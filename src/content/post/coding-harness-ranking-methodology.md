---
title: "對模型排名也太弱了，該來對 harness 排名"
description: "同一顆模型換 harness 成績可以差近十個百分點。從社群 tier list 出發，談 harness 決定的五件事，以及一份對 harness 排名的方法論草稿：對照實驗、任務完成率、token 效率、人類介入次數、diff 品質與長任務衰退。"
pubDate: 2026-08-24T14:05:40+08:00
category: ai
tags: ["coding-agent", "harness", "benchmark", "opencode", "pi"]
draft: false
source: "facebook"
sourceType: "相片"
sourceTimestamp: 1787551540
---
> 本文擴寫自 2026-08-24 的隨筆。

![社群自製的 coding agent tier list，從 S++ 排到 F-，數十個工具依梯次排列](/media/2026-08/122173470950958395.jpg)

那張圖是社群自製的 coding agent tier list：pi 一個人佔據 S++，S+ 放了 Claude Code、Codex CLI、amp，還有 OpenClaw 和 Kilo Code CLI；Cursor、Continue、SWE-agent 落在 S；opencode 被塞在 B+，最底下 F- 釘著幾個我不太想再碰的名字。幾十個工具排成一整面牆，看起來很熱鬧，但原文那句話才是真正的重點：對模型排名也太弱了，我們應該也來對 harness 排名。我對前半句舉雙手贊成，後半句也願意認真對待。

模型排名弱的理由很簡單：榜上那個數字其實是「模型乘上 harness」的乘積，而排行榜從不告訴你因子各是多少。同一顆模型，換一個 harness，成績可以差到像換了一顆模型。harness 決定了起碼五件事：context 怎麼管理——什麼時候截斷、怎麼壓縮、舊對話要不要摘要；工具呼叫的可靠性——逾時怎麼重試、schema 給得清不清楚；diff 怎麼施打——patch 套不上時是重試、重讀檔案，還是硬蓋下去；權限怎麼處理——哪些指令先問、哪些放行；還有失敗恢復——跑炸一個測試之後是換路線還是原地打轉。這五件事沒有一件屬於模型本身，卻天天決定我下班時間。

這個論點有實測背書，不用停留在體感。Terminal-Bench 的官方排行榜（[tbench.ai](https://www.tbench.ai/)）把模型和 agent 拆成成對欄位列，翻 2.0 版的資料就會看到：Gemini 2.5 Pro 配 Mini-SWE-agent 拿 26.1%，同一顆模型配 OpenHands 只剩 16.4%；GPT-5 配 OpenHands 43.8%，配 Mini-SWE-agent 掉到 33.9%；Claude Sonnet 4.5 在 Claude Code、OpenHands、Mini-SWE-agent 三種 harness 之間則落在 40.1% 到 42.6%。同一顆模型，光換 harness 就有近十個百分點的差距，比很多模型代際升級還大。Anthropic 自己也在 [Claude 3.7 Sonnet 的公告](https://www.anthropic.com/news/claude-3-7-sonnet)裡攤牌過：同一顆模型，基本 scaffold 拿 62.3% SWE-bench Verified（[swebench.com](https://www.swebench.com/)），加上 extended thinking 和高算力 scaffold 就到 70.3%。反方向也有證據：[Mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent) 整個 agent 只有一百行 Python、只給 bash 一個工具，照樣在 SWE-bench Verified 上超過 74%——harness 的好壞跟工具多寡關係不大，設計得好不好才是關鍵。

所以如果要對 harness 排名，我會先設一個對照實驗：固定模型、固定題組、固定權限模式，只換 harness，每一格跑多次並把變異數報出來，這樣名次的升降才不會是抽籤結果。要測的維度，我目前的草稿有五項：一是終端任務完成率，可以直接借用 Terminal-Bench 的題組，省得自己出題還被說偏心；二是 token 效率，同一題解完總共燒掉多少 token、多少錢，這項通常把「看起來很聰明」的 harness 打回原形；三是人類介入次數，我自己救場幾次、按幾次 esc、重下幾次指令，這是最貼近日常體感的指標；四是 diff 品質，patch 施打失敗率、需要手動收拾的殘局比例；五是長任務衰退，連續工作兩三小時後成績掉多少，這考的是 context 管理。權限處理我想另外記一筆：把權限開到最嚴，harness 是乖乖在框架內做事，還是開始誘導我放寬權限，這個訊號比分數誠實。

照這份草稿，我自己這兩個月的日常倒是可以先自首。主力是 opencode 和 pi：opencode 連用一個月的心得我寫過（見 [opencode 一個月](/blog/oh-my-opencode-one-month/)），圖裡把它放 B+，我覺得略低了，至少 diff 施打的穩定度比名次暗示的好；pi 排 S++ 我沒意見，拿它在 DGX Spark 上跑 DeepSeek 做 AoC 的過程相當順（見 [pi agent 實測](/blog/dgx-spark-deepseek-pi-agent-aoc/)），context 給得省、工具呼叫幾乎不鬧脾氣。Claude Code 是另一種個性：完成率高，但同樣一題燒的 token 是別家的一倍起跳，權限模式開嚴之後介入次數跟著暴增。這些印象如果能換成上面那五個維度的數字，吵架會少很多。

那張 tier list 的娛樂價值很高，當參考資料也行，但它回答的問題和我想問的不一樣。模型排名告訴我哪顆腦袋好，harness 排名才會告訴我哪雙手好用——而現在我手上只有一張社群塗鴉和幾個零散的排行榜，缺的是一份把因子拆開的實測。等我照那份草稿把幾個主要 harness 跑完一輪，再來認真排一次。
