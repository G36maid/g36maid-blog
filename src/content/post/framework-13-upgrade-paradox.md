---
title: "Framework 13 的可升級性悖論：換殼還是換板，換下來的零件去哪裡？"
description: "Framework 13 Pro 發表前後的自我拷問：只買新殼塞舊板（官方升級 kit 實價 $510 起）、只換板留舊殼（換下來的零件變第二台、Cooler Master $39 mini PC 殼、3D 列印殼或 RISC-V 板），以及摔機之後的答案——黑白雙色 FW 13 的升級計畫與 2026-11 的後續追蹤。"
pubDate: 2026-04-27T21:48:03+08:00
category: hardware
tags: ["framework", "hardware", "laptop", "repairability", "mini-pc", "riscv"]
draft: false
source: "facebook"
sourceType: "相片"
sourceTimestamp: 1777297683
---

# Framework 13 的可升級性悖論：換殼還是換板，換下來的零件去哪裡？

> 原稿是 2026-04-27 的 Facebook 相片貼文（兩張 Framework 黑色機身照）；本篇擴寫於 2026-11，價格與供貨狀態以 frame.work 各頁面當時的內容為準。

我要買 Framework 13 Pro 嗎？（這台機器從 2024 年 10 月裝 Arch 用到現在，當時的安裝過程寫在[這篇](/blog/framework-13-arch-linux-install/)。）

