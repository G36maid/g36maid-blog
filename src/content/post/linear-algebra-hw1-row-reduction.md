---
title: "線性代數作業題解（一）：RREF、rank-nullity 與 Leontief 投入產出"
description: "一份線代作業的八題完整題解：用 RREF 判聯立方程組一致性並寫出通解的向量式、rank-nullity 定理的實際算法、Leontief 投入產出模型的經濟直覺、兩題線性獨立性證明，以及 RREF 的五個性質題——其中一題原稿答錯，實算後修正。全部數值用 Python（sympy）重算複核。"
pubDate: 2025-09-26T09:46:10+08:00
category: programming
tags: ["linear-algebra", "rref", "rank-nullity", "leontief", "sympy", "coursework"]
draft: false
source: "hackmd"
sourceType: "note"
sourceTimestamp: 1758851170
---

> 本文擴寫自 2025-09-26 的 HackMD 筆記（英文作業題解，八題），擴寫於 2026-11-29，課程與人員資訊已去識別化。所有數值用 Python（sympy 1.14）重算複核，原稿算錯或跳步處見文末「驗算」。

這份作業的計算題核心工具全是同一個：基本列運算把矩陣化成 RREF（reduced row echelon form，最簡列階梯形），證明題則圍繞線性獨立性。先把 RREF 的讀法講清楚，後面每一題都只是在用它。

## Q1（11%）：判一致性與通解的向量式

**題目：** 判斷下列聯立方程組是否一致（consistent），若一致求通解的向量式：

$$
\begin{cases}
x_1 - x_2 + x_4 = -4 \\
x_1 - x_2 + 2x_4 + 2x_5 = -5 \\
3x_1 - 3x_2 + 2x_4 - 2x_5 = -11
\end{cases}
$$

**解：** 寫增廣矩陣做列運算。$$R_2 = R_2 - R_1$$、$$R_3 = R_3 - 3R_1$$：

$$
\left[\begin{array}{ccccc|c}
1 & -1 & 0 & 1 & 0 & -4 \\
0 & 0 & 0 & 1 & 2 & -1 \\
0 & 0 & 0 & -1 & -2 & 1
\end{array}\right]
$$

再 $$R_3 = R_3 + R_2$$、$$R_1 = R_1 - R_2$$ 把 $$x_4$$ 的係數從第一列清掉：

$$
\left[\begin{array}{ccccc|c}
1 & -1 & 0 & 0 & -2 & -3 \\
0 & 0 & 0 & 1 & 2 & -1 \\
0 & 0 & 0 & 0 & 0 & 0
\end{array}\right]
$$

沒有 $$[0\;0\;0\;0\;0 \mid c]$$（$$c \neq 0$$）矛盾列，系統**一致**。

讀 RREF 的方式：pivot 落在 $$x_1$$、$$x_4$$ 兩行，所以 $$x_2$$、$$x_3$$、$$x_5$$ 是自由變數（free variables）——非 pivot 行有哪些，自由變數就是哪些。把 pivot 變數用自由變數表示：

- $$x_1 = -3 + x_2 + 2x_5$$
- $$x_4 = -1 - 2x_5$$
- $$x_2, x_3, x_5$$ 任意

**通解的向量式：**

$$
\mathbf{x} = \begin{bmatrix} -3 \\ 0 \\ 0 \\ -1 \\ 0 \end{bmatrix} + x_2\begin{bmatrix} 1 \\ 1 \\ 0 \\ 0 \\ 0 \end{bmatrix} + x_3\begin{bmatrix} 0 \\ 0 \\ 1 \\ 0 \\ 0 \end{bmatrix} + x_5\begin{bmatrix} 2 \\ 0 \\ 0 \\ -2 \\ 1 \end{bmatrix}
$$

通解 = 特解 + 齊次解：第一個向量是自由變數全設 0 的特解，後三個向量乘上自由變數後是齊次系統 $$A\mathbf{x} = \mathbf{0}$$ 的 null space 基底。這條結構定理之後學對角化、差分方程時會一直出現。

## Q2（11%）：rank 與 nullity

**題目：** 求 $$\text{rank}(A)$$ 與 $$\text{nullity}(A)$$：

$$
A = \begin{bmatrix}
1 & 1 & -1 & 6 \\
0 & 5 & -1 & 7 \\
2 & -4 & 1 & -3 \\
-1 & -3 & 1 & 1
\end{bmatrix}
$$

**解：** 列運算：$$R_3 = R_3 - 2R_1$$、$$R_4 = R_4 + R_1$$，接著 $$R_2 = \frac{1}{5}R_2$$ 把 pivot 正規化成 1，再用它消去下方：

