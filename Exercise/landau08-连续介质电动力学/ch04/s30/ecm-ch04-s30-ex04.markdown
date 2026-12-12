## 题面

> [中文第 8 卷 · §30 · 第 4 题 · 原书 PDF 第 162 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s30-problems.tex) / [英文第 8 卷 · §30 · 第 4 题 · 原书 PDF 第 126 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s30-problems.tex)

从局限在有限区域内的恒定电流的矢势积分公式 (30.12) 出发，推导距电流分布很远处的磁偶极矢势公式 (30.16)。本节第 1—4 题均假定处处 $\mu=1$，采用高斯单位制。

## 解答

### 解题思路

把矢势积分中的距离倒数按源点坐标展开。先用稳恒电流的无散条件证明 $1/R_0$ 项为零，再用同一个条件把 $1/R_0^2$ 项中的电流矩写成反对称形式，从而认出磁偶极矩。

### 展开远场矢势

在电流区域内选取原点，令 $\boldsymbol x$ 指向源点，$\boldsymbol R_0$ 指向观察点，$R_0=|\boldsymbol R_0|$。设电流分布的尺度为 $d$，当 $R_0\gg d$ 时，式 (30.12) 给出

$$
\boldsymbol A(\boldsymbol R_0)
=\frac1c\int\frac{\boldsymbol j(\boldsymbol x)}{|\boldsymbol R_0-\boldsymbol x|}\,\mathrm dV,
\qquad
\frac1{|\boldsymbol R_0-\boldsymbol x|}
=\frac1{R_0}+\frac{\boldsymbol R_0\cdot\boldsymbol x}{R_0^3}
+O\!\left(\frac{d^2}{R_0^3}\right).
$$

稳恒电流满足 $\boldsymbol\nabla\cdot\boldsymbol j=0$。取一个包围全部电流的积分区域，使边界位于电流区域之外。由 $\boldsymbol\nabla\cdot(x_i\boldsymbol j)=j_i$ 及散度定理，有

$$
\int j_i\,\mathrm dV
=\int\boldsymbol\nabla\cdot(x_i\boldsymbol j)\,\mathrm dV
=\oint x_i\boldsymbol j\cdot\mathrm d\boldsymbol S=0.
$$

于是远场展开的首个可能非零项是

$$
A_i=\frac{R_{0k}}{cR_0^3}\int x_kj_i\,\mathrm dV+O(R_0^{-3}),
$$

其中重复指标 $k$ 求和，余项的系数由固定的电流分布决定。

### 将反对称电流矩写成磁偶极矩

对 $\boldsymbol\nabla\cdot(x_ix_k\boldsymbol j)$ 再用散度定理，得到

$$
0=\int\boldsymbol\nabla\cdot(x_ix_k\boldsymbol j)\,\mathrm dV
=\int(x_kj_i+x_ij_k)\,\mathrm dV.
$$

因此一阶电流矩的对称部分为零，矢势的偶极项为

$$
A_i^{\rm dip}
=\frac{R_{0k}}{2cR_0^3}
\int(x_kj_i-x_ij_k)\,\mathrm dV.
$$

定义磁偶极矩 $\boldsymbol m=(1/2c)\int\boldsymbol x\times\boldsymbol j\,\mathrm dV$。利用

$$
(\boldsymbol x\times\boldsymbol j)\times\boldsymbol R_0
=\boldsymbol j\,(\boldsymbol x\cdot\boldsymbol R_0)
-\boldsymbol x\,(\boldsymbol j\cdot\boldsymbol R_0),
$$

得到式 (30.16) 的矢量形式

$$
\boldsymbol A(\boldsymbol R_0)
=\frac{\boldsymbol m\times\boldsymbol R_0}{R_0^3}+O(R_0^{-3}).
$$

偶极项随距离按 $R_0^{-2}$ 衰减。移动坐标原点时，$\boldsymbol m$ 的改变量正比于 $\int\boldsymbol j\,\mathrm dV$，故磁偶极矩与原点选择无关。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We write $\mathbf{R} = \mathbf{R}_0 - \mathbf{r}$ , where $\mathbf{R}_0$ and $\mathbf{r}$ are the radius vectors from the origin (situated somewhere among the currents) to the point considered and to the volume element $dV$ respectively. Expanding the integrand in powers of r and using the fact that $\int j\,dV\equiv0$ , we have $A_{j}\cong(R_{k}/cR^{3})\int x_{k}j_{i}\,dV$ . The suffix 0 to R is omitted. Integrating by parts the identity $\int x_{i}x_{k}\,div\,j\,dV=0$ gives $\int(j_{i}x_{k}+j_{k}x_{i})\,dV=0$ . Hence we can write

<!-- Source PDF p. 127 -->

$$
A _ {i} = (R _ {k} / 2 c R ^ {3}) \int (x _ {k} j _ {i} - x _ {i} j _ {k}) \mathrm{d} V,
$$

which agrees with (30.16).

<!-- Source footnote, PDF p. 125 -->
‡ In Problems 1–4, μ = 1.

---
