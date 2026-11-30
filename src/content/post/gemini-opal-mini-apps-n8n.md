---
title: "Gemini 推出 opai (歐派)了——正名 Opal，順便跟 n8n 比一比"
description: "2025-12 Opal 進駐 Gemini 網頁版時的一則短文擴寫：Opal 是什麼、跟 self-host 的 n8n 在部署模型、資料掌握度、AI-native 程度上的定位差異，以及 2026-11 的後續跟蹤。"
pubDate: 2025-12-17T20:21:20+08:00
category: ai
tags: ["gemini", "google-labs", "no-code", "n8n", "automation"]
draft: false
source: facebook
sourceType: "相片"
sourceTimestamp: 1765974080
media:
  - /media/2025-12/122138174036958395.jpg
---

> 本文原為 2025-12-17 的一則 Facebook 短文（當時還把工具名打成「opai (歐派)」），2026-11 擴寫成完整心得；2025-12 當時的脈絡照原樣保留，文末補一段事後跟蹤。

![2025-12-17 Google Labs 在 X 的公告截圖：宣布 Opal 進駐 Gemini 網頁版，成為實驗性 Gem，附圖寫著 Build a new kind of Gem with Opal](/media/2025-12/122138174036958395.jpg)

期末考前幾天晚上刷到 Google Labs 的貼文：Opal 進駐 Gemini 網頁版了。當時眼殘把它念成「opai (歐派)」，順手發了則短文說看起來能拿來做 POC 或個人工作流的小 app，考完試再來跟 n8n 比一比。先正名：這工具叫 Opal，Google Labs 出的 no-code 迷你 app 建置器，網址在 opal.google，跟歐派沒有關係。

其實 Opal 不是 12 月才出現的東西。2025 年 7 月 24 日 Google 就發表了它，當時是美國限定的 public beta：用一句自然語言描述想要的小 app，它會自動生成一條視覺化的工作流，每個步驟可以是 prompt、模型呼叫或外部工具的組合，之後可以在視覺編輯器裡直接改，或者繼續用講的叫它改。做完用連結分享出去，拿到連結的人用 Google 帳號就能直接跑，Google 負責 hosting。10 月初先擴到 15 個國家，11 月 6 日直接跳到 160 多國，官方 FAQ 的國家名單裡台灣有列在內，所以 12 月這波整合上線時，在台灣本來就進得去。12 月 17 日的更新是把 Opal 塞進 Gemini 網頁版的 Gems manager，取名「Gems from Google Labs」：在 Gemini 裡描述想要的小 app，它會列出一串步驟和預覽，複雜的編輯再跳回 opal.google 的 Advanced Editor。當時的支援頁把限制寫得很明白：僅限英文介面、只能在電腦上建置、必須用個人 Google 帳號（工作與學校帳號不行）。

會想拿 n8n 來比，是因為兩者表面上解決同一個問題：把一串步驟接起來自動跑。但真的擺在一起，定位差得很遠。

部署模型上，Opal 全託管在 Google 雲端，開瀏覽器就能用，連「部署」這個詞都用不上；n8n 是 fair-code 的 Node.js 專案，用 Sustainable Use License 發布，自己內部用、自架 server 都免費，但拿它包成商業服務轉售就得談企業授權。我本來就想在家裡的 server 上跑一套 n8n，程式跟執行環境都在自己手上。資料掌握度也跟著拉開：Opal 的每一步都發生在 Google 的伺服器上，prompt 跟輸出都過 Google 的手（FAQ 說不拿這些內容訓練模型，但這句話本身就得信他們）；n8n self-host 的話，credentials 跟每次執行的資料都留在自己的資料庫裡，要串公司內部系統或家裡 NAS 上敏感的東西，這條線很關鍵。

反過來說，AI-native 的程度是 Opal 贏：它從第一天就把 LLM 當主角，工作流的每一步幾乎都是 prompt，Gemini 的文字、圖像、影片模型是現成積木，改流程靠講話就行；n8n 是經典的工作流自動化工具，AI 只是其中一類節點，模型、API key、參數都得自己接。所以適用場景也分得開：想幾分鐘做出一個丟連結給別人就能用的小工具，Opal 那種全託管加分享確實方便；要的是「每週一固定抓資料、整理、寄報告」這種會跑好幾年的排程自動化，n8n 的穩定性跟幾百種現成整合節點實在得多。

當時我對 Opal 的疑慮其實只有一個：它是 Labs 實驗品。Google 砍實驗產品的前科太多了，全託管加閉源，代表它收掉的那天你什麼都帶不走——這正好是 self-host 陣營最愛講的論點。我當下的結論是：POC 跟小玩具交給 Opal，要長期跑的東西給 n8n，兩者不衝突。

**2026-11 update**：結果一語成讖。2026 年 2 月 Opal 加了 agent step，由 Gemini 3 Flash 驅動，會自己挑工具跟模型，還加了跨 session 記憶、動態路由和互動提問，看起來正要起飛。然後 11 月 17 日，opal.google 跟 Gemini 裡的「Gems made by Labs」同一天關閉，官方說法是「畢業」成 Gemini 的 skills 功能：工作流檔案還留在個人 Google Drive 的 Opal 資料夾裡不會被刪，但不再能執行，也不會自動遷移，得自己把 prompt 抄去別處。如果那半年我真拿它建了什麼長期工作流，現在就是一片空白。n8n 呢，repo 還在動，我家的 server 不受任何公告影響。半年前那句「跟 n8n 的差異有多大」，答案現在很清楚：差異就是現在誰還活著。