$$
\begin{bmatrix}
1 & 1 & -1 & 6 \\
0 & 5 & -1 & 7 \\
0 & -6 & 3 & -15 \\
0 & -2 & 0 & 7
\end{bmatrix}
\to
\begin{bmatrix}
1 & 1 & -1 & 6 \\
0 & 1 & -\frac{1}{5} & \frac{7}{5} \\
0 & 0 & \frac{9}{5} & -\frac{33}{5} \\
0 & 0 & -\frac{2}{5} & \frac{49}{5}
\end{bmatrix}
$$

$$R_3 = \frac{5}{9}R_3$$、$$R_4 = R_4 + \frac{2}{5}R_3$$ 之後第四列只剩 $$\frac{125}{15} \neq 0$$，四行都是 pivot 行：

$$
\textbf{Rank} = 4, \qquad \textbf{Nullity} = 4 - 4 = 0
$$

rank 數 pivot 行數、nullity 數非 pivot 行數，兩者加起來剛好把 $$n$$ 行分完——這就是 **rank-nullity 定理**。偷吃步：方陣算 $$\det(A) = 75 \neq 0$$ 就知道可逆、滿秩 4，列運算不用做完。

## Q3（14%）：Leontief 投入產出模型

**題目：** 設投入產出矩陣為

$$
C = \begin{bmatrix}
0.2 & 0.2 & 0.1 \\
0.4 & 0.4 & 0.2 \\
0.2 & 0.2 & 0.1
\end{bmatrix}
$$

**(a)** 金屬、非金屬、服務三部門的總產出為 $$50M$$、$$60M$$、$$40M$$，求淨產出。**(b)** 若外部需求為 $$120M$$、$$180M$$、$$150M$$，求應有的總產出。

**(a) 解：** $$C$$ 的第 $$(i, j)$$ 元代表 $$j$$ 部門每生產 1 元要向 $$i$$ 部門買多少元的中間投入，所以 $$C\mathbf{x}$$ 是三部門**內部互相消費掉**的量：

$$
C\mathbf{x} = \begin{bmatrix} 10 + 12 + 4 \\ 20 + 24 + 8 \\ 10 + 12 + 4 \end{bmatrix} = \begin{bmatrix} 26 \\ 52 \\ 26 \end{bmatrix}
$$

淨產出 = 總產出 − 內部消費：

$$
\mathbf{x} - C\mathbf{x} = \begin{bmatrix} 50 \\ 60 \\ 40 \end{bmatrix} - \begin{bmatrix} 26 \\ 52 \\ 26 \end{bmatrix} = \begin{bmatrix} 24 \\ 8 \\ 14 \end{bmatrix}
$$

即 $$24M$$ 金屬、$$8M$$ 非金屬、$$14M$$ 服務能賣出體系之外。

**(b) 解：** 反過來：要滿足外部需求 $$\mathbf{d}$$，總產出 $$\mathbf{x}$$ 要多少？把 (a) 的恆等式重排得 $$(I - C)\mathbf{x} = \mathbf{d}$$：

$$
I - C = \begin{bmatrix} 0.8 & -0.2 & -0.1 \\ -0.4 & 0.6 & -0.2 \\ -0.2 & -0.2 & 0.9 \end{bmatrix}, \qquad \mathbf{d} = \begin{bmatrix} 120 \\ 180 \\ 150 \end{bmatrix}
$$

對增廣矩陣做高斯消去，解得：

$$
\mathbf{x} = \begin{bmatrix} 370 \\ 680 \\ 400 \end{bmatrix}
$$

經濟直覺：非金屬需求 180 卻要產出 680，因為它每 1 元產出有 1.0 元中間投入餵回體系，總產出遠大於淨需求是正常的；模型有意義的前提是 $$(I - C)$$ 可逆且解出的 $$\mathbf{x}$$ 非負。

## Q4（11%）：基本列運算保持列獨立

**題目：** 證明：若 $$A$$ 的列線性獨立，$$B$$ 是 $$A$$ 經**單次**基本列運算所得，則 $$B$$ 的列也線性獨立。

**證明：** 設 $$A$$ 的列為 $$\mathbf{r_1}, \mathbf{r_2}, \ldots, \mathbf{r_m}$$（線性獨立），對三種基本列運算分別討論：

**Case 1：列交換 $$R_i \leftrightarrow R_j$$。** $$B$$ 的列只是 $$A$$ 的列重排，線性獨立性與排列順序無關（係數跟著向量換位置即可），所以 $$B$$ 的列線性獨立。

**Case 2：列倍乘 $$R_i \rightarrow cR_i$$，$$c \neq 0$$。** 反設 $$B$$ 的列線性相依，則存在不全為零的 $$k_1, \ldots, k_m$$ 使

$$
k_1\mathbf{r_1} + \cdots + k_i(c\mathbf{r_i}) + \cdots + k_m\mathbf{r_m} = \mathbf{0}
$$

