---
title: "Firefox 149 偷偷帶上了 Brave 的 Rust 廣告攔截引擎"
description: "Firefox 149 無聲地把 Brave 的 adblock-rust 引擎編進 stable 版，預設關閉且無過濾清單。拆解 Bug 2013888 的整合方式、ETP 名單模型與規則引擎的落差，並補上 2026-12 的後續進度。"
pubDate: 2026-04-26T20:49:57+08:00
category: programming
tags: ["rust", "firefox", "adblock", "privacy", "brave"]
draft: false
source: "facebook"
sourceType: "連結分享"
sourceTimestamp: 1777207797
---

原稿是 2026-04-26 的 Facebook 連結分享短稿，全文只有一句話加一條 linuxiac 連結；本文擴寫於 2026-12-03，把當時沒查的細節補齊。

當時那則新聞：Firefox 149 偷偷把 Brave 的 adblock-rust 引擎編進了 stable 版 binary，預設關閉、沒有過濾清單、release notes 一個字都不提。linuxiac 在 2026-04-24 挖出來，Brave 的 Privacy & Security VP Shivan Kaul 也寫了短文證實。我第一眼以為是標題黨——Mozilla 拿競爭對手的廣告攔截引擎？追進 Bugzilla 才發現技術脈絡比標題有意思得多。

