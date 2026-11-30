---
title: "ODE 解法套路：從一階到二階的公式筆記"
description: "把工程數學期中 ODE 對照表筆記改寫成解法流程：一階（線性、可分離、正合、積分因子、代換）到二階（特徵方程式三情況、Euler-Cauchy、降階、待定係數 vs 參數變動），含 m-c-k 阻尼、共振與 RLC 機電類比，關鍵公式以 SymPy 實算驗證。"
pubDate: 2025-10-18T00:13:18+08:00
category: programming
tags: ["engineering-mathematics", "ode", "differential-equations", "study-notes", "sympy", "kreyszig"]
draft: false
source: hackmd
sourceType: "note"
sourceTimestamp: 1760717598
---

> 本文整理自 2025 年 10 月的工程數學期中筆記——當時把教材章節壓成幾張對照表硬背，考前有用、考完就忘。2026 年 11 月重新整理成解法流程文，把「什麼形式用什麼法」的決策順序寫清楚，並用 SymPy 實算驗證文中關鍵公式。章節編號對應 Kreyszig《Advanced Engineering Mathematics》第 10 版第 1、2 章。

## 一階：按順序檢查，不要硬猜

一階 ODE 的解法就是一連串「轉成可積分形式」的手術，檢查順序按成本低到高排：

**第一關，線性。** 標準形式 $$y' + p(x)y = r(x)$$。線性是獎勵關卡：算出 $$h = \int p(x)\,dx$$，積分因子 $$F = e^h$$，通解直接套：$$y(x) = e^{-h}\left(\int e^h r(x)\,dx + c\right)$$。齊次情況 $$r \equiv 0$$ 退化成 $$y_h = c\,e^{-h}$$。這是最機械化的解法，能套就套。

**第二關，可分離。** 能整理成 $$g(y)\,dy = f(x)\,dx$$ 的，兩邊各自積分，$$\int g(y)\,dy = \int f(x)\,dx + c$$。唯一要小心的是積分完立刻補常數 $$c$$，這步漏掉後面初始條件就沒東西可代。

**第三關，微分形式。** 拿到 $$M(x,y)\,dx + N(x,y)\,dy = 0$$，先測正合性：$$\frac{\partial M}{\partial y} = \frac{\partial N}{\partial x}$$ 成立就是正合，通解是潛在函數的等值線 $$u(x,y) = c$$，其中 $$u = \int M\,dx + k(y)$$（或對稱地 $$u = \int N\,dy + l(x)$$）。不正合也先別死心：若 $$\frac{1}{N}\left(\frac{\partial M}{\partial y} - \frac{\partial N}{\partial x}\right)$$ 只依賴 $$x$$，乘上積分因子 $$F = e^{\int R\,dx}$$ 就能救成正合；這個比值只依賴 $$y$$ 時改用 $$F^*(y) = e^{\int R^*\,dy}$$。

**最後才考慮代換。** 齊次形式 $$y' = f(y/x)$$ 設 $$u = y/x$$，化成 $$u'x = f(u) - u$$ 再分離變數；Bernoulli 方程式 $$y' + p(x)y = r(x)y^a$$ 設 $$v = y^{1-a}$$，代換完變成一階線性，回到第一關的積分因子法。代換法的共同點是消掉那個讓方程式「不線性也不可分離」的項。

## 二階齊次：特徵方程式三情況

常係數齊次 $$ay'' + by' + cy = 0$$ 用特徵方程式 $$a\lambda^2 + b\lambda + c = 0$$ 一次解決，判別式 $$b^2 - 4ac$$ 給三種解的形狀：

- 相異實根：$$y = c_1 e^{\lambda_1 x} + c_2 e^{\lambda_2 x}$$
- 重根：$$y = (c_1 + c_2 x)e^{\lambda x}$$
- 共軛複根 $$\lambda = \alpha \pm i\omega$$：先用歐拉公式 $$e^{it} = \cos t + i\sin t$$ 把複數解轉實，得 $$y = e^{\alpha x}(A\cos\omega x + B\sin\omega x)$$，其中 $$\alpha = -\dfrac{b}{2a}$$、$$\omega = \dfrac{\sqrt{4ac - b^2}}{2a}$$

