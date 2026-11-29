---
title: "大學的 DSA 課程該教 SwissTable——以及為什麼它得排在計算機結構之後"
description: "Rust 與 Go 的標準庫底層早就是 SwissTable 了,但沒有 cache、pipeline、SIMD 的知識,它就只是黑魔法——一篇立場文,附實現原理深掘。"
pubDate: 2026-05-24T19:22:52+08:00
category: programming
tags: ["dsa", "swisstable", "rust", "go", "cache"]
draft: false
source: "facebook"
sourceType: "貼文"
sourceTimestamp: 1779621772
---

> 本文擴寫自 2026-05-24 的 Facebook 貼文,於 2026-11 補上調查與原理章節。

剛剛想到,大學的 DSA 課程其實該教 SwissTable。

但這在排課上有個硬傷:它必須放在「計算機結構」之後。如果不懂 L1/L2 cache、pipeline、SIMD、branch prediction,那就只是黑魔法。

「該教」有很硬的現實依據。Rust 的 `std::collections::HashMap` 從 1.36.0(2019 年 7 月)起,底層就是 hashbrown crate——官方 release notes 講明這是 Google SwissTable design 的 Rust port(PR #58623),只是保留 SipHash 當預設 hasher。Go 走得更徹底:1.24(2025 年 2 月)把內建 map 整個重寫成 Swiss Table,新實作住在 `go/src/internal/runtime/maps`,還附了 `GOEXPERIMENT=noswissmap` 給想切回去的人。源頭則是 Google 內部用了多年的 hash table:Matt Kulukundis 在 CppCon 2017 演講〈Designing a Fast, Efficient, Cache-friendly Hash Table, Step by Step〉,逐步展示設計過程;2018 年 9 月隨 Abseil 開源成為 `absl::flat_hash_map`。一個 2017 年才公開的設計,八年內成了兩大語言的標準庫內建,而課本還在教 chaining——這個斷層本身就是教它的理由。

## 它到底快在哪

SwissTable 是開放定址(open addressing):所有元素放進一條連續陣列,碰撞時往鄰近槽位探測,不像 `std::unordered_map` 或 Java `HashMap` 那樣每個桶後面掛鏈結串列。它的快可以拆成三個決定,每一個都是硬體層面的。

第一,metadata 與資料分離。hash 值切成兩半:高 57 位(H1)決定從哪個 group 開始探測,低 7 位(H2)當指紋。每個 slot 對應一個 control byte——滿槽時低位放 H2、高位是狀態位,空槽和墓碑(tombstone,刪除標記)是特殊值,例如 Go 的編碼分別是 `0x80` 與 `0xFE`。這些 control bytes 緊密排成一條獨立的小陣列:掃 64 個候選槽位只讀 64 bytes,一兩條 cache line 就結束,主資料陣列根本不必碰,指紋不符的槽位連 key 都不用讀。

第二,SIMD。x86 上用 SSE2 一次載入 16 個 control bytes(一個 group)到 128-bit 暫存器:`_mm_set1_epi8` 把要找的 H2 廣播成 16 份、`_mm_cmpeq_epi8` 一次比對、`_mm_movemask_epi8` 抽出命中 bitmap。三條指令,16 個候選縮到只剩指紋相同的少數幾個,才做真正的 key 比較。Go 的 runtime 則用 SWAR,在一條 `uint64` 上對 8 bytes 做同樣的事。Abseil 源碼註解對這招的評語是:它讓你「便宜地搜很深的 probe chain」。

第三,探測序列。SwissTable 用三角數版的二次探測:第 i 步往前跳 W·i(i+1)/2 個槽(W 是 group 寬度)。因為 i(i+1)/2 在 2 的冪模數下是雙射,這條序列恰好把所有 group 各走一次、不重不漏——順帶示範了課本說「二次探測可能探不完整張表」時沒提的例外。負載上限 7/8:16 寬的 group 平均還留兩個空槽,靠指紋過濾,lookup 幾乎停在頭一兩個 group。對照組是素樸的線性探測:Knuth 的公式算出負載 0.875 時,一次未命中平均要摸 32 個槽,每個都得把 key 讀出來比。

一個誠實聲明:以上按 CppCon 演講、Go 官方部落格與 Abseil 源碼註解寫成,細節各家不同——hashbrown 的空槽編碼就不是 `0x80`,Go 為了支援迭代中增刪加了 extendible hashing 目錄層,連 Abseil 自己都在 2025 年的 LTS 改過 H1/H2 的切法。我沒有逐版追源碼,寫錯請留言糾正。

## 排課的硬傷,就是論點本身

回頭看「必須放在計算機結構之後」。上面三個決定各自預設一件硬體知識:metadata 分離的收益取決於 cache line 是 64 bytes、第一次碰主記憶體要上百 ns 而 cache 命中只要個位數;SSE2 那三條指令划算,是因為它們無分支、無依賴,pipeline 吃得動;連 7/8 都是「多留空槽換短探測」的空間換時間。教科書的複雜度分析只數「做了幾次記憶體存取」,但每次存取的代價可以差兩個數量級,數錯模型就整個失效。這件事有很好的科普:Igor Ostrovsky 的〈Gallery of Processor Cache Effects〉用幾個小實驗就演示了 cache line 的威力,Drepper 的〈What Every Programmer Should Know About Memory〉是完整版;branch prediction 最有名的演示是 Stack Overflow 那題「為什麼排序過的陣列跑得比較快」。

所以「該教」和「得先懂硬體」其實是同一句話:SwissTable 是少數能把 DSA 的 hash table 章節和計算機結構的 memory hierarchy 章節焊在一起的材料。現在的課綱順序,讓 hash table 講完鏈結串列就收工;等學生真正懂 cache 了,沒有人回頭告訴他:你每天在用的 map 就是拿這些知識造的。就算系上不調整修課順序,至少可以在計算機結構教到 cache 那週指定 Go 官方的〈Faster Go maps with Swiss Tables〉當讀物,讓兩門課在這裡互相指名,總比互不相干好。

對了,不要以為都用標準庫,就不需要了解底層為什麼這麼快。標準庫的作者正是用這些知識替你做了決定;看不懂他們的決定,你就只能照單全收。

## 2026-11 update

擴寫時回頭查了 2026-05 之後的動態:查不到新的主流標準庫跟進改採 SwissTable。最接近的進展是 Ruby 社群的 [Feature #22011](https://bugs.ruby-lang.org/issues/22011),提案替 `st_table` 加一層 Swiss-table 式的 control-byte 探測,目前狀態 Open、尚未併入任何 Ruby 版本。學界倒是出現呼應:2026 年 10 月 arXiv 上一篇 SIMD hash table 的機率分析([arXiv:2610.02385](https://arxiv.org/abs/2610.02385))把 Abseil、Rust、Go、Meta F14 的收斂視為「cache locality 已取代碰撞次數成為主要約束」的訊號。就查到這裡,查不到的不硬湊。

## References

- Matt Kulukundis, "Designing a Fast, Efficient, Cache-friendly Hash Table, Step by Step", CppCon 2017: <https://www.youtube.com/watch?v=ncHmEUmJZf4>
- Abseil, "Swiss Tables Design Notes": <https://abseil.io/about/design/swisstables>
- Abseil blog, "Swiss Tables and absl::Hash"(2018-09-27 開源公告): <https://abseil.io/blog/20180927-swisstables>
- abseil-cpp `absl/container/internal/raw_hash_set.h`(probe_seq、7/8 負載上限、SSE2/SWAR): <https://github.com/abseil/abseil-cpp/blob/master/absl/container/internal/raw_hash_set.h>
- Rust 1.36.0 announcement(HashMap 改用 hashbrown,PR #58623): <https://blog.rust-lang.org/2019/07/04/Rust-1.36.0/>
- rust-lang/hashbrown README: <https://github.com/rust-lang/hashbrown/>
- Go 1.24 Release Notes(Runtime: new builtin map based on Swiss Tables): <https://go.dev/doc/go1.24>
- The Go Blog, "Faster Go maps with Swiss Tables"(2025-02-26): <https://go.dev/blog/swisstable>
- Go source `src/internal/runtime/maps/map.go`(H1/H2、control word 定義): <https://cs.opensource.google/go/go/+/master:src/internal/runtime/maps/map.go>
- Ruby Feature #22011 "Hash tables with swiss table"(2026-11 時狀態 Open): <https://bugs.ruby-lang.org/issues/22011>
- arXiv:2610.02385, "Fine-Grained Analysis of SIMD-Based Hash Table Implementations"(2026-10-01): <https://arxiv.org/abs/2610.02385>
- Igor Ostrovsky, "Gallery of Processor Cache Effects": <https://igoro.com/archive/gallery-of-processor-cache-effects/>
- Ulrich Drepper, "What Every Programmer Should Know About Memory": <https://akkadia.org/drepper/cpumemory.pdf>
- Stack Overflow, "Why is processing a sorted array faster than processing an unsorted array?": <https://stackoverflow.com/questions/11227809/>
- 中文深入參考:quant67,〈Swiss Table:控制字節、分組探測與墓碑——對照 Abseil、Go 與 hashbrown 源碼〉: <https://quant67.com/post/algorithms/09-swiss-table/swiss-table.html>