整合由 Mozilla 工程師 Benjamin VanderSloot 主導，Bugzilla [Bug 2013888](https://bugzilla.mozilla.org/show_bug.cgi?id=2013888)「Add a prototype rich content blocking engine」拆成五個 part：vendor adblock crate 連同依賴做供應鏈審計、跑 `./mach vendor rust`、寫一個 ContentClassifierService（adblock-rust 的 C bindings 加乾淨的 C++ wrapper）、把 service 接進 AsyncUrlChannelClassifier 這條網路請求分類路徑、最後驗證 annotation 與 blocking 兩種行為。各 part 在 2026-02-20 前後落進 mozilla-central（我查過 [hg.mozilla.org 的 commit](https://hg.mozilla.org/mozilla-central/rev/49132131843a)），Firefox 149 三月底 release 時隨車出貨。對外的開關只有 about:config 裡兩個 pref：`privacy.trackingprotection.content.protection.enabled` 打開攔截，`privacy.trackingprotection.content.protection.test_list_urls` 用 pipe 分隔塞清單 URL（例如 EasyList 加 EasyPrivacy）；另有一組 `annotation.*` pref 只標記請求不擋，給遙測跟 UI 用。pref 名稱裡的 `test_` 前綴把實驗性質寫在臉上，[korben.info](https://korben.info/en/how-to-enable-firefox-149-native-adblock.html) 特別提醒未來可能改名。

值得記錄的是 Mozilla 對這件事的官方定位。Firefox 的官方 Reddit 帳號說得很直白：我們沒有 bundle Brave 的廣告攔截系統，是在測試他們的 Rust 元件來改進 ETP 處理 tracker 清單的方式（[The Register](https://theregister.com/software/2026/05/06/firefox-integrates-an-ad-blocker-but-not-to-block-ads/5230420) 的解讀相同）。所以這個實驗的第一目標是改進 ETP，消費級 adblock 排在很後面——korben 甚至發現當時的整合沒接上 cosmetic filtering 的 `##` 規則，uBO 靠 CSS 隱藏的元素它一律放行。

這裡有個歷史落差值得講。Firefox 35 在 2015 年就導入 Tracking Protection（[LWN 當年有報導](https://lwn.net/Articles/646339/)），機制是 Disconnect 提供的 domain 名單轉成 Safe Browsing 式的 digest256 hash 檔，由 C++ url-classifier 在網路層比對，[清單每六小時向 shavar 服務要更新](https://firefox-source-docs.mozilla.org/toolkit/components/antitracking/anti-tracking/tracking-lists/index.html)。這套系統只回答「這個 domain 在不在清單上」，adblock 引擎回答的是完整規則語言：EasyList 那種帶萬用字元、例外規則、`$domain` 選項的 ABP 語法。兩者隔著一整個表達力的數量級，這也是內建攔截長期被認為跟 uBlock Origin 不可同日而語的原因——「Firefox 應該內建 adblocker」的呼聲（[Bug 1638808](https://bugzilla.mozilla.org/show_bug.cgi?id=1638808)，開了六年還 NEW 著）卡點一直在這。

Brave 自己的路線印證了這種引擎該長什麼樣。2019 年 6 月 Brave 把原本最佳化過的 C++ 攔截引擎整個換成 Rust，[宣稱平均 69 倍提速](https://brave.com/blog/improved-ad-blocker-performance/)，EasyList 加 EasyPrivacy 五萬多條規則平均每個 request 只花 5.7μs；整合工作記錄在 [brave-browser issue #4793](https://github.com/brave/brave-browser/issues/4793)，0.68.x milestone 完成。[adblock-rust repo](https://github.com/brave/adblock-rust) 2019-03-18 建立，MPL-2.0 授權（目前約 2,900 stars），支援網路攔截、cosmetic filtering、scriptlet injection、resource replacement、hosts 語法和 uBO 語法擴充，crates.io 上的 [adblock crate](https://crates.io/crates/adblock) 現在是 0.13.6。2025 年 Brave 團隊再用 [FlatBuffers 把引擎記憶體占用砍了 75%（約 45 MB）](https://shivankaul.com/blog/adblock-memory-reduction)，因為 Brave 預設載十萬條規則。Rust 在系統元件層吃掉既有 C++ 地盤這條線，我寫過的 [/blog/cuda-oxide-rust-cuda/](/blog/cuda-oxide-rust-cuda/) 是同一個趨勢的另一例。

我的取捨觀點（寫在 4 月當下）：拿競爭對手的 crate 不丟臉，重造輪子才丟臉。過濾列表生態全壓在 ABP/uBO 語法上，自研引擎的真正成本是規則相容性的長尾——有第三方專案拿 242,945 條真實請求實測，[adblock-rust 對 uBO 清單的解析率 98.3%](https://github.com/MartinPTielemans/ilo/issues/2111)，行為差異只有 25 條請求，但 procedural filters、動態規則這些 uBO 招牌功能它沒有，Firefox 等於還是不能丟掉擴充生態。預設關閉、無 UI、無清單、連 release notes 都不提，這種謹慎我買單：一個會過手每一條網路請求的引擎，本來就該從 foxfooding 開始。

## 2026-12 update

- 桌面端：寫這段的當下（最新 release 是 [Firefox 161.0.1](https://product-details.mozilla.org/1.0/firefox_versions.json)），實驗還是 pref 後面那個狀態，沒有 UI、沒有預設清單；Bug 1638808 仍開著，firefox161–163 的 tracking flag 都未設定。我沒查到展開實驗的任何公告。
- 9 月有一步實質推進：[Bug 2053161](https://bugzilla.mozilla.org/show_bug.cgi?id=2053161)「Add ETPengine into mozilla-central」resolved fixed，target 158 Branch，內容是把 brave/adblock-rust 直接 check in 進 mozilla-central、Content Classifier 改成 build against `etp_engine`。我對照 hg 實查：`third_party/rust/adblock` 在 [ESR153 分支](https://github.com/mozilla-firefox/firefox/tree/esr153/third_party/rust/adblock)還在，tip（162/163 nightly）已經移走，跟這次搬遷吻合。方向看起來是往 ETP 正式管線整合，離「內建 adblocker」還遠。
- iOS 走了另一條路：2026 年 9 月起 Firefox for iOS 陸續 rollout [內建廣告攔截](https://support.mozilla.org/en-US/kb/block-ads-firefox-ios)（Settings > Browsing > Ad Blocker，預設關閉），以 EasyList 為基礎，搜尋結果廣告和自家贊助內容不擋。iOS 平台引擎不同，這條線跟 adblock-rust 無關。
- 上游 crate 很活躍：0.13.3（2026-08-20）到 0.13.6（2026-11-17），[Waterfox](https://theregister.com/software/2026/05/06/firefox-integrates-an-ad-blocker-but-not-to-block-ads/5230420) 也改用 adblock-rs 0.13.5 做自家內建攔截。這個引擎短期內不會消失。
