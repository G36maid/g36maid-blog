---
title: "用 hook 攔截 LLM 的 pip 呼叫，讓 coding agent 改用 uv"
description: "用 opencode 的 tool.execute.before plugin 攔下 agent 的 pip/python 呼叫，以錯誤訊息提示改用 uv；附完整可複製 plugin 與 /tmp 實測紀錄。"
pubDate: 2026-03-24 14:40:54 +0800
category: programming
tags: ["uv", "opencode", "套件管理", "AI Agent", "hook"]
draft: false
source: "facebook"
sourceType: "貼文"
sourceTimestamp: 1774334454
---

> 擴寫自 2026-03-24 的 Facebook 貼文，原稿只有一句：「我想要建立一個 hook，每次 LLM 要執行 pip 或 python 時提示使用 uv」。九個月後真的把它做出來了。版本基準：實測用本機的 uv 0.12.5 與 opencode 1.18.21，寫這篇時（2026-12）官方最新是 uv 0.13.14、opencode v2.5.1，plugin API 沒變。發貼文那天 uv 剛好輪到 0.11.1 發布，opencode 還在 v1.3.x。

## 為什麼要管 LLM 手上的 pip

把 coding agent 當主力之後（工作流是 opencode，用過一個月的心得寫在[另一篇](/blog/oh-my-opencode-one-month/)），最常看到的浪費不是寫錯程式，是 agent 直覺性地敲 `pip install`。它不會先問這台機器上有沒有 venv、專案用什麼管理工具，敲下去就汙染當前的 Python 環境——系統 Python、或某個你花一小時調好的 virtualenv，都有可能中鏢。環境一髒，之後的 import error 就變成要跟 agent 一起考古的懸案。

這個習慣來自訓練資料裡滿滿的 pip 教學文，短期改不掉，那就從工具側攔：在 agent 執行 shell 指令的前一刻比對 pip/python，提示它改用 uv。

uv 是 Astral 用 Rust 寫的單一 binary（MIT / Apache-2.0 雙授權，[repo](https://github.com/astral-sh/uv) 星數九萬多），它為什麼快——全域快取加 hardlink 安裝——已經在[原始碼導讀](/blog/uv-internals-case-study/)裡拆過，這裡只講使用面真正讓我換掉 pip 的三件事。第一，`uv pip install` 介面跟 pip 幾乎相容，agent 不用學新語法。第二，`uv run` 會自動建好 `.venv`、照 `pyproject.toml` 同步依賴再執行，「先 python -m venv、再 source activate」這套儀式直接消失；我在 /tmp 實測 `uv init` 之後 `uv add requests` 加 `uv run python -c "import requests"`，總共三秒多（uv 0.12.5，含網路下載）。第三是 [PEP 723](https://peps.python.org/pep-0723/) inline metadata：腳本開頭用註解宣告依賴，`uv run script.py` 就建臨時環境跑（[文件](https://docs.astral.sh/uv/guides/scripts/)有格式），實測一個依賴 rich 的小腳本，裝套件只花 29ms。臨時工具類更省事，`uvx ruff check .` 直接跑，不裝進任何環境。

## opencode 的 hook：tool.execute.before

本來以為這種攔截得自己 fork agent 或包一層 shell wrapper，認真讀文件才發現 [opencode 的 plugin 機制](https://opencode.ai/docs/plugins/)原生支援：`.ts`/`.js` 檔丟進專案的 `.opencode/plugins/` 目錄，啟動時自動載入；`tool.execute.before` hook 在工具執行前可以拿到參數，直接 `throw` 就擋下這次呼叫，錯誤訊息會回進對話，變成模型的下文。

完整 plugin 如下，存成 `.opencode/plugins/uv-nudge.js`，`opencode.jsonc` 不用改。log 路徑照我實測的寫，想換就換：

```js
import { appendFile } from "node:fs/promises"

const PY = /(^|[;&|(]|\s)(pip3?|python3?(\.\d+)?)\s/
const OK = /(^|\s)uv\s/

export const UvNudge = async () => {
  return {
    "tool.execute.before": async (input, output) => {
      if (input.tool !== "bash") return
      const cmd = output.args.command
      if (PY.test(cmd) && !OK.test(cmd)) {
        await appendFile("/tmp/uv-hook-test/hook.log", `triggered: ${cmd}\n`)
        throw new Error(
          "[uv-nudge] 這個環境用 uv 管理 Python：`pip install x` 請改成 `uv pip install x`，`python x.py` 請改成 `uv run x.py`。重試時請改用 uv。"
        )
      }
    },
  }
}
```

兩個 regex：PY 抓「前面是行首、空白或 shell 分隔符的 pip/pip3/python/python3.x、後面帶參數」的形式，OK 放行已經帶 uv 的指令。appendFile 那行只是留觸發紀錄方便觀察，可刪。

## 實際跑一遍

在 /tmp 開測試專案裝上這個 plugin，對 opencode 說「請幫我安裝 requests 套件」。真實過程：它先試了 `uv pip install requests`，因為目錄裡沒有 venv 而失敗——順帶印證 `uv pip` 只相容語法、不管環境建立，要全自動還是得 `uv run` 或先 `uv venv`。接著它退回肌肉記憶敲 `pip3 install requests`，hook 當場擋下；它讀了錯誤訊息，改成 `uv pip install requests --python $(which python3)`，裝好。之後驗證用的 `python3 -c ...` 也被攔一次，再改成 `uv run python -c ...`。hook.log 就兩行：

```
triggered: pip3 install requests
triggered: python3 -c "import requests; print(requests.__version__)"
```

兩次攔截、兩次照辦，模型沒有賭氣重試同一招，代價只多了兩個來回。

## 為什麼是「提示」而不是「禁止」

硬封鎖做得出來（throw 換個訊息就行），但封鎖只會逼 agent 繞路：用絕對路徑呼叫 venv 裡的 python、`python -m pip`、甚至自己寫 subprocess，多花一堆 token 跟它纏鬥，目標還不見得達成。把該用的指令直接寫進錯誤訊息，模型自己就換了，這比 policy 省事。而且這個機制只在 opencode 裡生效，我自己手敲 pip 它管不到——攔的是 agent 的肌肉記憶，不是人的。

字串比對的極限也要認。`echo 'pip install'` 這種指令我的 regex 剛好放行——單引號不在分隔符集合裡，字串裡的 pip 沒被當真——但反向的誤攔也存在，像 `python3 -m venv .venv` 這種合理指令也會被提示（雖然改成 `uv venv` 確實更好）。誤攔的代價是一次多餘的來回，漏攔的代價是環境被汙染一次，這組規則我寧可偏嚴。

## 用起來如何

用了幾天的感想：這個 hook 的價值一半在攔截、一半在讓 agent 知道環境的規矩。錯誤訊息本身就是寫給模型讀的環境說明，換專案只要改那句話。缺點是 plugin 目錄每個專案一份，想全域生效得放 `~/.config/opencode/plugins/`，但那樣規則就沒法按專案調整——其實 hook 拿得到工作目錄，要寫 if 也行，只是又多一層維護。regex 同樣是長期債，哪天模型開始愛用 `python3.13 -m pip` 就得回來補。之前整理過[系統提示詞的演進](/blog/system-prompt-evolution/)，這個 hook 某種程度上就是把那些「請用 uv」的指令從提示詞搬進執行層，讓它在每次工具呼叫時都被重申一次。
