---
title: "超好笑，AI 影片生成進入「生成比你看得還快」的時代：從被 ban 的無限直播到 Infinite Slop"
description: "fal 把 MiniMax H3 後訓練成 H3 Max，5 秒 768p 影片 3 秒內生成完；rehan_shei 拿它做「infinite interdimensional cable」直播 Rick and Morty，一小時內被 Twitch 和 Kick 連環封禁，levelsio 接著做出聊天室點菜的 Infinite Slop——生成速度超過播放速度之後，永不結束的直播、版權治理與 AI slop 一次攤在桌上。"
pubDate: 2026-08-30T05:50:16+08:00
category: ai
tags: ["ai", "video", "livestream", "fal", "minimax", "levelsio"]
draft: false
source: "facebook"
sourceType: "連結分享"
sourceTimestamp: 1788040216
---
> 本文擴寫自 2026-08-30 的隨筆。

超好笑，AI 影片生成正式進入「生成比你看得還快」的時代 🚀 fal 把 MiniMax 開源權重的 H3 影片模型拿來後訓練，做出 H3 Max：5 秒 768p 影片（含同步音訊）3 秒內生成完，吞吐量約為 MiniMax 官方 H3 endpoint 的 35 倍，平均比同品質等級的模型快 15 倍。這代表什麼？可以做永不結束的直播了。

先修正我自己原稿裡的數字。我當時寫「15 秒影片 9 秒生成、快 50 倍」，那是 levelsio 的說法：他實測 15 秒影片 9 秒生成完，並稱比原版快 50 倍。對照 fal 官方基準表，15 秒 480p 只要 3.14 秒、768p 要 15.17 秒，9 秒落在中間，可信；而「50 倍」恰好跟獨立評測 Design Arena 量到的「超過 50 倍速度」對得上，所以這兩個數字其實都站得住，fal 自己講得比較保守。品質部分官方是用 head-to-head 人類偏好評測（Bayesian Elo）驗證的，H3 Max 在整體品質、prompt 理解、美學三個維度都排第一——這套評測方法跟我之前玩的偏好蒸餾實驗有點親戚關係（參考：[自我提純](/blog/gemini-preference-distillation/)）。

最先玩出花樣的是 fal 工程師 Rehan Sheikh。8 月 29 日凌晨他把 H3 Max 接上 Twitch 直播，取名「infinite interdimensional cable」——無限跨維度有線電視，致敬 Rick and Morty 的經典橋段：兩人坐沙發轉台，看無限平行世界的電視。畫面裡 Rick and Morty 真的坐在沙發上，螢幕下方還有一塊 DIRECTOR MAX 面板顯示當前 prompt，觀眾在聊天室下 `!prompt` 就能改變下一幕。這則貼文衝到六百多萬次觀看，然後好戲開場：一小時內 Twitch 封了他，轉戰 Kick，又封；再躲到 Rumble。兩個平台都沒給正式理由，X 上的影片還被版權方檢舉停用，媒體普遍猜測是 DMCA——聊天室亂打提示，模型就一直長出 Rick and Morty。fal 團隊的反應也很乾脆：乾脆週末自己刻了一個 AI 串流服務 fal.live，不再看人臉色。

接著 levelsio 做了更瘋狂的版本 Infinite Slop（原網址 https://skunkworks.levels.io/infinite-slop/ ，現在會轉址到 infiniteslop.ai）。規則超簡單：你在聊天室打什麼，AI 就接著生成下一段，還會盡量跟前一段劇情接起來，於是直播變成貓偵探、鴨子內戰、機器人唱聖歌、外星人偷看觀眾的超混亂頻道。他公開了一些實作細節：瓶頸是每分鐘只能生成四支 15 秒影片，人多的時候不是每個人的提示都排得到；有人建議拿上一支的最後一格畫面當條件去生成、做到無縫接軌，但他說這要求生成速度永遠不掉鏈子，最後選了「稍微不完美的接法」。整個專案他說是在 Hetzner 伺服器上用 Claude Code 寫的，fal 贊助所有生成費用，第一天就湧進三萬七千人。

技術上這是「生成速度 > 播放速度」的首次實用落地。原理不複雜：播放 A 段的同時生成 B 段，B 在 A 播完前進 buffer，迴圈轉下去直播就永遠不缺料——影片從「做完才能看的檔案」變成「邊看邊長的內容系統」。連貫性有個硬上限：單次生成就是 15 秒，更長的內容得把前一段的 video/audio latent 塞回去當條件續接。至於 fal 到底用了哪些加速手段（蒸餾、減採樣步數、KV cache 或 latent cache 之類的研究技巧），官方部落格只說是後訓練跟推論引擎「共同設計」、跑在 GB200 NVL72 上，具體細節沒公開，這點查不到就明講。

順便算一下帳：H3 Max 定價 768p 每秒 0.08 美元，24 小時不間斷推理一天就是四千多美元起跳（480p 費率估算），這種直播燒錢跟開水龍頭一樣。而治理面才是真正的地雷：DMCA 那套制度是為「有人上傳了什麼」設計的，遇到「系統即時合成、觀眾點菜」的直播完全沒有處理路徑——頻道主得為觀眾輸入的提示負全責，Twitch 和 Kick 兩小時內連環封禁就是預告。往前追，2023 年 Twitch 上的 Nothing, Forever（AI 生成 Seinfeld 脫口秀）早就預演過一輪，只是當時生成慢到能被人工盯梢；現在生成比觀看快，slop 從偶發事件變成常態流水線。娛樂上，這是數位垃圾美學巔峰；治理上，還是一團亂。

## 2026-12 update

- Infinite Slop 那波熱潮過後已收播：infiniteslop.ai 現在只掛著「Infinite Slop has ended」的公告與 8,500 美元獎金領取說明，重播可看；levelsio 也在 X 發了「RIP 🫟 Infinite Slop TV」。
- fal.live 目前以 307 轉址回 fal.ai（2026-12-10 curl 驗證），那個週末刻出來的實驗串流平台看起來也退場了。
- Rehan 的 Twitch/Kick 帳號是否解封，查不到公開資訊；有報導指出 fal 並未提出申訴，直接另起爐灶。
- 平台政策沒有大幅轉向：Twitch 執行長 Dan Clancy 9 月受訪時說暫時不需要 AI 披露規則；Kick 反而在 2026 年 3 月就更新社群準則、要求揭露 AI 生成內容；Twitch 8 月把「內容用於訓練 Amazon 生成式 AI」設為預設開啟（opt-out），惹來一陣罵。
- H3 Max 於 9 月 1 日以新聞稿正式發布，768p 每秒 0.08 美元、工具頁提供每日免費額度；需要 2K、reference-to-video 或編輯功能仍要回官方 H3 endpoint，而 H3 Max 權重本身未公開釋出。
