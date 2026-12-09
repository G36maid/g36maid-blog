---
title: "系統程式課的 SIC/XE 組譯器：我寫的 optimizer 模組"
description: "用 Rust 做系統程式課作業的實作記錄：SIC/XE 是 Beck 教科書的教學用假想機，組譯管線基於 JacobLinCool 的 sicxe crate（AGPL-3.0），自己寫的 optimizer 模組負責把 T/M/E object records 重排壓縮、縮小 object program，以及那條授權聲明為什麼是義務。"
pubDate: 2024-12-24 01:41:06 +0800
tags: ["rust", "assembly", "agpl", "system-software"]
draft: false
source: "hackmd"
sourceType: "note"
sourceTimestamp: 1734975666
category: programming
---

# 系統程式課的 SIC/XE 組譯器：我寫的 optimizer 模組

> 原稿是 2024-12 的系統程式課作業 README，英文條列，功能清單加架構描述。這篇把它讀回來用中文重講一次：課堂用的假想機長什麼樣、套件解決了哪些、我自己寫的 optimizer 在做什麼，以及那條 AGPL-3.0 授權聲明為什麼必須寫。

## SIC/XE：教科書裡造出來的電腦

SIC/XE 是 Leland Beck 在《System Software: An Introduction to Systems Programming》裡設計的教學用假想機（Simplified Instructional Computer）。課本第 1 章講得很直白：真實處理器塞滿了為效能服務的複雜機制，拿來教系統程式會讓核心觀念被實作細節淹沒，所以乾脆造一台把不必要的複雜度拿掉、保留常見硬體特徵的機器。XE 在課本原話裡是 "extra equipment, or perhaps extra expensive"——社群文件常寫成 eXtended Edition，聽起來風光，課本自嘲的味道其實更濃。它以 System/360/370 一類真機為藍本取子集：記憶體以 byte 定址、word 是 3 bytes（24-bit）、XE 多了浮點與更多定址模式，並且與基本版 SIC 向上相容。

組譯器作業的樂趣就藏在這台假想機的規格裡。two-pass 結構是基本功：第一遍掃出 symbol table、算好位址，第二遍生成物件碼。XE 版本加了幾樣讓第一遍不能只算位址的東西。program blocks 把程式切成幾個獨立計位的區段，執行時靠 BASE 暫存器做相對定址，組譯器得處理每個符號屬於哪個 block、該用哪種 displacement；literals 允許 `=X'05'` 這類立即常數，組譯器要自己找位置把它們塞進物件碼，`LTORG` 就是手動催促的點；control sections 則讓一份原始檔拆成多個可分開重定位的單元，彼此用 `EXTREF`/`EXTDEF` 引用，物件檔裡因此多了 R、D 記錄與一堆 M 記錄。

## 套件與我的部分

我沒有從 tokenizer 開始刻。專案建立在 JacobLinCool 的 sicxe crate 上（crates.io 上的 0.1.0，2023-12 發佈，授權 AGPL-3.0），它提供從 tokenizer、parser 到 frame 的基礎管線：原始碼先拆成 token，再解析成三種 frame——Instruction（`LDA`、`JSUB` 這類指令）、Directive（`START`、`BYTE`、`WORD` 這類假指令）、ObjectRecord（組譯產物裡的 T/M/E 記錄）。frame 依序流過五個 transformer：Section Splitter 切出控制段、Block Rearranger 按 program block 重排、Literal Dumper 把 literal 轉成 `BYTE` 假指令、Symbol Resolver 查表代位址、Translator 生成物件記錄。管線到這裡為止，都是套件的能力。

我自己實作的是最後一段：optimizer。它的任務只有一句話——把組譯器吐出的 object program 壓到盡量小，同時不違反 SIC/XE 物件檔規格。同一份組譯結果，T 記錄排得緊不緊，物件檔大小差上一截，所以 optimizer 做成獨立的子命令（`sicxe-asm optimize`，還能對整個目錄批次跑 `dir`）。

壓縮的空間來自組譯過程的碎屑。SIC/XE 規範單一 T 記錄上限 30 bytes，program blocks 和 literals 會把物件碼切成不連續的段落，組譯器照流程走完後常留下一堆沒裝滿的 T 記錄；M 記錄也是，相對定址的修正項逐條登記，能合的沒合。optimizer 的做法是把相鄰 T 記錄的內容重新拼接、丟掉重排後多出的空白與 padding、合併可以合併的 M 記錄，再重算 E 記錄的進入點。全程以 frame 為單位操作，ObjectRecord 本身就是 frame 的一種，所以壓縮邏輯可以直接接在 transformer 管線後面，不需要另外寫一層文字處理。

## 那條授權聲明是義務

原稿最後有一段 Copyright Claim，逐條寫明哪些是自己實作的、哪些用了 open source，結尾附上 AGPL-3.0。當時寫起來像例行客套，後來查了條文才確定它是必要動作：AGPL-3.0 要求衍生作品以相同授權釋出，第 13 條甚至規定以網路提供服務、遠端互動的場景同樣要附上原始碼。基於 AGPL 的 crate 交作業，隨作品聲明授權是合規流程的一部分，省不得。

查證時也發現一個現況：原稿連的 github.com/JacobLinCool/sicxe 如今回 404，crates.io API 的 repository 欄位也沒登記來源 repo。現在能查到的是 crates.io 上的 metadata——版本號、授權、發佈日期都在，原始碼連結已經失效，這也讓當年那句「原始碼可於 GitHub 取得」成了時代的一部分。

寫完的感想：Rust 對這種「文字進、位元組出、中間全是重排」的工作意外合手，enum 加 match 把 frame 三型與記錄格式的分支表達得很乾淨，optimizer 改動任何一個重排步驟時，編譯器都會逼我把所有記錄型別的 case 走完才肯放行。同樣用 Rust 寫直譯器與編譯器的經驗，我記錄過 [brainfuck-rs-benchmark](/blog/brainfuck-rs-benchmark/)；另一個 Rust 專題的架構筆記在 [rusty-bbs-architecture](/blog/rusty-bbs-architecture/)。
