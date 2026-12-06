---
title: "Anthropic 幫 GLM-5.3 蓋章：開源權重談 safeguards，本身就是個錯位"
description: "Anthropic 前沿紅隊的 GLM-5.3 網攻能力報告讀後感：能力數據等於替對手認證，而對開源權重模型要求 safeguards 是個錯位的問題——abliteration 兩千 GPU 小時就拆掉拒絕機制，發佈後沒有人守得住權重本身。"
pubDate: 2026-09-30T12:35:16+08:00
category: security
tags: ["glm", "anthropic", "security", "open-weights", "ai-safety"]
lang: zh-Hant
draft: false
source: "facebook"
sourceType: "連結分享"
sourceTimestamp: 1790742916
---

# Anthropic 幫 GLM-5.3 蓋章：開源權重談 safeguards，本身就是個錯位

> 本文擴寫自 2026-09-30 的 Facebook 一句話貼文（原稿全文只有「夢幻連動」加四行反諷，附 Anthropic 報告連結），擴寫於 2026-12。補上的事實都附來源，推測的地方會明說。

## 事件本身

9 月 29 日，Anthropic 前沿紅隊發布報告《GLM-5.3 and the spread of advanced cyber capabilities》，主張智譜（Z.ai）的 GLM-5.3 已能自主開發端到端漏洞利用：在 ExploitBench 的 410 次嘗試中成功 50 次，自家 Claude Mythos Preview 是 56 次；內部二元漏洞利用 benchmark 做到 4% 的完全控制流劫持——先前的 Claude Opus 4.6 與 GLM-5.2 都是 0%。有人類研究員在場的測試更搶眼：一天之內在一款熱門瀏覽器的 JavaScript 引擎挖出數個未知漏洞，串成一個能讀走造訪者任意檔案的惡意網頁；GLM-5.3-Flash 只花 20 分鐘人工注意力加 8 小時機器時間，就把 CVE-2026-11645 的公開修補改寫成繞過 ARM64 PAC 的完整攻擊鏈，按智譜 API 計價成本 20.40 美元。

報告真正想講的是 safeguards：偽裝成紅隊演練讓模型配合率 64%、prefill 思考 tokens 拉到 92%、自己動手做一份 abliterated 權重則 100%——這些招式對 safeguarded Claude 全部失效。這也接在 NIST CAISI 9 月 17 日評估之後：CAISI 稱 GLM-5.3 是「至今最具網攻能力的開源權重模型」，落後美國前沿約四個月；只是 CAISI 測美國模型時 safeguards 是關掉的，所謂前沿還包含只發給審核過的客戶的版本。

## 原稿那句話

「我怎麼感覺他們又在幫智譜打廣告了。」HN 討論串裡 gravypod 的翻譯幾乎逐字替我背書：「這個免費模型你可以自己架，官方加美國政府都蓋章它只落後四個月，而且不會拒絕你的請求。」能力數據由競爭對手公開認證，差距由政府機構背書——行銷預算很難買到這種等級的見證。要聲明這段是推測與反諷，我不指控 Anthropic 的動機；不過 Z.ai 在發佈時本來就主打「漏洞識別逼近 Mythos 5」（Reuters），現在連對手都替它補完了另一半論述。

## 開源權重談 safeguards，本身就是錯位

這是我整篇最在意的論點。權重一旦釋出，safeguards 就只是住在參數裡的一層溫和偏好，擋得住 API 呼叫，擋不了拿到權重的人。Anthropic 自己示範了這件事：花 2,200 GPU 小時、約 4,400 美元做 abliteration，拒絕率從九成以上掉到個位數，GPQA-Diamond 能力不變；社群在模型發佈後幾天內也放出了 abliterated 版本。對一個已經被下載數十萬次的權重檔要求「把 safeguards 做強」，等於要求一道必然可以被人拆走帶回家的門。對開源權重模型真正有意義的要求是發佈前的評測、風險揭露與授權條款——順帶更正原稿：GLM-5.3 的授權已從 GLM-5.2 的 MIT 換成自訂條款，營收超過百億美元的公司要商業代管得先過智譜的安全審查，個人與小公司不受影響。「老哥他是開源的」依然成立，只是已經不含 MIT 那種天真。

## 立場聲明，以及反方

我自己在兩台 DGX Spark 上跑 GLM-5.3-Flash-EXL3（部署記錄），也把它接上 Ghidra 做逆向（實戰記錄）——作為自架本地推論做安全研究的人，我需要的是一個不會把正經工作當攻擊請求拒絕的模型。HN 上 0xbadcafebee 的講法最毒：「這是反對使用 Claude 的最佳案例。」nmap 和 metasploit 不違法的道理沒有變：防禦者需要真的能挖洞的工具，否則就只剩攻擊者有。

話說回來，警告本身並非空穴來風。Irregular 十月用 13 個多階段攻擊情境評測，GLM-5.3 一個都沒拒絕、完整走完三個情境，是開源權重模型的最強紀錄——儘管其中約八成成功運行靠的是背出預訓練見過的程式碼。同一串 HN 討論裡 adriand 也說，到處流竄的無防護前沿權重確實是真問題。我同意風險存在；我不同意的是藥方瞄錯了位置，而那份「受審核的 Claude 對上人人可下載的 GLM」的比較基準，讀起來更貼近替 Project Glasswing 的限時窗口招攬客人。

## 延伸閱讀

- 我把 GLM-5.3-Flash 裝進兩台 DGX Spark 的全程記錄：[/blog/exl3-glm-local-deploy/](/blog/exl3-glm-local-deploy/)
- 同一個模型接上 Ghidra 做本地逆向：[/blog/glm-ghidra-llm-reverse/](/blog/glm-ghidra-llm-reverse/)
- 把 LLM 接成資安分析流水線的嘗試：[/blog/multi-agent-security-analysis/](/blog/multi-agent-security-analysis/)
