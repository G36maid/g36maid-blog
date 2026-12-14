---
title: "兩條指令開好一個測試 VM：Quickemu 與 quickget"
description: "開測試 VM 不想被安裝精靈和冗長參數折磨，Quickemu 把流程壓到兩行：抓官方映像檔與產生設定檔一行、開機一行。整理安裝、資源調校、連線埠轉發、巢狀環境退路與清理。"
pubDate: 2026-04-30T03:54:55+08:00
category: linux
tags: ["qemu", "virtualization", "freebsd"]
draft: false
source: "facebook"
sourceType: "貼文"
sourceTimestamp: 1777492495
---

> 本文擴寫自 2026-04-30 的 Facebook 貼文（原稿只有「推薦 Quickemu，兩條指令就結束」的短文）。擴寫於 2026-12-14，Quickemu 的版本號與安裝方式以當下查證的 repo/wiki 為準。

想開一個一次性測試 VM 的時候，最磨人的往往是前置作業：VirtualBox 開精靈、配記憶體、掛 ISO、裝完還要處理額外套件；改下 `qemu-system-x86_64` 也行，但那串 `-drive`、`-netdev`、`-device` 參數長到每次都得翻筆記。後來改用 Quickemu 之後，整件事壓縮成兩條指令：

```shell
quickget freebsd 15.0 disc1
quickemu --vm freebsd-15.0-disc1.conf
```

第一條把 ISO 抓下來並產生設定檔，第二條把 VM 開起來。舉例來說我想在 Linux 上測 FreeBSD，從零到看到 FreeBSD 安裝選單，就是這兩行結束，中間沒有任何精靈介面要點。

Quickemu 是 QEMU 的 wrapper，MIT 授權，由 Martin Wimpress 主導的 [quickemu-project](https://github.com/quickemu-project/quickemu) 維護，目前最新版是 4.9.10（2026 年 11 月釋出）。README 開頭就講明設計目標：讓快速測試發行版這件事不需要繁瑣設定，VM 與設定檔可以整包放家目錄或外接硬碟，而且不需要 root 權限。除了 Linux，它也支援 macOS、Windows（含 TPM 2.0）、大部分 BSD、FreeDOS、Haiku 這些冷門系統，支援的 OS edition 將近一千種。

## 1. 安裝

發行版套件已經相當齊全：Fedora 41 之後、Debian 13（trixie）之後、Ubuntu 25.04（plucky）之後官方 repo 都直接有；Arch 走 AUR。macOS 主機也能用，透過 Homebrew 安裝。

```shell
sudo dnf install quickemu   # Fedora 41+
sudo apt install quickemu   # Debian 13 / Ubuntu 25.04+
yay -Sy quickemu            # Arch（AUR）
```

版本更新的話，官方在 [apt.wimpys.world](https://apt.wimpys.world/#quickemu)、[rpm.wimpys.world](https://rpm.wimpys.world/#quickemu) 等地提供簽章套件庫，[安裝文件](https://github.com/quickemu-project/quickemu/wiki/01-Installation)有各發行版的完整步驟。Ubuntu 24.04 額外要裝 `qemu-system-modules-spice`，這是唯一的小陷阱。

## 2. quickget：抓 ISO 並產生設定檔

`quickget` 的價值在於它直接對接各 OS 的官方下載來源。以 FreeBSD 來說，就是 [download.freebsd.org](https://download.freebsd.org/ftp/releases/amd64/amd64/ISO-IMAGES/15.0/) 的官方 mirror，抓完比對 checksum，不用自己去網頁翻下載連結。FreeBSD 15.0-RELEASE 在 2025 年 12 月發布，所以這條指令在 2026 年抓到的是當前支援中的版本。

```shell
quickget freebsd 15.0 disc1
# 產生 freebsd-15.0-disc1.conf 和 freebsd-15.0-disc1/ 目錄
```

FreeBSD 有 disc1 和 dvd1 兩種 edition 可選。我一律拿 disc1（約 1.4 GB）：它內含 base system，離線就能裝完；dvd1 有 4.4 GB，多出來的是現成套件集，對 VM 測試沒什麼用。FreeBSD mirror 上另有 boot-only ISO（約 550 MB），開機後全部靠網路安裝，quickget 沒把它列進選項——順帶一提，`quickget` 不帶參數執行會列出所有支援的系統，也可以用 `--url`、`--check` 先看下載網址和檔案可用性，這些進階用法都記在 [quickget 文件](https://github.com/quickemu-project/quickemu/wiki/06-Advanced-quickget-features)。

## 3. quickemu：開機

```shell
quickemu --vm freebsd-15.0-disc1.conf
```

quickemu 會偵測硬體，自動決定 CPU 核心數和記憶體配置，並自動做好 SSH port forwarding；實際 port 號寫在 VM 目錄的 `.ports` 檔裡，`cat` 一下就知道怎麼連。FreeBSD 裝完之後在 guest 開好 sshd，host 端就能 `ssh -p <port> user@localhost` 直接進去，連視窗都可以省了。想加剪貼簿共享可以改用 `--display spice`，不過 BSD guest 沒有 SPICE guest tools，剪貼簿共享和 VirGL 3D 加速在 BSD 上都沒有——[相容表](https://github.com/quickemu-project/quickemu/wiki/05-Advanced-quickemu-configuration)明寫 BSD guest 一律是 VGA。顯示後端預設是 sdl，headless 跑法用 `--display none`。

## 4. conf 調校

quickget 產生的 `.conf` 是純文字變數，想要固定資源配置就直接改：

```bash
guest_os="bsd"
iso="freebsd-15.0-disc1/freebsd-15.0-disc1.iso"
disk_img="freebsd-15.0-disc1/disk.qcow2"
ram="4G"
cpu_cores="4"
disk_size="20G"
port_forwards=("2222:22" "8080:80")
```

幾個實測上要注意的地方：`.conf` 可以複製成多份，指向同一個 ISO 但各自不同 `disk_img`，開多台同版本 VM 做對照很方便；qcow2 磁碟只增不減，砍掉 guest 裡的檔案不會自動縮小，測完就整台刪掉比較實在。另外在巢狀環境——像 VM 裡面再開 VM、host 沒暴露 KVM——quickemu 會偵測到並退回 TCG 軟體模擬，也可以自己在 conf 加 `cpu_model="qemu64"` 強制，能用但慢很多。我之前在巢狀 bhyve 上踩過更硬的牆（[另文](/blog/bsd-nas-opnsense-nested-virt/)），相較之下 TCG 至少還跑得動。

## 5. 清除

測完直接：

```shell
quickemu --vm freebsd-15.0-disc1.conf --delete-vm
```

連 disk image、EFI 變數、設定檔一起清掉，ISO 留著可以給下一台同版本 VM 用。quickemu 也支援 `--snapshot create/apply` 做快照，不過走拋棄式路線的測試環境，我通常懶得經營到需要快照。這種「開→用→扔」的循環正是 Quickemu 最舒服的使用場景。

## 什麼時候不該用它

如果 VM 是要長期經營的——需要快照管理、橋接網路、和其他 VM 組虛擬網路拓撲、隨時遷移——就用 libvirt/virt-manager，那些 Quickemu 都不管。Quickemu 賭的是另一種需求：拋棄式測試環境，開了就丟。我的 Arch 主力機上大部分測試屬於後者，所以這兩條指令寫進了肌肉記憶；真要搭長期實驗環境時，再回去開 virt-manager 就好。