關於複數根那組公式要特別註記：原始筆記寫的是 $$\alpha = -a/2$$、$$\omega = \sqrt{b - a^2/4}$$，那其實是把 ODE 寫成首一形式 $$y'' + ay' + by = 0$$（$$a$$ 是 $$y'$$ 的係數）時的記法，Kreyszig 教材正文用的就是這種；筆記把方程式開頭寫成 $$ay'' + by' + cy = 0$$（$$a$$ 是 $$y''$$ 的係數），公式卻沿用首一版，兩種記法混在一起。本文統一用一般式版本：$$\alpha = -b/(2a)$$、$$\omega = \sqrt{4ac-b^2}/(2a)$$，解首一形式時把係數對號入座即可。

用 SymPy 實算確認一條：解 $$y'' + y' + y = 0$$，此處 $$a=b=c=1$$，代入公式得 $$\alpha = -1/2$$、$$\omega = \sqrt{3}/2$$。`dsolve` 回傳 $$y = e^{-x/2}\left(C_1 \sin\tfrac{\sqrt{3}}{2}x + C_2 \cos\tfrac{\sqrt{3}}{2}x\right)$$，與公式一致。再試一條有阻尼味的 $$y'' + y' + \tfrac{25}{4}y = 0$$：判別式 $$1 - 25 < 0$$，$$\omega = \sqrt{24}/2 = \sqrt{6}$$，SymPy 給 $$e^{-t/2}(C_1\sin\sqrt{6}\,t + C_2\cos\sqrt{6}\,t)$$，同樣吻合。

**Euler-Cauchy。** 變係數但形狀固定：$$x^2 y'' + axy' + by = 0$$，設 $$y = x^m$$ 代入得輔助方程式 $$m^2 + (a-1)m + b = 0$$，三情況對應 $$y = c_1 x^{m_1} + c_2 x^{m_2}$$、重根配 $$x^m \ln x$$、複數根配 $$x^{\alpha}\cos(\omega \ln x)$$——結構跟特徵方程式完全平行，只是指數換成冪次。驗算一條 $$x^2 y'' + xy' - y = 0$$（$$a=1, b=-1$$）：$$m^2 - 1 = 0$$，$$m = \pm 1$$，解為 $$y = C_1 x + C_2/x$$，SymPy 給同一結果。

**降階法。** 當方程式不是常係數、又已知一個解 $$y_1$$ 時，第二解用 $$y_2 = y_1 \int U\,dx$$，其中 $$U = \dfrac{1}{y_1^2}e^{-\int p(x)\,dx}$$。這招把「找第二個線性獨立解」從靈感題變成積分題。

## 非齊次：y = y_h + y_p 的兩條路

非齊次線性 ODE 的通解結構固定是齊次解加特解。齊次解照上一節算，特解按 $$r(x)$$ 的複雜度選方法：

**待定係數法**適用於常係數 ODE 且 $$r(x)$$ 是多項式、指數、三角函數或其乘積組合。套路是照形狀猜：$$r = ke^{\gamma x}$$ 就猜 $$Ce^{\gamma x}$$；$$r = kx^n$$ 猜完整的 $$n$$ 次多項式（不能只猜最高次項）；$$r = k\cos\omega t$$ 猜 $$A\cos\omega t + B\sin\omega t$$——就算 $$r$$ 只有 cos 也必須連 sin 一起猜。猜完代入比較係數。唯一的坑是修正規則：猜的形式若有項與 $$y_h$$ 重疊，整個猜解乘上 $$x$$（重根則乘 $$x^2$$）再代入。

