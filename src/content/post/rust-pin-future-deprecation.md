---
title: "Rust 真的在考慮把 Pin deprecate 掉：一句話貼文背後的路線之爭"
description: "從 2026-07 一句話 FB 貼文查起的 Rust Pin 去留脈絡：pin ergonomics 與 Move trait 兩條路線，以及 2026-12 的現況——pin ergonomics 已收攤、Move 還在 nightly 打滾。"
pubDate: 2026-07-02T16:19:31+08:00
category: programming
tags: ["rust", "async"]
draft: false
source: "facebook"
sourceType: "貼文"
sourceTimestamp: 1782980371
---

> 本文擴寫於 2026-12-13。原稿是 2026-07-02 的一句話 Facebook 貼文：「Rust 居然在考慮把 Pin 给 deprecate 了。」當時只留下一句驚訝，現在把當時的脈絡和這半年來的後續補齊。

那句驚訝是有憑有據的。Rust 官方的 [2026 project goals](https://goals.rust-lang.org/2026/move-trait.html) 裡有一項「Immobile types and guaranteed destructors」，文件裡白紙黑字寫著：與其繼續修 Pin，不如改善「不可移動型別」在 Rust 裡的編碼方式，「with the eventual goal to deprecate `Pin` in Rust entirely」——最終目標是把 Pin 整個 deprecate 掉。這項目標狀態是 Accepted，由 Jana Dönszelmann 掛名，lcnr、Niko Matsakis、Yoshua Wuyts 等人都是 task owner，[追蹤 issue](https://github.com/rust-lang/goals/issues/635) 從 2026-05-05 開到現在。所以「Rust 在考慮把 Pin deprecate」不是空穴來風，是官方文件上的既定方向。

## Pin 為什麼被討厭

Pin 是 2018 年 [RFC 2349](https://github.com/rust-lang/rfcs/pull/2349) 的產物，就是 async/await 的地基。問題是這樣來的：async fn 產生的 future 常常是自參照的——await 暫停時，編譯器產生的狀態機裡存著指向自己另一個欄位的引用。這種型別一旦移動，內部引用全部懸空。當年 withoutboats 的解法是把「不可移動」做成一個包裝型別 `Pin<P>`，配上一個 `Unpin` auto trait 讓大多數型別跳出去。未來的 `poll` 於是長成 `fn poll(self: Pin<&mut Self>, cx: &mut Context)`。

設計上它把 immovability 編碼成「位址的性質」而非「型別的性質」，代價從此由全體 async 使用者分攤：pin projection 要靠 unsafe 或 pin-project 巨集，trait 簽名裡出現 `Pin<&mut Self>` 這種普通教學不敢碰的東西，Yoshua Wuyts 在 [Why Pin is a part of trait signatures](https://blog.yoshuawuyts.com/why-pin/) 裡把這叫「重複定義問題」——每個 trait 都可能要長出 pinned 版本。withoutboats 本人（Pin 就是他的設計）在 2024 年的 [Pin](https://without.boats/blog/pin/) 一文裡承認這是個「complexity cliff」：使用者一碰到 Pin 就直接摔下去。

## 兩條路線

社群吵了幾年，解法分成兩派。一派是 pin ergonomics：不改變 Pin，用語法糖把它藏起來。withoutboats 在 [IRLO 的 Pin ergonomics 討論](https://internals.rust-lang.org/t/pin-ergonomics/21172)提出 `&pinned mut` 運算子、`&pinned self` receiver 等一整套語言支援，後來 Frank King 的 pinned places 實驗（[RFC 3709](https://github.com/rust-lang/rfcs/issues/3709)）演化成 `let pin mut x` 這種語法，2025 下半年成為官方 project goal。

另一派就是 Move trait：Niko Matsakis 的 [Move, Destruct, Leak](https://smallcultfollowing.com/babysteps/blog/2025/10/21/move-destruct-leak/) 一文把整個設計空間鋪開——讓型別用 `!Move`、`!Forget` 這種 opt-out trait 直接宣告「我不能被移動」「我的 destructor 保證會跑」。Rust for Linux 的 self-referential 資料結構剛好也是重度受災戶，所以 Linux kernel 被列為實測場。2026 年的 goal 文件裡，Move 派明講了他們勝出的理由：把 `pin` 做成和 `&`、`mut` 平級的語言關鍵字，等於永久承諾維護它，而 Rust 承諾永不破壞向後相容；既然最終目標是讓 Pin 退場，就不該再造一個綁死語言的 pin 語法。所以 Move 的定位是 pin ergonomics 的替代品，互補品都算不上。

順帶一提，guaranteed destructors（`!Forget`）這半邊還能解掉另一個老問題：`mem::forget` 是 safe 的，所以 scoped spawn 這種「handle 的 destructor 必須 join task」的模式目前做不進 safe Rust。Move 的野心比「救 async」大。

## 但成本擺在那

真正卡住進度的問題，lcnr 在 [2026-07-31 的 status update](https://github.com/rust-lang/goals/issues/635#issuecomment) 講得很直白：nightly 上實作 Move（[PR #156018](https://github.com/rust-lang/rust/pull/156018)）最大的困難，是在不讓現有 stable 程式碼退化的前提下加進新 trait。隱性 default bound 要在每個地方被證明，效能 suite 上最多量到 7400% 的編譯時間退化，ParamEnv 的表示法得重做。另一個地雷是 `Future`：它是唯一依賴 Pin 的 stable trait，要遷移到 Move 得有整條遷移故事，官方文件明確把它列為今年範圍之外——所以就算 Move 做成了，async 生態還要在 Pin 上住很久。

## 2026-12 update

半年過去，情勢比當時更清楚了：

- **pin ergonomics 路線正式收攤。** Frank King 的 [2026 goal 已標記 Discontinued](https://goals.rust-lang.org/2026/pin-ergonomics.html)，追蹤 issue [goals#389](https://github.com/rust-lang/goals/issues/389) 於 2026-08-28 關閉。兩派之爭目前只剩 Move 一條路。
- **Move 還在 nightly 打滾，沒有 RFC。** #156018 沒有合併，改由 zannabianca1997 接手 [PR #161457](https://github.com/rust-lang/rust/pull/161457)；計畫是讓所有 crate 都自動帶上隱性 `Move` bound 以免 unsoundness，即便如此仍有約 5% 的編譯效能退化要壓。[2026-12-04 的更新](https://github.com/rust-lang/goals/issues/635#issuecomment)列了一串還在修的 PR，主軸就是隱性 default trait 的效能。Move 的 RFC 到 12 月為止還沒出現在 rust-lang/rfcs 的 PR 列表上，周邊先出現了 [`Forget` marker trait RFC](https://github.com/rust-lang/rfcs/pull/3782) 和第三方的 [Place traits RFC](https://github.com/rust-lang/rfcs/pull/3921)。
- **Pin 本體沒有任何 deprecate 時程。** 未來一年內 `Future` 照樣吃 `Pin<&mut Self>`。生態端倒是有一個小訊號：[pin-utils crate 於 2026-10-01 封存](https://rustsec.org/advisories/RUSTSEC-2026-0441.html)（[repo](https://github.com/rust-lang/pin-utils)），不過那是因為 std 的 `pin!` 巨集早就取代了它，跟 Pin 要不要退場無關。

所以當初那句驚訝，現在可以這樣回答：Rust 真的在考慮把 Pin deprecate，而且已經寫進官方目標、連替代品（Move trait）都做進 nightly 了；但「考慮」跟「做到」之間隔著編譯器效能、向後相容和整個 async 生態的遷移成本。Pin 會在這個語言裡活很久，Move 能不能成為它的接班人，看 Move RFC 什麼時候寫出來、`Future` 什麼時候敢搬家。
