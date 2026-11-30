---
title: "Tailscale 用 Rust 重寫 tsnet：tailscale-rs preview 觀察"
description: "Tailscale 2026-04 刊出 tailscale-rs 預告：以 Rust 重寫的 tsnet 函式庫、附 Python/Elixir/C bindings。從自架 headscale 的視角看這個 preview 的內容、限制，以及「終於知道為什麼招 Rust 工程師」的呼應，文末附 2026-11 進度更新。"
pubDate: 2026-04-17T02:47:33+08:00
category: self-hosting
tags: ["tailscale", "rust", "tsnet", "headscale", "self-hosting"]
draft: false
source: facebook
sourceType: "相片"
sourceTimestamp: 1776365253
media:
  - /media/2026-04/122157550142958395.jpg
---

> 本文原是 2026-04-17 的一則短文：一張 Tailscale 官方部落格截圖，配一句「終於知道為什麼他們之前要招 Rust 工程師了」。2026-11 回頭把當時的脈絡與查證補齊成完整一篇，文末另附 2026-11 的進度更新。

![Tailscale 官方部落格截圖：〈Meet tailscale-rs, our new Rust library preview〉，2026-04-15 刊出，作者 David Anderson](/media/2026-04/122157550142958395.jpg)

2026 年 4 月 15 日，Tailscale 在[官方部落格](https://tailscale.com/blog/tailscale-rs-rust-tsnet-library-preview)刊出這篇預告：他們正在用 Rust 寫一份「函式庫版」的 Tailscale，程式碼放在 [tailscale/tailscale-rs](https://github.com/tailscale/tailscale-rs)（BSD-3-Clause 授權），以實驗性 preview 的名義公開。我當時的第一個反應，就是那句感慨：終於知道為什麼他們之前要招 Rust 工程師了。

因為早在 2025 年，Tailscale 的職缺頁就掛過「Software Engineer, Networking (Rust)」，描述裡的關鍵字很具體：物聯網用的 Tailscale client、嵌入式與資源受限環境、控制平面與 relay 的網路功能、在團隊內推動 Rust 的最佳實務。當時看只覺得是一般擴編，現在對起來，那批人做的就是 tailscale-rs。

先說 tsnet 是什麼。Tailscale 除了裝在系統上的 daemon，還有一個 Go 函式庫 tsnet：把 Tailscale 直接編進自己的程式，程式本身就成了 tailnet 上的一台 device，完全不用動 OS 的網路棧。官方拿它寫了 setec、tsidp、golink、tclip 這些單 binary 服務，社群也有人拿它做 reverse proxy。tailscale-rs 就是同一個概念的 Rust 版：API 長得像砍掉不少功能的 tsnet，在程式裡開一台 device，之後直接對 tailnet 裡的節點講 TCP/UDP，也能跟 Go 版 client 互通。除了 Rust 原生使用，還附 Python、Elixir、C 三種 FFI bindings，另有接 axum 的 glue crate。

有人會問：給非 Go 語言用的方案不是已經有 libtailscale 了嗎？問題在它的實作方式——第一次被呼叫時，它會在對方的 process 裡整個拉起一個 Go runtime，然後照樣跑 tsnet。Go runtime 對 process 生命週期很有自己的意見，跟另一個同樣有意見的 runtime（部落格舉的例子是 Ruby VM）住在同一個 process，下場就是互踩到 crash。所以選 Rust 的理由很直接：沒有自己的強勢 runtime、FFI 介面跟 C 一樣普及、又有記憶體安全的保證。三個條件同時滿足，他們認為 Rust 是唯一合適的選擇。

至於「是不是要把整個 Tailscale 重寫成 Rust」，部落格自己就留了一個標題在問，答案是重寫了核心、但 Go 版不會被取代：桌面 client、tsnet 照舊維護，兩套實作會並行一段時間。他們也認真評估過在 Go codebase 裡逐步抽換成 Rust 的原地改寫，結論是最糟的走法——主要團隊還是 Go 陣營，混著寫會拖慢出貨速度，Rust 部分還得沿用 Go 的既有結構，寫不出道地的 Rust。分開兩個 codebase 各自發展，反而對雙方都乾淨。

四月當下的 preview 能動的範圍很窄：TCP/UDP socket、跟 Go client 互通，僅此而已。所有流量都走 DERP relay，P2P 直連與 NAT traversal 全是 TODO；沒有 DNS，只能用 IP 撥號；exit node、Tailscale SSH、Taildrop 更是別想；程式碼也還沒做外部安全稽核，官方明講先別拿去進 production。

對自架派來說，這條路線有趣的地方在部署形狀。我的 tailnet 控制端是 headscale（升級 v0.23 的過程寫過[一篇](/blog/headscale-v023-upgrade/)），client 端向來得裝一個 daemon；而「程式即節點」的模式最適合的，正是那些不值得跑整個 daemon 的場景——小 VPS 上一支 script 想進 tailnet、容器環境不允許動網路棧、單板機上記憶體得省著用。Rust 版又多一層意義：不用把 Go runtime 塞進別人的 process，各語言寫的既有服務都能直接掛上 tailnet。headscale 能不能餵 tailscale-rs，我當時沒測過，不代它打包票。順帶一提，我的 tailnet 節點上下線通知也是自架環境在處理的（[另一篇](/blog/headscale-notifier-online-offline/)），如果未來服務都用 library 形式嵌進 tailnet，這類管理工具的想像空間會不太一樣。

回到那句話。「終於知道為什麼他們要招 Rust 工程師」的後半段是：這家公司把哪種語言該寫哪一層想得相當清楚——Go 繼續守既有產品線，Rust 去開嵌入式與異質語言的新戰場，招人只是提前兩年給你的一點線索而已。

## 2026-11 update

以 2026-11-30 對 repo 的實查為準：tailscale-rs 仍在 pre-1.0，repo 描述還掛著「preview, experimental」，但七個月下來推進不少。release 已到 v0.7.1（2026-11-06），crate 上了 crates.io，GitHub 約 1,273 stars。v0.4.0 加入 STUN，direct connections 在多數場景已可用，macOS 也補到與 Linux/Windows 同級；v0.6.0（2026-09-17）完成了 ts_tunnel 加密部分的第三方安全稽核並修掉相關發現，README 的安全警語與 TS_RS_EXPERIMENT 環境變數要求都移除了。還缺的照 README 實寫：NAT traversal 仍標 work in progress、部分情況會退回 DERP，MagicDNS、exit node、subnet router 都還在 unsupported 清單。跟四月「只能走 DERP、別用」相比，已經是可以認真試的階段，只是要進 production 前仍建議盯著 issue tracker。
