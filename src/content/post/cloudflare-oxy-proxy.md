---
title: "Cloudflare 又在整新活了：NGINX、Pingora 到 Oxy 的邊緣代理大改組"
description: "2025-11 我在 FB 分享 Cloudflare Oxy，只留一句「酷東西」。這篇補齊脈絡：FL（NGINX+OpenResty+LuaJIT，2010 年起）→ Pingora（2022，對外代理，開源）→ Oxy（2023，內部 Rust 代理框架）→ FL2（2025-09，−10ms/+25%/CPU 減半）；對比 Envoy 與 NGINX 解釋為何邊緣 CDN 要自研 Rust proxy；同月 11-18 大停電的 unwrap() panic 與 2026-12 現況（Gen 13 全跑 FL2、吞吐翻倍）。"
pubDate: 2025-11-03T18:38:01+08:00
category: programming
tags: ["cloudflare", "rust", "nginx", "proxy", "pingora"]
draft: false
source: "facebook"
sourceType: "連結分享"
sourceTimestamp: 1762166281
---

> 本文擴寫自 2025-11-03 的一則 Facebook 分享短稿，當時全文只有「Cloudflare 又在整新活了 酷東西」兩行加一條連結。擴寫時間 2026-12-13。資料以 Cloudflare 官方部落格各篇公告為準，已逐條抽查連結；2026 年之後的最新狀況見文末 update。

## 當時在整什麼新活

