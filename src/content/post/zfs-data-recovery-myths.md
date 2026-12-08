---
title: "「ZFS 沒有救援公司能救？」——一句 FB 貼文背後的資料救援迷思"
description: "「玩 NAS 的基本默認 ZFS 這種 fs 沒有救援公司能救」——字面是錯的（多家救援公司公開接 ZFS pool 案），直覺是對的（RAIDZ 條帶 + CoW 讓單碟救援無意義、RAIDZ 和 snapshot 都不等於備份）。從 on-disk 格式（blkptr、vdev label、uberblock 環）解釋 ZFS 為何難救，附 scrub/raw send/加密 key 的操作建議。"
pubDate: 2026-04-08T00:07:10+08:00
category: linux
tags: ["zfs", "nas", "data-recovery", "backup"]
draft: false
source: "facebook"
sourceType: "分享的貼文"
sourceTimestamp: 1775578030
---

# 「ZFS 沒有救援公司能救？」——一句 FB 貼文背後的資料救援迷思

> 本文擴寫自 2026-04-08 分享的一則 Facebook 貼文，原稿只有一句話：「玩 NAS 的基本默認 ZFS 這種 fs 沒有救援公司能救」。擴寫時間 2026-12-08。先聲明證據等級：我沒有真的送過碟給救援公司，以下引用的是 OpenZFS 官方文件、支援廠商 Klara 的技術文、幾家救援公司自己的公開服務頁，以及 ZFS on-disk 格式的二手整理（未逐行讀源碼驗證）；寫錯請留言糾正。

一句話結論：這句話當字面命題是錯的，當警語是對的。

## 救援公司到底接不接 ZFS？

接，而且不只一家把這件事公開寫在服務頁上。英國 Data Clinic 有整頁 TrueNAS/ZFS pool 修復服務，明確列出他們收 FAULTED、UNAVAIL 的 pool，也收 resilver 做到一半死掉的案子，平台涵蓋 TrueNAS、Proxmox 等主流系統。同頁寫了他們的流程：所有碟先成像、讀 label 判斷哪些碟屬於哪個 vdev、從 uberblock 環裡挑一個一致的時間點、用 RAIDZ parity 補缺席成員、最後靠 block checksum 驗證抽出來的資料是不是正確而不只是讀得出來。另一家 MJM Data Recovery 宣稱支援 RAIDZ 全部等級，還貼了一個救回 95% 資料的案例。其他地區也有類似服務。所以「沒有救援公司能救」這半句，字面上站不住。

但同一批頁面也寫出了這句話背後的真實直覺。Data Clinic 的「請不要做的事」清單值得整段抄下來：不要跑 `zpool import -F`、不要 replace/detach/wipe/重建任何東西、不要讓別的作業系統「初始化」那些碟、pool 一出事就乾淨關機放著。另外兩個硬條件：第一，所有成員碟都要到——ZFS 已經標成 FAULTED 的碟，在實驗室設備上常常還讀得出來，RAIDZ 裡救回一顆「壞碟」可能就是全有全無的分界；第二，加密 dataset 一定要有 key 或 passphrase，沒有就是無法解，他們會在評估階段直接告訴你這是天花板。

## 為什麼 ZFS 對救援特別難？——on-disk 層的解釋

先看單一資料塊怎麼被指到。ZFS 每個塊都有一個 128-byte 的 block pointer（blkptr_t），裡面最多放 3 個 DVA（這份資料最多三份實體位置的裝置位址）、checksum 和 birth txg。整個 pool 是一棵樹：uberblock → MOS（meta object set）→ 各 dataset 的 block tree → 檔案資料塊。所有存取都從樹根走下來，沒有「檔案在碟上第幾磁柱」這種概念。

每顆成員碟頭尾各有 label，總共四份；label 裡有一個 uberblock 環，保存最近一百多個 txg 的 pool 一致狀態（實際槽位數隨 ashift 變動）。因為寫時複製，每個 txg 都寫到新位置，舊塊要等空間重用才會被蓋掉，所以「較舊的 pool 狀態」通常還完整躺在碟上。這是救援公司敢說「從 uberblock 環挑一個一致時間點」的物理依據：最新的 MOS 壞了，就退回幾個 txg 之前。CoW 在這裡呈現雙面性——它讓「刪檔救援」失效（blkptr 一釋放，傳統救援的立足點就沒了），卻讓 pool 級的回退還原變成可能。

