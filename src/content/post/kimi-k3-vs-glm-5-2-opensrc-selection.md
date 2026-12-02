---
title: "看到一些討論跟自己的經驗：Kimi K3 與 GLM-5.2 的開源模型選型"
description: "開源模型討論串各說各話，因為「one-shot 成就感」跟「複雜 codebase 表現」是兩把不同的尺。2026-07-29 短評擴寫：Kimi K3 與 GLM-5.2 的規格、定位與適用邊界，附 2026-12 update（GLM-5.3、K3.1 Pro）。"
pubDate: 2026-07-29T18:13:28+08:00
category: ai
tags: ["ai", "glm", "kimi", "llm", "coding-agent", "模型"]
draft: false
source: "facebook"
sourceType: "貼文"
sourceTimestamp: 1785320008
---

（本文擴寫於 2026-12-02。原稿是 2026-07-29 貼在 Facebook 的短評，兩句話帶過 Kimi K3 跟 GLM-5.2 的取捨——當時 K3 的權重才剛開源兩天。正文保留 7 月底的脈絡與語氣，這幾個月的變動整理在文末的 2026-12 update。）

每次有新的開源模型出來，討論串就會分裂成兩種人：一種貼 benchmark 截圖，一種貼自己 codebase 的翻車紀錄。七月底 Kimi K3 開源那幾天特別明顯，有人說它前端一把梭、Terminal-Bench 屌打全場，也有人說拿它跑自己的 agent 工作流沒幾步就跑偏。兩邊講的都不算錯，問題是各自在量的東西根本不同。我那陣子兩款都玩了一輪，把觀察濃縮成兩句話丟上 Facebook，這篇把它展開。

## Kimi K3：第一個開源的 3T-class 模型