2025 年 11 月初刷版面的 Cloudflare 新聞，主角其實不是 Oxy 本身——Oxy 的介紹文是 2023 年 3 月的舊文。真正的時事是 9 月 26 日 Birthday Week 那篇 [「Cloudflare just got faster and more secure, powered by Rust」](https://blog.cloudflare.com/20-percent-internet-upgrade/)：他們把服務了 15 年的核心請求處理層 FL 重寫成 Rust 版的 FL2，中位數回應時間少 10ms、第三方 CDN 測試效能提升 25%，CPU 用不到原本一半，記憶體更少。我在 FB 只留兩行「酷東西」，是因為整個故事要從三代代理架構一起看才有意思。

Cloudflare 每個請求的旅程：HTTP/TLS termination（NGINX）→ FL（跑 WAF、快取規則等產品邏輯的「大腦」）→ Pingora（抓 origin、做快取）。FL 的第一個 commit 是 2010 年 1 月創辦人 Lee Holloway 打的，比公司開幕還早九個月，技術棧是 NGINX 加 OpenResty 加 LuaJIT。

## 三代代理：Pingora、Oxy、FL2

[Pingora](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/) 先出場。2022 年公告、[2024 年開源](https://github.com/cloudflare/pingora)，Rust 加 Tokio 寫的對外代理，每天超過一兆請求，只需要舊 NGINX 基礎設施三分之一的 CPU 和記憶體。公告講得很白：NGINX 在他們的規模下撐不住，worker process 各自維護連線池，對 origin 的連線重用率就是上不去；他們連 hyper 都嫌不夠彈性，直接在 tokio 上自建 HTTP 實作。

[Oxy](https://blog.cloudflare.com/introducing-oxy/) 則是「內部的下一代代理框架」，2023 年 3 月介紹。Zero Trust Gateway、iCloud Private Relay 第二跳、內部 egress routing 都是它的應用，工程師寫幾百行 code 就能起一個 production 等級的代理。特點在 on-ramp/off-ramp 從 L3 開到 L7，還能強制解封裝：收到 IP 封包可以往裡拆出 UDP，再嗅探出 HTTP/3，同一段程式處理三層；TLS 用自家的 BoringSSL fork。graceful restart 靠 [systemd socket activation 加一個 restart coordination socket](https://blog.cloudflare.com/oxy-the-journey-of-graceful-restarts/)——新版沒驗過就不讓舊版退場，失敗用 exit code 回報，這套後來抽成開源的 [shellflip](https://github.com/cloudflare/shellflip)。公告明講 Pingora 和 Oxy 曾考慮合併，但目標差太多：Pingora 專攻「跟整個混亂的網際網路連線時的疑難雜症」，Oxy 是套能承載業務邏輯的多功能平台。FL2 兩者都用。

## 為何要自研，Envoy 不行嗎

對比一下：Envoy 是 C++ 的通用 data plane，強項在 xDS 動態設定和生態；NGINX 是設定檔驅動的 C 程式。Cloudflare 處理掉全球約五分之一的 web 請求，需要的是能跟內部基建（Unimog 負載均衡、Quicksilver 設定同步、egress 網路）緊密整合、L3 到 L7 都可程式化、還能在自家硬體上榨效能的框架，現成品沒有一個給得起。語言選 Rust 則有歷史傷痕：[2017 年 Cloudflare 曾因 C parser 的記憶體漏洞洩漏敏感資料](https://blog.cloudflare.com/incident-report-on-memory-leak-caused-by-cloudflare-parser-bug/)，之後整個公司往 memory-safe 語言靠。FL2 公告裡還有個務實細節：FL1 混著 C、Lua、Rust 三種語言，光在層與層之間轉換資料表示就燒掉大量 CPU 和記憶體，單一 Rust codebase 直接把這筆稅收走。

## 三週後：unwrap() 大停電

我 11 月 3 日分享 Oxy 時，心裡想的是「把 15 年的技術債一次還清」。三個星期後，2025-11-18，就被現實打臉——順便驗證了新架構的性質。當天 11:20 UTC 起，[核心流量大規模 5xx](https://blog.cloudflare.com/18-november-2025-outage/)，五個多小時才完全恢復。肇因是 ClickHouse 權限調整讓 bot management 的 feature file 從約 60 筆暴增到 200 多筆，撞上 FL2 預留的 200 筆上限，Rust code 一個 `unwrap()` 在 Err 上 panic：

```
thread fl2_worker_thread panicked: called Result::unwrap() on an Err value
```

worker 執行緒成串死掉，5xx 牆就來了。諷刺的地方有兩層：舊 FL1 對同樣情境有 graceful handling，新的 FL2 code 把 Result 一路鏈上去最後 unwrap 掉；Rust 擋的是記憶體不安全和 data race，擋不了工程師對輸入的錯誤假設。Cloudflare 把出事的 code 原樣貼在 postmortem 裡，這份透明度倒是無話可說。（該不該 unwrap，寫 Rust 服務時的取捨我以前也記過一篇：[/blog/rusty-bbs-architecture/](/blog/rusty-bbs-architecture/)。）

## 2026-12 update

一年過去，幾個後續：

- FL1 原訂 2026 年初關閉。2026 年 3 月的 [Gen 13 伺服器公告](https://blog.cloudflare.com/gen13-launch/)證實新世代機隊直接跑 FL2：同一台 Turin 機器上，FL1 換 FL2 每單位 CPU 的請求量提升 50%，相對 Gen 12 延遲低 70%，整機吞吐翻倍——FL2 對大 L3 cache 的依賴低，讓他們敢換核心數更多、cache 更小的 CPU。
- 最後一塊 NGINX（HTTP & TLS termination）的 Rust 重寫，9 月公告預計 2026 年初完成；我沒找到明確的完工公告，先不寫死。
- 2026 年 4 月的[網路效能更新](https://blog.cloudflare.com/network-performance-agents-week/)稱，FL2 遷移後對全球頂尖網路的效能領先擴大到 60%。

回頭看，「又在整新活」的直覺沒錯。只是 2026 年結帳時，新活的代價（那個 unwrap）跟收穫（Gen 13 翻倍）是一起到貨的。走到「沒有 NGINX 可退」這一步之後，邊緣層的每一次事故都會是自家 Rust 的責任——11-18 那次只是預演。
