---
title: "在 Zed 裡透過 ACP 跑 gemini-cli：那些奇怪的工具偏好，八個月後回去查證"
description: "在 Zed 內透過 ACP 跑 gemini-cli 時觀察到兩個怪行為：agent 捨棄原生 read_file 改用 cat 讀檔、批次操作偏愛 python。八個月後對照源碼與 GitHub issues 查證：行數上限實際是 2000 行（非原稿猜的 100），cat/python 偏好確實是反覆出現的已知 issue（#24670 等），並補上 2026-06 Gemini CLI 轉型 Antigravity CLI 的後續。"
pubDate: 2026-04-12 04:55:40 +0800
draft: false
category: ai
tags: ["gemini", "bash", "python", "agent", "zed", "acp"]
source: facebook
sourceType: "貼文"
sourceTimestamp: 1775940940
---

> 本文由 2026-12-01 擴寫，原稿為 2026-04-12 的 FB 貼文。

原稿只有兩句話：在 Zed 內透過 ACP（Agent Client Protocol）跑 gemini-cli，發現 agent 不太用原生的 file-read tool，改拿 cat 讀檔，當時盲猜是想突破一次一百行的限制；另外批次操作特別偏愛 python，很少用 bash 或 unix command。八個月後回頭把這兩個觀察拿出來對源碼和 GitHub issues 查了一遍，結論是：直覺方向猜對一半，數字猜錯，而這個行為確實是別人也撞過的老毛病。

先交代當時的組合。Zed 從 2025 年起透過 ACP 把外部 agent 接進 Agent Panel；ACP 是 Zed 發起的開放協議，JSON-RPC 走 stdio，規格與 schema 放在 [zed-industries/agent-client-protocol](https://github.com/zed-industries/agent-client-protocol)（Apache-2.0，文件在 [agentclientprotocol.com](https://agentclientprotocol.com/)），目前穩定協議版本是 v1。Google 的 gemini-cli 是 Zed 官方合作的 reference implementation，它的 ACP 支援是內建的：直接 `gemini --acp` 就能以 agent 身分被 Zed 拉起來，實作在 repo 的 `packages/cli/src/acp/`（acpRpcDispatcher、acpSessionManager、acpFileSystemService 等模組，line-delimited JSON-RPC），不像 Claude Code 得另外跑 [zed-industries/claude-code-acp](https://github.com/zed-industries/claude-code-acp) 這種外掛 adapter。照同期 GitHub issue 回報的環境推算，2026-04 前後的最新版是 4 月 1 日出的 [v0.36.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.36.0)，模型跑在 gemini 3 系列上。

第一個查證：read_file 到底有沒有 100 行限制？翻源碼的結果是沒有。上限集中在 `packages/core/src/utils/constants.ts`：`DEFAULT_MAX_LINES_TEXT_FILE = 2000`，另有單行 2000 字元、單檔 20MB 的上限；超過時 read_file 會截斷輸出，並在回傳內容前加一段「IMPORTANT: The file content has been truncated...」要求模型下次帶 `start_line` 續讀。作者往前翻了舊 tag，這個 2000 從 2025 年中（v0.1.14 時代）就沒變過，整段歷史裡都找不到 100 這個數字。2026-02-20 的 [PR #19526](https://github.com/google-gemini/gemini-cli/pull/19526) 把參數從 0-based 的 `offset`/`limit` 改成 1-based 的 `start_line`/`end_line`，2026-03-02 的 [PR #20619](https://github.com/google-gemini/gemini-cli/pull/20619) 才把這些常數集中到 constants.ts；原稿發文時（04-12）這兩個改動都還沒滿兩個月。所以「一百行」是猜錯的，但直覺的方向沒錯——cat 完全不受 2000 行、2000 字元、20MB 這套限制管，也不會在輸出裡塞截斷警告；gemini 3 的[工具描述](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/tools/definitions/model-family-sets/gemini-3.ts)甚至直接告訴模型「觸發這些上限算是 token-inefficient」。對模型來說，一個會截斷、會囉嗦的工具，自然比不過一條想讀多少就讀多少的 shell 指令。

第二個查證：這個偏好是不是已知 issue？是。就在原稿發文前八天（2026-04-04），有人開了 [#24670](https://github.com/google-gemini/gemini-cli/issues/24670)，抱怨 gemini-cli「每次要建檔就用 cat 或 python 腳本，不用內建的 write_file」，環境欄寫的正是 v0.36.0 加 `auto-gemini-3`。官方的 dedup bot 在這張 issue 底下列了四張舊案——[#11568](https://github.com/google-gemini/gemini-cli/issues/11568)、[#4865](https://github.com/google-gemini/gemini-cli/issues/4865)、[#11484](https://github.com/google-gemini/gemini-cli/issues/11484)、[#16350](https://github.com/google-gemini/gemini-cli/issues/16350)——從 2025 年中到 2026 年初，全是同一類「模型繞過檔案工具」的回報，而且多半發生在寫檔方向。#24670 本身則在 2026-05-29 因為缺補充資訊、十四天沒回應被關掉（標 `not_planned`），沒有任何「已修復」的後續。換句話說，這行為是公開可查、反覆出現、官方沒給出修法的老問題。

至於 python 壓過 bash 那半個觀察，作者在 issues 裡沒找到單獨對應的案件，只能留在推測層：模型訓練語料裡 python 的先驗本來就重，批次處理、解析檔案這類任務寫成一段 python 腳本，比串一堆 unix pipeline 更不依賴各平台的工具版本，模型自然往這邊倒。這段沒有實證，讀到的人請當成作者的直覺。另外 ACP 模式下檔案存取還多了一層：gemini-cli 在 2025-08 就有「Read and write files through Zed」的整併（[PR #6169](https://github.com/google-gemini/gemini-cli/pull/6169)），ACP session 裡的檔案讀寫可以經由 client 的 fs 能力走，跟終端機直跑的路徑不完全一樣；工具選擇會不會因此漂移，同樣是沒查到數據的猜測。

模型愛寫程式勝過逐個 tool call 這件事，之前讀 Anthropic 的 code execution with MCP 那篇也撞過類似主題（[/blog/mcp-code-execution-mode/](/blog/mcp-code-execution-mode/)）；把 agent 的行為偏好記下來、回頭調教模型，作法整理在 [/blog/gemini-preference-distillation/](/blog/gemini-preference-distillation/)。

2026-12 update：這篇拖了八個月才擴寫，工具本身先出事了。2026-05-19 Google 在 [I/O 宣告](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli)把 Gemini CLI 轉型成 Antigravity CLI；[6 月 18 日](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals)起，Gemini CLI 對 Google AI Pro/Ultra 與免費個人方案停止服務，企業（Code Assist Standard/Enterprise）與 API key 認證不受影響，GitHub repo 維持 Apache-2.0、繼續修企業客戶會碰到的 bug。也就是說，文中的觀察對消費者版的 gemini-cli 已經是歷史；Zed 這邊要繼續用 ACP 接 Google 家的 agent，得照遷移指南搬到 Antigravity CLI。cat/python 偏好在新的 harness 裡長什麼樣，還沒人查——等作者真的跑過再來寫下一篇。
