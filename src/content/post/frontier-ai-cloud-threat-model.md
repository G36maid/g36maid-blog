---
title: "如果標準是「資料以任何方式外洩都不行」，那連雲端硬碟和 Email 都不該用"
description: "不願用 frontier AI 的理由若是「資料以任何方式外洩都不行」，同一把尺量下去，雲端硬碟和 Email 早該停用：Gmail 掃描內容投廣告做了十三年、Google Drive 條款授予全球通用授權、Yahoo 30 億帳號外洩。真正的差異在信任面、E2EE 與資料可撤回性——重點是供應商要不要納進威脅模型，而非零外洩。"
pubDate: 2026-07-29T02:01:11+08:00
category: security
tags: ["ai", "threat-model", "privacy", "cloud"]
draft: false
source: "facebook"
sourceType: "貼文"
sourceTimestamp: 1785261671
---
> 本文擴寫自 2026-07-29 的隨筆。

很多人不願用 [frontier AI](/blog/gpt-is-not-a-generic-term-for-llms/) 服務（幾乎都跑在雲端上），理由是資料可能以任何方式外洩：訓練、廣告、販賣、蒐集、統計。我理解這種顧慮，但這個標準有個尷尬的推論：如果「資料以任何方式離開我」就等於不能用，那雲端硬碟和 Email 早該一起停用了。

把 AI 服務的資料流向攤開來看。訓練是最常被討論的一條：OpenAI 的說明頁寫明，個人版 ChatGPT 的內容預設可能拿來訓練模型，要自己到設定裡關掉「Improve the model for everyone」；ChatGPT Business、Enterprise 和 API 則預設不拿來訓練。內部存取是另一條：OpenAI 的企業隱私頁寫著，存在他們系統上的資料，只有為了工程支援、調查濫用、法律遵循而需要接觸的授權員工，以及受保密義務約束、專門審查濫用的第三方承包商可以存取。這個結構和任何雲端服務商的內部存取都一樣。再來是統計與產品改善，最後才是最戲劇性的一種：資料外洩事故。

用同一把放大鏡看 Email，歷史其實更難看。Gmail 從 2004 年上線起就掃描信件內容來投個人化廣告，爭議纏身十幾年，直到 2017 年 6 月 Google 才宣布停止掃描消費者 Gmail 的內容做廣告定位。換句話說，「信件內容被拿去餵廣告系統」早在 AI 熱潮之前就存在，Gmail 做了十三年才收手。

雲端硬碟也一樣。Google 雲端硬碟條款說內容所有權仍是你的，但同時授予 Google 全球通用的授權，可以「使用、代管、儲存、重製、修改、製作衍生作品」，目的是營運、宣傳、改善服務以及開發新服務；2019 年生效的舊版條款甚至寫明，這個授權在你停止使用服務後仍然持續，直到你刪除內容為止。條款也明文允許自動化系統分析你的內容，用途包括垃圾郵件與惡意軟體偵測和個人化搜尋。現行條款多了一句「我們不會將您的內容用於行銷或宣傳性廣告活動」，但那終究是條款層級的承諾；技術上，Google 的伺服器仍然看得到全部明文。

那麼真正的差異在哪？我看到三層。第一是信任面：雲端硬碟、Email 和 AI 服務都是把明文交給一個集中式供應商，差別只在供應商拿資料做什麼，以及這件事寫在哪一份文件裡。第二是資料保留與可撤回性：硬碟裡的檔案刪掉，等備份週期過了就真的消失；對話一旦進了訓練管線，可能沉進模型權重裡，事後撤回在技術上近乎不可能，模型還可能在特定提示下把訓練資料吐回來。這一點 AI 服務確實比傳統雲端服務難善後——把個人品味、工作機密一口氣倒給雲端模型的行為（我自己的[偏好蒸餾實驗](/blog/gemini-preference-distillation/)就是典型），也正因為這樣才值得想清楚。第三是端對端加密：Proton Mail 這類服務存在，就是因為有人認定連供應商都必須看不到內容；如果你的威脅模型要求這個等級，AI 服務固然不合格，Gmail 和 Google Drive 也同樣不合格。

順帶一提，外洩事故從來沒有繞過 Email 和雲端硬碟。Yahoo 在 2013 年被偷走的資料，最初宣布影響約十億個帳號，2017 年 10 月收購方 Verizon 證實三十億個帳號全數中鏢——那可是當時最大的 Email 服務之一。信件、電話、生日就這樣流出去，而大家照樣用 Email。

所以我認為判準應該換掉。零外洩在任何雲端服務上都不存在，值得問的問題是：這個供應商的資料使用方式，要不要納進我的威脅模型。拒用 frontier AI 可以是理性決定——訓練不可撤回、條款可以單方面改、消費者版的預設明顯偏向收集——但把理由講成「資料會以任何方式外洩」，同時繼續把履歷放 Google Drive、把私密信件留在 Gmail，這在邏輯上站不住。威脅模型是拿來排序風險的工具，一致性比潔癖重要。

## 參考資料

- OpenAI, [How your data is used to improve model performance](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance)（個人版預設可訓練、可退出；Business/Enterprise/API 預設不訓練）
- OpenAI, [Enterprise privacy at OpenAI](https://openai.com/enterprise-privacy/)（授權員工與承包商的內部存取範圍）
- Google, [Google 雲端硬碟服務條款](https://www.google.com/intl/zh-TW/drive/terms-of-service/)（限定用途授權、不用於行銷廣告）與 [封存版條款（2019 年生效）](https://www.google.com/intl/zh-TW/drive/terms-of-service/archived/)（全球授權、停止使用後仍持續、自動化系統分析內容）
- Ars Technica, [Gmail will no longer scan e-mails for ad personalization](https://arstechnica.com/gadgets/2017/06/gmail-will-no-longer-scan-e-mails-for-ad-personalization/)（2017 年 6 月宣布停止；紐約時報同日 [報導](https://www.nytimes.com/2017/06/23/technology/gmail-ads.html) curl 抽查回 403，付費牆）
- CNBC, [Yahoo: every single account, 3 billion people, affected in 2013 attack](https://www.cnbc.com/2017/10/03/yahoo-every-single-account-3-billion-people-affected-in-2013-attack.html)（2017-10-03 Verizon 證實 30 億帳號全受影響；Yahoo/Oath 官方公告原文 SEC 抽查回 403）
