---
title: "GitHub Copilot 暫停新註冊、改 token 計費：copilot 已死的那一週"
description: "2026 年 4 月 GitHub 先暫停 Copilot Pro、Pro+ 和 Student 新註冊並收緊使用限制，一週後再宣布 6 月起全面改按 token 計費的 AI Credits、0x 內含模型與 fallback 消失。對照官方 changelog 逐條核對原稿說法，整理 Reddit「copilot 已死」的社群語境，並補上 2026-12 的後見之明：註冊 6 月重開、計費確實全面 token 化，方案比當時更貴。"
pubDate: 2026-04-21T10:50:23+08:00
category: ai
tags: ["github", "copilot", "模型", "訂閱制"]
draft: false
source: "facebook"
sourceType: "連結分享"
sourceTimestamp: 1776739823
---

> 本文擴寫於 2026-12，合併自 2026-04 的兩則 FB 動態（4/21 方案暫停新註冊的公告分享、4/28「GitHub copilot 已死」截圖動態）；官方公告逐條核對後重寫，現況對照見文末 update 段。

4 月 20 日 GitHub 在 [changelog 公告](https://github.blog/changelog/2026-04-20-changes-to-github-copilot-plans-for-individuals/)裡丟出消息：Copilot Pro、Pro+ 和 Student 三個方案暫停新註冊，只剩 Copilot Free 還讓新人進得來，既有用戶仍可在方案之間升級。同一份公告也收緊個人方案的使用限制，並把 Opus 模型整個從 Pro 拿掉——Opus 4.7 之後是 Pro+ 限定，4.5 和 4.6 連 Pro+ 也會被移除。我當下就覺得，這算是 GitHub 親口承認包月制的 Copilot 撐不下去了。

我把原稿的說法跟官方公告逐條核對過：暫停註冊的方案清單、收緊使用限制、Pro 用不到 Opus，都沒出入；唯一的小差異是官方原文寫 Pro+ 的上限「超過」Pro 的五倍（more than 5X），不是剛好五倍。官方同時給了台階：4/20 到 5/20 之間可以取消 Pro 或 Pro+ 訂閱、退回剩餘期間的費用，等於明講你現在有正當理由退錢。

限制的機制也值得記一筆：這時的 Copilot 有 session 和週（7 天）兩層上限，都按 token 消耗量乘上模型倍率計算，premium requests 還沒用完也可能撞牆，兩套系統互不干涉。GitHub 說 session 上限是為了擋尖峰時段的過載，週上限則是整週的 token 總量封頂；VS Code 和 Copilot CLI 會在接近上限時跳出警告，進度條追蹤「即將推出」。

理由官方也說得很白：agentic 工作型態改變了 Copilot 的成本結構。產品副總 Joe Binder 在[公司部落格](https://github.blog/news-insights/company-news/changes-to-github-copilot-individual-plans)寫道，現在跑幾個 agent 請求就燒掉超過整月訂閱費的運算成本，已經是常態。這波緊縮其實有前兆——4/10 先因為盜用氾濫暫停了 Copilot Pro 免費試用，4/22 連 Copilot Business 的自助註冊也停了。一個禮拜內三道禁令，算力荒沒在藏的。

結果才隔一週，4/27 又丟出更重的一顆炸彈：

![GitHub 部落格公告截圖，標題「GitHub Copilot is moving to usage-based billing」，副標寫著 Starting June 1, your Copilot usage will consume GitHub AI Credits](/media/2026-04/122159226308958395.jpg)

「[GitHub Copilot is moving to usage-based billing](https://github.blog/2026-04-27-github-copilot-is-moving-to-usage-based-billing)」，副標直接寫著 Starting June 1, your Copilot usage will consume GitHub AI Credits。也就是 6 月 1 日起，premium requests（PRU）整個廢掉，改按 token 計費——input、output、cached tokens 全算，價格照各模型的 API 牌價換算成 AI Credits，1 credit 等於 0.01 美元。月費數字不變，Pro 還是 $10、Pro+ 還是 $39，但內含額度就是同等值的 credits。更要命的是 fallback 沒了：以前 PRU 用完還有 0x 模型兜底（GPT-5 mini、GPT-4.1 這種零倍率的內含模型，用超量照樣能繼續跑），改 token 計費後這條底線消失；年約方案更被判死刑，GitHub 明講年約到期不續，0x 的 standard-tier 模型在年約上也不再提供。

所以「GitHub copilot 已死」這句吐槽，放在當時的社群脈絡裡完全不算誇張。r/GithubCopilot 公告當天洗滿「rip copilot」「Copilot is dead」，4/28 甚至有人發文標題就叫「Copilot is dead and burial was today」——跟我發這則動態同一天，看來不少人挑同一天送葬。最扎心的一句是鄉民算完帳說的：Pro+ 一個月 $39，內含額度就是 $39 的 AI Credits，等於 GitHub 原價轉售 API 額度，訂閱制存在的意義被抽掉了。「Why would I buy a subscription for that?」我覺得這句就是整起事件的墓誌銘。

我自己看完的判斷是：真正死掉的是「包月吃到飽」這種定價模式，產品本身還在。agent 時代一個 session 可以跑幾小時、開平行 thread，token 消耗和自動補全時代完全是兩個量級；OpenAI 先對 Codex 改 token 計費，Anthropic 也在尖峰時段收緊 Claude 的時限，GitHub 只是跟進。訂閱還是能買，只是買到的東西從「安心」變成「代管帳單」。我的選擇是把日常的 coding 輔助挪到自己控 token 的 CLI agent 上（[之前寫過一個月 OpenCode 的使用心得](/blog/oh-my-opencode-one-month/)），至少帳單透明，不會哪天醒來發現模型被悄悄降級。

2026-12 update：事後看，6/1 token 計費如期全面上線，6/17 重開個人方案註冊，還加了 $100 的 Copilot Max。現在定價頁上 Pro 含 1,500 credits、Pro+ 含 7,000、Max 含 20,000，其中一半是 GitHub 保留調整空間的 flex 額度。「已死」說得太滿了——Copilot 活得好好的，只是比當時更貴、更計較。