這個規則在共振問題裡不是技術細節，是主角本身。解 $$y'' + y = F_0\cos t$$ 時，齊次解 $$C_1\cos t + C_2\sin t$$ 正好撞掉標準猜解，乘 $$t$$ 修正後得 $$y_p = \dfrac{F_0}{2m\omega_0}\,t\sin\omega_0 t$$（此例 $$m=\omega_0=1$$ 即 $$y_p = \tfrac{F_0}{2}t\sin t$$）。SymPy 代入驗證殘差為 0。那個 $$t$$ 因子就是共振的數學面目：振幅隨時間線性成長，外力每拍都往系統裡塞能量。

**參數變動法**是通用後備：$$r(x)$$ 形狀怪異（如 $$\sec x$$、$$\csc x$$）或係數本身是變數時唯一可靠的路。要求先把 ODE 化成標準形式 $$y'' + p(x)y' + q(x)y = r(x)$$，算朗斯基行列式 $$W = y_1 y_2' - y_2 y_1'$$，然後套公式：$$y_p = -y_1\int \frac{y_2 r}{W}\,dx + y_2\int \frac{y_1 r}{W}\,dx$$。以 $$y'' + y = \sec x$$ 為例，$$y_1 = \sin x$$、$$y_2 = \cos x$$、$$W = -1$$，SymPy 算出特解 $$y_p = x\sin x + \cos x \ln|\cos x|$$。參數變動法保證積得出來，代價是積分常常很難看，所以能猜的題目優先用待定係數法。

## 物理模型：同一條方程式換三次衣服

質量-彈簧系統無阻尼時是 $$my'' + ky = 0$$，自然角頻率 $$\omega_0 = \sqrt{k/m}$$，換算赫茲除以 $$2\pi$$。加上阻尼器變成 $$my'' + cy' + ky = 0$$，判別式 $$c^2 - 4mk$$ 決定三種命運：過阻尼緩慢爬回平衡位置不振盪、臨界阻尼最快回到平衡、低阻尼衰減振盪。特徵根實部為負時，齊次解隨時間趨零，稱為暫態解。

外力進場後 $$my'' + cy' + ky = F_0\cos\omega t$$，長期行為由特解主導——穩態響應的頻率永遠跟著外力走，而不是自然頻率。無阻尼且 $$\omega = \omega_0$$ 時就是上一節的共振特解，振幅無限增大；實務上靠加阻尼、改 $$m$$ 或 $$k$$ 把自然頻率推離操作頻率來壓制。

同一套數學原封不動搬到電路：串聯 RLC 線路的克希荷夫電壓定律給 $$LI'' + RI' + \dfrac{1}{C}I = E'(t)$$，對應關係 $$L \leftrightarrow m$$、$$R \leftrightarrow c$$、$$1/C \leftrightarrow k$$——電感是質量、電阻是阻尼、電容倒數是彈簧常數。之前整理應用電子學期中內容時（見[應用電子學期中筆記](/blog/applied-electronics-midterm-notes/)）也碰過 RLC 步階響應，當時從電路角度算的東西，在 ODE 這邊是同一條方程式的特例。

最後補初始值問題的收尾動作：通解及其導數代入初始條件解出所有常數；係數連續的線性 ODE 保證唯一解。手算完的題目值得丟給 SymPy 對答案——`dsolve` 解方程式、`checkodesol` 驗殘差，[官方 ODE 求解指南](https://docs.sympy.org/latest/guides/solving/solve-ode.html)有完整範例。期中筆記最值錢的從來不是那些公式表，而是「看到形式就知道下一步」的反射，這篇照這個目標重排了一遍。

## References

- Erwin Kreyszig, *Advanced Engineering Mathematics*, 10th ed., Wiley, Ch. 1（一階 ODEs）、Ch. 2（二階線性 ODEs）——原筆記的 Sec 編號即對應本書章節
- [SymPy 官方文件：Solve an ODE Algebraically](https://docs.sympy.org/latest/guides/solving/solve-ode.html)、[sympy.solvers.ode API](https://docs.sympy.org/latest/modules/solvers/ode.html)——文中所有實算以 SymPy 1.14.0 的 `dsolve` / `checkodesol` 驗證
