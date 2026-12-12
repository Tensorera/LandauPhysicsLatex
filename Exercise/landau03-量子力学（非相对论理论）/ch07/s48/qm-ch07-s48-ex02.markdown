## 题面

> [中文第 3 卷 · §48 · 第 2 题 · 原书 PDF 第 174 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s48-problems.tex) / [英文第 3 卷 · §48 · 第 2 题 · 原书 PDF 第 189 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s48-problems.tex)

求准经典有心势场 $U(r)$ 中的分立能级总数的近似值。与上一题一样，以无穷远处的势能为零，统计连续谱阈值以下的能级。角动量方向简并的一组态按一个能级计。题署名为波克罗夫斯基（V. L. Pokrovskii）。

## 解答

### 解题思路

先固定角动量大小，把径向运动当成一维问题，用 $(r,p_r)$ 平面的面积计算径向能级数。再对角量子数 $l$ 求和，每个 $l$ 只计一次，从而去掉磁量子数带来的简并。

### 固定角动量的径向计数

设粒子质量为 $m$，角动量大小为 $M$。径向哈密顿量和有效势为

$$
H_r=\frac{p_r^2}{2m}+U_{\mathrm{eff}}(r),\qquad
U_{\mathrm{eff}}(r)=U(r)+\frac{M^2}{2mr^2}.
$$

在 $U_{\mathrm{eff}}<0$ 的径向区域，负能量条件允许

$$
-\sqrt{-2mU_{\mathrm{eff}}(r)}
<p_r<
\sqrt{-2mU_{\mathrm{eff}}(r)}.
$$

径向相空间同时包含向外和向内的运动。把完整的动量区间积分后，固定 $M$ 的能级数为

$$
N_r(M)\simeq
\frac{\sqrt{2m}}{\pi\hbar}
\int_{U_{\mathrm{eff}}<0}
\sqrt{-U(r)-\frac{M^2}{2mr^2}}\,\mathrm{d}r.
$$

这也可从径向作用积分得到：一次径向往复的 $\oint p_r\,\mathrm{d}r$ 等于两倍的单程积分。给定材料的系数 $\sqrt{2m}/(2\pi\hbar)$ 对应只积分了 $p_r>0$ 的半区，因而少一倍。

### 对角量子数求和

准经典下相邻的 $l$ 对应的角动量大小相差约 $\hbar$，所以 $\sum_l$ 可换成 $\int_0^\infty \mathrm{d}M/\hbar$，没有因子 $2l+1$。交换积分次序后，在固定 $r$ 且 $U(r)<0$ 时，允许的最大角动量为 $M_{\max}=r\sqrt{-2mU(r)}$。令 $y=M/M_{\max}$，有

$$
\begin{aligned}
\int_0^{M_{\max}}\sqrt{-U(r)-\frac{M^2}{2mr^2}}\,\mathrm{d}M
&=M_{\max}\sqrt{-U(r)}\int_0^1\sqrt{1-y^2}\,\mathrm{d}y\\
&=\frac{\pi}{4}\,r\sqrt{2m}\,[-U(r)].
\end{aligned}
$$

因此

$$
N\simeq \frac{m}{2\hbar^2}\int_{U(r)<0}[-U(r)]\,r\,\mathrm{d}r.
$$

给定材料中的 $m/(4\hbar^2)$ 延续了径向相空间计数中少掉的因子 $2$。修正后的公式按 $(n_r,l)$ 计数，其中 $n_r$ 为径向量子数。若不同的 $(n_r,l)$ 因额外的对称性具有完全相同的能量，还需将这些重合的能级合并。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In a centrally symmetric field the number of states is not the same as the number of energy levels, on account of the degeneracy of the latter with respect to the direction of the angular momentum. The required number can be found by noting that the number of levels with a given value of the angular momentum $M$ is the same as the number of (non-degenerate) levels for a one-dimensional motion in a field with potential energy $U_{\mathrm{eff}} = U(r) + M^2 / 2m^2$ . The maximum possible value of the momentum $p_r$ for given $r$ and energies $E \leqslant 0$ is $p_r, \max = \sqrt{(-2mU_{\mathrm{eff}})}$ . The number of states (i.e., the required number of levels) is therefore

$$
\int \frac {\mathrm{d} r \mathrm{d} p _ {r}}{2 \pi \hbar} = \frac {\sqrt {(2 m)}}{2 \pi \hbar} \int \sqrt {\left(- U - \frac {M ^ {2}}{2 m r ^ {2}}\right)} \mathrm{d} r.
$$

The required total number of discrete levels is obtained from this by integration with respect to $M / \hbar$ (which replaces in the quasi-classical case the summation with respect to $l$ ), and is

$$
(m / 4 \hbar^ {2}) \int (- U) r d r.
$$

[Source: Quantum Mechanics, §48, Problem 2, English PDF p. 189.]

---
