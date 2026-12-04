---
title: "GLM-5.3：基座不動，後訓練把 coding 與挖漏洞推上開源天花板"
description: "GLM-5.3 與 GLM-5.2 共用 743B 基座、只靠放大後訓練就讓 Terminal-Bench 3.0 從 4.6 衝到 28.3，漏洞挖掘能力則是訓練中意外冒出來的 emergent 能力（CyberGym 84.5% 開源 SOTA）。本文查證 z.ai 官方公告與 Hugging Face model card，整理後訓練堆疊（IndexShare/SAO/slime）、安全後訓練的兩面刃、API 破壞性變更與 coding plan points 制，並補上 2026-12 update：權重 8/28 上架自訂授權、Ox Alpha 事件、GLM-5.4 Loop Transformer 之後「權重等安全評估」成為常態。"
pubDate: 2026-08-14T14:47:47+08:00
category: ai
tags: ["ai", "glm", "程式設計", "資安", "模型"]
draft: false
source: "facebook"
sourceType: "相片"
sourceTimestamp: 1786690067
---
本文擴寫自 2026-08-14 的 Facebook 貼文（當時 GLM-5.3 剛發布），擴寫於 2026-12。

![GLM-5.3 來了　專為程式設計打造。準備好迎接網路防禦挑戰。](/media/2026-08/122172219836958395.jpg)

8 月 14 日刷到 z.ai 的公告時，我把那張卡片看了兩遍：743B 基礎模型的後訓練、網路安全領域的重大躍進。這兩行拆開看都不特別，組起來就有意思了——GLM-5.3 跟 GLM-5.2 用同一個基座，官方原話是「Scaling post-training is all we did」；而安全能力是他們在放大後訓練規模時冒出來的，部落格原句寫著「cyber capability developed faster than we expected」。再加上權重要等兩週安全審查才放，這三件事讓它成為我當時最想追蹤的一次模型發布。

## 後訓練到底做了什麼

