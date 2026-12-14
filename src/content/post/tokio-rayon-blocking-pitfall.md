---
title: "在 Async Rust 中混用 Tokio 與 Rayon 的陷阱"
description: "把 rayon 的 par_iter 直接寫進 async handler，會卡死 Tokio worker 讓整個服務假死。整理 PostHog 生產事故的教訓：thread pool 預算分配、spawn_blocking 與 block_in_place 的語意差別、rayon::spawn 加 oneshot 通道的橋接寫法，以及 semaphore 背壓與小批次不平行化的取捨。"
pubDate: 2026-04-21T14:38:21+08:00
category: programming
tags: ["rust", "async", "tokio", "rayon"]
draft: false
source: "facebook"
sourceType: "連結分享"
sourceTimestamp: 1776753501
---

> 本文擴寫自 2026-04-21 的 Facebook 連結分享（原稿只貼了 PostHog 那篇文章的連結）。擴寫於 2026-12-14，文中的延遲與吞吐量數字皆出自該文原文。

> 讀到 [PostHog 的〈Untangling Tokio and Rayon in production〉](https://posthog.com/blog/untangling-rayon-and-tokio)時馬上想到這個坑：把 `par_iter()` 直接寫進 async handler，壓測時 p99 偶爾暴衝，當下一直懷疑資料庫。這篇是他們 feature flags 服務的生產事故檢討，以下數字都是文中原數，我把它整理成可以照著做的步驟。

## 1. 兩套執行緒池，預設都想吃滿所有核心

Tokio 的 multi-thread runtime 預設開的 worker thread 數等於 CPU 核心數，[Rayon](https://docs.rs/rayon/latest/rayon/fn.current_num_threads.html) 的全域 thread pool 預設也是同一個數字。兩套疊在一起、又沒做任何協調，就是雙倍執行緒搶同一份 CPU 預算。PostHog 在 Kubernetes pod 裡同時用這兩套，執行緒直接超訂一倍，Linux 的 CFS 排程器開始 throttling：平均 CPU 使用率明明不高，延遲卻一陣一陣地噴。教訓很簡單——只要行程裡跑了不止一個 thread pool，預算就得自己分配，crate 的預設值都假設機器上只有它。

## 2. par_iter 放進 async handler 的後果

最原始的寫法長這樣：

```rust
async fn evaluate_flags(flags: &[Flag]) -> Vec<Outcome> {
    // Tokio worker thread 被卡死在這一行
    flags.par_iter().map(|f| eval(f)).collect()
}
```

Tokio worker 的本業是輪詢 future、推進 I/O。一旦它原地等 Rayon 算完，這個 worker 上其他的 future 就沒人 poll：HTTP 不回、DB 查詢卡住、連線池看起來 100% 滿載——但資料庫端一切正常，因為應用根本還沒走到「開始查詢」那一步，是應用層整個凍結了。PostHog 的服務就這樣 p99 噴到 2.5 秒、閘道器狂吐 504，加 pod 也沒用，因為問題在每一個 pod 裡面。

## 3. 作法一：spawn_blocking 把工作丟出去

[tokio::task::spawn_blocking](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html) 把 closure 丟到專門允許阻塞的執行緒池，回傳的 `JoinHandle` 照樣可以 `.await`：

```rust
let res = tokio::task::spawn_blocking(move || {
    flags
        .into_par_iter()
        .map(|f| eval(f))
        .collect::<Vec<Outcome>>()
})
.await
.unwrap();
```

官方文件有兩個提醒：blocking pool 的上限預設非常大（它本來是為各種同步 I/O 設計的），拿來跑 CPU-bound 工作時要用 semaphore 之類的機制限制並行數；文件也直接點名 Rayon 是這種場景的好選擇。另一個容易搞混的 API 是 [tokio::task::block_in_place](https://docs.rs/tokio/latest/tokio/task/fn.block_in_place.html)：它不換執行緒，而是告訴 runtime「這條執行緒要卡住了，先把其他 task 移走」，所以只在 multi-thread runtime 有效，在 `current_thread` runtime 上呼叫會直接 panic。它能緩解但解決不了重活，CPU-heavy 的部分還是該交給別的池。

## 4. 作法二：rayon::spawn 加 oneshot 通道當橋

PostHog 最終採用的做法是給 Rayon 自己的 lane：用 `rayon::spawn` 把工作排進 Rayon 的 pool，算完用 `tokio::sync::oneshot` 把結果送回 async 世界（這個模式出自 Tokio 維護者 Alice Ryhl 的 [Async: What is blocking?](https://ryhl.io/blog/async-what-is-blocking/)）：

```rust
let (tx, rx) = tokio::sync::oneshot::channel();

rayon::spawn(move || {
    let processed = flags
        .into_par_iter()
        .map(|f| eval(f))
        .collect::<Vec<Outcome>>();

    let _ = tx.send(processed);
});

let res = rx.await.unwrap();
```

這樣 Tokio worker 排完隊就走人了，等結果的是 future，不是執行緒。細節有兩個：一，用 [ThreadPoolBuilder](https://docs.rs/rayon/latest/rayon/struct.ThreadPoolBuilder.html) 把 pool 執行緒數釘死，因為 Rust 的 `available_parallelism()` 在容器裡讀到的是 cgroup limit，PostHog 特別把執行緒數綁在 CPU request 上，免得 pool 開出比保證資源更多的執行緒；二，外圍再加一個 semaphore 當洩壓閥，最多 N 批工作在飛，池滿了就在 async 端非同步等待，Rayon 內部的 queue 才不會在流量尖峰無限成長。

## 5. 不是每個請求都值得平行

PostHog 事後統計，85–90% 的請求其實只有少量 flag，付了平行調度的 overhead 卻沒賺到什麼。他們設了門檻：低於 200 個 flag（歐盟 100）就用循序跑，這是他們整批修改裡最簡單也最有效的一條。Rayon 的文件本來就講它適合夠大的資料集，協調開銷才攤得平，所以我後來寫平行化之前都會先看資料量級。

改完之後，他們的服務在固定 50 個 pod 上撐住每秒約 13,000 個請求，p99 從 2.5 秒的尖峰變成一條 94 ms 的平線，連線池使用率掉到約 10%。同一類問題在 Node.js event loop、Go 的 goroutine 排程上也會發生：cooperative scheduling 撞上有限算力時，卡住 I/O 執行緒永遠是第一嫌疑犯。之後再用 Axum 之類的 async 框架寫服務（像之前整理的 [Rusty-BBS](/blog/rusty-bbs-architecture/) 架構），CPU-heavy 的段落都會先問自己一句：這段會不會把 worker 卡住？
