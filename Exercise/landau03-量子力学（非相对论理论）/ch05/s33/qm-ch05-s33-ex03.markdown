## 题面

> [中文第 3 卷 · §33 · 第 3 题 · 原书 PDF 第 115 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch05-ex-s33-problems.tex) / [英文第 3 卷 · §33 · 第 3 题 · 原书 PDF 第 125 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch05-ex-s33-problems.tex)

在半径固定为 $a$ 的球对称方势阱中，$r<a$ 时 $U(r)=-U_0$，$r>a$ 时 $U(r)=0$。从浅阱开始逐渐增大阱深 $U_0$，求不同轨道角动量量子数 $l$ 的束缚能级先后出现的次序。

## 解答

### 解题思路

比较能级的出现次序，就是比较它们各自达到连续谱下缘 $E=0$ 时的临界阱深。此时阱外径向解是幂函数，可以直接写出它在阱边的对数导数，再把匹配条件化为贝塞尔函数的零点条件。

### 推导零能阈值条件

设粒子质量为 $m$，$R_l(r)$ 为轨道角动量 $l$ 的径向波函数。阱外 $E=0$ 的径向方程为

$$
R_l''+\frac2r R_l'-\frac{l(l+1)}{r^2}R_l=0.
$$

其两个幂次解为 $r^l$ 和 $r^{-l-1}$。由负能束缚态取 $E\to0^-$，应选后者。因此，以英文 OCR 中的 $r^{-l+1}$ 代入会给出错误的阱边条件。对 $l=0$，阱外 $R_0\propto1/r$ 在阈值处尚不可归一化。对 $l\ge1$，阱外归一化积分 $\int_a^\infty r^{-2l}\,dr$ 收敛，零能解在临界深度可以归一化。超过各自的临界深度后，能级进入 $E<0$。增大 $U_0$ 会降低哈密顿量在阱内的势能，因此同一径向能级随阱深增加而下移。

在 $r=a$ 处匹配 $R_l$ 和 $R_l'$。由于阱外的 $r^{l+1}R_l$ 为常数，阱内解必须满足

$$
\left.\frac{d}{dr}\bigl(r^{l+1}R_l\bigr)\right|_{r=a}=0.
$$

阱内的正则解为 $R_l(r)\propto j_l(kr)$，其中 $k=\sqrt{2mU_0}/\hbar$。令 $x=ka$，对 $l\ge1$ 使用球贝塞尔函数的递推关系，

$$
\frac{d}{dx}\bigl(x^{l+1}j_l(x)\bigr)
=x^{l+1}j_{l-1}(x).
$$

因此 $l\ge1$ 时阈值由 $j_{l-1}(x)=0$ 决定，也就是 $J_{l-1/2}(x)=0$。对 $l=0$，$rR_0$ 正比于 $\sin(kr)$，所以阈值方程直接化为 $\cos x=0$。

### 按临界阱深排序

对每个 $l$，依次取阈值方程的正根。它们对应阱内径向节点数 $0,1,2,\ldots$，所以可依次标为 $1,2,3,\ldots$。每根所对应的临界阱深为 $U_{0,\mathrm c}=\hbar^2x^2/(2ma^2)$。对 $l\ge1$，这些根正是前题 $l-1$ 的硬壁零点。对 $l=0$，取 $x=(n-\frac12)\pi$。

| 能级 | $1\mathrm{s}$ | $1\mathrm{p}$ | $1\mathrm{d}$ | $2\mathrm{s}$ | $1\mathrm{f}$ | $2\mathrm{p}$ |
|---|---:|---:|---:|---:|---:|---:|
| 阈值 $x$ | 1.571 | 3.142 | 4.493 | 4.712 | 5.763 | 6.283 |

| 能级 | $1\mathrm{g}$ | $2\mathrm{d}$ | $3\mathrm{s}$ | $1\mathrm{h}$ | $2\mathrm{f}$ |
|---|---:|---:|---:|---:|---:|
| 阈值 $x$ | 6.988 | 7.725 | 7.854 | 8.183 | 9.095 |

故随着 $U_0$ 增大，各能级的出现次序为

$$
\boxed{
1\mathrm{s},\ 1\mathrm{p},\ 1\mathrm{d},\ 2\mathrm{s},\
1\mathrm{f},\ 2\mathrm{p},\ 1\mathrm{g},\ 2\mathrm{d},\
3\mathrm{s},\ 1\mathrm{h},\ 2\mathrm{f},\ \ldots
}
$$

与前题的深阱能量排序相比，最先交换位置的是 $3\mathrm{s}$ 与 $1\mathrm{h}$。例如 $3\mathrm{s}$ 的阈值 $x=5\pi/2$ 小于 $1\mathrm{h}$ 的阈值 $x\simeq8.183$，但在硬壁极限中，$3\mathrm{s}$ 的零点 $3\pi$ 大于 $1\mathrm{h}$ 的零点 $x\simeq9.356$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When it first appears, each new level has energy E = 0. The corresponding wave function in the region outside the well, which vanishes as $r \rightarrow \infty$ , is

$$
R _ {l} = \text { constant } \times r ^ {- l + 1}
$$

(the solution of equation (33.3) with $k = 0$ ). From the continuity of $R_{l}$ and $R_{l}'$ at the boundary of the well it follows, in particular, that the derivative $(r^{l+1}R_{l})'$ is continuous, and so we have the following condition for the wave function within the well:

$$
(r ^ {i + 1} R _ {i}) ^ {\prime} = 0 \quad \text {   for   } \quad r = a.
$$

This is equivalent to the condition for the function $R_{t-1}$ to vanish and, from (33.10), we obtain the equation

$$
J _ {l - 1 / 2} (a \sqrt {} (2 m L _ {0}) _ {j} h) = 0;
$$

for l = 0 the function $J_{l-1/2}$ must be replaced by the cosine. This gives the following order of appearance of new levels as $U_{0}$ increases:

$$
1 s, 1 p, 1 d, 2 s, 1 f, 2 p, 1 g, 2 d, 3 s, 1 h, 2 f, \dots .
$$

It may be noted that differences from the order of levels in a deep well occur only for comparatively high levels.

Original footnotes

According to (33.7) and (33.8) we have $(r^{-l}R_{l})' = r^{-l}R_{l + 1}$ . Since the equation (33.3) is unaltered when $l$ is replaced by $-l - 1$ , we also have $(r^{l + 1}R_{-l - 1})' = r^{l + 1}R_{-l}$ . Finally, since the functions $R_{-l}$ and $R_{l - 1}$ satisfy the same equation, we obtain $(r^{l + 1}R_{l})' = r^{l + 1}R_{l - 1}$ , the formula used in the text.

[Source: Quantum Mechanics, §33, Problem 3, English PDF p. 125.]

---