基座沒動，動的是訓練堆疊的使用方式。GLM-5.2 世代就把三件套建好了：IndexShare 處理長上下文、SAO 跑長程任務的 RL、[slime](https://github.com/THUDM/slime) 做大規模非同步訓練，全都是開源的。5.3 這一個月做的事就是往堆疊裡加環境、加任務多樣性、加算力，而且環境開始長得像真實的工程工作——公告舉的例子是給模型一台和工程師同款的 ML 基礎設施環境，要它自己診斷訓練瓶頸、實作最佳化、跑實驗、交付可量測的端到端加速，有些任務的設計量級是「有經驗的工程師要做上幾天」。

結果是同基座底下 benchmark 全面跳升：Terminal-Bench 3.0 從 4.6 衝到 28.3、DeepSWE v1.1 從 46.2 到 66.9、Agents' Last Exam 從 23.8 到 28.5。token 效率也一起變好，Max effort 下 34.5% 只花約 75K 輸出 token（5.2 是 23.4% 花 96K），High effort 的 31.4%@50K 已經壓過 Claude Opus 4.8 的 29.5%@120K。系統端同樣有乾貨：訓練與 rollout 路徑的 logprob 差對齊到 1e-7 等級，長程 coding RL 的端到端吞吐提升 2.3 倍——這種數字對真要自己跑 RL 的人才是重點。

## 挖漏洞是冒出來的能力

安全後訓練的部分，z.ai 說他們只是把漏洞挖掘資料與環境混進 RL 訓練組合，預期模型會更會找漏洞，沒預期到的是它開始規劃完整的利用鏈。數字上：CyberGym（從白箱源碼找漏洞並觸發驗證，1,507 題 Pass@1）拿到 84.5%，超過 Mythos 5 的 83.8% 與 GPT-5.6 Sol 的 83.6%；ExploitBench 從 24.4 翻倍到 54.4；ExploitGym 兩小時內完成 105 題（5.2 是 29 題）。公告也附了實戰數字：跟幾個資安團隊合作掃真實程式碼，經專家複核後在 269 個專案回報 2,436 個漏洞，其中 1,097 個中高危，最老的問題存在約 40 年。

要對照著看的是：越靠利用鏈上層，與閉源前沿差距越大——ExploitBench 上 Mythos 5 有 78.0%。官方自己講得很直白，能力漲最快的地方正是他們離閉源最遠的地方，這種自曝式的寫法在發布文裡不多見。

我更在意的是開放權重在這裡的意義。我平常讓本地跑的 GLM-5.3-Flash 接 GhidraMCP 做自主逆向工程，就是因為權重在自己手上，才能把 agent 關在隔離環境裡離線跑，不擔心程式碼外流。一個懂漏洞的開源權重模型是兩面刃：企業可以用它掃自家程式碼，不必把敏感代碼送進雲；反過來攻擊方的門檻也跟著降。z.ai 這次把權重押兩週做安全評估才放——5.2 當時是直接丟 MIT 權重——是 GLM 系列第一次這樣處理。當時我就覺得這會變成常態，後來證明猜對了，詳見文末 update。

## API 與 coding plan 的異動

想接 API 的人要注意：GLM-5.3 不再支援關閉 thinking，`thinking.type: "disabled"` 會讓請求直接失敗，要先遷移到 `enabled` 加 `reasoning_effort: "low"`。effort 有 low/high/max 三檔，預設 max，coding 場景官方也建議 max。Coding Plan 同步改成 points 制，尖峰時段（週一至五 14:00–18:00 UTC+8）全額計費，其餘時段半價，上線還疊了限時 1.5 倍配額的活動。

## 當時的評價

對一個手邊只有兩台 DGX Spark 的人來說，743B 全量是無緣的，能自架的只有等社群 quant 出 Flash 版。所以 8 月中的我對 5.3 的態度是「值得關注但用不到」：同基座只換後訓練就把 Terminal-Bench 3.0 拉高六倍、token 更省、CyberGym 拿下開源 SOTA，這些都是真的；但 exploitation 能力跟閉源前沿還差 20 分以上，CyberGym 那個「SOTA」也只是白箱找漏洞這個鏈上最底層的階段。日常 coding 我用的還是本地 Flash。授權當時也還沒揭曉——前一代 5.1、5.2 都是 MIT，旗艦這次會不會變卦是個懸念。

## 2026-12 update

- 權重在 8 月 28 日上架 [Hugging Face](https://huggingface.co/zai-org/GLM-5.3)。授權是自訂的 GLM-5.3 License：內容接近 MIT，但條款 2 規定經營 MaaS 業務、合計年營收超過 100 億美元的授權方，商用前要先過 z.ai 的安全審查。Flash 版維持 MIT（320B-A18B，權重 8 月 26 日先出）。從 5.1、5.2 的 MIT 退到自訂授權，旗艦這代算是縮水了。
- 原定「兩週後」放權重，HF repo 8 月 25 日先以佔位形式出現，社群一路盯著等權重、期間出現跳票疑慮，8 月 28 日前後正式上架。安全審查的標準與簽核流程官方始終沒有公開。8 月底 OpenRouter 上的隱形模型 Ox Alpha 被指紋分析認出就是 GLM-5.3-Flash，隨後 z.ai 正式認領並發 MIT 權重。
- 我後來真的把 Flash 用 EXL3 部署上兩台 DGX Spark，接著玩了 GhidraMCP 自主逆向，過程都記在站內。
- 11 月 23 日 GLM-5.4 進 Coding Plan（首個 Loop Transformer，750B 基座、28 層跑兩次，加了視覺），12 月 2 日開 API、價格與 5.3 持平，權重到本文擴寫當天（12 月 4 日）還沒放。「API 先行、權重等安全評估」從 5.3 的例外變成了標準流程。5.3 權重單月下載量已破 63 萬，開源這條路至少還沒走回頭。

延伸閱讀：[GLM-5.3-Flash 的 EXL3 本地部署](/blog/exl3-glm-local-deploy/)、[拿本地 GLM 做自主逆向工程](/blog/glm-ghidra-llm-reverse/)、[EXL3 量化之後的進步調查](/blog/miaai-exl3-progress/)、[Ox Alpha 指紋分析](/blog/ox-alpha-fingerprint/)。
