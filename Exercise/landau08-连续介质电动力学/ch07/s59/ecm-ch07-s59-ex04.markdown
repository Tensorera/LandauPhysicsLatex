## 题面

> [中文第 8 卷 · §59 · 第 4 题 · 原书 PDF 第 274 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s59-problems.tex) / [英文第 8 卷 · §59 · 第 4 题 · 原书 PDF 第 221 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s59-problems.tex)

求半径为 $a$、电导率为 $\sigma$ 的各向同性导电球中，磁场自由衰减的最小衰减系数。衰减系数 $\gamma$ 按磁场随时间变化的因子 $e^{-\gamma t}$ 定义。仍采用高斯单位制和磁准静态近似，磁导率取为 $1$。球外无外加磁场，磁场在无穷远处趋于零。

## 解答

### 解题思路

把时间因子 $e^{-\gamma t}$ 代入磁扩散方程，就能把求衰减系数化为求径向波数 $k$ 的本征值。先用第 1 题的偶极场求出候选值，再检查所有角分布的边界条件，证明它对应最慢的衰减。

### 偶极模的衰减系数

球内磁扩散方程为 $\partial_t\mathbf H=(c^2/4\pi\sigma)\nabla^2\mathbf H$。分离出时间因子后，球内空间部分满足

$$
\nabla^2\mathbf H^{(i)}+k^2\mathbf H^{(i)}=0,
\qquad
\nabla\cdot\mathbf H^{(i)}=0,
\qquad
k^2=\frac{4\pi\sigma\gamma}{c^2}.
$$

首先排除球对称模。球对称矢量场只能沿径向，而三维无散条件为

$$
\frac1{r^2}\frac{\mathrm d}{\mathrm dr}(r^2H_r)=0.
$$

因此 $H_r=C/r^2$。球心处有限要求球内的 $C$ 为零，球面法向场的连续性也使球外的 $C$ 为零。材料中的 $r^{-1}\mathrm d(rH_r)/\mathrm dr$ 是二维柱坐标的径向散度，用于三维球时应改为上式。

对偶极模，取任意恒定矢量 $\mathbf q$，并沿用第 1 题的球内形式

$$
\mathbf H^{(i)}=\beta\nabla\times\nabla\times(f\mathbf q),
\qquad
f=\frac{\sin kr}{r}.
$$

球外仅有衰减的偶极场。若其在球面上的法向分量为 $2b\mathbf q_n$，切向分量就是 $-b\mathbf q_t$，其中 $\mathbf q_n=\mathbf n(\mathbf n\cdot\mathbf q)$、$\mathbf q_t=\mathbf q-\mathbf q_n$。由两分量的连续条件，

