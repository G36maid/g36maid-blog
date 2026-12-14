---
title: "Cargo 在 nightly 預設瘦身 target/：-Zembed-metadata=no 實驗開跑"
description: "Cargo 團隊在 nightly 預設啟用 -Zembed-metadata=no，砍掉 pipelined compilation 造成 .rmeta 與 .rlib 重複儲存的 crate metadata，替 target/ 目錄省下最多約三成體積。整理機制原理、三種 opt-out 方式、驗證方法與手動連結 .rlib 時的踩雷點，數字全部引用原文實測。"
pubDate: 2026-08-19T13:58:07+08:00
category: programming
tags: ["rust", "cargo"]
draft: false
source: "facebook"
sourceType: "連結分享"
sourceTimestamp: 1787119087
---

> 本文擴寫自 2026-08-19 的 Facebook 連結分享（原稿只貼了 Inside Rust 文章的連結）。擴寫於 2026-12-14；文中的 `target/` 體積數字皆出自該文原文實測，我沒有重跑。

看到 Inside Rust 那篇「Experiment in reducing target directory size on nightly」的第一反應是好早就該有了。寫 Rust 的人大概都遇過：`target/` 動輒長到幾十 GB，磁碟緊張的開發機得反覆 `cargo clean`，CI 的快取空間更是被吃得毫不手軟。在 2025 年的 State of Rust 問卷裡，「編譯產物占太多磁碟空間」是被回報第二多的問題，只輸給編譯速度（[問卷結果](https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results/)）。

先講清楚定位：這是 Cargo 團隊放在 nightly 上的實驗，不是穩定功能。改動在 2026-08-17 合進 cargo master（[PR #17267](https://github.com/rust-lang/cargo/pull/17267)），之後的 nightly 工具鏈會預設啟用 `-Zembed-metadata=no`。作者 Kobzol 在 PR 裡講明這是為了在野外觀察實際影響、蒐集回饋，還沒有要 stabilize；他在討論裡預估實驗跑個三個月左右應該就夠判斷。遇到問題就回報 issue，撐不住就 opt-out，穩定期望就是這樣，別當成已定案的新預設行為去依賴。

## 1. target/ 為什麼會肥

文章點出三個原因：Cargo 預設從零編整個依賴圖、debug 資訊、增量編譯的中間產物。前兩個關掉有代價（編譯變慢、程式沒辦法 debug），但第三個來源——crate metadata——其實被重複存了兩份。

Rust 1.38 開始的 [pipelined compilation](https://blog.rust-lang.org/2019/09/26/Rust-1.38.0/#pipelined-compilation) 會讓 library crate 先把 `.rmeta`（給下游用的 metadata）吐出來，下游不用等完整程式碼就能開工。問題是等 library 編完，最終產出的 `.rlib` 裡又把同樣一份 metadata 塞進去。結果每個 library 的 metadata 在磁碟上存兩次：`.rmeta` 一份、`.rlib` 一份，量大的時候相當可觀。

其實這招不是這篇文章才出現。Kobzol 自己在 2025 年 6 月就寫過一篇[用 `-Zno-embed-metadata` 縮減 cargo target 目錄體積的測試文章](https://kobzol.github.io/rust/rustc/2025/06/02/reduce-cargo-target-dir-size-with-z-no-embed-metadata.html)，當時還得手動傳 flag。這次差別在於 cargo 正式接手：rustc 端的 `-Zembed-metadata` flag 在 [rust PR #137535](https://github.com/rust-lang/rust/pull/137535) 實作（2025-04-01 合併，延伸自 bjorn3 的 #120855），cargo 端支援在 [cargo PR #15378](https://github.com/rust-lang/cargo/pull/15378) 合併，整體追蹤在 [cargo issue #15495](https://github.com/rust-lang/cargo/issues/15495)。

## 2. 怎麼開

答案是不用開：只要 cargo 和 rustc 都是 nightly（或 dev build），新版 cargo 會自動傳 `-Zembed-metadata=no` 給 rustc，`.rlib` 從此只剩小小的 metadata stub。stable 工具鏈完全不受影響，用其他 build system 的專案也無關。細節記錄在 [Cargo Book unstable features 的 embed-metadata 段](https://doc.rust-lang.org/nightly/cargo/reference/unstable.html#embed-metadata)。

遇到問題要退回舊行為，有三種 opt-out 方式。命令列直接傳 flag（注意是傳給 cargo，不是丟進 `RUSTFLAGS`，因為 cargo 自己要讀這個值）：

```console
$ cargo +nightly -Zembed-metadata=yes build
```

或用環境變數：

```console
$ CARGO_UNSTABLE_EMBED_METADATA=true cargo +nightly build
```

或寫進 `.cargo/config.toml`：

```toml
[unstable]
embed-metadata = true
```

## 3. 怎麼驗證生效

最直接的是量測比較。清掉重建之後看體積：

```console
$ cargo clean && cargo +nightly build
$ du -sh target
```

想確認 flag 真的有傳下去，開 verbose 看 rustc 的呼叫參數：

```console
$ cargo +nightly build -v 2>&1 | grep embed-metadata
```

原文的量測方法是用 rustc 1.100.0-nightly (67854e511 2026-08-15) 在 x86_64-unknown-linux-gnu 上編 serde 和 cargo 本體，比較前後的 `target/` 大小。差距取決於 metadata 在整個 `target/` 裡占的比重：serde 在 dev profile 預設設定（開增量編譯與 debuginfo）下從 179.70 MiB 降到 171.29 MiB，只省 4.7%；關掉增量編譯和 debuginfo 的 release 設定則是 40.88 降到 28.68 MiB，省 29.8%。cargo 本體更明顯，最好情況省 33.4%（807.05 → 537.15 MiB），絕對值接近 300 MiB。這些全是原文表格的數字，我沒重跑，你的專案會省多少得自己量。

## 4. 限制與何時不該開

多數人不用有任何動作，但兩種情況會踩到。第一是手動拿 `.rlib` 來連結的工具：metadata 已經不在 `.rlib` 裡，要另外把對應的 `.rmeta` 也用 `--extern` 傳給編譯器，不然會看到這個錯誤：

```text
error: only metadata stub found for `rlib` dependency `foo`
please provide path to the corresponding .rmeta file with full metadata
```

第二，cargo 目前不會把 `.rmeta`「uplift」到 `target/<profile>/` 頂層——`.rlib` 會被搬上去當最終產物，`.rmeta` 不會，得翻巢狀的 build 目錄或靠 [cargo 的 JSON output](https://doc.rust-lang.org/cargo/reference/external-tools.html#json-messages) 找路徑。這個問題記錄在 [cargo issue #17359](https://github.com/rust-lang/cargo/issues/17359)，還開著，修復 PR 也在跑。

所以何時不該開：工具鏈會手動消費 `.rlib`、或 pipeline 依賴 `.rmeta` 出現在固定路徑，這種情況先用上面的方式 opt-out，等問題收斂。反過來，受益最大的正是磁碟緊張的開發機和 CI 快取瘦身——尤其 release 或無 debuginfo 的建置，兩三成的目錄體積是白撿的。之前試過用 Btrfs reflink 複製 `target/` 當快取（[/blog/btrfs-cow-rust-build-cache/](/blog/btrfs-cow-rust-build-cache/)），那條路卡在 Cargo 指紋上；這次官方直接從產物本身下手，算是同一個痛點的另一條路線。至於會不會進 stable，等 Cargo 團隊看完回饋再說，把追蹤 issue 訂閱起來等消息就好。
