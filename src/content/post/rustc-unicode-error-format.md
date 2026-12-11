---
title: "現在可以使用 cargo 在 rustc 中使用 Unicode 錯誤格式了：human-unicode 實測與原理"
description: "rustc 的 human-unicode 錯誤格式用 box-drawing 畫出跨行借用範圍；實測 cargo -Z rustc-unicode 開啟方式與 uncommon_codepoints 等 Unicode 診斷。"
pubDate: 2025-11-23 04:04:28 +0800
category: programming
tags: ["rust", "編譯器", "unicode", "cargo", "資訊安全"]
draft: false
source: "facebook"
sourceType: "相片"
sourceTimestamp: 1763841868
---

十一月底我在 FB 發了兩句話：「現在可以使用 cargo 在 rustc 中使用 Unicode 錯誤格式了，非常的漂亮阿」，附了一張自己跑 cargo build 的截圖。隔了幾天才把話展開：這個「Unicode 錯誤格式」到底是什麼、cargo 要怎麼打開它，以及為什麼我覺得它漂亮。

截圖裡的實驗專案名字取得很直白，就叫 rustc-fancy-errors，跑在 1.88.0-nightly 上：

![作者截圖：rustc-fancy-errors 專案以 1.88.0-nightly 執行 cargo build，E0502 借用檢查錯誤以新版格式渲染——圓角框線包住整則 diagnostic，跨行的借用範圍用連線畫出，被省略的中間行以 `#` 標示](/media/2025-11/122133852170958395.jpg)

## human-unicode：rustc 的第三種錯誤格式

rustc 的輸出長期只有兩種：給人看的預設版，和給工具解析的 JSON。2024 年 11 月，[rust-lang/rust#126597](https://github.com/rust-lang/rust/pull/126597)（milestone 1.84.0）加了第三種 `--error-format=human-unicode`：整個 diagnostic 介面改用 Unicode box-drawing 字元繪製，行首的 `|` 換成圓角的 `╭▸` 與 `╰╴`，跨行 span 用連線畫出範圍。只是當時得手動叫 rustc 才看得到：

```console
$ rustc +nightly -Zunstable-options --error-format=human-unicode main.rs
```

之後大半年，這功能就掛在 nightly 上沒什麼動靜，直到今年十一月才動起來：追蹤 issue [rust#148607](https://github.com/rust-lang/rust/issues/148607) 於 2025-11-06 開設，cargo 側的 [rust-lang/cargo#16243](https://github.com/rust-lang/cargo/pull/16243) 隨後在 2025-11-12 合併（milestone 1.93.0），加了 unstable feature `rustc-unicode`。我 11-23 貼文那天看到的，八成就是這條消息——所以說「現在可以使用 cargo」。

## 實測：cargo build -Z rustc-unicode

工具鏈裝好 nightly（`rustup toolchain install nightly --profile minimal`）就夠了，專案本身不用改任何設定：

```console
$ cargo +nightly build -Z rustc-unicode
```

拿一段借用檢查一定會擋下的程式：

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];
    v.push(*first + 1);
    println!("{}", first);
}
```

輸出如下（本機 nightly 1.102.0-nightly 實測）：

```text
error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
  ╭▸ src/main.rs:4:5
  │
3 │     let first = &v[0];
  │                  ─ immutable borrow occurs here
4 │     v.push(*first + 1);
  │     ━━━━━━━━━━━━━━━━━━ mutable borrow occurs here
5 │     println!("{}", first);
  ╰╴                   ───── immutable borrow later used here
```

不可變借用從第 3 行出生、第 5 行死亡，中間哪段是 mutable borrow，粗實線一筆畫完。同樣的錯誤在舊格式裡是幾條 `|` 加箭頭，視線得自己來回對行號；新格式直接把範圍的形狀畫給你看。截圖裡那種橫跨二十幾行的借用更誇張——連線把起訖直接接起來，中間不相干的行以 `#` 略過，長而不亂。