Kimi K3 是 Moonshot AI 在 2026-07-16 發布的旗艦，權重照承諾在 7 月 27 日的「Kimi K3 Open Day」釋出，我寫原稿時權重才放了兩天。規格很誇張：2.8T 總參數的 MoE，每 token 激活 104B；架構用自家的 Kimi Delta Attention（KDA）加 Attention Residuals，896 個 expert 選 16 個；context 1M token，原生看得懂圖片和影片，訓練階段就做了 MXFP4 量化感知。這些數字出自官方 [model card](https://huggingface.co/moonshotai/Kimi-K3) 和[技術部落格](https://www.kimi.com/blog/kimi-k3)。

官方卡的成績單確實兇：Terminal-Bench 2.1 拿 88.3、FrontierSWE 81.2、SWE-Marathon 42.0、BrowseComp 91.2，表內的 GLM-5.2（82.7 / 67.3 / 13.0）全都被壓在地上。但有一個但書：Kimi 用自家 Kimi Code harness 測，GLM-5.2 的分數是從 Z.ai 的 release blog 抄過來的（Claude Code harness），兩邊 harness 不同，直接比高低要打折扣。授權也不是 MIT，是自訂的 Kimi K3 License，要商用得先讀條款。

## GLM-5.2：為 coding agent 而生的長程選手

GLM-5.2 是 Z.ai 在 2026-06-16 開源權重的旗艦（6 月 13 號先開放給 Coding Plan 訂戶），753B 的 MoE，架構走 DeepSeek Sparse Attention，加上自家的 IndexShare：每四層稀疏注意力層共用同一個 indexer，把 1M context 下的 per-token FLOPs 降到約 2.9 分之 1。context 從 GLM-5.1 的 200K 一口氣拉到 1M，MIT 授權，純文字輸入（vision 是另一條 GLM-5V 產品線）。這些出自 [Z.ai 的 release blog](https://z.ai/blog/glm-5.2) 和 [HF model card](https://huggingface.co/zai-org/GLM-5.2)。

它的定位從頭到尾都很一致：long-horizon coding agent。官方主打的賣點是 1M context 的穩定度——長而亂的 agent trajectory 跑到底，品質不掉；另外提供 High / Max 兩檔 thinking effort 可以在能力和延遲之間取捨。Terminal-Bench 2.1 81.0、SWE-bench Pro 62.1，是當時開源模型裡排最前面的。發布前的開發者回饋裡，Z.ai 自己點名的強項包括「守住生產級工程規範的硬約束」。

753B 本地當然跑不動，不過小一號的 GLM 用 EXL3 量化塞進消費級硬體是可行的，我的部署紀錄在[這篇](/blog/exl3-glm-local-deploy/)。

## 「one-shot 成就感」跟「複雜 codebase 表現」是兩把不同的尺

討論串吵不起來的原因，就是這兩把尺被混在一起量了。

第一把尺量的是：餵一個非常大的 one-shot prompt，第一次輸出能給你多少驚喜。新手最容易從這裡獲得成就感，prompt 寫得越壯觀，出來的成品越像一回事，回饋越直接。K3 在這條路上有先天優勢：原生多模態，前端視覺成品正是它官方展示的主打場景，一發巨型 prompt 吐出像樣的成品，是它最能打的用法。

第二把尺量的是：已經很複雜的 codebase 裡，agent 能不能持續推進而不跑偏。拆開是三件事：長上下文一致性（改到第四十個檔案時還記得第三個檔案的約定）、工具呼叫可靠度（不會亂傳參數、不會在錯的時機硬呼叫）、對 repo 慣例的遵循（命名、錯誤處理、測試寫法跟著專案走，而不是跟著模型自己的品味走）。這三件事在 benchmark 上很難直接量——MCP-Atlas 上兩款其實只差一點多（84.2 對 82.6）——反倒在日常體感裡差異最大。

## 我的評價

原稿是這樣寫的：「感覺 K3 目前比較適合新手去使用非常複雜的 one-shot prompt，獲得一些與 AI 互動的成就感。開源模型裡面，如果是高階工程師使用的話，我還是推 GLM-5.2，在已經很複雜的 codebase 效果依舊不錯。」

現在把判斷展開：K3 給人的是一次性產出的爽感，適合從零開始、repo 還不存在的場景；GLM-5.2 給人的是連續跑完一百多個 commit 之後東西還能合回去的穩定感。我每天的工作對象幾乎都是有歷史的複雜 repo，coding agent 用 [opencode 一個月下來的心得](/blog/oh-my-opencode-one-month/)寫過，後來又在 DGX Spark 上跑 [pi agent](/blog/dgx-spark-deepseek-pi-agent-aoc/)，所以第二把尺對我值錢得多。GLM 對工作紀律的堅持也確實好，連[叫它做 Ghidra 逆向](/blog/glm-ghidra-llm-reverse/)這種離題任務都守得住流程。

適用邊界也講清楚：這個判斷的基礎是七月底那一週的體感加討論串的雜訊，樣本不大，也沒做過嚴謹的對照比較；K3 當時權重剛出，第三方部署跟 agent 工具鏈的整合都還在追，結論帶有明顯的時效。另外 2.8T 我本地跑不動，K3 的體感全部來自 API，拿來跟本地量化過的 GLM 比本來就不完全公平。相關的 prompt 設計經驗另記在[系統提示演進那篇](/blog/system-prompt-evolution/)。

## 2026-12 update

幾個月過去，這篇的結論已經被版本號追過去了。

- GLM-5.3 在 2026-08-14 發布，跟 5.2 用同一顆 base model（約 743B），進步全來自 post-training；coding 和長程任務更強，還意外長出了很強的漏洞挖掘能力。權重兩週後開源，授權從 MIT 換成了自訂的 GLM-5.3 License——一般使用和商用照樣自由，只有年營收超過一百億美元的 MaaS 業者要過安全審查（我拉過 [LICENSE 原文](https://huggingface.co/zai-org/GLM-5.3/blob/main/LICENSE)確認過）。
- Moonshot 在 2026-10-24 發布 Kimi K3.1 Pro，是 K3 的大規模 post-training 版（11 月 4 號開權重），注意力層換成 Gated DSA，官方數字顯示 coding 成績又往上走了一大段。
- 同期還有 GLM-5.3-Flash（320B 總參數、只激活 18B、MIT、原生多模態），激活參數小到本地派終於又追得動。
- 我現在的選型已經往下走了一輪，七月底「新手 K3、高階工程師 GLM-5.2」的二分法，到年底只能當歷史紀錄看。正文上面的判斷就留在 7 月 29 日那個時間點，不再回頭改。