當然……才怪。認真想的是一個更奇怪的問題：既然主板可以單買、殼也可以單買，那「升級」到底是什麼？就在官方發表會前後，我的 Framework 13 摔到了一個小角落，這個問題從網路嘴砲升級成必答題。先把時間點對齊：Framework 在 [2026-04-21 的 Next Gen Event](https://frame.work/blog/framework-laptop-13-pro-and-highlights-from-the-framework-next-gen-event) 發表 [Laptop 13 Pro](https://frame.work/laptop13pro)——Intel Core Ultra Series 3（Panther Lake）、74Wh 電池、LPCAMM2 記憶體、全 CNC 鋁合金機身，DIY 版 $1,199 起。（原稿印象中的「發表會前兩天」和官方 4/21 的行程對不太上，可能指別的公布場合；總之摔機就發生在發表前後那幾天。）

![黑色 CNC 機身、橙色 Expansion Card 與 Framework 螺絲起子——2026-04-27 原貼文配圖](/media/2026-04/122159134976958395.jpg)

## 兩條升級路，各自的尷尬

**路線一：只買新殼，把舊主板塞進去。**官方在 [Laptop 13 Pro 頁面](https://frame.work/laptop13pro)明說新機殼相容「每一代」Framework Laptop 13 主板，連第一代 11 代 Intel 板都能裝。聽起來很美，但實際上這代底蓋幾何全改了：[r/framework 的相容性討論串](https://reddit.com/r/framework/comments/1ssudq5/megathread_compatibilityupgrade_for_framework)裡反覆確認——新 74Wh 電池比較厚、新底蓋只配得下新喇叭與新 Input Cover，硬把舊 Input Cover 塞進新底蓋可能壓壞電池。官方乾脆把整包綁成一個 [Bottom Cover Upgrade Kit](https://frame.work/products/laptop13pro-bottom-cover-upgrade-kit)：底蓋 $169、音效板 $14、喇叭 $19、74Wh 電池 $89、Input Cover Frame $159、鍵盤 $39 起、螺絲組 $21，結帳頁估總 **$510 起**。「只換個殼」的夢想價格，直逼半台筆電。

![Framework 全模組化零件的俯視陳列——原貼文第二張配圖](/media/2026-04/122159135012958395.jpg)

**路線二：只升主板，殼留舊的。**主板單買確實成熟：[Marketplace 主板頁](https://frame.work/marketplace/mainboards)從 11 代 Intel 一路排到 Ryzen AI 300，舊世代的 Core Ultra Series 1 主板在官方 [Cooler Master kit 頁面的選項裡特價 $369 起](https://frame.work/products/cooler-master-mainboard-case-and-mainboard-13th-gen-intel-core-kit)；新一代 Series 3 主板 6 月起 [預購 $449 起](https://pcvenus.com/framework-laptop-13-pro-intel-mainboard-pre-orders-start-at-449/)。真正的難題是：換下來的舊主板和舊殼怎麼辦？這才是悖論本體。

## 換下來的零件去哪裡

- **再買一套零件組成第二台。**聽起來最環保，實際上是花錢把自己變成擁有兩台半新不舊的 Framework 13 pro^0.5——可升級性在這條路上變成一種收集癖。如果只是想脫手，[r/hardwareswap 這類二手市場](https://reddit.com/r/hardwareswap/comments/1wm4uew/usaks_h_framework_13_pro_core_ultra_325_mainboard)確實有流動，但價格折損自己承擔。
- **Cooler Master 主板殼當 mini PC。**這是原稿裡我認為最合理的答案：Framework 與 Cooler Master 合作的[主板殼只要 $39](https://frame.work/products/cooler-master-mainboard-case-and-mainboard-13th-gen-intel-core-kit)，[The Verge 在 2023 年 3 月就報導過](https://www.theverge.com/2023/3/23/23652939/framework-cooler-master-sff-pc-case)，退役主板塞進去、配一張 Ethernet Expansion Card 就是小主機。[Engadget 的實測](https://www.engadget.com/cooler-masters-framework-case-gives-your-laptop-a-second-life-150051741.html)提醒幾個坑：主板要進 standalone mode 才會輸出影像（BIOS 裡找不到這設定，裝完韌體更新直接塞殼裡反而會動）、塑膠殼偏軟、得自備 100W USB-C PD 電源。
- **3D 列印外殼。**Framework 公開外殼的規格與 3D 檔（[PCMag 的報導](https://www.pcmag.com/news/this-cooler-master-case-turns-a-framework-laptop-mainboard-into-a-mini)提到檔案免費下載），社群早有現成設計，適合本來就玩列印的人。
- **把殼留給 RISC-V 或 ARM 板玩玩。**DeepComputing 的 DC-ROMA RISC-V 主板第一代早就在 Framework 生態裡（[Marketplace 現在還掛著 €199 的 RISC-V 主板](https://frame.work/marketplace/mainboards)），第三代 [DC-ROMA Mainboard III 在 2026-05-12 正式發表](https://deepcomputing.io/deepcomputing-launches-dc-roma-risc-v-mainboard-iii-advancing-open-risc-v-laptop-computing-on-framework-laptop-13/)：$699 起、SpacemiT K3 八核 2.5GHz、60 TOPS NPU、支援 Ubuntu/Fedora，還是第一顆支援 RVA23 profile 的 RISC-V SoC。但別太浪漫——[社群已有抱怨文](https://community.frame.work/t/dead-on-arrival-deepcomputing-dc-roma-risc-v-iii/82325)指出買了板子卻搶不到機殼、供貨斷斷續續，效能也追不上 x86。塞舊殼當實驗機可以，當主力不行。

## 摔出來的答案

回到原稿的結論。與其糾結「換主板還是換殼」，不如承認我對可升級性的真實需求是「修復＋耐用」：摔壞的是角落的底蓋，那就換新款更耐用的 CNC Bottom Cover，順便上 74Wh 新電池；主板跟螢幕維持舊款，組一台黑白雙色的 FW 13——以官方產品線來說，這正好就是那個 $510 的 [Bottom Cover Upgrade Kit](https://frame.work/products/laptop13pro-bottom-cover-upgrade-kit)（Silver 底蓋配 Graphite 鍵盤框架，雙色是官方支援的選項），而整套底蓋+螢幕+上蓋全換的方案，[社群算出來要 $921 左右](https://community.frame.work/t/cost-of-chassis-upgrade-for-13-pro/81974)。省近一半，機器還是熟悉的舊板。

這次摔機反而把悖論想清楚了：可升級性的意義不在「每一代都追新」，而在壞哪換哪、舊件有地方去——換殼留板，舊殼舊件退居二線；換板留殼，舊板進 Cooler Master 殼當 mini PC。兩條路都有出口，才是這個生態真正值錢的地方。

## 2026-11 update

半年後回頭看：13 Pro 如期在 6 月首波出貨，但曾因 haptic 觸控板與螢幕的量產問題[延後約一個月](https://pcvenus.com/framework-laptop-13-pro-intel-mainboard-pre-orders-start-at-449/)；Core Ultra Series 3 主板 6 月底開放預購 $449 起、可同時加購 LPCAMM2（16GB $239 / 32GB $439 / 64GB $849），X9 旗艦板已售罄。想走「換殼留板」路線的舊機主，官方的 Bottom Cover Upgrade Kit 也已上架可訂。至於那台黑白雙色 FW 13 到底組成了沒——公開貼文裡查不到後續，這個計畫大概還停在紙上；哪天真的動手，再寫一篇。