改寫為 $$k_1\mathbf{r_1} + \cdots + (k_ic)\mathbf{r_i} + \cdots + k_m\mathbf{r_m} = \mathbf{0}$$。由原列獨立性知所有係數為零，得 $$k_ic = 0$$；又 $$c \neq 0$$，所以每個 $$k_i = 0$$，矛盾。

**Case 3：列相加 $$R_i \rightarrow R_i + cR_j$$，$$i \neq j$$。** 反設相依，則

$$
k_1\mathbf{r_1} + \cdots + k_i(\mathbf{r_i} + c\mathbf{r_j}) + \cdots + k_j\mathbf{r_j} + \cdots + k_m\mathbf{r_m} = \mathbf{0}
$$

整理成 $$k_1\mathbf{r_1} + \cdots + k_i\mathbf{r_i} + \cdots + (k_j + k_ic)\mathbf{r_j} + \cdots + k_m\mathbf{r_m} = \mathbf{0}$$。由原列獨立性知每個係數為零，得 $$k_i = k_j + k_ic = 0$$，矛盾。QED

三個 case 合起來就是：**任何有限次基本列運算都保持列獨立性**——這正是「用 RREF 判 rank」成立的理論根據，化簡前後的列空間一樣，非零列數不會騙人。更快的一站式證法：$$B = EA$$（$$E$$ 可逆），$$\mathbf{c}^T B = \mathbf{0}$$ 結合列獨立性推得 $$E^T\mathbf{c} = \mathbf{0}$$，再由 $$E$$ 可逆得 $$\mathbf{c} = \mathbf{0}$$。

## Q5（20%）：各種組合矩陣的 RREF

**題目：** 設 $$A$$ 為 $$m \times n$$ 矩陣、RREF 為 $$R$$，求下列矩陣的 RREF。

**(a) $$[A \quad 0]$$：** $$[R \quad 0]$$。零行不改變任何列運算的需求，原步驟原封不動適用。

**(b) $$[a_1 \quad a_2 \quad \cdots \quad a_k]$$（$$A$$ 的前 $$k$$ 行，$$k < n$$）：** RREF 就是 $$R$$ 的前 $$k$$ 行——化簡前 $$k$$ 行時，每一步只由這 $$k$$ 行自己的 pivot 位置決定，右側的行只是被動跟著變動。

**(c) $$cA$$，$$c \neq 0$$：** 化簡 $$A$$ 的每步作用在 $$cA$$ 上得到 $$cR$$，但 $$cR$$ 的 leading entry 是 $$c$$ 不是 1，**不符合 RREF 定義**，還要把每個 pivot 列除以 $$c$$——所以 RREF$$(cA) = R$$。陷阱在於「RREF 是唯一的」。

**(d) $$[I_m \quad A]$$：** 左塊已是單位矩陣，$$m$$ 個 pivot 佔滿前 $$m$$ 行、pivot 行其他列皆 0——$$[I_m \quad A]$$ **本身就是 RREF**。化簡右塊的列運算會同樣作用在左塊，把 $$I_m$$ 變成 $$E_A \neq I_m$$，反而破壞最簡形式。

**(e) $$[A \quad cA]$$，$$c$$ 為任意純量：** $$c \neq 0$$ 時右塊的行是左塊行的 $$c$$ 倍，化簡到最後兩塊收斂到同一個 RREF，得 $$[R \quad R]$$；$$c = 0$$ 時右塊是零矩陣，同 (a)，得 $$[R \quad 0]$$。

## Q6（11%）：$$Ax = b$$ 是否對所有 $$b$$ 一致

**題目：** 判斷 $$Ax = b$$ 是否對**所有** $$b \in \mathbb{R}^4$$ 一致：

$$
A = \begin{bmatrix}
0 & -1 & 1 & 1 \\
2 & -1 & 0 & 3 \\
-2 & 1 & 1 & -3
\end{bmatrix}
$$

這題不用真的做列運算：$$Ax = b$$ 有解的 $$b$$ 全體是行空間，「對所有 $$b$$ 一致」等價於行空間 = $$\mathbb{R}^4$$，即 $$\text{rank}(A) = 4$$；但 $$\text{rank}(A) \leq \min(m, n) = 3 < 4$$，行空間至多是 3 維子空間，總有 $$b$$ 落在外面，所以**不是**對所有 $$b \in \mathbb{R}^4$$ 一致。$$\text{rank} \leq \min(m,n)$$ 是判解存在性最快的一道篩子。

## Q7（11%）：求使行向量線性相依的 $$r$$

**題目：** 求一個 $$r$$ 值使下列矩陣的行向量線性相依：

