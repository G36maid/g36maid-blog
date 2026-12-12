---
title: "RISC-V 上的魔術數除法：GCC 為什麼把 num/73 編成七條指令"
description: "從計算機結構作業的一道題出發：GCC 在 RISC-V 上把 num/73 編成 mulh+shift 的七條指令而不是一條 div。逐條拆解組譯、驗算魔數 ⌈2³⁸/73⌉ 的負等價形式，並回頭談「指令數少不等於快」的效能方程式謬誤。"
pubDate: 2024-09-26 13:31:46 +0800
category: programming
tags: ["compiler", "riscv", "assembly", "gcc", "algorithm", "作業"]
draft: false
source: "hackmd"
sourceType: "note"
sourceTimestamp: 1727328706
---

> 本文擴寫自 2024-09-26 的計算機結構作業題解（原為答題筆記，當時對這題只寫了「div 比較貴」一句）；2026-12 擴寫，把魔術數除法的原理補完，數字全部重新驗算過。

## 題目

作業給了一個很平凡的函式：

```c
int div73(int num) {
    return num / 73;
}
```

然後放了兩版 RISC-V 組譯（可到 [Godbolt](https://godbolt.org/z/1Ynx94Pjz) 自己重編）。GCC -O2 產出的是七條指令版：

```asm
div73(int):
        li      a5,-529514496
        addi    a5,a5,-2019
        mulh    a5,a0,a5
        srai    a4,a0,31
        add     a5,a5,a0
        srai    a5,a5,6
        sub     a0,a5,a4
        ret
```

同一個函式也可以只用三條指令寫完：

```asm
div73(int):
        li      a1,73
        div     a0,a0,a1
        ret
```

題目問：編譯器為什麼挑了比較長的那版？指令越少不是越好嗎？

## 逐條拆七指令版

前兩行合起來在載入一個常數：-529514496 + (-2019) = **-529516515**。這就是魔數。注意 73 在整段程式裡根本不存在——它已經被編譯期算進這個常數裡了。

- `mulh a5,a0,a5`：RISC-V 的 `mulh` 取兩個帶符號 32 位元數相乘後，64 位元乘積的**高 32 位**。
- `srai a4,a0,31`：把 num 算術右移 31 位，num 是負數時得到 -1，正數或零得到 0。等於複製了一份符號位。
- `add a5,a5,a0`：把 num 加回 mulh 的結果。這條是整個序列最巧妙的地方，下面會算。
- `srai a5,a5,6`：右移 6 位，等於除以 64。
- `sub a0,a5,a4`：把符號位減掉。C 語言整數除法向零截斷，但 `srai` 向 -∞ 捨入，兩者對負數差 1，這條 sub 就是在補那一格。

數學上這串指令等於：先算 ⌈2³⁸/73⌉ × num 的高 32 位，再右移 6。⌈2³⁸/73⌉ = 3765450781，正是 2³² × 64/73 進位後的值；乘完右移 6，就是 num × 64/73 ÷ 64 ≈ num/73。

問題來了：3765450781 超過帶符號 32 位元的上限（2147483647），`mulh` 的輸入裝不下。所以 GCC 存的是它的負等價形式：3765450781 − 2³² = **-529516515**。代數上，(M⁺ − 2³²) × num 右移 32 位，正好等於 M⁺ × num 右移 32 位再減 num——因為 2³² × num 右移 32 位就是 num 本身。也就是說 `mulh` 拿到的高位會「少一個 num」，那條 `add a5,a5,a0` 就是把減掉的 num 加回來。

我照 32 位元語義把這串指令在 Python 裡完整模擬，跑了 42 萬多個輸入（含 INT_MIN、INT_MAX 和一堆負數邊界），每一個都對上 num/73 的 C 語義。魔術數除法不是近似值，是精確的。

順帶一提，-529516515 不是 4096 的倍數，RISC-V 一條 `lui` 只能載入 4096 倍數的常數，所以拆成 `li -529514496`（= −129276 × 4096）加 `addi -2019` 兩條，不是編譯器在湊行數。

## 那為什麼不用 div？

RISC-V 的 M extension 有 `div`/`rem`，但乘法有 `mulh`、除法卻沒有對應的「高位」指令。魔術數法需要的恰恰是乘積的高位，這在 RISC-V 上剛好唾手可得；除法的高位則無從取得，只能乖乖迭代。而 `div` 在硬體上是逐位元迭代除法器，常見實作的延遲落在 5 到 40+ cycle，沒有專用除法器的核心甚至破百；`mulh` 通常固定幾個 cycle 而且能管線化。七指令版的依賴鏈是 mulh → add → srai → sub，約四到六個 cycle 跑完，比分發一次 `div` 快，還不佔除法器。

## 指令數少就一定快嗎？

不一定。CPU 時間 = 指令數 × CPI × 時脈週期，三個因子乘起來才算數。一條 `div` 的 CPI 可能是 40，七條簡單指令各約 1——作業同一章的另一題就在考這件事：時脈高不等於快、MIPS 高不等於快、指令數多也不等於時間長。這題等於是同一課的實機案例：指令數是個很爛的效能指標，編譯器算的是總 cycle，不是原始碼行數。

魔術數版也不是免費午餐：光載入常數就吃掉兩條指令，而且只在除數是編譯期常數時可行。除數執行期才決定時，還是得靠 `div`，或者像 [libdivide](https://github.com/ridiculousfish/libdivide) 那樣在執行期算一次魔數然後沿用——Granlund & Montgomery 的論文本來就涵蓋 runtime invariant 的情形。

## 來龍去脈

把常數除法換成乘法的想法，正式理論基礎是 Torbjörn Granlund 與 Peter L. Montgomery 1994 年的 PLDI 論文 [*Division by Invariant Integers using Multiplication*](https://doi.org/10.1145/178243.178249)（[免費 PDF](https://gmplib.org/~tege/divcnst-pldi94.pdf)），論文裡的實作範例正是 GCC；今天這段組譯的誕生地在 GCC 源碼 [`gcc/expmed.cc`](https://gcc.gnu.org/git/?p=gcc.git;a=blob;f=gcc/expmed.cc) 的 `choose_multiplier()`。想要更口語的推導，Hacker's Delight [第 10 章](http://www.hackersdelight.org/) "Integer Division by Constants" 是最好的入門；`mulh` 與 `div` 的精確定義則在 [RISC-V ISA 手冊](https://github.com/riscv/riscv-isa-manual)。

站內相關閱讀：[用 Rust 寫 SIC/XE 組譯器優化器](/blog/sicxe-assembler-rust-optimizer/)——同樣是在指令層次跟 ISA 打交道的作品。

