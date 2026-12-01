---
title: "N1X 跑 Linux 的聽聞查證：nv/mtk 分工屬實，contributor 各補各的 die"
description: "2026-06-02 的三句 FB 聽聞逐句查證：GB10 die 分工（MediaTek S-die 連記憶體控制器與顯示都做）、NPU 55 TOPS 但 die 歸屬查無實據、Linux 能跑先靠 DGX Spark 出貨、MT8901 主線補丁出自 @mediatek.com 工程師，外加 2026-10 出貨與社群 Linux 帶起的後續。"
pubDate: 2026-06-02 19:32:01 +0800
draft: false
category: linux
tags: ["linux", "驅動", "gpu", "nvidia", "mediatek", "arm"]
source: facebook
sourceType: "貼文"
sourceTimestamp: 1780399921
---

> 本文由 2026-12-01 擴寫，原稿為 2026-06-02 的 FB 貼文，僅三句聽聞，查證擴寫後的事實修正如下文。

作者 2026 年 6 月初聽到的消息是：N1X 應該可以直接跑 Linux，因為 NVIDIA 只負責 GPU 加 NPU，其他部分都由聯發科負責，所以 Linux 驅動開發快，而且「contributor 也都是 mtk 的人」。三句都是聽聞，而貼文寫下來的前三天（5 月 31 日），NVIDIA 才剛在 Computex 2026 把這顆晶片以 RTX Spark 之名端上檯面，機器都還沒出貨。半年後回頭逐句查，每句各對一半。

N1X 的本體是 GB10。2025 年 1 月 CES 上，NVIDIA 以 Project DIGITS 發表這顆超級晶片，並確認 20 核的 Grace CPU 是與 MediaTek 合作開發；同年 10 月搭載它的 DGX Spark 開賣。執行長黃仁勳後來也親口說過，給 PC 用的 N1 跟 GB10 是同一顆矽。所以 2026 年 6 月作者聽到「N1X 應該可以跑 Linux」時，同矽的桌機已經跑了半年多 Linux，這個直覺有依據。

分工傳聞最早的脈絡可以追到 Reuters：2023 年 10 月報導 NVIDIA 與 AMD 都在做 Arm PC 晶片，2024 年 6 月 11 日的獨家進一步寫出 NVIDIA 的 PC 晶片計畫有 MediaTek 幫忙；2024 年 8 月起中國媒體與 Wccftech 開始傳雙方合攻 AI PC。把分工真正攤在陽光下的是 2025 年 8 月的 Hot Chips：GB10 是兩顆 chiplet，MediaTek 那顆 S-die 裝了 20 核 CPU（10 個 Cortex-X925 加 10 個 A725）、256-bit LPDDR5X 記憶體控制器、安全子系統、電源管理，以及全部的通用 I/O 與顯示控制器；NVIDIA 的 G-die 則是 Blackwell GPU、視訊編解碼引擎，和兩顆 die 之間 600 GB/s 的 NVLink-C2C。照這份官方資料，「其他部分都是 mtk」屬實，甚至比傳聞更多——連記憶體控制器和顯示輸出都在 MediaTek 那顆 die 上，「nv 負責 GPU」也對。微妙的是 NPU：筆電版確實有 55 TOPS 的 NPU（拿來應付 Copilot+ 認證），但公開的 die 分工資料沒有寫清楚它擺在哪一側，原稿這半句查不到實據，只能存疑。

「Linux 驅動開發快」這句，因果要修正。發文當下 Linux 跑得起來的是 GB10 桌機，原因很直接：DGX Spark 本來就是 NVIDIA 自家出貨的 Linux 開發機（DGX OS，Ubuntu 底），開賣第一天就有 Linux 可用，這是產品定位使然，跟 MediaTek 參與設計沒有因果關係。主線 kernel 那側，在 patchwork 與 lore 的公開檢索範圍內，MT8901（N1X 平台塊的內部型號）主題的補丁集中在兩個時間點：2025 年 11 月 25 日 MediaTek 工程師 Lei Xue 的 pinctrl 驅動系列，和 2026 年 11 月 5 日起另一位 MediaTek 工程師 Shubham Paralikar 的 MT8901/MT8971 ACPI pinctrl（v3 一路送到 v5）。2026 上半年反而查不到新的 MT8901 主題系列——N1X 的平台程式碼大多以 SAUCE 補丁的形式活在 NVIDIA 自家的 NV-Kernels 與 Ubuntu-nvidia 內核樹裡，社群發行版 Omarchy 的 N1x 支援就是從那裡把補丁 rebase 出來的。

「contributor 也都是 mtk 的人」，部分屬實。主線上 GB10 的 PCIe secondary bus reset quirk（2025 年 11 月 13 日）作者 Johnny-CC Chang（張晋嘉）的信箱是 @mediatek.com；MT8901 的 pinctrl 兩個系列同樣都出自 @mediatek.com 工程師之手。不過 NVIDIA 側也有人持續進場：Sumit Gupta 2025 年 5 月替主線加上 GB10 的 soc: tegra cbb 支援，Mikko Perttunen 2026 年 10 月為 Tegra264 加入 GB10B GPU 節點，後續還有 CPPC 相關修復。實際圖像比較接近「誰的 die 誰補」：MediaTek 的人寫平台塊，NVIDIA 的人寫 GPU 與 Tegra 塊。「都是 mtk 的人」是過度概括，但方向沒有全錯。

