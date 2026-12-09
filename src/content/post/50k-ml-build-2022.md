---
title: "2022 年五萬元機器學習主機選配筆記"
description: "2022 年 9 月課程作業的 50K 配置單：i7-12700 搭 B660、RTX 3080 10G/12G 糾結、DDR4/DDR5 過渡期的取捨。還原原稿 <== 記號背後的決策過程，附 2026-12 後記對照 AI 硬體生態的變化。"
pubDate: 2022-09-22 08:42:10 +0800
tags: ["硬體", "機器學習", "RTX3080", "AlderLake", "組機"]
draft: false
source: "hackmd"
sourceType: "note"
sourceTimestamp: 1663807330
category: hardware
---

2022 年 9 月，課程要交一張機器學習主機的配置單，預算五萬。這份作業實用得很：那年確實該組電腦了。顯卡在 2021 年被礦工掃到一卡難求，2022 下半年總算回到能正常買的價位。我把規格攤在 HackMD 上逐項比價，配置單上的每一個 <== 記號，都是當下猶豫的痕跡。

CPU 先在 i5-12400 和 i7-12700 之間擺盪。12700 是 Alder Lake，8 個 P-core 加 4 個 E-core、20 條執行緒，睿頻 4.9 GHz（[Intel ARK](https://www.intel.com/content/www/us/en/products/sku/134591/intel-core-i712700-processor-25m-cache-up-to-4-90-ghz/specifications.html)）。跑機器學習的資料前處理和編譯，多核有用，所以最後停在 12700，順手在 12700 和 12700KF 之間也畫了箭頭——KF 沒內顯，萬一顯卡送修還能亮機，幾百塊的差價值得想一下。

不挑 K 版就沒有超頻需求，主機板直接落在 B660。當時在華碩 B660M K D4（+12700 共 13,150）、B660M A D4（13,690）、技嘉 B660M GAMING DDR4（13,150）、微星 B660M BAZOOKA DDR4（14,190）四張之間比價，筆記最後補了一句「板子改好一點拿 TUF」，供電和 M.2 槽位多一點，加的錢換耐用。

記憶體卡在 DDR4 與 DDR5 的過渡期。Alder Lake 兩邊都支援，但 DDR5 當時溢價高，B660 的 D4 版本便宜一截，於是選美光 16G×2 DDR4 3200，兩條 2,799。事後看這個決定很省事：DDR5 那兩年的性價比確實不上不下。

顯卡是整張單子最糾結的地方，3070 Ti、3080 10G、3080 12G 三行都畫了 <==。3070 Ti 先比過一輪：華碩 ROG 19,990、微星 18,990、INNO3D 17,888，可是和最便宜的 3080 10G 只差兩千，一比就出局。3080 12G 是 NVIDIA 在 2022 年 1 月默默端出的版本：GA102-220、8,960 個 CUDA core、384-bit 位寬、912 GB/s、TDP 350W；10G 版是 GA102-200、8,704 core、320-bit、760 GB/s、320W（[NVIDIA 官方規格](https://www.nvidia.com/en-us/geforce/graphics-cards/30-series/rtx-3080/)、[Digital Trends 對測](https://www.digitaltrends.com/computing/nvidia-rtx-3080-10gb-vs-rtx-3080-12gb/)、[TechPowerUp GPU DB](https://www.techpowerup.com/gpu-specs/geforce-rtx-3080.c3621)）。打遊戲兩者差距幾個百分點，但對機器學習來說多 2GB VRAM 是實惠——模型和 batch size 能不能塞進顯卡，差 2GB 就差一個檔位。比價記到 INNO3D 3080 10G 19,888、微星 19,990，ZOTAC 12G 雖然同樣 19,990，旁邊還是注了「別買」。礦潮尾聲買卡，品牌和保固比帳面規格重要。

儲存走省錢路線，挑法照 PTT [選購指南](http://tinyurl.com/h2otspw)的慣例：筆電裡那顆美光 CT1000P2SSD8（P2，PCIe 3）拆過來當系統碟，再補一條 PCIe 4 的 M.2。候選是 P5+ 1TB 3,199 和 WD SN850X 1TB 4,500，筆記先寫「P5+ 就夠用了」，箭頭卻又指到 SN850X——最後大概還是想省那一千三。HDD 那格直接寫「不打算拆」，筆電的 HGST 1TB 留在原處。

散熱在一體水和塔扇之間，考量機殼裡 GPU 的風道，傾向一體水把 CPU 的熱直接排出去，比較不會全悶在機殼裡。電源選 850W：3080 整卡 320–350W，12700 最大睿頻功耗 180W，加上其他零組件還有餘裕，之後換卡也不用重買。螢幕照 2K 144Hz 的選購清單挑了華碩 XG27AQ；鼠鍵已有；OS 用學校的[師大授權](https://www.itc.ntnu.edu.tw/sw/)下載，這格是最省的一項（那個連結現在已經 404，路徑遷移過）。

回頭看這張單子，「機器學習主機」其實是一台遊戲規格的機器。PTT PC_Shopping 版的開菜單文化教人怎麼把每一塊錢花在刀口上，但消費級卡跑訓練，VRAM 上限 10–12GB，Tensor core 的吞吐也遠不及資料中心的卡，能做的多半是課堂規模的 vision 模型和小型 NLP。五萬元在 2022 年能買到的，就是這種折衷。

2026-12 update（後記）：四年後硬體風景完全不同。2025 年我組了 7800X3D 的遊戲兼開發機，跑 Arch、btrfs，過程記在[Arch 安裝筆記](/blog/arch-install-notes-2025/)。2026 年入手兩台 DGX Spark，靠統一記憶體和量化模型在桌面上跑本地 LLM 分散式推論（[DGX Spark 上的 agent 實驗](/blog/dgx-spark-deepseek-pi-agent-aoc/)、[GLM 本地部署](/blog/exl3-glm-local-deploy/)）。當年五萬元換來的 10GB VRAM 天花板，如今被記憶體統一定址和模型量化繞開了——2022 年那張配置單想要的東西，換了一種方式實現。
