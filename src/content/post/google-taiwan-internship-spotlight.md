---
title: "Google Taiwan 實習說明會筆記：三種轉正路徑與資料中心裡的開源韌體"
description: "2025-12-03 實習說明會筆記：在台布局的官方數字回頭全查得到來源，三位前實習生的功耗分析、硬體訊號完整性與 gBMC 韌體團隊各是一種轉正劇本，技術棧 Yocto/OpenBMC/Redfish 的開源底層最對胃口。"
pubDate: 2025-12-03 06:46:36 +0800
draft: false
category: work
tags: ["google", "internship", "career", "openbmc", "hardware", "event-note"]
source: hackmd
sourceType: "note"
sourceTimestamp: 1764715596
---

> 本文由 2026-12-01 擴寫，原稿為 2025-12-03 的 HackMD 活動筆記，講者姓名已去識別化。

2025 年 12 月初，暑期實習結束幾個月後，我報名了 Google Taiwan 的實習說明會。場次一小時半，由一位 Recruiter 主持，流程分成兩半：前半是招募經理談 Google 在台灣的布局，後半請三位已經轉正的前實習生，分別介紹自己待的團隊。以下是當天筆記的整理，加上我自己回頭查證的東西。

## 在台灣的布局：硬體、AI、軟體

招募經理的主軸很簡單：AI 發展吃運算也吃儲存，而台灣的位置剛好能把硬體、AI、軟體三件事接在一起，做出真正落到日常的產品。她列了三項台灣的優勢——健全的 IT 生態系、頂尖的研發人才、穩健的網路基礎建設——然後給了一組時間軸：

- 2006 年，Google 在台灣設立第一個辦公室
- 2013 年，彰濱工業區的資料中心啟用，是 Google 在亞太區的第一座資料中心
- 2024 年，板橋 Tpark 的第二棟硬體研發大樓啟用，內含 50 多間實驗室

還有兩個規模數字：過去十年台灣團隊成長超過 20 倍，成員來自 30 多個國家與地區。這些我當場全部抄進筆記，回來對照 Google 官方部落格 2024 年的開幕文章，一一吻合——板橋新大樓確實設了 50 多間實驗室，台灣也確實已是 Google 在美國以外最大的硬體研發基地。彰化資料中心則在 2023 年滿十年，中央社的報導確認了「亞太區首座」的說法。招募場合的數字通常聽聽就好，這次居然經得起查。

## Panel：三位前實習生，三種劇本

三位講者的背景差異之大，是這場對我最值錢的部分。

第一位走的是學術路線：成大電機系雙主修材料，畢業後先當了幾年軟體工程師，再赴 UCSB 進修。他分發在 System Power Team，也就是系統功耗組，工作內容是對 AI 模型做功耗分析與量化、畫能效曲線圖，平台以手機為主。我印象最深的是他把「能效曲線」講成一種日常產物——模型在裝置上跑得動跑不動、跑多划算，曲線圖一攤開就知道了。

第二位是硬體掛：高雄大學畢業後進台科大電機所，在凌華科技實習過，再到 Google 做 Hardware Intern。他所在的團隊負責電訊號與訊號完整性，他把硬體設計的流程濃縮成四段：規格與架構、模擬與設計、審核與簽核、量測與驗證。這四段念起來像口號，但他解釋每一段都有對應的團隊成員和工具鏈，簽核不過就得退回重模擬——硬體的迭代成本遠高於軟體，流程因此被設計得很防呆。

第三位最對我的胃口：交大畢業，先在 Mozilla 的 DOM 團隊寫瀏覽器，曾赴德國工作，後來進了 Google Cloud 資料中心伺服器團隊的 gBMC 子團隊，負責 host boot、telemetry、management 與 operations。他報技術棧的瞬間我筆記寫到斷墨：Yocto、OpenBMC、DMTF 的 Redfish 規格、Linux kernel。

## gBMC：資料中心裡的開源 Linux

BMC 是焊在伺服器主機板上的管理控制器，主機本身關機斷電它仍在運作，遠端開關機、看感測器、抓 log 都靠它。OpenBMC 是 Linux Foundation 底下的開源 BMC 韌體專案，而 Google 的發行版就是 gBMC——官方原始碼託管在 googlesource 上，用 Yocto 與 OpenEmbedded 建置，管理介面走 DMTF 制定的 Redfish API 規格。換句話說，Google 機房裡那幾十萬台伺服器，機箱深處跑的是一套開源 Linux 發行版。

一個小插曲：原稿裡我把 Yocto 聽成了「yicto」，現場來不及查，回家翻筆記才確認正確拼法。也因為這個錯字，我才真的去讀了 OpenBMC 和 gBMC 的文件，算是這篇筆記意外收穫的延伸閱讀。

## 幾點帶走的心得

轉正的路徑沒有標準劇本：先工作再留學、碩士在學期間連續實習、在業界繞一圈（Mozilla、德國）之後才進來，三種都走到了同一個地方。實習內容則從手機功耗、硬體訊號一路涵蓋到資料中心韌體，「實習生做的是真事」在這三位身上不像場面話。

對照我自己夏天那份把公司 fork 的專案追上上游的實習（[實習報告](/blog/moxa-internship-report/)寫過），第三位講者的處境最讓我共鳴：資料中心的韌體建立在開源專案上，上游社群、自家發行版、機房實際需求三邊要同時顧，那種「你改的 code 下週就跑在全球機房裡」的重量感，正是大規模系統和 side project 的分野。會後我記下的待辦很樸素：確認下一次實習申請的時程，然後把履歷裡 open source 那段再修一遍。

- Google 官方部落格：板橋第二棟硬體研發大樓開幕（2024-04）——<https://blog.google/intl/zh-tw/company-news/inside-google/2024_04_taiwan-opens-second-new-hardware-engineering-building/>
- Google 官方部落格：在台資料中心滿十年（2023-09）——<https://blog.google/intl/zh-tw/company-news/inside-google/2023_09_twdc10>
- 中央社：Google 在台資料中心啟用 10 年（2023-09-26）——<https://cna.com.tw/news/ait/202309260091.aspx>
- OpenBMC 專案——<https://openbmc.org/>
- Google gBMC 原始碼（googlesource）——<https://gbmc.googlesource.com/openbmc/>
- DMTF Redfish 規格——<https://www.dmtf.org/standards/redfish>
