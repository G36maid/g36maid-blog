---
title: "APT 也要鏽了🫨：Debian 套件管理器的 Rust 化，從郵件列表的最後通牒說起"
description: "2025-10-31 APT 維護者 Julian Andres Klode 宣布不早於 2026 年 5 月在 APT 引入 Rust 硬依賴：.deb/.ar/.tar parser 與 HTTP 簽章驗證改 Rust、沒有 Rust toolchain 的四個非官方 port 六個月內 sunset。拆解既成事實（trixie 已用 Rust 版 sqv）、社群正反反應，以及我對「技術合理、程序瑕疵」的看法。"
pubDate: 2025-11-02T09:36:13+08:00
category: linux
tags: ["debian", "apt", "rust", "linux"]
draft: false
source: "facebook"
sourceType: "分享的貼文"
sourceTimestamp: 1762047373
---

> 本文由 2025-11-02 的 Facebook 貼文於 2026-12-08 擴寫而成。原稿只有一句話：「APT 也要鏽了🫨」——查完資料之後發現，實際狀況比標題看起來複雜，也比「整個重寫」收斂很多。

APT 也要鏽了🫨

這句話是我在 2025 年 11 月初看到新聞時的直覺反應。apt 是 Debian 最核心的系統元件，連這個都要鏽，代表 Rust 已經滲透到 Linux 發行版的地基了。把郵件列表原文翻完，事情是這樣的：

## 這是什麼

2025 年 10 月 31 日，萬聖節當天，APT 的長期維護者 Julian Andres Klode 在 debian-devel 郵件列表發信宣布：他計畫「不早於 2026 年 5 月」開始在 APT 裡引入 Rust 程式碼和對 Rust 的硬依賴。第一波範圍是 Rust 編譯器、標準庫，以及 Sequoia 生態系（Rust 實作的 OpenPGP）。他點名要改的是解析 `.deb`、`.ar`、`.tar` 檔案格式的程式碼，以及 HTTP 簽章驗證的程式碼——這些地方最容易出記憶體安全漏洞，用 memory-safe 語言加上更完整的單元測試，收益最大。

原信裡更狠的是這段：維護沒有 Rust toolchain 的 port 的人，請在六個月內把 Rust 環境弄出來，「否則讓這個 port 退役」。他還補了一句：專案必須往前走、依靠現代工具，「不該被把現代軟體硬塞進復古運算裝置的嘗試拖累」。

先講清楚：這**不是把整套 apt 重寫成 Rust**。Klode 自己七月就在 IRC 說過「大概應該把 parser 用 Rust 重寫」，這次是在現有 C++ 程式碼庫裡逐步混入 Rust 元件，先從檔案解析和簽章驗證這些安全敏感的角落下手。新聞標題讀起來像整個重寫，實際上是漸進式整合。

## 為什麼 Debian 要做

其實這步棋早有前情。Debian 13（trixie）的 APT 3.0 就已經改用 Sequoia 專案的 `sqv` 工具驗證套件的 OpenPGP 簽章——而 `sqv` 是純 Rust 寫的。在沒有 Rust 編譯器的 port 上，APT 才退回用 GNU 的 `gpgv`。換句話說，Rust 對所有 Debian 正式發行架構早就已經是硬依賴了，Klode 在討論串裡也是這樣回應的：「Rust 已經是大多數 Debian port 的硬需求，這沒什麼好意外的」。真正沒有 Rust toolchain 的只剩四個非官方 port：Alpha、m68k、hppa、sh4——這些 port 連 Debian 6.0 之後就沒進過官方支援名單（sh4 從來沒有過）。

所以與其說這是突然的轉向，不如說是把既成事實攤開來講，然後把下一層 parser 也搬過去。Klode 本人在 Canonical 工作，也參與 Ubuntu 把 GNU coreutils 遷移到 Rust 版 uutils，走的是同一條「系統工具鏈逐步 Rust 化」的路線。

## 對使用者意味什麼

