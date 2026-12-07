---
title: "半年前的開坑清單，年底結算：我其實有很多想寫的"
description: "2026-04-28 在 Facebook 貼出的部落格寫作坑清單（六大類 38 個條目），半年後逐類結算：OS & Filesystems 兌現率最高、AI & Context Engineering 從清單末位長成產能冠軍，也留下 Ext/ZFS、Nginx 101、Tauri vs Electron、LSP 等還開著的坑。"
pubDate: 2026-04-28 08:49:49 +0800
category: essay
tags: ["blog", "寫作", "開坑", "雜談"]
draft: false
source: "facebook"
sourceType: "貼文"
sourceTimestamp: 1777337389
---

> 本文擴寫自 2026-04-28 的 Facebook 貼文（原稿就是下面那份坑清單本身，題目是「我其實有很多想寫的，而且我手邊有蠻多文件」）。半年後的 2026-12-07 回頭結算：哪些坑填了、哪些還開著。填好的坑直接連到對應文章。

我其實有很多想寫的，而且我手邊有蠻多文件。四月底我把這些東西全部攤開來，列成一張六大類、三十八個條目的清單貼上 Facebook，當作對自己的公開承諾——開坑的意思就是遲早要填。半年過去，回頭數一數，發現填坑的速度比想像中好，但分佈非常不平均：有的類別整個長成了系列，有的類別一行都沒動。與其再開新坑，先把這份藍圖拿出來結算一次。原稿照貼：

> - OS & Filesystems
>   - Arch Linux 專題
>     - How/When/Why：你什麼時候、為什麼需要，以及如何上手 Arch Linux？
>     - DE (Desktop Environment) 與 WM (Window Manager) 該選誰？
>   - 現代檔案系統 (Modern Filesystem) 專題
>     - 穩紮穩打的標準配備：Ext 家族 (Ext3/Ext4)
>     - 企業的終極選擇：ZFS 原理與實戰
>     - 現代化與快照：Btrfs
>     - 隕落的新星：Bcachefs
>     - 其他 FS 介紹
>     - 特殊 FS 介紹
> - Networking & Infra
>   - Mesh VPN 與 Tailscale 系列
>     - 基礎篇：Tailscale 完全教學與快速上手
>     - 進階篇：Tailscale 核心 CLI Flag 詳解
>     - 實戰篇 (1)：Tailscale 應用之 Subnet-router (子網路路由)
>     - 實戰篇 (2)：Tailscale 應用之 Docker-compose Sidecar
>     - 深度解析：從 Headscale 原始碼分析 Mesh VPN 的運作原理
>   - 其他內網穿透與 VPN 技術方案比較
>     - Cloudflare Tunnel
>     - ZeroTier
>     - WireGuard 原理與應用
>   - 網路服務的好朋友：Reverse-proxy (反向代理)
>     - Nginx 101
>     - Traefik 201
> - Homelab
>   - 我的 homelab 配置
>   - 常見的放在 Homelab 的實用服務
> - DevOps
>   - Docker 與 Docker-compose 實戰指南
>   - Dockerfile 最佳化
>   - 從單機跨入 Kubernetes (k8s) 的第一步
>   - 從 GitHub Actions 了解 CI/CD
>   - 什麼是 IaC？以 Ansible 與 Terraform 為例
> - Rust
>   - Async Rust 專題
>     - Async Rust 基礎：Future、Waker 與 Await 的底層機制
>     - Async Rust runtime：以 Tokio vs Rayon 為例
>   - 現代前端與 UI 框架
>     - 跨平台桌面框架：Tauri vs Electron
>     - 2026 年的 Rust 框架：Leptos or Dioxus？
>   - Ratatui：TUI in Rust
>   - Functional programming（待補）
> - Editor
>   - 編輯器的前世今生：從 Vim/Emacs/Notepad 到 Atom/Atom Shell，再到 VSCode/Cursor/Zed（+Electron 的誕生）
>   - 什麼是 LSP (Language Server Protocol) 與 Tree-sitter？
>   - 新世代極速編輯器：Zed 與其背後的 GPUI 框架解析
> - AI & Context Engineering
>   - Agent 基礎與設定
>     - OpenCode 教學：什麼是 AI Agent？
>     - 系統提示詞工程：如何寫出正確的 AGENTS.md？為什麼它對專案如此重要？
>   - Agent 架構與進階實戰
>     - 任務拆解與協作：平行 Agent (Parallel) 還是子代理 (Subagent)？
>     - Context Engineering：什麼是 Editing History？為什麼它目前這麼少見？

## OS & Filesystems：兌現率最高的一區

檔案系統專題填得最徹底。Btrfs 一口氣寫了四篇：[RAID5/6 的設計缺陷盤點](/blog/btrfs-raid56-flaws/)、[斷電實驗室裡實測 RAID5 掉資料](/blog/btrfs-raid5-power-cut-lab/)、[Linux 7 的 large-block direct I/O 支援](/blog/btrfs-linux7-large-block-dio/)，還有[拿 Rust 狂改 build cache 逼出 CoW 效能問題](/blog/btrfs-cow-rust-build-cache/)的實錄；對照組另外補了一篇 [APFS 的設計比較](/blog/apfs-design-vs-btrfs/)。Bcachefs 兩篇：一篇整理它跟 btrfs maintainers 之間的[歷史恩怨](/blog/bcachefs-btrfs-maintainers/)，一篇記錄 2026 年 6 月[拿掉「實驗性」標籤](/blog/bcachefs-experimental-label-removed/)的來龍去脈。[10TB 硬碟的 SMART 健檢](/blog/10tb-hdd-smart-checkup/)勉強算這區的番外篇。

