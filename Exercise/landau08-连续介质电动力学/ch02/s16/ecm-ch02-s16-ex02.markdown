## 题面

> [中文第 8 卷 · §16 · 第 2 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s16-problems.tex) / [英文第 8 卷 · §16 · 第 2 题 · 原书 PDF 第 81 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s16-problems.tex)

求各向同性固体介电球在真空中的均匀外电场内发生的小形变。求形状改变时取球的总体积不变，体积变化另由第 12 节第 1 题处理。采用高斯单位制。

## 解答

### 解题思路

均匀外场选定了一条对称轴，最低阶形变由沿场和垂直于场的半轴之差描述。电场一方面随退极化系数的变化改变自由能，另一方面通过应变改变介电常量。先在均匀应变模型下把这两项与剪切弹性能一起极小化，再看自由表面的弹性边界条件如何影响结果。

### 定体积椭球的均匀应变解

设原球半径为 $R$、体积为 $V=4\pi R^3/3$，外场沿 $x$ 轴，大小为 $E_0$。形变后的轴向半轴为 $a$，两个横向半轴均为 $b$。定义 $\delta=(a-b)/R$，记剪切模量为 $\mu$。在均匀应变模型中，一阶定体积条件是 $u_{xx}+2u_{yy}=0$，而 $u_{xx}-u_{yy}=\delta$。所以

$$
u_{xx}=\frac{2\delta}{3},\qquad
u_{yy}=u_{zz}=-\frac{\delta}{3},\qquad
F_{\mathrm{el}}=\mu V\sum_{i,k}u_{ik}^2
=\frac23\mu V\delta^2.
$$

记无应变时的介电常量为 $\varepsilon_0$，介电张量随应变的一阶变化中，$a_1$ 是乘在 $u_{ik}$ 前的系数，另一项与应变的迹成正比。这里应变的迹为零，故 $\varepsilon^{(x)}=\varepsilon_0+2a_1\delta/3$。均匀外场下，沿椭球轴的内场为 $E_0/[1+n(\varepsilon^{(x)}-1)]$，$n$ 为轴向退极化系数。电自由能等于感应偶极矩与外场乘积的负一半，即

$$
F_{\mathrm e}=-\frac{VE_0^2}{8\pi}
\frac{\varepsilon^{(x)}-1}{1+n(\varepsilon^{(x)}-1)}.
$$

轴向退极化系数的积分及其一阶展开为

$$
\begin{aligned}
n
&=\frac{ab^2}{2}\int_0^\infty
\frac{\mathrm d\xi}{(\xi+a^2)^{3/2}(\xi+b^2)}\\
&=\frac12\int_0^\infty
\frac{\mathrm dt}{(1+t)^{5/2}}
\left[1-\frac{4\delta}{3(1+t)}\right]+O(\delta^2)
=\frac13-\frac{4\delta}{15}+O(\delta^2).
\end{aligned}
$$

这里用了 $t=\xi/R^2$ 和 $ab^2=R^3$，并将 $a^2/R^2$、$b^2/R^2$ 分别展开为 $1+4\delta/3$ 和 $1-2\delta/3$。令 $\chi=\varepsilon_0-1$，则 $F_{\mathrm e}$ 中分式在 $\delta=0$ 处的导数为

$$
\left.
\frac{\mathrm d}{\mathrm d\delta}
\frac{\varepsilon^{(x)}-1}{1+n(\varepsilon^{(x)}-1)}
\right|_{\delta=0}
=
\frac{2a_1/3+4\chi^2/15}{(1+\chi/3)^2}.
$$

在总自由能中保留弹性能的二次项和电自由能的一次项，令 $\mathrm d(F_{\mathrm{el}}+F_{\mathrm e})/\mathrm d\delta=0$，得原解所列的均匀应变结果

$$
\boxed{
\left.\frac{a-b}{R}\right|_{\text{均匀应变}}
=\frac{9 E_0^2}{40\pi\mu}
\frac{(\varepsilon_0-1)^2+5a_1/2}{(\varepsilon_0+2)^2}
}.
$$

正值表示沿电场伸长，负值表示沿电场缩短。在这个模型中，若 $a_1/(\varepsilon_0+2)^2\to 0$，则 $\varepsilon_0\to\infty$ 时，结果趋于 $9E_0^2/(40\pi\mu)$。

### 自由表面的线弹性解

原解的弹性能对应整个球内的均匀应变。若把题面理解为自由表面的圆球，仅固定总体积，球内还可以出现非均匀位移。此时需要逐点满足表面应力条件，总体积约束可由均匀压力实现。

