---
title: "TPS 上千之後，瓶頸換人當：從一則找不到原 Po 的轉述談 agent 時代的工具鏈"
description: "從一則找不到原 Po 的網路轉述出發：agent 高 TPS 下 tool call 固定開銷的佔比放大效應，對照 agentic workload 量測與 uv/bun 收購案，檢驗「Shell 成為瓶頸」這句話對了哪一半。"
pubDate: 2026-09-11T11:20:19+08:00
category: essay
tags: ["ai", "coding-agent", "uv", "bun", "performance"]
draft: false
source: "facebook"
sourceType: "貼文"
sourceTimestamp: 1789096819
---

# TPS 上千之後，瓶頸換人當

> 擴寫於 2026-12-03。原稿是 2026-09-11 的 Facebook 短文，全文只有三句話：當時看到一則轉述自網路的說法，找不到原文出處，覺得有道理就先記下來。

原話是這樣：「如果 TPS 提高到 1000 以上，電腦的 Shell 等系統語言和一般程式語言就會成為執行瓶頸。」九月寫下這句時我只憑直覺覺得有理，後來真的跑了幾個數字，發現它對了一半；對的一半很有意思，錯的一半更有意思。

## 固定開銷的佔比，是被分母放大的

agent 每一輪循環都是「生成 → 呼叫工具 → 把結果塞回 context」。生成一段 200 token 的 tool call，20 TPS 時要十秒，1000 TPS 時只要 0.2 秒；但一次 shell fork+exec 的固定開銷並不會跟著變快。我在自己的機器上實測：`bash -c "true"` 中位數約 2.2 ms，Python 直譯器空跑啟動 22.8 ms，`node -e ''` 26.3 ms，`npm --version` 74.4 ms。同樣 50 ms 的固定開銷，在 20 TPS 的循環裡佔 0.5%，在 1000 TPS 的循環裡佔 20%，2000 TPS 時爬到三分之一。分母縮小四十倍，固定成本的佔比就放大四十倍——原 Po 說的「Shell 成為瓶頸」，數學上就是這件事。

不過這筆帳有個前提：工具本身要夠快。今年幾份 agentic workload 的量測給了參考值：read/edit/search 這類本地操作的延遲中位數在 0.8–1.4 秒，直譯器執行 2.4 秒，build/test 6.3 秒。一個有 200 次工具呼叫的 session，光這些就是四分鐘到二十分鐘；200 次 fork 累積的 10 秒（200 × 50 ms）在其中只是零頭。瓶頸先移到「工具做的事」本身，之後才輪得到工具的啟動成本。

## 模型那一側也還很大

Harvard 對 agentic trace 的分析把 active session 的時間切成幾塊：工具 21.7%、decode 18.1%、prefill 9.9%，剩下的大半是等下一條訊息進來的閒置。把工具時間砍半能換到 1.38 倍加速，prefill 只有 1.10 倍、decode 1.16 倍。微軟對 GitHub Copilot 生產流量的分析則走向另一個極端：session 時間中位數有 87.7% 花在 LLM 推理，工具只佔 4.7%——但工具結果貢獻了 28% 的 prompt token。兩份資料對「瓶頸在哪」結論相反，倒是共同排除了一個答案：bash 啟動那 2 ms。1000 TPS 時 agent 每秒往 context 塞近 4 KB 的新文字，prefill 與 cache 管理的壓力比 fork 快慢大了幾個數量級。

## 那 uv 和 bun 為什麼被搶著買？

我覺得這個說法抓對了方向，只是把「工具鏈」講得太窄。uv 官方宣稱比 pip 快 10–100 倍（冷快取 8–10 倍、暖快取 80–115 倍）；bun 的 benchmark 頁面寫首次安裝 1.41 秒對 npm 的 18.12 秒，CI 暖快取 210 ms 對 4.45 秒。對一個人來說這是少等幾秒；對一個每小時重建環境幾十次的 agent 來說，這直接乘在循環速率上。Anthropic 在 2025-12-02 買下 Bun（後來的 SEC 文件揭露約 1.71 億美元），OpenAI 在 2026-03-19 宣布收購 Astral（金額未公開，2026-12-03 寫作當下仍待監管核准、未見交割確認）。兩份新聞稿給的理由指向同一處：工具鏈是 agent 工作流的承重牆。Rust/Zig 工具鏈的價值在 agent 時代被重新定價，賣的東西從「讓人少等幾秒」變成「每輪循環省下的幾十 ms 都乘以呼叫次數」。

## 2026-12 update

年底回頭看，TPS 1000 這個前提還沒完全兌現。GLM-5.3-Flash 在 8×MI300X 加 vLLM 0.31 的實測，單一請求 decode 約 85 tok/s、256 路併發總吞吐 6,167 tok/s；8×RTX PRO 6000 的社群實測單流約 156 tok/s。現況是「併發總量上千、單流兩位數到數百」：單一 agent 的循環速率還沒碰到當初命題的門檻，但被併發放大的總量早就越過了。工具鏈這邊，Bun 在 2026-08 的 v1.4 把核心改寫成 Rust，並宣稱降低了 Claude Code 內的 CPU 用量；Astral 併入 Codex 的整合持續進行。兩家 AI 公司買下的東西，標價寫的是速度，實際買的是位置：把 agent 循環裡最常重複的那幾個動作收進自己家。

延伸閱讀：先前寫過的 [uv 內部實現導讀](/blog/uv-internals-case-study/)、[在 2× DGX Spark 上部署 GLM-5.3-Flash-EXL3](/blog/exl3-glm-local-deploy/)，以及 [DGX Spark 跑 DeepSeek 讓 pi agent 打 AoC](/blog/dgx-spark-deepseek-pi-agent-aoc/)——後兩篇剛好是這個命題的本地版註腳。
