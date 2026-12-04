---
title: "做出官方都想學的工具，然後被解雇：gws 與 Google Workspace 的一場風暴"
description: "DevRel 工程師 Justin Poehnelt 開源的 Google Workspace CLI（gws）爆紅上 HN 頭條，兩個月後他被 Google 解雇，時間點就在官方宣布自家 Workspace CLI 前兩天。整理完整時間線、各方立場，與 Evan You 的 Vue 對照，並補 2026-12 後續：官方 CLI 已 GA 加上計費閘門。"
pubDate: 2026-06-24T15:50:52+08:00
category: programming
tags: ["google", "open-source", "ai", "agent", "cli", "rust", "github"]
draft: false
source: "facebook"
sourceType: "分享的貼文"
sourceTimestamp: 1782287452
---
本文擴寫自 2026-06-24 的 Facebook 貼文，擴寫於 2026-12。

今年三月初，Google Workspace Developer Relations 工程師 Justin Poehnelt 在官方 [googleworkspace](https://github.com/googleworkspace/cli) GitHub org 下開源了 Google Workspace CLI（指令就叫 `gws`），以 Rust 寫成，可操作 Gmail、Drive、Calendar、Docs、Sheets 等 Workspace API。它爆紅的技術原因值得先講清楚：`gws` 在執行期直接讀 Google 的 Discovery Service，動態長出整個指令面——Google 加了新 endpoint，`gws` 自動跟上。輸出是結構化 JSON、附 dry-run 模式、還內建 40 多份 agent skill 檔。Justin 在開源前一天發表的文章 [You Need to Rewrite Your CLI for AI Agents](https://justin.poehnelt.com/posts/rewrite-your-cli-for-ai-agents/) 說得很直白：人類用的 CLI 追求好探索、好原諒錯誤，agent 用的 CLI 追求可預測與深度防禦，兩者差到把人類版 CLI 改造成 agent 版是穩輸的賭注，得從頭設計。

爆紅速度快到 Google 內部來不及反應。3 月 5 日 Addy Osmani 推文稱讚，說這是「built for humans and agents」；同一週它登上 [Hacker News 頭條](https://news.ycombinator.com/item?id=47255881)（953 分），幾天內收到數千 stars 和「數千名實際用戶」——這是 Justin 自己在 6 月 23 日的長文裡用的數字。那篇貼文現在累積到 [32,600+ stars](https://github.com/googleworkspace/cli)，也是我寫這篇 update 時查到的實數。順帶一提，repo 開源後第四天就有 breaking change 把 MCP server mode 拿掉（[PR #275](https://github.com/googleworkspace/cli/pull/275)，3 月 6 日合併），HN 上還有人專門開帖討論；事後看，這幾乎是內部張力浮上檯面的第一個訊號。

然後是大家已經知道的結局：4 月下旬（Justin 的說法是長文發出前「兩個月」），他被 Google 解雇。時間點弔詭到難以當巧合——解雇前兩天，Google Cloud Next '26 才剛宣布官方版 Workspace CLI 與 agent 工具正在開發中。6 月 23 日 Justin 在 X 上發長文交代整個經過，我引他的原話：最初有主管來問能從這工具學到什麼，接著 legal 團隊質疑為什麼 Google 的 logo 和品牌顏色會出現在 GitHub repo 上。他對原因的判斷是：Workspace 和某些主管（以及某些專案）害怕被顛覆，而且恐懼的對象遠遠超出他的 CLI，是對 agents 將如何改變 Workspace 的整體焦慮。長文末尾他感謝了快七年的同事和全程支持他的主管。Google 官方對此從未公開回應，我查不到任何聲明。

各方立場裡，我覺得最值得琢磨的是 legal 那一關。HN 上的確有人指出，未走品牌審批流程就把 Google logo 放上 repo，不管技術多漂亮都是政策違規，這個批評站得住腳——Justin 也從未否認流程沒走完。但把「品牌問題」當成解雇主因很難說服我：repo 掛在官方 org、由 DevRel 工程師維護、上級主管一開始還來取經，這些都是事實上背書。真實的張力恐怕在業務面：Workspace 是 Google 最賺錢的訂閱產品之一，一個能讓 agent 大量讀寫 Gmail 和 Drive 的免費工具，動的是 API 存取控制與未來計費的主導權。旁證是 Addy Osmani 那則推文被 Justin 自己稱為「讓我被 fired 的推文」——放大工具知名度的行為本身成了罪狀，這家公司要管的顯然是敘事，不只是商標。

類似的劇本其實有過一次結局相反的版本。Evan You 在 Google Creative Lab 工作時寫了 Vue，刻意不掛公司 org、不碰公司品牌，當成純 side project 養大，最後 2016 年和平離職全職做 Vue，現在是前端三大框架之一。對照 Justin 的案例，差異就浮出來了：Google 容忍公司牆外的爆紅，容忍不了公司牆內、帶著官方印記的爆紅。前者對公司是無害的好名聲，後者則在內部治理和產品策略上都有人要負責。同一個雇主，兩種下場，界線畫在哪裡非常清楚。另外這個生態系擴散得很快，3 月那一兩週 GitHub 上就冒出一堆以 `gws` 為底層的 MCP wrapper 和 Claude Code plugin——社群認定的「事實官方」地位，恐怕也讓 Workspace 團隊更不舒服。我之前寫過 [AI agent 在企業環境的權限與安全疑慮](/blog/multi-agent-security-analysis/)，企業對 agent 直接碰生產資料的戒心是真實存在的，Workspace 團隊的恐懼並非無理取鬧，只是這份恐懼最後落在了一個把事情做對的工程師頭上。

我的看法：這件事最諷刺的地方在於時間差。Justin 已經做出一個 agents-first、動態發現、結構化輸出的 Workspace CLI，Google 的官方版本卻在他被解雇兩天前才宣布「正在開發」。公司真正需要的那個東西，是它自己開除的人先做出來的。

2026-12 update：後續發展把整個故事的輪廓補完了。11 月 24 日 Google 宣布官方 [Workspace CLI 與 Workspace MCP servers 正式 GA](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html)，同時推出 Standard／Scaled 兩級用量計費，並發布 Workspace AI Tools Addendum：要求 AI agent 必須透過官方 MCP servers 或 Workspace CLI 存取 Workspace，不得直呼 REST API，2027 年 2 月 1 日起技術強制、4 月 1 日起 Scaled 級開始計費。社群版 repo 也在同一天更新 README，[註明已轉移至官方 CLI](https://github.com/googleworkspace/cli)。Justin 現在是 Helen's Foundry 的創辦人兼 CTO，公司介紹寫著「Keep AI agents aligned with your plan」，GitHub bio 自稱「Creator of the Google Workspace CLI. Ex-Google DevRel」；連當初讚揚他的 Addy Osmani 也離開了 Google，去 Anthropic 當工程師。回頭看，4 月那場解雇擋下的東西，半年後被 Google 原封不動地做成了產品——還加上了計費。
