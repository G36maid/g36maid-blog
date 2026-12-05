---
title: "opencode 公開模型使用統計：cache 撐起的開源模型盤面"
description: "opencode 公開 OpenCode Go 的模型使用統計：開源模型盤面由中國實驗室主導、cache ratio 高達九成以上。本文解讀 cache 為何同時牽動定價、速度與模型行為，對照截圖時點與 2026 年 12 月的頁面現況，並查證 repo 已遷至 anomalyco/opencode。"
pubDate: 2026-06-12T03:45:49+08:00
category: ai
tags: ["opencode", "AI", "開源模型", "cache"]
draft: false
source: "facebook"
sourceType: "相片"
sourceTimestamp: 1781207149
---

> 本文擴寫於 2026-12，底稿是 2026-06-12 的 FB 動態（opencode 公開模型使用統計）；文內截圖為當時頁面，半年後的現況對照寫在文末 update 段。

opencode 在六月中把 OpenCode Go 的模型使用統計公開在 [opencode.ai/data](https://opencode.ai/data)，難得的是這些數字來自訂閱服務實際跑過的 token 量，等於替「開源模型到底被怎麼用」開了一扇窗。我把六月中截下的畫面跟現在的頁面對照，有幾件事值得記下來。

先看盤面。截圖當時（資料截至 6 月 11 日）deepseek-v4-flash 以 39T tokens 居首，deepseek-v4-pro 18T，kimi-k2.6 6.4T，glm-5.1 雖然只有 2.5T，一週內卻暴漲 534%。把鏡頭拉到模型作者的市占：Zhipu 31.2%、MiniMax 24.8%、Qwen 22.5%、Moonshot 16.3%、Xiaomi 5.2%，前五名清一色是中國實驗室。這裡有個抽樣前提要先講清楚：OpenCode Go 只收開源模型，Claude 或 GPT 本來就不在榜上，拿它當「全球模型排行」來讀就錯了。

![Top Models：截圖時點 deepseek-v4-flash 以 39T tokens 排第一，glm-5.1 一週成長 534%（資料截至 2026-06-11）](/media/2026-06/122165220998958395.jpg)

全篇我最在意的是 Cache Ratio 這個指標：輸入 token 有多少比例由 cache 供應。截圖時點 qwen3.7-max 高達 98%（cached 122.3B 對 uncached 2.7B），deepseek 兩款都 97%，榜上最低的 qwen3.6-plus 也有 88%。

![Cache Ratio：截圖時點 qwen3.7-max 達 98%，cached 122.3B 對 uncached 2.7B](/media/2026-06/122165221226958395.jpg)

這數字初看誇張，放進 coding agent 的工作形態就想得通：每次請求都得重送系統提示、repo 上下文與對話歷史，這些內容在同一個 session 內幾乎不變，輸入自然絕大多數命中 cache。cache 為什麼重要？第一是定價，deepseek-v4-flash 每百萬 token 輸入 $0.14、輸出 $0.18，cached 輸入直接標 $0.00，等於九成七的輸入免費，把單一 session 壓到幾美分——截圖時 mimo-v2.5 平均一個 session 燒 400 萬 token 只花 $0.0549，同一張表上 qwen3.7-max 要 $1.599。第二是速度，命中部分免掉重新 prefill，第一顆 token 出得快，agent 的互動節奏整個變順。第三是它透露模型被「怎麼用」：ratio 高到九成五以上，就是典型的長 session agent 用法，跟一次性問答完全是兩種世界；反過來說，一個模型的 cache ratio 明顯偏低，通常代表它的流量裡有很高比例是短互動，性質完全不同。

![Token Cost：deepseek-v4-flash 輸入 $0.14、輸出 $0.18，cached 輸入 $0.00（截圖時點）](/media/2026-06/122165221154958395.jpg)

按國家別的分布同樣有意思：截圖時點中國 27T（15%）第一，美國 20T（11%），印度 11T（6%）。中國排第一的成因我不下斷言，客觀條件倒是可以並列：開發者基數大、這批開源模型對中文工作流親和、低價加上免費額度讓重度 agent 用法在訂閱制下變得可行。opencode 執行長 Jay V 後來在訪談裡給了官方版本：deepseek flash 便宜到可以當每日額度耗盡後的備援，逼近上限就切過去把工作收尾，便宜模型的用量因此被結構性放大。這也提醒我別把 token 量直接讀成品質排名，榜單裡混雜了價格、速度、免費額度與使用習慣；同一份資料用 token 量和不重複人數兩種切法會得出不同故事，便宜 flash 模型的 token 往往集中在少數重度 session 上，只看排行榜很容易誤讀。

![Geo Breakdown：截圖時點中國 27T（15%）居首，美國 20T（11%）、印度 11T（6%）](/media/2026-06/122165221382958395.jpg)

我自己的使用經驗也對得上這個盤面：[用 oh-my-opencode 一個月](/blog/oh-my-opencode-one-month/)的日子裡，換便宜模型收尾是家常便飯；後來拿 [GLM 做 Ghidra 逆向](/blog/glm-ghidra-llm-reverse/)、把 [GLM 用 EXL3 塞進本地顯卡](/blog/exl3-glm-local-deploy/)，走的都是同一條開源模型實用化的路。

順手查了下專案本身：repo 已從 sst/opencode 遷到 anomalyco/opencode，舊網址會 permanent redirect，repo 內也有 PR 把全部引用改掉，之後引用原始碼要認新的 org。

## 2026-12 update

半年後回看，頁面已改名「OpenCode Data」並大幅擴充：新增本週留存率與明確的 methodology，附上每小時更新的 JSON，token 計入 input、output、reasoning 與 cached 四項。規模也放大到另一個世界——12 月初單日 token 量超過 40T、每日不重複人數約 50 萬，deepseek-v4.1-flash 週用量 170T 以上、cache ratio 仍維持 96.6%。國家排序不變：中國 20.8% 居首、美國 10.9%、印度 4.5%。模型換了好幾代，「便宜 flash 模型吃下大多數 token、cache 撐起 agent workload」這個六月看到的結構，年底依舊成立。
