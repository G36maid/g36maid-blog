---
title: "opencode 支援 ACP 之後：把 opencode 接進 Zed 的工作流"
description: "opencode 於 2025-10 併入 Agent Client Protocol 支援，可以 `opencode acp` 直接掛進 Zed 的 Agent Panel。本文從本來就 opencode + Zed 開發的工作流出發，記錄 ACP 的來龍去脈、完整設定步驟、compact 與 plan/build mode 為何特別適合 panel 型介面，以及踩雷注意事項。"
pubDate: 2025-10-29T16:11:02+08:00
category: ai
tags: ["opencode", "zed", "acp", "ai"]
draft: false
source: facebook
sourceType: "連結分享"
sourceTimestamp: 1761725462
---

> 本文原為 2025-10-29 的一則 Facebook 短文，記錄 opencode 剛併入 ACP 支援時的即時反應；2026-11 擴寫成完整的工作流筆記。正文保留當時的版本狀態與觀點，文末另補 2026-11 的現況更新。

我本來就是 opencode + Zed 的組合：終端機開一個 opencode TUI，編輯器開 Zed，中間靠眼睛對照。agent 改了什麼，要切視窗看終端機輸出，再回 Zed 開 diff 確認；要貼的 context 也常常在兩邊搬來搬去。2025 年 10 月底 opencode 直接支援 ACP 之後，這條縫就補起來了——opencode 變成 Zed Agent Panel 裡的一個外部代理，對話 thread 直接長在編輯器旁邊，diff 就地展開。

ACP（Agent Client Protocol）是 Zed 在 2025 年 8 月底推出的開放協議，定位很像 LSP 之於 language server：以前 editor 要支援某個 agent，就得自己幹一個 extension，agent 那邊再對每個 editor 重做一次 UI 整合；ACP 把這層抽掉，agent 實作一次協議，任何支援的 editor 都能用。協議走 JSON-RPC over stdio（agent 是 editor 的子進程），diff 顯示、權限請求、plan 進度這些 coding agent 特有的 UX 都有對應的訊息類型。Zed 自己先寫了 claude-code-acp adapter 當示範，9 月初 Claude Code 就以 ACP 的形式進了 Zed beta；Neovim 陣營的 CodeCompanion 跟著支援；10 月 JetBrains 宣布要一起共編這份協議。一個月內生態就長出來了。

opencode 這邊的時間點我實際翻了 GitHub：7 月就有 issue #892 要求整合 Zed 的協議，9 月 4 日出現第一版 PR #2422，最後合併的是 10 月 20 日的重寫版 PR #2947——改用官方的 `@zed-industries/agent-client-protocol` SDK，並新增 `opencode acp` 子指令。隔天起的 v0.15.10 之後的版本都帶這個功能；我發那則短文時（10/29）最新是 v0.15.27，兩天後 opencode 直接出了 1.0。文件在 10 月 27 日上線：https://opencode.ai/docs/acp/

設定其實兩步。先把 opencode 升到支援 ACP 的版本，然後在 `~/.config/zed/settings.json` 加：

```json
{
  "agent_servers": {
    "OpenCode": {
      "command": "opencode",
      "args": ["acp"]
    }
  }
}
```

存檔後 Zed 會自己偵測設定變更，不用重開。開新 thread 用 command palette 的 `agent: new thread`，選 OpenCode 就行。我順手在 keymap.json 綁了一組快捷鍵：

```json
[
  {
    "bindings": {
      "cmd-alt-o": ["agent::NewExternalAgentThread", { "agent": "OpenCode" }]
    }
  }
]
```

terminal 版的東西全部照用：`AGENTS.md` 的專案規則、自訂工具與 slash command、opencode config 裡的 MCP server、formatter 和權限系統，模型選擇也直接出現在 panel 的 composer 下拉選單。

為什麼我覺得 opencode 特別適合放進 Zed：它的壓縮（compact）和 plan/build 分工剛好對上 panel 這種長期掛著的介面。agent 的 thread 會一直在同一個 panel 裡長大，context 塞爆之後反應會明顯變慢；opencode 的 `/compact` 把前面的對話壓成摘要再繼續做，等於讓一個 thread 活得久一點，不必砍掉重開——這個指令在 ACP 模式下能用，是 10 月 28 日的 PR #3490 補的（同一支 PR 也補了 `/init` 和 file diff 顯示）。plan/build 則是節奏問題：先讓 agent 在 plan mode 寫計畫，我在 Zed 這邊看完計畫再放行 build，比一次性丟任務然後事後驗收安心得多。

有幾個坑要記。`/undo`、`/redo` 在 ACP 模式不支援，想回滾得回終端機補；當時 plan/build 切換還沒接到 Zed 的 UI——PR #2947 的 future work 清單裡寫著 session modes——要在 thread 裡靠 opencode 自己的指令切，原生對應是後面才補上的。另外 GUI 啟動的 Zed 不吃 shell rc 的 PATH，`opencode` 裝在非標準路徑時 agent 會直接起不來，這時候用 command palette 的 `dev: open acp logs` 看 JSON-RPC 訊息，最快定位問題。

## 2026-11 update

一年過後回看，這條路走通了。opencode 在 2025-10-31 出了 1.0（我發短文兩天後），目前主線是 v1.19.x；團隊在 2026 年 1 月把公司名定為 Anomaly，repo 也從 sst/opencode 搬到 anomalyco/opencode（舊路徑會 redirect）。ACP 文件還在 opencode.ai/docs/acp/，後來補了 JetBrains 與 CodeCompanion.nvim 的設定範例。Zed 端上了 ACP Registry，OpenCode 直接從 registry 安裝，舊的 extension 型 agent 已標記 deprecated；claude-code-acp adapter 移到 agentclientprotocol 組織下改名 claude-agent-acp；JetBrains 如期把 ACP 帶進整條 IDE 產品線；協議本身在 v1 之外開出了 v2 draft，遠端 agent 的場景也在規劃中。我的日常仍然是 Zed + 外部 agent 的組合，只是現在手邊更常跑 pi coding agent，那是另一篇的事了。

延伸閱讀：用 opencode 一個月的整體心得寫在 [oh-my-opencode-one-month](/blog/oh-my-opencode-one-month/)；Zed 遠端開發的架構筆記見 [zed-remote-architecture](/blog/zed-remote-architecture/)。