Arch 則變成兩篇實錄：[Framework 13 從零裝機](/blog/framework-13-arch-linux-install/)，和[2025 年那台主力機的重裝筆記](/blog/arch-install-notes-2025/)。還開著的：How/When/Why 的 Arch 總論、DE vs WM 之爭、Ext 家族、ZFS，以及「其他/特殊 FS」兩個萬用坑。

## Networking & Infra：重心整條滑走

Mesh VPN 是長歪得最嚴重的一條。原訂五篇的 Tailscale 系列，基礎教學補齊了，但重心整個滑向自架 Headscale：[v0.23 大改版的升級與重構](/blog/headscale-v023-upgrade/)、[上下線通知系統](/blog/headscale-notifier-online-offline/)、一路做到 [DERP 客戶端驗證的實作](/blog/derp-client-verification-implementation/)——越寫越深，原訂的「CLI Flag 詳解」反而不重要了。完全沒動的：Cloudflare Tunnel、ZeroTier、WireGuard 原理、Nginx 101 和 Traefik 201。反向代理這個坑每次架新服務都會痛一次，但始終沒痛到動筆。

## Homelab

配置文寫了，實際內容比清單上那一行多不少。實用服務側兌現了幾篇：用 [fclones 替照片庫去重](/blog/fclones-photo-dedup-homelab/)、在 [BSD NAS 上玩 OPNsense 巢狀虛擬化](/blog/bsd-nas-opnsense-nested-virt/)、[租屋處的暗線佈線](/blog/rental-ethernet-concealed-wiring/)，還有[繞過中華電信數據機 QR code 綁定](/blog/chunghwa-modem-qrcode-bypass/)那段折騰。

## DevOps：教學全數逾期，意外產物倒是一片

Docker 與 compose 實戰、Dockerfile 最佳化、k8s 入門、GitHub Actions、IaC——五個教學坑一個都還沒填。這區倒是出了清單上沒有的東西：[一次 IaC 在 production 出包的事故覆盤](/blog/ai-iac-production-incident/)。動手側有[整套線上評測系統搬起來跑](/blog/cms-online-judge-deployment/)、[實習報告](/blog/moxa-internship-report/)，還有[拆解 uv 內部實作](/blog/uv-internals-case-study/)——最後這篇本來不在任何清單上，是讀源碼讀上癮的副產品。

## Rust

Async 專題寫了一半：Future/Waker 底層機制還是坑，Tokio vs Rayon 倒是寫了。原本標「待補」的 functional programming 兌現成一篇 [Haskell 的 lazy evaluation 與精度問題](/blog/fp-lazy-eval-precision/)。Tauri vs Electron、Leptos or Dioxus、GPUI 解析——前端框架的坑全數開著。Ratatui 沒寫成教學，實作倒是累積不少：[brainfuck 直譯器與 benchmark](/blog/brainfuck-rs-benchmark/)、[Terminal Shop 的 TUI](/blog/ssh-terminal-shop-tui/)、[自幹 BBS 的架構文](/blog/rusty-bbs-architecture/)。另外還有一篇計畫之外的：NVIDIA 發布 Rust-To-CUDA 編譯器當天跟進寫的 [CUDA-Oxide 介紹](/blog/cuda-oxide-rust-cuda/)。

## Editor

編輯器的前世今生寫了，LSP 與 Tree-sitter 還開著。Zed 從單獨一坑長成一整條產線：[port 到 FreeBSD](/blog/zed-freebsd-port/)（因為我自己要用）、[remote 開發架構拆解](/blog/zed-remote-architecture/)，中間夾了好幾篇日常折騰。玩 TUI 的過程裡，連 [SSH 的 TERM 環境變數](/blog/ssh-term-environment/)都考據了一輪——這篇也是清單上沒有的。

## AI & Context Engineering：清單末位變產能冠軍

當時排在最後的一區，半年後變成產能最高的。Agent 基礎側：[opencode 用一個月的心得](/blog/oh-my-opencode-one-month/)、[系統提示詞的演化史](/blog/system-prompt-evolution/)、[同行註解與 AGENTS.md 規則的取捨](/blog/same-line-comments-agent-rules/)。架構側：[平行 agent 與子代理的安全分析](/blog/multi-agent-security-analysis/)、[MCP 的 code execution 模式](/blog/mcp-code-execution-mode/)、[moodle-mcp 開發日誌](/blog/moodle-mcp-devlog/)、[Ox alpha 的指紋事件](/blog/ox-alpha-fingerprint/)，連 [GPT 能不能當 LLM 的通稱](/blog/gpt-is-not-a-generic-term-for-llms/)這種考據文都寫了。模型側又是另一片：[EXL3 量化跑 GLM 的本機部署](/blog/exl3-glm-local-deploy/)與[後續進度](/blog/miaai-exl3-progress/)、[DGX Spark 上用 pi agent 打 AoC](/blog/dgx-spark-deepseek-pi-agent-aoc/)、[GLM 拆 Ghidra 做逆向](/blog/glm-ghidra-llm-reverse/)、[Gemini 的偏好蒸餾](/blog/gemini-preference-distillation/)、[Debian 社群的 genAI 投票](/blog/debian-genai-contribution-vote/)。這區的坑越填長得越快，清單上原本只有四個題目。

## 結算

三十八個條目，半年填了十五個上下，四成左右。分佈很有訊息量：寫出來的都是過程中真的動手踩到的——裝機、檔案系統爆掉、self-host 折騰、agent 用到出事；還開著的多半是「總論式」題目：Ext/ZFS 比較、Nginx 101、Docker 入門、DE vs WM。原因不難猜：教學文得先假設自己夠懂，實錄只要夠痛。

還開著的坑就照舊掛著。這份清單會過時，但「手邊有蠻多文件」到今天依然成立——照這個速度，下一次結算大概又是半年後。