$$
\begin{bmatrix}
1 & 0 & -1 & -1 \\
0 & -1 & 1 & 9 \\
-1 & 2 & 1 & r \\
1 & 1 & 0 & -2
\end{bmatrix}
$$

**解：** 方陣的行向量線性相依 $$\iff$$ 行列式為 0。沿第一行做餘因子展開：

$$
\det = 1 \cdot M_{00} + (-1)(+1) \cdot M_{02} + (-1)(-1) \cdot M_{03}
$$

三個三階子行列式：

$$
M_{00} = \begin{vmatrix} -1 & 1 & 9 \\ 2 & 1 & r \\ 1 & 0 & -2 \end{vmatrix} = r - 3, \quad
M_{02} = \begin{vmatrix} 0 & -1 & 9 \\ -1 & 2 & r \\ 1 & 1 & -2 \end{vmatrix} = -25 - r, \quad
M_{03} = \begin{vmatrix} 0 & -1 & 1 \\ -1 & 2 & 1 \\ 1 & 1 & 0 \end{vmatrix} = -4
$$

代回，注意 $$M_{03}$$ 的行指標 3 是奇數、餘因子帶負號：

$$
\det = 1 \cdot (r - 3) + (-1)(+1)(-25 - r) + (-1)(-1)(-4) = (r - 3) + (25 + r) - 4
$$

$$
\det = 2r + 18 = 2(r + 9)
$$

令 $$\det = 0$$：

$$
\boxed{r = -9}
$$

驗證：$$r = -9$$ 代入後 rank 降到 3，確實相依。原稿只寫 "After careful calculation" 就跳到答案，這裡把展開補齊（答案是對的，見文末驗算）。

## Q8（11%）：Span 縮放不變

**題目：** 證明 $$\text{Span}\{u_1, u_2, \ldots, u_k\} = \text{Span}\{c_1u_1, c_2u_2, \ldots, c_ku_k\}$$，其中所有 $$c_i \neq 0$$。

**證明：** 記 $$S_1 = \text{Span}\{u_1, \ldots, u_k\}$$、$$S_2 = \text{Span}\{c_1u_1, \ldots, c_ku_k\}$$，用**雙包含**證相等。

**($$S_1 \subseteq S_2$$)：** 任取 $$\mathbf{v} \in S_1$$，$$\mathbf{v} = a_1u_1 + a_2u_2 + \cdots + a_ku_k$$。因為每個 $$c_i \neq 0$$，可改寫成

$$
\mathbf{v} = \frac{a_1}{c_1}(c_1u_1) + \frac{a_2}{c_2}(c_2u_2) + \cdots + \frac{a_k}{c_k}(c_ku_k)
$$

係數 $$\frac{a_i}{c_i}$$ 都有意義，所以 $$\mathbf{v} \in S_2$$。

**($$S_2 \subseteq S_1$$)：** 任取 $$\mathbf{w} \in S_2$$，$$\mathbf{w} = b_1(c_1u_1) + \cdots + b_k(c_ku_k)$$，整理成

$$
\mathbf{w} = (b_1c_1)u_1 + (b_2c_2)u_2 + \cdots + (b_kc_k)u_k
$$

所以 $$\mathbf{w} \in S_1$$。兩個方向都成立，$$S_1 = S_2$$。QED

這題的「$$c_i \neq 0$$」不是裝飾：哪個 $$c_i = 0$$，那個向量就從生成系統消失，兩個 Span 可能不等。除法只在 $$c_i \neq 0$$ 時能做、乘法永遠能做，這是兩個包含方向難度不對稱的原因。

## 驗算

八題全部用 Python（sympy 1.14）重算複核：

- **Q1**：`.rref()` 與原稿 RREF 一致，通解代回三條原方程式成立。
- **Q2**：rank = 4、nullity = 0，$$\det(A) = 75 \neq 0$$ 交叉印證。
- **Q3**：$$C\mathbf{x} = [26, 52, 26]$$、淨產出 $$[24, 8, 14]$$；(b) 得 $$[370, 680, 400]$$，代回誤差為 0。
- **Q4、Q8**：以隨機矩陣抽驗對應的數值版本。
- **Q5**：(a)(b)(c)(e) 用隨機 $$A$$ 驗證成立；**(d) 原稿答案 $$[I_m \quad R]$$ 是錯的**——實算 RREF$$([I_m \quad A]) = [I_m \quad A]$$ 本身，上文已修正。
- **Q6**：rank = 3，與論證一致。
- **Q7**：sympy 算得 $$\det = 2(r+9)$$，與上文展開一致；**原稿答案 $$r = -9$$ 正確**，僅過程跳步，已補齊。

寫作業最好把這種驗算腳本留在手邊：列運算手滑一格答案就整組錯，sympy 的有理數算術不會。
