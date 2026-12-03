---
title: "Gemini Spark 的沙盒環境實測：gVisor、Debian 12 與一份鎖死的工具鏈"
description: "從四張截圖重走 Gemini Spark 沙盒實測：4.19.0-gvisor kernel 指紋、Debian 12 的 Python 與 gcc 工具鏈、網路全封限制、持久性查不到的部分，與本機 opencode agent 的鏡像對比。"
pubDate: 2026-07-31T19:57:37+08:00
category: ai
tags: ["gemini", "spark", "sandbox", "gvisor", "agent"]
draft: false
source: "facebook"
sourceType: "相片"
sourceTimestamp: 1785499057
---

> 本文擴寫於 2026-12-03。原稿是 2026-07-31 的 Facebook 相片短稿，全文只有「Gemini spark 的沙盒環境：」一句加四張手機截圖，當時只存圖沒寫脈絡，趁重讀草稿把這四張圖當實測紀錄整理成一篇。

七月底 Gemini Spark 在台灣上線，我拿到當天就想戳一個問題：號稱能代你跑任務的 agent，程式到底跑在哪？官方文案只說跑在 Google Cloud 的代管環境，消費端 app 從沒交代過細節。與其信文案，不如直接問它本人。

## 先講名字：spark 是哪個 spark

命名先查證。「Gemini Spark」是 Google 的正式產品名：2026 年 5 月 I/O 發表，定位 24 小時背景運作的個人 agent；7 月 29 日官方部落格宣布台灣開放給 Google AI Pro 訂閱戶，由 Gemini 3.6 Flash 驅動，還會越用越懂你的偏好（我把 Gemini 調教成懂我的工具的路線不同，心得在[另一篇](/blog/gemini-preference-distillation/)）。原稿的「spark」就是它，與 NVIDIA 那台被我拿來跑 DeepSeek 的[ DGX Spark 小主機](/blog/dgx-spark-deepseek-pi-agent-aoc/)只是撞名，兩個我都碰過，剛好湊成一對雙關。

比較尷尬的是「沙盒」二字。Google 只在企業端文件描述 Spark 的執行環境：每項任務在全新且短暫的 VM 裡執行，流量走 Agent Gateway。Gemini app 端沒有沙盒規格的官方文件，以下環境細節全是從對話裡問出來的，Google 沒背書，查不到文件佐證的部分我會明講。

## 第一步：問環境資訊

進入方式很單純：Gemini app 開對話下指令，它要執行程式時就會用到沙盒。我想看系統規格，照慣例先叫 fastfetch：

```
使用 bash 執行 fastfetch 或是 neofetch
```

它回說環境沒預裝這兩個指令，改用內建指令查，報出來的規格相當詳細：

![叫 fastfetch 結果環境沒預裝，改用內建指令問出 Debian 12 + gVisor kernel](/media/2026-07/122170536824958395.jpg)

- OS：Debian GNU/Linux 12 (bookworm)
- Kernel：`Linux 4.19.0-gvisor x86_64`
- CPU：GenuineIntel，2 核心
- RAM：7.8 GiB，可用約 7.5 GiB

最有價值的是那串 kernel 字串。`4.19.0-gvisor` 是 gVisor 的指紋——Google 開源的 user-space kernel，在應用與宿主機核心之間攔截 syscall，Cloud Run 和 Gemini Enterprise Agent Platform 的沙盒都用它。第三方實測（my2cents.ai，2026-11）在 Gemini API 代管 agent 沙盒裡 `uname -r` 拿到一模一樣的字串，Debian 12 加 Python 3.11.2 的組合也和 Agent Platform Shell 沙盒的實測紀錄對得上。消費端沒文件，但這個指紋夠強，幾乎可斷定 Gemini app 背後就是同一族 gVisor 沙盒——這一步算旁證推斷，沒有官方證實。

## 第二步：盤點語言工具鏈

接著一種一種問。Python 3.11.2 可用，預裝 numpy、pandas、scipy、matplotlib、seaborn、openpyxl、pypdf、python-docx、Pillow，資料分析和文件處理直接能跑，但它自己聲明：沙盒網路隔離，`requests`、`urllib` 對外不通，也不能 `pip install` 裝新套件。

![Python 3.11.2 與預裝套件清單，附帶網路隔離與 pip 限制的聲明](/media/2026-07/122170536884958395.jpg)

C/C++ 也行，GNU 工具鏈齊全：gcc 12.2.0、g++ 12.2.0、make，支援到 C++20，代價同樣是不能 `apt` 或 `git clone` 抓外部函式庫，只能用標準庫。

![gcc/g++ 12.2.0 與 make，明講無外部網路、無法 apt 或 git clone](/media/2026-07/122170536938958395.jpg)

最後要了一張彙整表：

![整個沙盒的工具鏈總表：Python 3.11.2、gcc/g++ 12.2.0、Perl 5.36.0、bash 5.2.15](/media/2026-07/122170536974958395.jpg)

全部家當就這樣：python3 3.11.2、gcc/g++ 12.2.0、perl 5.36.0、bash 5.2.15。JavaScript、Go、Java、Rust、Ruby、PHP 都沒有。這套版本組合（Debian bookworm 的套件庫）再次呼應 Debian 12 的指紋。

## 第三步：限制與沒驗證的部分

截圖能確認的限制：對外網路全封，pip、apt、git 都動不了，等於一份「標準庫計算器」。企業端文件確實寫著沙盒預設無外部網路、要用 allowlist 明示開啟，兩邊對得上。但有一件事要翻車聲明：Gemini API 的代管環境文件寫的恰好相反——Ubuntu、預設開放外網、執行時可以 pip install。同一家的兩種沙盒預設相反，介面上根本分不出來，用之前只能實測。

持久性我沒驗證：當時沒測關掉對話後檔案還在不在，企業端沙盒有 7 天 TTL 與閒置快照機制，app 端是否保留，查無資料，現在也補不回去了。

## 跟本機 agent 比較

我日常的 agent 是 opencode 配本機 shell，用了一個月的心得寫過。兩者是鏡像設計：本機 shell 什麼都能跑、什麼都能搞壞，還要自己處理環境；Spark 沙盒什麼都鎖，但也不怕你搞壞任何東西。至於想自己掌控環境，ssh 到遠端主機跑 agent 是另一條路，那條路上的 $TERM 陷阱我也踩過。

## 評價

Spark 沙盒的優勢是零設定、隨手可用、隔離乾淨，問它系統細節它也照實回答，這種透明度比很多產品好。缺點同樣清楚：網路全封讓它只能吃標準庫和預裝套件，工具鏈固定且無法擴充，環境規格不透明只能靠問，資源上限（2 核心、8 GB）也只從側面得知。拿來算數學、跑 pandas、編譯小片段很稱職，認真開發請回本機。

## 2026-12 update

半年後回看，這套沙盒所屬的版圖變化不小。2026-05-19 Google 宣布 Gemini CLI 轉型 Antigravity CLI（`agy`），2026-06-18 起個人與 AI Pro/Ultra 的 Gemini CLI 停止服務；截至 12 月 Antigravity CLI 已到 v1.5.17，與 Antigravity 2.0 共用 agent harness。企業端文件也寫明沙盒以 Antigravity 框架編排，spark 背後這套環境正和開發者端的 Antigravity 合流。再加上前述 Gemini API 代管環境的第三種預設，「Google 沙盒」在 2026 下半年已分裂成三種規格，用之前先確認自己在哪個介面上。