難救的地方在條帶。mirror 之外，RAIDZ 把每個 block 切成 rows，攤在 vdev 所有成員碟上，每個 row 的寬度依 recordsize 和 parity 數計算，並不一致。要還原一個檔案，得先重建 block tree 走到它的 blkptr，把散在 N 顆碟上的 rows 按 DVA 組回去，用 checksum 確認組對了，可能還要解壓縮、反 dedup。這跟 ext4/NTFS 那個「檔案大致連續、有 inode/MFT 表可循」的世界完全不同——單獨送一顆碟去救援，對 RAIDZ pool 幾乎沒有意義。這一半，原句是對的。

## 你自己能做的事

1. 平時定期 scrub 並保留狀態輸出：

```bash
# systemd timer 或 cron，每月一次
zpool scrub tank
# 出事第一時間：
zpool status -v > /root/pool-status-$(date +%F).txt
```

`-v` 會把 permanent errors 對到具體檔案路徑，這份輸出對救援公司是關鍵線索。換新碟上場前先照 [10TB 硬碟 SMART 驗貨實錄](/blog/10tb-hdd-smart-checkup/) 跑一輪檢測，別讓救援開局就輸。

2. 出事時照救援公司的清單：乾淨關機、不要 `import -F`。RAIDZ1 的 resilver 途中再壞一顆碟，vdev 就直接死掉——8 顆大碟的 RAIDZ1 做 resilver 要把其餘 7 顆完整讀一遍，這是概率問題，不是理論嚇唬。

3. snapshot 和 RAIDZ 都不是備份。Klara 的說法很直白：RAIDZ 不是備份，mirror 不是，DRAID 也不是——火燒掉機房、admin 手滑 `zpool destroy`，redundancy 一樣幫不了你。真正的備份是把 snapshot 送出去：

```bash
zfs snapshot -r tank/data@offsite-20261208
zfs send -R -w tank/data@offsite-20261208 | ssh backup@remote zfs receive -s -u backup/tank/data
```

`-w`（raw send）讓加密 dataset 在 key 沒載入的狀態下也能備份，接收端讀不了也改不了，OpenZFS 的 `zfs-send` man page 明載這個用途。照 [在 NAS 裡虛擬化防火牆](/blog/bsd-nas-opnsense-nested-virt/) 那篇的經驗，備份目標放不同機器、不同失敗域，才叫備份。

4. 加密 dataset 的 key 本身要另外備份，而且要備份整個 encryption root：子 dataset 單獨 `zfs send` 到別台機器是解不開的（mtlynch 踩過的坑）。OpenZFS 原生加密只加密 leaf blocks，dataset 名稱、層級、檔案大小都是明文；反過來說，pool 的 scrub 和 resilver 不需要 key，這是設計上的取捨。至於 dedup，Klara 的建議是別開——省不了多少空間還拖累效能，等你真要救資料時又多一層反查。

## scrub 與 resilver 的風險

checksum 只負責偵測，修復得看 redundancy 還在不在。scrub 期間 RAIDZ1 再壞一顆碟，受影響的檔案直接變 permanent error，這個 pool 裡就是沒有這份資料了，唯一的救星是備份。另外兩個容易忽略的細節：`zpool replace -s` 的循序重建在 OpenZFS 2.3 不支援 RAID-Z；重建過程不做 checksum 驗證，要靠之後的 scrub 補驗，恢復 redundancy 和完成驗證是兩個不同的里程碑。CoW 加 parity 的坑也不是 ZFS 獨有，[Btrfs RAID5/6 的 write hole 實測](/blog/btrfs-raid5-power-cut-lab/) 和 [Btrfs RAID5/6 三缺陷](/blog/btrfs-raid56-flaws/) 是同一個家族的另一種痛法，設計取捨的比較可以看 [APFS 與 Btrfs 的設計對照](/blog/apfs-design-vs-btrfs/)。

結論：那句貼文的價值不在字面正確，而在提醒 ZFS 的安全邊際跟直覺不同。把它當一台會自我檢查的機器，而不是保險箱——機器會告訴你哪裡壞了，把資料變回來的永遠是異地備份。