在 $E_0^2$ 阶，用未变形球求电应力即可。记球内场大小为 $U=3E_0/(\varepsilon_0+2)$，$\theta$ 为与外场的夹角，$P_2(\cos\theta)=(3\cos^2\theta-1)/2$。球面外侧的真空场分量为 $\varepsilon_0 U\cos\theta$ 和 $-U\sin\theta$。真空应力减去球内通常的介电麦克斯韦应力后，切向分量相消，法向分量为

$$
\frac{U^2}{8\pi}\left(\chi+\chi^2\cos^2\theta\right).
$$

其中改变形状的部分是法向应力 $tP_2(\cos\theta)$，$t=\chi^2 U^2/(12\pi)$。此外，电致伸缩的 $a_1$ 项给弹性应力增加一项所需补偿的均匀张量 $a_1 U^2\hat{\mathbf x}\hat{\mathbf x}/(8\pi)$。它的无迹部分可由均匀应变平衡，给出 $u_{xx}-u_{yy}=a_1 U^2/(16\pi\mu)$。各向同性的应力项由体积约束处理。

对剩下的法向载荷 $tP_2$，设 $\lambda_{\mathrm L}$ 为第一拉梅常量，取球心处正则的轴对称位移

$$
u_r=(Ar+Br^3)P_2,\qquad
u_\theta=(Ar/2+Dr^3)\partial_\theta P_2.
$$

代入无体力的纳维方程 $\mu\nabla^2\mathbf u+(\lambda_{\mathrm L}+\mu)\nabla(\nabla\cdot\mathbf u)=0$，三次项满足 $(5\lambda_{\mathrm L}+7\mu)B=6\lambda_{\mathrm L}D$。令 $B=6\lambda_{\mathrm L}H$、$D=(5\lambda_{\mathrm L}+7\mu)H$。由线弹性应力公式，表面切向应力为零、法向应力为 $tP_2$ 分别给出

$$
A+(16\lambda_{\mathrm L}+14\mu)HR^2=0,\qquad
\mu(2A-6\lambda_{\mathrm L}HR^2)=t.
$$

于是表面径向位移为 $u_r(R,\theta)=wP_2(\cos\theta)$，其中

$$
\frac{w}{R}=A+BR^2
=\frac{t}{\mu}\frac{5\lambda_{\mathrm L}+7\mu}{19\lambda_{\mathrm L}+14\mu}.
$$

极点与赤道的 $P_2$ 值分别为 $1$ 和 $-1/2$，故这项对 $(a-b)/R$ 的贡献为 $3w/(2R)$。加上 $a_1$ 项，得自由表面结果

$$
\boxed{
\left.\frac{a-b}{R}\right|_{\text{自由表面}}
=\frac{U^2}{8\pi\mu}
\left[
\frac{5\lambda_{\mathrm L}+7\mu}{19\lambda_{\mathrm L}+14\mu}
(\varepsilon_0-1)^2+\frac{a_1}{2}
\right]
}.
$$

这项 $P_2$ 形变在整个球面上的平均径向位移为零，满足一阶总体积不变。若材料还满足局部不可压缩，取 $\lambda_{\mathrm L}\to\infty$，方括号内 $(\varepsilon_0-1)^2$ 的系数为 $5/19$。均匀应变模型给这个系数的值为 $1/5$，差别来自法向电载荷所激发的非均匀弹性位移。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As in §5, Problem 4. In determining the change in shape, we assume the volume of the sphere to be unchanged.‡ The elastic part of the free energy is given by the same expression as in §5, Problem 4. The electric part is given by (8.9):

$$
- \frac {1}{2} \mathcal {P} \cdot \mathfrak {E} = - \frac {V}{8 \pi} \frac {\varepsilon^ {(x)} - 1}{1 + n (\varepsilon^ {(x)} - 1)} \mathfrak {E} ^ {2},
$$

and the permittivity in the $x$ -direction is, by (16.1), $\varepsilon^{(x)} = \varepsilon_0 + a_1u_{xx} = \varepsilon_0 + \frac{2}{3} a_1(u_{xx} - u_{yy}) = \varepsilon_0 + \frac{2}{3} a_1(a - b) / R$ . From the condition that the total free energy be a minimum we find (since the quantity concerned is small)

$$
\frac {a - b}{R} = \frac {9 \mathbb {E} ^ {2}}{4 0 \pi \mu} \frac {(\varepsilon_ {0} - 1) ^ {2} + 5 a _ {1} / 2}{(\varepsilon_ {0} + 2) ^ {2}}.
$$

For $\varepsilon_0\to \infty$ this tends to the value for a conducting sphere.

---
