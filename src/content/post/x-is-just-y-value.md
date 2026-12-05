---
title: "「只是」是最省錢的批評：七句技術圈的 X 只是 Y 逐條查證"
description: "把「Linux 只是 Unix 複製品」「Tailscale 只是 WireGuard 的漂亮 UI」「Android 只是 Linux」「Cloudflare 只是個 CDN」「GitHub 只是 Git 的 Wrapper」「AI 只是偷來的書本」「Omarchy 只是 Arch + dotfiles」逐一拿去查證：前六句全在抹掉加值層（重寫的 kernel、coordination server、Bionic userland、edge compute、PR/CI、未定案的訴訟），唯一完全成立的是 Omarchy——而 MIT 授權、48,104 顆星的 dotfiles repo 恰好證明「只是」也能有很大的價值。"
pubDate: 2026-08-29T07:31:58+08:00
category: essay
tags: ["essay", "linux", "tailscale", "wireguard", "android", "cloudflare", "github", "ai", "omarchy", "open-source"]
draft: false
source: "facebook"
sourceType: "貼文"
sourceTimestamp: 1787959918
---

> 本文擴寫自 2026-08-29 的 FB 貼文：原稿是一串「X 只是 Y」的列舉式吐槽，2026-12-05 擴寫並逐句查證，半對半錯的照實講。

「Linux 只是個 Unix 的複製品。」「Tailscale 只是 WireGuard 的一個漂亮 UI。」「AI 只是偷來的書本。」這種句型在技術圈氾濫到沒人覺得有問題，我自己也照樣脫口而出過。它的公式很省事：挑一塊知名的地基，把整棟樓講成那塊地基，中間幾萬人年的工程就這樣被當成空氣。最近我把原稿裡那幾句逐一拿去查證，結果比預期有趣：有些錯得離譜，有些半對半錯，還有一句居然完全成立——而那句真話反而最能說明「只是」的價值。

先看最老的一句。1991 年 8 月 25 日，Linus Torvalds 在 comp.os.minix 貼出那段著名的宣告："I'm doing a (free) operating system (just a hobby, won't be big and professional like gnu)"。有意思的地方在於，原版「只是」句的作者就是 Linus 本人。而 Linux kernel 對 Unix 的關係，是照著介面從零重寫：他從給 Minix 用的終端機模擬器開始寫起，同一篇貼文的附言特別聲明 "it's free of any minix code"，9 月釋出的 0.01 版只有 10,239 行。商標上更乾脆：UNIX 這個商標 1993 年由 Novell 移轉給 X/Open（今日的 The Open Group），只有通過 Single UNIX Specification 認證的系統能用這個名字；Linux 從頭到尾不含任何 AT&T 的程式碼，只能掛 Unix-like 的牌子。所以「Linux 是 Unix 的複製品」在血統上和法律上都站不住，它複製的只有 API 的形狀——然後這個「複製品」如今跑著世界大部分的伺服器。

「Tailscale 只是 WireGuard 的漂亮 UI」這句最嗆，也最半對半錯。半對：Tailscale 的資料面確實就是 WireGuard，加密隧道沒有重新發明。半錯的部分，官方〈How Tailscale works〉寫得明白：節點之間怎麼互相交換公鑰、NAT 後面的機器怎麼打洞、打不通時怎麼走 DERP 中繼、ACL 怎麼下發、MagicDNS 怎麼自動註冊域名——這整個 control plane 才是 Tailscale 真正做的工程，官方文件把它形容成「公鑰的共享置物櫃」。我自己在家跑的是 headscale，社群重寫的 coordination server，[升級 v0.23 那次的折騰我還寫過一篇](/blog/headscale-v023-upgrade/)；正是碰過才知道，那個被講成「漂亮 UI」的東西是整套系統裡最難寫的部分。

「Android 只是 Linux」在技術上是半對。對的一半：Android 裝置跑的確實是 Linux kernel。錯的一半：kernel 之上完全沒有典型發行版的影子——沒有 glibc（Google 自製 BSD 授權的 Bionic）、沒有 GNU coreutils、沒有 bash，init 用自己的 init.rc。Google 在 AOSP 文件裡明講 userland 偏好 Apache 2.0，刻意把 GPL 擋在 user space 之外，LWN 早在 2011 年就為 Bionic 有沒有踩過 GPL 線寫過長文。拿 kernel 當整個作業系統，就像指著引擎說這輛車「只是」一顆引擎。

「Cloudflare 只是個 CDN」是被時間打臉最響的一句。CDN 是 2004 年創業時的生意，現在官網列的是 Workers、R2、D1、WAF、Zero Trust，邊緣運算早已反客為主。「GitHub 只是 Git 的 Wrapper」倒是句誠實的描述，只是罵錯方向：Git 本身連 pull request 的概念都沒有，PR、code review、issue、Actions CI 全是 Git 之上長出來的協作層，GitHub 官方文件也老實寫著 GitHub builds on Git。加值層厚到讓人以為它就是地基本身，這在罵聲裡其實是種恭維。

「AI 只是偷來的書本」得拆兩半。語料來源那半：對，大型語言模型的訓練資料大量來自未授權的書籍、新聞與網頁。「偷」那半是法律結論，而法庭到現在還沒下：紐約時報告 OpenAI 與微軟的案子（2023 年 12 月起訴），2025 年 4 月法官 Stein 先裁掉不正當競爭等主張，2026 年 8 月基於最高法院 Cox v. Sony 判例的 contributory infringement 主張被駁回且不得再提，2026 年 9 月雙方互提 summary judgment，fair use 這個核心問題至今沒有任何裁定。訓練資料該不該付錢仍是未定案的法律問題；把還沒判決的案件講成既成的犯罪，跟假定它一定無罪一樣草率。

然後是全場唯一一句我查完只能承認完全正確的：「Omarchy 只是 Arch + dotfiles。」實查 github.com/basecamp/omarchy：MIT 授權，截稿時 48,104 顆星。它就是 DHH 把 Arch Linux 加上 Hyprland 設定與一組選好的套件，綁成一鍵安裝腳本——repo 自己的描述就寫著 "Opinionated"。成立，無可辯護，然後一份 dotfiles 拿到將近五萬顆星，比絕大多數自稱原創的專案一輩子的成績都好。大家要的從來就是有人替你把輪子選好、裝好、調好。

繞一圈回來，「只是」的問題在於它假裝拆穿真相，效果卻是把地基上多蓋的樓層全部遮住。這種命名的扁平化我以前寫過另一篇：[把 GPT 當成所有語言模型的通稱](/blog/gpt-is-not-a-generic-term-for-llms/)，是同一種偷懶的另一面。認出「這是 X 加上什麼」才是有效的技術敘事——Linux 是 Unix 介面的自由重寫，Tailscale 是 WireGuard 加一個難寫的控制面，Omarchy 是 Arch 加一份替你選好的品味。也許「只是」某個東西，就有很大的價值。原稿最後這句我原封不動留著，因為查完這一圈它更成立了：每個值得做的專案開頭都是「只是」，價值是之後長出來的；而急著說別人「只是」的人，多半只是還沒自己蓋過任何東西。