有個踩過才知道的細節：把 `--error-format=human-unicode` 直接塞進 `RUSTFLAGS` 行不通。cargo 為了解析編譯事件，自己一定會傳 `--error-format=json` 給 rustc，重複指定會當場報 `Option 'error-format' given more than once`（[cargo#12486](https://github.com/rust-lang/cargo/issues/12486) 在 2023 年就有人踩過同一個坑）。cargo#16243 的做法是繞道：error-format 維持 JSON，但在 `--json=` 清單追加 `diagnostic-unicode`，讓 rustc 把 rendered 版式換成 Unicode 版——cargo 照樣拿到結構化資料，我照樣看到漂亮輸出，兩邊都不用讓步。這也是 `-Z rustc-unicode` 必須存在的原因。

## 名字裡的 Unicode：不只是畫框漂亮

叫 human-unicode，Unicode 三個字承擔的不只是 box-drawing。rustc 的診斷體系裡有一整族針對非 ASCII 的機制，我拿三個例子在 stable 1.99.1 上實測。

先說結論，讓用中文寫 identifier 的人放心：`let 範例變數 = 42;` 完全合法，編譯安靜通過——[RFC 2457](https://rust-lang.github.io/rfcs/2457-non-ascii-idents.html) 之後，rustc 自 1.53 起支援 non-ASCII identifier。但全形英數會被攔下來：

```text
warning: identifier contains a non normalized (NFKC) character: 'ｘ'
 --> cjk.rs:3:9
  |
3 |     let ｘ = 範例變數 + 1;
  |         ^^
  |
  = note: this character is included in the Not_NFKC Unicode general security profile
  = note: `#[warn(uncommon_codepoints)]` on by default
```

這是 uncommon_codepoints lint：全形 ｘ（U+FF58）落在 [UTS #39](https://www.unicode.org/reports/tr39/) 定義的 Not_NFKC security profile——它經 NFKC 正規化後與半形 x 等價，肉眼卻幾乎分不出來，正是混碼攻擊愛用的材料。

第二個例子是 homoglyph。看起來一模一樣的 `аррle`，開頭兩個字母其實是西里爾的 а（U+0430）與 р（U+0440），不是拉丁的 a 和 p：

```text
warning: found both `apple` and `аррle` as identifiers, which look alike
 --> confusable.rs:3:9
  |
2 |     let apple = 1;
  |         ----- other identifier used here
3 |     let аррle = 2;
  |         ^^^^^ this identifier can be confused with `apple`
  |
  = note: `#[warn(confusable_idents)]` on by default

warning: the usage of Script Group `Cyrillic` in this crate consists solely of mixed script confusables
 --> confusable.rs:3:9
  |
3 |     let аррle = 2;
  |         ^^^^^
  |
  = note: the usage includes 'а' (U+0430), 'р' (U+0440)
  = note: please recheck to make sure their usages are indeed what you want
  = note: `#[warn(mixed_script_confusables)]` on by default
```

confusable_idents 的比對基礎是 UTS #39 的 skeleton 演算法：把每個 identifier 折疊成 skeleton 再互相撞，撞到就警告，這是對 CVE-2021-42694 這類 homoglyph 攻擊的直接防禦。零寬字元則更乾脆，lexer 直接擋下，還順手解釋為什麼這行程式在你眼裡看起來沒問題：

```text
error: unknown start of token: \u{200b}
 --> zerowidth.rs:2:10
  |
2 |     let a​b = 1;
  |          ^
  |
  = help: invisible characters like '\u{200b}' are not usually visible in text editors
```

把這條線推到極端，就是 [Trojan Source](https://trojansource.codes/)（Boucher 與 Anderson 的[論文](https://trojansource.codes/trojan-source.pdf)，CVE-2021-42574）：用 bidi override 控制字元，讓 code review 時讀到的邏輯跟實際編譯的邏輯不同。[rustc 1.56.1](https://blog.rust-lang.org/2021/11/01/cve-2021-42574.html) 起用兩個 deny-by-default lint 直接拒編含這類字元的原始碼。錯誤訊息肯把 `U+0430`、`\u{200b}` 這種碼位明明白白印出來，是整條防線的最後一環——編譯器看到的世界跟編輯器不一致的時候，至少它會開口告訴你。

## 還沒穩定，但值得先玩

human-unicode 至今仍是 unstable：[rust#148607](https://github.com/rust-lang/rust/issues/148607) 還開著，`-Z rustc-unicode` 也只在 nightly cargo 上有效。等它 stabilize，這大概會是我最樂見 default 的改動之一。在那之前，`cargo +nightly build -Z rustc-unicode` 隨時可以開起來看——非常的漂亮阿。

延伸閱讀：[拿 Rust 硬幹 CUDA](/blog/cuda-oxide-rust-cuda/)、[拆解 uv 的內部實作](/blog/uv-internals-case-study/)。
