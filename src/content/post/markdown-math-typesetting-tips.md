---
title: "Markdown 數學公式排版小抄"
description: "在 HackMD 寫線性代數筆記被 LaTeX 卡住後整理的數學語法小抄：matrix 與 \\left\\right 邊界符號、pmatrix 系列環境、三種省略號、cases 聯立方程式與 \\tag 編號，並附 KaTeX／MathJax 渲染器生態與本站 $$…$$ 語法限制說明。"
pubDate: 2023-10-24 09:27:24 +0800
tags: ["markdown", "latex", "math", "katex", "mathjax"]
draft: false
source: "hackmd"
sourceType: "note"
sourceTimestamp: 1698110844
category: programming
---

## 為什麼有這份小抄

前陣子在 HackMD 上寫線性代數筆記，矩陣的定義背得起來，LaTeX 語法卻一直卡關：欄位怎麼對齊、括號怎麼撐到跟矩陣一樣高、聯立方程式那個大括號從哪裡來，每查一次就打斷一次思路。乾脆把最常用的幾個寫法整理成小抄，每個語法都附上原始碼與渲染結果成對對照，之後要查直接翻這頁照抄就好。

## 兩大渲染器

嚴格說，數學公式從來不在 Markdown 規格裡，頁面上看得到的公式全是渲染器的功勞，而目前主流就是 KaTeX 與 MathJax 兩家。KaTeX 走同步渲染，速度快到可以在網站建置階段就把公式直接編成 HTML，代價是支援的 LaTeX 指令範圍比較窄，官方的支援清單頁面列得很清楚；MathJax 反過來，語法覆蓋廣、無障礙支援完整，官網開宗明義說它要在所有瀏覽器呈現美觀且可及的數學，但渲染比較吃資源。HackMD 走 MathJax 路線，官方 features 文件把 MathJax 列在 Externals 底下，行內與區塊公式都支援。

本站這套 Astro 部落格則是 remark-math 加 rehype-katex，在建置時就把公式編好。設定裡刻意關掉了 singleDollarTextMath，讓單一 `$` 不再被當成數學分隔符——中文行文太容易撞到錢號，「特價`$100`」會被誤判成公式開頭，整段文字跟著爆掉。所以本站只認 `$$…$$` 區塊語法，本文所有展示公式也一律照這個規矩寫，跟我在 HackMD 寫筆記的習慣剛好一致，搬過來一個字都不用改。

## 矩陣：matrix 環境與邊界符號

matrix 環境本身不帶任何括號，用 `&` 分欄、`\\` 換行。括號要另外用 `\left` 和 `\right` 包住一對邊界符號，它們會自動依內容高度伸縮：

```
$$
    \left\{
    \begin{matrix}
    1 & 2 & 3 \\
    4 & 5 & 6 \\
    7 & 8 & 9 \\
    \end{matrix}
    \right\} \tag{1}
$$
```

$$
    \left\{
    \begin{matrix}
    1 & 2 & 3 \\
    4 & 5 & 6 \\
    7 & 8 & 9 \\
    \end{matrix}
    \right\} \tag{1}
$$

把 `\right\{` 換成 `\right]` 就得到中括號版本；`\left` 與 `\right` 之間可以放任何成對符號，圓括號、絕對值直線都行。如果不想自己挑符號，pmatrix、bmatrix、vmatrix、Vmatrix 這幾個環境直接內建圓、方、直線、雙直線邊界，語法更省事。要提醒的是 `\left` 與 `\right` 必須成對出現，少了半邊整個公式就編譯失敗；只想單獨微調括號大小時，KaTeX 也提供 `\big`、`\Big` 這類固定尺寸的指令可以替補。用它們寫個矩陣乘法，順便複習一下線代：

```
$$
    \begin{pmatrix}
    1 & 2 \\
    3 & 4
    \end{pmatrix}
    \begin{pmatrix}
    5 & 6 \\
    7 & 8
    \end{pmatrix}
    =
    \begin{pmatrix}
    19 & 22 \\
    43 & 50
    \end{pmatrix}
$$
```

$$
    \begin{pmatrix}
    1 & 2 \\
    3 & 4
    \end{pmatrix}
    \begin{pmatrix}
    5 & 6 \\
    7 & 8
    \end{pmatrix}
    =
    \begin{pmatrix}
    19 & 22 \\
    43 & 50
    \end{pmatrix}
$$

## 三種省略號

大矩陣寫不完的時候靠省略號撐場面：`\cdots` 橫向、`\vdots` 直向、`\ddots` 斜向，三個指令長得很像，方向卻各管各的，打錯馬上看出來。寫一般化的 m 乘 n 矩陣時三種一起上場，位置剛好各占一角：

```
$$
    \begin{bmatrix}
    {a_{11}}&{a_{12}}&{\cdots}&{a_{1n}}\\
    {a_{21}}&{a_{22}}&{\cdots}&{a_{2n}}\\
    {\vdots}&{\vdots}&{\ddots}&{\vdots}\\
    {a_{m1}}&{a_{m2}}&{\cdots}&{a_{mn}}\\
    \end{bmatrix} \tag{4}
$$
```

$$
    \begin{bmatrix}
    {a_{11}}&{a_{12}}&{\cdots}&{a_{1n}}\\
    {a_{21}}&{a_{22}}&{\cdots}&{a_{2n}}\\
    {\vdots}&{\vdots}&{\ddots}&{\vdots}\\
    {a_{m1}}&{a_{m2}}&{\cdots}&{a_{mn}}\\
    \end{bmatrix} \tag{4}
$$

## 聯立方程式：cases

cases 環境自帶左大括號，用 `&` 對齊、`\\` 隔開，每一行就是一條方程式，三元聯立直接排上去：

```
$$
    \begin{cases}
    a_1x+b_1y+c_1z=d_1 \\
    a_2x+b_2y+c_2z=d_2 \\
    a_3x+b_3y+c_3z=d_3 \\
    \end{cases}\tag{5}
$$
```

$$
    \begin{cases}
    a_1x+b_1y+c_1z=d_1 \\
    a_2x+b_2y+c_2z=d_2 \\
    a_3x+b_3y+c_3z=d_3 \\
    \end{cases}\tag{5}
$$

## 編號：\tag

最後是 `\tag`，直接接在公式後面，渲染時右側就會浮出編號，編號內容自己給，要寫 (1) 還是 (4.2) 都行。寫筆記要回頭引用「式 (4)」的時候特別好用，KaTeX 與 MathJax 都支援這個指令，所以同一份原始碼在 HackMD 和本站渲染出來的編號位置一致，不用為了哪個站台再改寫法。這份小抄到此湊齊了矩陣、省略號、聯立方程式與編號四件套，之後寫數學筆記卡住，回來照抄原始碼再改數字就好。