對 x86-64、ARM 這些主流架構的使用者（包括 Ubuntu、Linux Mint 等衍生發行版），日常體驗不會有任何變化，`apt update && apt upgrade` 照樣跑——Rust toolchain 是建置時的依賴，不會要求使用者裝 Rust。

真正受影響的是三種人：四個復古 port 的維護者，得想辦法把 Rust 搬上去，否則只能用舊版 apt；Debian 的建置基礎設施和打包流程，要處理 Rust 套件靜態連結的重建問題；還有嵌入式圈用 apt 的人，CI pipeline 要跟著動。

## 社群反應

debian-devel 上的討論相當熱烈。Paul Tagliamonte 認為推動 Rust 是「好消息」；但 hppa port 的維護者 John Paul Adrian Glaubitz 抱怨的是 Klode 的措辭——信的結尾寫「謝謝體諒」，看起來根本沒有討論空間。他另外澄清自己不反對 Rust，他本人就幫很多架構修過 Rust toolchain 和 LLVM 的問題。

技術面上最有力的質疑來自 APT 的另一位重要貢獻者 David Kalnischkies：那三種檔案格式的 parser 其實只有 `apt-ftparchive` 和 `apt-extracttemplates` 兩個工具在用，其中 `apt-ftparchive` 認真在用的只有 Klode 的僱主 Canonical 的 Launchpad。既然用得這麼少，直接把這段程式碼移除就好，用什麼語言重寫都沒意義。他還補刀：單元測試在 C++ 當然可以做，我們一直有在做，問題是得有人寫——「你的新 solver 就一個單元測試都沒有，你不會想說那是 C++ 的錯吧？」

另外還有兩層隱憂。Bjørn Mork 指出重寫本身就會引入新 bug，過渡期的退化誰來承擔？Adrian Bunk 和 Debian Rust toolchain 維護者 Fabian Grünbichler 則點出更結構性的問題：trixie 的 release notes 就明講，靜態連結的 Go/Rust 套件目前在 Debian 基礎設施上重建有困難，只有「有限的安全支援」——更新可能得等到兩個月一次的 point release。`sqv` 依賴超過 40 個 Rust crate，用來追蹤重建需求的 Static-Built-Using 欄位政策從 2024 年 4 月討論到現在還沒定案。基礎設施問題沒解決，把更多 Rust 塞進核心工具是在放大這個缺口。LWN 在 11 月底的報導也點出治理面的尷尬：由單一維護者宣布影響全專案的政策，在 Debian 的社群文化裡本來就容易踩雷。

## 我的看法

拆完之後我的結論是：技術方向合理，程序有瑕疵。套件解析和簽章驗證確實是 parser 漏洞的溫床，這類攻擊面用 Rust 收掉是值得的，而且 trixie 早已透過 `sqv` 事實上依賴 Rust——2025 年 11 月被新聞標題嚇到的我，其實慢半拍。

但 Kalnischkies 那段質疑我覺得才是重點：如果一段程式碼只有一個內部工具在用，正確答案是刪掉它，不是幫它換語言。為了改寫一段幾乎沒人用的 parser 而給四個 port 下最後通牒，成本收益對不上。加上 Debian 處理 Rust 靜態連結的基礎設施還沒整備好，時程「不早於 2026 年 5 月」又配上「謝謝體諒」的結尾，難怪社群的反應是針對溝通方式多過針對技術。

這種「一個人宣布、全專案埋單」的張力在 Debian 不是第一次：[GenAI 貢獻爭議最後走到一般決議投票](/blog/debian-genai-contribution-vote/)那次也是同樣的劇本——技術上各有道理，但 Debian 對程序正義的執著就是它的文化底色。

**2026-12 update**：截至 2026 年 12 月，我沒查到當初點名的 Rust parser 已實際併入 APT 的公開紀錄；Klode 2026 年 11 月的部落格文章反而是在介紹以 C++23 寫的 `apt-core-json` 核心函式庫，記憶體安全的目標還在，但手段未必全是 Rust。2026 年 5 月之後實際落地到什麼程度，我查不到，就照實說。
