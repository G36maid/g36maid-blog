---
title: "OPNsense 防火牆規則入門：Block vs Reject、Alias 與 hping3 驗證實作"
description: "第一次碰 OPNsense 規則加一堆卻不通的心得：Block 與 Reject 的行為差異、alias 用法與限制、規則順序與 default deny 設計，最後用 hping3 打流量、以 traffic reporting 驗證。"
pubDate: 2024-06-02 23:59:56 +0800
category: self-hosting
tags: ["防火牆", "OPNsense", "網管課作業", "網路設定", "hping3"]
draft: false
source: "hackmd"
sourceType: "note"
sourceTimestamp: 1717343996
---

第一次碰 OPNsense 的時候，我在 VirtualBox 裡建了一台 FreeBSD VM 裝 OPNsense，再掛上三個 VLAN 介面當作三個內部網段。接著開始一條一條加防火牆規則，加了不通、刪了也不通，完全不知道該從哪裡 debug 起。後來把網管課作業裡踩過的雷和查到的觀念重新整理一遍，才發現問題多半不是規則寫錯，而是我根本不了解每個選項背後的行為。這篇就是那份整理，給同樣第一次碰 OPNsense 的人一個方向。後來我甚至把它整台塞進 NAS 的虛擬機裡玩，那是另一篇[嵌套虛擬化](/blog/bsd-nas-opnsense-nested-virt/)的故事了。

## Block vs Reject：丟棄不等於拒絕

OPNsense 規則的動作有 Pass、Block、Reject 三種，最容易混淆的是 Block 和 Reject。兩者都會丟掉封包，差別在 Reject 會額外回一個訊息給來源端——TCP 是送 RST，其他協定則回 ICMP unreachable，這在[官方 manual](https://docs.opnsense.org/manual/firewall.html) 裡有寫。

差異具體反應在 client 端的感受：

- Block：TCP 連線會一路等到 timeout，瀏覽器轉圈圈轉到天荒地老；nmap 掃描會把該 port 判成 `filtered`。
- Reject：TCP 立刻收到 RST 連線馬上失敗，應用程式能立刻報錯或改試備援；nmap 則會判成 `closed`。

所以對外不想曝光的服務用 Block，讓掃描器猜不出這個 IP 上到底有沒有東西；對內部網段用 Reject，讓自己人馬上知道「這是被防火牆擋的」，不用傻等 timeout。作業裡我兩種都用過，體感差非常多。順帶一提，OPNsense 是 stateful firewall，連線狀態會被記在狀態表裡，回程封包不需要另外寫規則放行，這件事後面會救我一次。

## Alias：把魔法數字收進一個名字

規則寫多了，IP 和 port 滿天飛，這時候 alias 很好用：

- **Host(s)**：把 `8.8.8.8`、`8.8.4.4` 收成一個 `GOOGLE_DNS`，DNS 放行規則的目的端直接選它。也可以填 hostname，OPNsense 會自己解析成 IP。
- **Port(s)**：把 `22, 80, 443` 收成 `ADMIN_PORTS`，之後 SSH 相關規則全部引用這個名字，要換 port 只改一處。
- **URL Table**：指到一個純文字清單的網址，OPNsense 定期抓回來當 IP 清單，適合維護在遠端、會變動的名單。

限制也要知道：alias 裡的 hostname 只在儲存和重載規則時解析，DNS 變了要手動套用才會更新；port alias 只能放進規則的 port 欄位。我自己還建了一個 `PrivateRanges` alias 把三個 VLAN 網段加 LAN 網段全部收進去，之後寫「拒絕內部互訪」這種規則時特別省事。

## 規則設計：順序、浮動規則與 default deny

OPNsense 底層是 pf，介面上的規則由上而下比對，第一條命中就生效，所以順序就是語意：放行「特定的」規則要排在擋「一般的」規則前面，寫反了後面整串都白寫。我當時最大的心得是先把 default deny 想清楚——OPNsense 各介面本來就預設擋掉所有進來的流量——然後一層層加例外，而不是反過來亂試。

舉實例：三個 VLAN 之間要「預設互擋，但 VLAN 5 可以 ping 到 VLAN 8，反向不行」。做法是在 VLAN 5 的介面加一條 pass ICMP 到 VLAN 8 的規則，VLAN 8 那邊什麼都不用加。回程封包靠 stateful 的狀態表自動放行，單向 ping 就成立了，這是 stateful firewall 最好玩的地方。

另外還有浮動規則（floating rules）：它可以一次套多個介面、指定方向，沒勾 quick 的話不會終止後續比對，適合寫全域性的原則再讓各介面規則去放行例外。作業裡還玩了 Schedules，把一條 block 規則綁上特定日期，就能做出「某天整天這個介面完全不通」的效果，排程到點自動失效。

## 用 hping3 驗證規則

規則寫完不能憑感覺說通或不通，我當時用 hping3 直接對防火牆介面 IP 發包：

```bash
hping3 -c 10 -d 100   -S <OPNsense_IP>
hping3 -c 10 -d 1000  -S <OPNsense_IP>
hping3 -c 10 -d 10000 -S <OPNsense_IP>
hping3 -c 10 -d 50000 -S <OPNsense_IP>
```

`-S` 送 SYN、`-d` 指定 payload 大小、`-c` 是封包數，從 100 bytes 一路打到 50000 bytes（約 0.1 Mb 到 5 Mb 的量）；要拉高每秒速率可以再加 `-i u1000` 這類間隔參數，細節看 [hping3 man page](https://linux.die.net/man/8/hping3)。搭配防火牆的 Log Files 看每個封包命中哪條規則，debug 速度會快非常多——我很多條規則的順序錯誤就是這樣抓出來的。

## Traffic reporting 收尾

最後到 Reporting → Traffic 看依介面分的流量圖。打 hping3 的當下，對應 VLAN 介面的曲線會隨 payload 變大整個抬高，停手後馬上掉回底線，表示統計和規則行為都如預期。這個頁面平時也很有用，哪個介面在偷吃流量、流量高峰在幾點，一眼就能看出來，[官方文件](https://docs.opnsense.org/manual/reporting_traffic.html)有各圖表的說明。

回頭看，這次作業最大的收穫不是把規則設好，而是學會「先懂行為、再寫規則、最後用工具驗證」這個循環。至於當年系館那台 pfSense 和 OPNsense 的恩怨情仇，有興趣可以參考 [biteno 的比較文章](https://www.biteno.com/en/opnsense-vs-pfsense/)或[這支影片](https://www.youtube.com/watch?v=kYFNa_zpeII)；如果想看我把家裡網路的實體線路拉起來的過程，還有這篇[自佈網路暗線](/blog/rental-ethernet-concealed-wiring/)可以接著讀。

## 參考資料

- [OPNsense Firewall — 官方 manual](https://docs.opnsense.org/manual/firewall.html)
- [OPNsense Aliases — 官方 manual](https://docs.opnsense.org/manual/aliases.html)
- [OPNsense Traffic Reporting — 官方 manual](https://docs.opnsense.org/manual/reporting_traffic.html)
- [hping3 man page](https://linux.die.net/man/8/hping3)
- [OPNsense vs pfSense 比較（biteno）](https://www.biteno.com/en/opnsense-vs-pfsense/)
- [OPNsense Firewall Rules Explained（YouTube）](https://www.youtube.com/watch?v=kYFNa_zpeII)