$$
-2\beta\frac{f'(a)}a=2b,
\qquad
\beta\left(\frac{f'(a)}a+k^2 f(a)\right)=-b.
$$

第一式加上第二式的两倍，得到 $2\beta k^2 f(a)=0$。对 $k>0$ 的非平凡模，这等价于 $\sin ka=0$。偶极模的最小正根为 $ka=\pi$。

### 验证没有更慢的模式

用球谐函数 $Y_{\ell m}$ 展开角分布，$\ell\ge1$。记 $\nabla_\Omega$ 为单位球面上的梯度，定义切向矢量 $\mathbf T_{\ell m}=\mathbf n\times\nabla_\Omega Y_{\ell m}$。对每个 $\ell,m$，无散磁场有两种独立形式。第一种为 $g(r)\mathbf T_{\ell m}$，完全沿球面切向。第二种为 $\nabla\times[g(r)\mathbf T_{\ell m}]$，可以具有径向分量。球面上的切向场可沿 $\nabla_\Omega Y_{\ell m}$ 和 $\mathbf T_{\ell m}$ 展开，而无散条件将第一类梯度方向的切向系数与径向系数联系起来，因此这两种形式覆盖了所有 $\ell\ge1$ 的无散模。

因为 $g\mathbf T_{\ell m}=\mathbf r\times\nabla(gY_{\ell m})$，且旋转生成算符 $\mathbf r\times\nabla$ 以及旋度都与拉普拉斯算符交换，两种形式的径向函数均满足

$$
g''+\frac2r g'+\left(k^2-\frac{\ell(\ell+1)}{r^2}\right)g=0.
$$

当 $k>0$ 时，正则解正比于球贝塞尔函数 $j_\ell(kr)$。球外场来自磁标势，给定 $\ell,m$ 时，衰减的势正比于 $r^{-\ell-1}Y_{\ell m}$。于是两类模式的边界条件如下。

- 对 $g\mathbf T_{\ell m}$，球外势场没有 $\mathbf T_{\ell m}$ 方向的分量，故 $g(a)=0$，即 $j_\ell(ka)=0$。
- 对 $\nabla\times(g\mathbf T_{\ell m})$，球面上法向与切向的系数分别是 $-\ell(\ell+1)g(a)/a$ 和 $-[rg(r)]'_{r=a}/a$，分别乘以 $\mathbf nY_{\ell m}$ 和 $\nabla_\Omega Y_{\ell m}$。球外势场这两个系数之比为 $-(\ell+1)$，匹配得 $a g'(a)+(\ell+1)g(a)=0$。由 $xj_\ell'(x)+(\ell+1)j_\ell(x)=xj_{\ell-1}(x)$，得到 $j_{\ell-1}(ka)=0$。

零波数时，正则径向解为 $g\propto r^\ell$，代入任一边界条件都只给出零场。对正波数，两类模式的本征条件都是某个 $j_p(ka)=0$，其中 $p$ 为非负整数。令 $u(r)=rj_p(kr)$，则 $u(0)=u(a)=0$，并满足

$$
-u''+\frac{p(p+1)}{r^2}u=k^2u.
$$

乘以 $u$ 后积分，利用两端为零的条件分部积分。又因为将 $u$ 在区间 $(0,a)$ 展开成正弦级数后，每项的波数都至少为 $\pi/a$，所以

$$
k^2
=\frac{\displaystyle\int_0^a
\left[(u')^2+\frac{p(p+1)}{r^2}u^2\right]\mathrm dr}
{\displaystyle\int_0^a u^2\,\mathrm dr}
\ge
\frac{\displaystyle\int_0^a(u')^2\,\mathrm dr}
{\displaystyle\int_0^a u^2\,\mathrm dr}
\ge\frac{\pi^2}{a^2}.
$$

当 $p=0$、$u\propto\sin(\pi r/a)$ 时取等号，这正是上面求得的 $\ell=1$ 偶极模。故最小衰减系数为

$$
\boxed{\gamma_{\min}=\frac{c^2}{4\pi\sigma}\frac{\pi^2}{a^2}
=\frac{\pi c^2}{4\sigma a^2}.}
$$

$c^2/(4\pi\sigma)$ 是磁扩散系数，量纲为长度平方除以时间，因此这里的半径因子必须为 $a^{-2}$。英文对照中分母的 $a^3$ 与本征条件及量纲均不相符。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution. The solutions of equations (58.10) for a sphere include functions with various symmetries. The most symmetrical solution is that which is defined by an arbitrary constant scalar. This solution is inapplicable, however, for the following reason: it would be spherically symmetrical $(H = H_{s}(r))$ and would have to be $H = \text{constant} / r$ in order to satisfy the equation $\operatorname{div} \mathbf{H} = (1 / r)\partial (rH) / \partial r = 0$ , which is valid both outside and inside the sphere; but this function is not finite at the centre of the sphere.

The least value of $\gamma$ corresponds to one of the solutions defined by an arbitrary constant vector. The form of these solutions is evidently the same as has been found in Problem 1, the only difference being that the constant term in the field $\mathbf{H}^{(s)}$ must be omitted so as to have $\mathbf{H} = 0$ at infinity. The quantity $k$ is now real ( $= \sqrt{(4\pi\sigma / c^2)}$ ), and the vector $\mathbf{H}$ is an arbitrary constant vector. From the boundary condition $\mathbf{H}^{(i)} = \mathbf{H}^{(d)}$ at $r = a$ we obtain two equations, and on eliminating $\alpha$ and $\beta$ we find $\sin ka = 0$ . The smallest non-zero root of this equation is $ka = \pi$ , and so the smallest value of $\gamma$ is $\gamma_1 = \pi c^2 / 4\sigma a^3$ .

---