作者的直覺——這顆晶片的 Linux 故事會比 Tegra 時代順——事後證明對了一半：同矽的桌機早就在跑 Linux，主線也真的有 MediaTek 的人在補平台驅動，同一顆 GB10 拿來跑 DeepSeek 的實測可見[作者的 DGX Spark 實錄](/blog/dgx-spark-deepseek-pi-agent-aoc/)；但筆電版到 2026 年底仍沒有官方 Linux，想在筆電上從零裝一套 Linux 依舊是[Framework 13 那種 x86 世界](/blog/framework-13-arch-linux-install/)才有的待遇。

## 2026-12 update

- RTX Spark N1X 於 10 月 7 日開放預購、10 月 16 日出貨，本體是 GB10 改封裝、拿掉 ConnectX-7，搭載機種涵蓋 Surface Laptop Ultra 與 Dell、ASUS、Lenovo、MSI 等六七款筆電。
- 原生 Linux 的官方定調仍是 deferred，NVIDIA 開發者文件給的路線是 WSL2；原生支援全靠社群，Omarchy 4.5 於 10 月起在 ASUS ProArt P14 與 Dell XPS 16 上實測帶起來。
- 11 月 4 日的開放核心模組 620.70.06 首次把 N1X 的裝置 ID（2E03、2E13、2E06）寫進支援清單，是 NVIDIA 把 N1X 當 Linux 目標的第一個訊號。
- 插電時 GPU 時脈被壓在 780 MHz 附近的電源管理問題在多款機器上回報（open-gpu-kernel-modules issue #1521），11 月中仍未解，原生 Linux 的 LLM 吞吐一度只有 Windows 的幾分之一。
- MediaTek 這邊持續送主線補丁（pinctrl ACPI 驅動 v3 到 v5），但 EC、USB4、音效等平台程式碼到 11 月底仍多數不在主線。

## References

- [Reuters 獨家：MediaTek designs Arm-based chip for Microsoft's AI laptops（2024-06-11）](https://www.reuters.com/technology/mediatek-designs-arm-based-chip-microsofts-ai-laptops-say-sources-2024-06-11/)
- [Reuters：Nvidia CEO says MediaTek will be able to sell Nvidia's desktop CPUs（2025-01-07）](https://www.reuters.com/technology/nvidia-ceo-says-mediatek-will-be-able-sell-nvidias-desktop-cpus-2025-01-07/)
- [TrendForce：MediaTek Reportedly Teams up with NVIDIA（2024-08-13）](https://www.trendforce.com/news/2024/08/13/news-mediatek-reportedly-teams-up-with-nvidia-aiming-ai-pc-chip-launch-in-1h25/)
- [Tom's Hardware：Nvidia and MediaTek may unveil jointly developed N1 Arm chips at Computex（2025-05）](https://www.tomshardware.com/pc-components/cpus/nvidia-and-mediatek-may-unveil-jointly-developed-n1-arm-chips-for-windows-pcs-at-computex)
- [Tom's Hardware：Huang confirms GB10 Superchip and N1/N1X SoCs are identical](https://tomshardware.com/pc-components/cpus/nvidia-ceo-huang-says-upcoming-dgx-spark-systems-are-powered-by-n1-silicon-confirms-gb10-superchip-and-n1-n1x-socs-are-identical)
- [HWCooling：GB10 die 分工詳解（Hot Chips 2025）](https://hwcooling.net/en/gb10-or-n1x-nvidias-arm-superchip-packs-rtx-5070-class-gpu)
- [IEEE Spectrum：RTX Spark Brings Nvidia AI Muscle to Windows PCs（Computex 2026）](https://spectrum.ieee.org/nvidia-rtx-spark-windows-pc)
- [ServeTheHome：NVIDIA RTX Spark N1X Launch Overview（NPU 部分）](https://servethehome.com/nvidia-rtx-spark-n1x-launch-overview-nvidia-arms-windows/2)
- [Patchwork：Lei Xue（mediatek.com），pinctrl: mediatek: mt8901（2025-11-25）](https://patchwork.ozlabs.org/project/linux-gpio/patch/20251125023639.2416546-4-lei.xue@mediatek.com/)
- [LKML 鏡像：Johnny-CC Chang（mediatek.com），PCI: Mark Nvidia GB10 to avoid bus reset（2025-11-13）](https://lore-kernel.gnuweeb.org/linux-arm-kernel/db8fb91b-e132-4d8e-ab7a-d7954fc6629d@nvidia.com/t)
- [LKML 鏡像：Shubham Paralikar（mediatek.com），pinctrl: mediatek: Add MT8901/MT8971 ACPI driver（2026-11-05）](https://lkml.iu.edu/2611.0/13467.html)
- [awesome-rtx-spark：N1X Linux 社群現況總表](https://github.com/Th0rgal/awesome-rtx-spark)
- [omacom/omarchy PR #14820：Support the NVIDIA N1x laptops](https://github.com/omacom/omarchy/pull/14820)
- [open-gpu-kernel-modules issue #1521：N1X 插電 GPU 降頻問題](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1521)
- [ComputingForGeeks：RTX Spark Linux Support（2026-11 查核）](https://computingforgeeks.com/nvidia-rtx-spark-linux/)
