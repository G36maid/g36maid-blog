---
title: "GLM coding plan 漲價了:半價標籤背後的用量數學"
description: "從 z.ai 訂閱頁上的 Migration Exclusive 50% Off 截圖出發,整理 GLM coding plan 7 月改積分制與漲價的脈絡,對照 Claude、Cursor、Copilot 的訂閱價格帶,並補上 2026 年 12 月 GLM-5.4 進套餐後的現況。"
pubDate: 2026-07-31T12:11:42+08:00
category: ai
tags: ["glm", "ai-coding", "subscription", "pricing"]
lang: zh-Hant
draft: false
source: "facebook"
sourceType: "相片"
sourceTimestamp: 1785471102
---

> 本文擴寫自 2026 年 7 月 31 日的 Facebook 貼文。原稿只有一句話加一張定價頁截圖:「GLM coding plan 漲價了,注意到我這邊是因為有舊 plan 所以 -50%」。以下是 2026 年 12 月補齊脈絡後的完整版,價格以查得到的公開頁面為準,查不到的就明說。

## 頁面上的 -50% 是什麼

七月底想確認續訂價格,打開 z.ai 的訂閱頁,三個方案全掛著「Migration Exclusive 50% Off」的標籤:Lite $9、Pro $40、Max $84,月繳價正好是標準價的一半。這折扣不是人人有,只給 4 月底那波舊套餐遷移的用戶——今年 4 月 z.ai 宣布把沒有週限額的 legacy plan 逐步收掉,給了兩個月免費方案,外加這個可以重複續訂的長期半價資格。我手上剛好有舊 plan,頁面才長這樣。

而這半價的基準,正是漲價後的新價。

![GLM coding plan 訂閱頁截圖:Lite $9、Pro $40、Max $84,三檔皆標示 Migration Exclusive 50% Off](/media/2026-07/122170497140958395.jpg)

## 漲了什麼

7 月 30 日 z.ai 一次做了兩件事。第一,計價單位從 prompt 換成 credits,用量按 token 消耗折算,並拆成「每 5 小時」和「每週」兩層額度,高峰時段(週一至週五 14:00–18:00 UTC+8)加倍扣。第二,價格上調:Pro 從 $72 到 $80,Max 從 $160 到 $168,而且 Max 的用量從 Lite 的 20 倍砍到 14 倍(Pro 則從 5 倍升到 6 倍)。截圖裡的 10,000 Credits/week、6× Lite、14× Lite,全是新制的寫法。

漲 $8 看起來不多,但 Max 這種「價格漲、額度砍」的組合,實際負擔的增幅比標價大。拿 Lite 的週額度當 1 來算,同樣的錢買到的用量少了將近三成。

## 用量單位一直在換

回頭整理這一年,z.ai 動了四次架構:2025 年 9 月開賣時 Lite $6、Pro $30,以 prompt 計;2026 年 2 月 GLM-5 上線順便改成三檔制,價格往上跳;4 月收 legacy plan、發半價遷移折扣;7 月底改積分制。每次改動都帶一個新名詞——prompt 數、倍數、credits——其中倍數制最麻煩的地方在於它是相對值:Max 是「14× Lite」,但 Lite 本身的額度定義也會被重寫,你得自己記住上一版是多少,才算得出實際漲幅。訂閱制 coding agent 大概都有這毛病:標價只是起點,真正的數學藏在額度定義裡。

## 對照組

7 月當時的競品價格帶:Claude Pro $20、Max $100(Claude Code 綁在訂閱裡);Cursor Pro $20、Pro+ $60;GitHub Copilot Pro $10、Pro+ $39。GLM 的 Lite $18 夾在中間,但以每週額度換算單價,仍是最便宜的一檔。

12 月再對一次:Claude 沒動(Pro $20、Max $100、Ultra $200);Copilot 多出了 Max $100;Cursor 則在 10 月被併進 X Subscription,方案整組換成 Plus $8 / Premium $30 / Super $100 / Ultra $200,第三方模型改為另行計費。半年內競品的方案名稱和計費方式也換了一輪——這個市場的方案穩定度,大約就是以「季」為單位在洗牌。

## 我續了嗎

續了。三個月重度用下來,Lite 的週額度對我的用量剛好,半價之後更沒有換掉的理由。我的 agent 工具組合在[另一篇 OpenCode 月記](/blog/oh-my-opencode-one-month/)寫過,搭配 GLM plan 日常開發是順的。真要挑毛病,就是高峰時段加倍扣,下午跑長任務得算著用。等這個 -50% 資格到期,再決定要不要用標準價續——以 $18 換每週 10,000 credits 來說,目前我還是願意付。

## 2026-12 update

補完這篇時又確認了一次現況:11 月 23 日 GLM-5.4 全面進入 coding plan,帶週限額的方案對 GLM-5.3 的額度提到 1.5 倍,扣抵係數是非高峰 0.67 倍、高峰 2 倍(GLM-5.3 則是 1 倍/3 倍);11 月 24 日起 GLM-5.3-Flash 限時以 0.2 倍/0.6 倍係數扣抵,等於變相加量。另外月繳的折價已經拿掉,現在只剩季繳 -20%、年繳 -30%;中國區也在 11 月底全面漲價,Lite 從 ¥49 漲到 ¥118。我後來把 GLM-5.3-Flash 用 EXL3 量化搬到兩台 DGX Spark 上本地跑([部署記錄](/blog/exl3-glm-local-deploy/)),高峰時段的扣倍焦慮少了大半,但訂閱照樣留著——排隊和等待省下來的時間,值得 $9。
