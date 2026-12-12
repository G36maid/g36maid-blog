---
title: "FreeBSD 15.0 終於 RELEASE 了：pkgbase、後量子加密與兩年的整隊"
description: "站在 Arch/Linux 陣營視角看 FreeBSD 15.0-RELEASE（2025-12-02）：pkgbase 十年一步、OpenSSL/OpenSSH 後量子換血、native inotify、32-bit 退役，附 2026-12 update（15.1 已出、15.2 在 RC）。"
pubDate: 2025-12-04T11:13:01+08:00
category: linux
tags: ["freebsd", "release-notes", "pkgbase", "openzfs", "post-quantum"]
draft: false
source: "facebook"
sourceType: "分享的貼文"
sourceTimestamp: 1764817981
---

# 註記

本文擴寫於 2026-12，原稿只有一句話——「FreeBSD 15.0 終於 RELEASE 了！」——是 2025-12-04 分享到 Facebook 的貼文，當時的興奮全部濃縮在「終於」兩個字裡。以下補上脈絡與一年的後續發展，寫成完整的發布評論。

# FreeBSD 15.0 終於 RELEASE 了：pkgbase、後量子加密與兩年的整隊

FreeBSD 15.0-RELEASE 在 2025-12-02 正式發布，距離 14.0（2023 年 11 月）整整兩年。我平常的主力是 Arch，FreeBSD 對我來說是 NAS、jail、以及偶爾想驗證「同一件事 BSD 會怎麼做」的第二系統，所以我看這個 release 的重點跟 BSD 老手不太一樣：pkg 化的 base system、安全棧整批換新，還有 kernel 端那些對 porting 有直接幫助的東西。

## pkgbase：等了十年的那一步

15.0 最大的變化是 base system 可以直接用 pkg(8) 安裝與管理。bsdinstall 現在會問你要「Distribution Sets」（傳統 tarball 加 freebsd-update）還是「Packages/pkgbase」，選後者的話整個 base 拆成一組 FreeBSD-base 套件，升級就是 `pkg upgrade`。官方定位是 technology preview，但 VM 與雲端映像已經預設走 pkgbase，而且計畫中的 FreeBSD 16 要移除 distribution sets，方向非常清楚。

以 Arch 的標準看這件事有點微妙。我已經習慣 pacman 管整台機器，而 FreeBSD 過去「base 一體、ports 各自為政」的切分其實是我欣賞的特質之一；用 pkg 統一之後它更像一般 Linux distro，少了點老派味道。但換到的是細粒度安裝（不要 toolchain、不要 debug symbols）、更乾淨的設定檔合併，還有能直接把 base 打包發出去測試。整體我認為是淨賺，而且這條路走了十年才走到這裡，來得不容易。

## 安全棧整批換新

OpenSSL 升到 3.5.4 LTS，帶 QUIC 支援與標準化的 ML-KEM、ML-DSA、SLH-DSA 後量子演算法；OpenSSH 升到 10.0p2，量子抵抗金鑰交換預設開啟。滾動更新的 Arch 上這些版本我早就用上了，但 FreeBSD 把它們整進 base 是另一回事——不管裝在多舊的機器或最小化的 VPS 上，官方 base 就有後量子準備，不需要任何人額外動手。

另外這次的 release artifacts 全部在不需要 root 權限的環境下產生，而且通過 reproducible builds 檢查。對一個以「base 由專案自己建、自己發」自豪的系統來說，這是實打實的工程進步。

## Kernel 與硬體支援

Kernel 端我最在意的是 native inotify。這是 Klara 贊助的實作，syscall 層跟 Linux 不完全相同，但 libc 提供相容介面，依賴 inotify 的軟體不必改就能跑。這對 porting 的影響非常直接——我之前把 [Zed port 到 FreeBSD](/blog/zed-freebsd-port/) 的時候，檔案監看只能靠 kevent 的 `EVFILT_VNODE` 繞，那種缺口現在補上了。

桌面與筆電面也補了不少：新的 `iwx(4)` 覆蓋較新的 Intel Wi-Fi 晶片、`rtwn(4)` 補上 802.11ac（VHT）、amdgpu 從 v5.15 起那批漸進拖慢與凍結的問題修掉了（Green Sardine、Polaris、Vega 受影響），安裝 media 直接內建 Wi-Fi 韌體套件，開箱就能無線安裝。其他值得記的：amd64 搭 LA57 可以吃超過 4TB RAM；NVMe-oF 的 TCP transport 併進 ctld(8)；Samsung 貢獻了 UFS 驅動；OpenZFS 升到 2.4.0-rc4；bhyve 把 arm64 與 RISC-V 補齊，還加了 slirp 使用者態網路後端，不用設 tap 就能起 VM；jail 加了 `zfs.dataset` 參數與 kevent 事件追蹤。AWS 的 pkgbase 映像開機比 14.0 快最多 76%。

## 退役與清理

清理也不手軟：i386、armv6、32-bit powerpc 的 native build 退役，armv7 是最後的 32-bit 平台，32-bit 應用靠 64-bit 平台的 compat mode 延續。base 裡的 ftpd 直接移除；Kerberos 後端從 Heimdal 換成 MIT KRB5 1.22.1（Heimdal 計畫在 16 整個拔掉）；AGP bus driver 標記 deprecated。看著 Debian 13 也剛丟掉 i386，這一波 32-bit 退場是整個 Unix 世界一起做的。

## 我的評價

我沒有把主力搬過去——Arch 加我熟的工具鏈仍是日常——但 FreeBSD 15.0 是這兩年來我最想認真重裝一次的 BSD release。理由很單純：OpenZFS 2.4 內建、jail 的事件介面補齊、pkgbase 讓升級路徑變得可預測，對 [NAS 或 self-hosting 這種裝好就放著的場景](/blog/bsd-nas-opnsense-nested-virt/)（跑 OPNsense 與 nested virt 的那台機器就是典型），這版比 14.x 有感得多。要挑毛病也有：pkgbase 還是 preview，desktop 體驗仍在追趕，LinuxKPI 底下的 kernel API 也還不算穩定。但 2025 年 12 月那個早上打的「終於」，是成立的。

## 2026-12 update

一年過後回看：15.1 在 2026-06-16 發布，原訂六月初，因 Intel microcode 相關的開機 crash 延了兩週；WiFi 驅動改以 Linux 7.0 為基礎，新增 `kern.sched.name` 可在開機時選 kernel scheduler，C23 支援大幅推進，Unicode 升到 17.0；原訂 15.0 就要有的 KDE 安裝器延到 15.2。15.0 已於 2026-09-30 屆齡 EOL，15.1 支援到 2027-03-31；15.2 目前在 RC2（12 月初又塞了九個 security fix），發布公告排在 2026-12-15，stable/15 整線支援到 2029-12-31。當初那句話的分享，一年之後看仍是對的判斷——15 這條線，現在就值得跳。

