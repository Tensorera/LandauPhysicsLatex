## 题面

> [中文第 3 卷 · §78 · 第 1 题 · 原书 PDF 第 292 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s78-problems.tex) / [英文第 3 卷 · §78 · 第 1 题 · 原书 PDF 第 316 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s78-problems.tex)

在固定两质子、核间距为 $R$ 的条件下，用椭圆坐标分离氢分子离子 $\mathrm H_2^+$ 的电子薛定谔方程。采用原子单位。

## 解答

### 解题思路

用电子到两核的距离之和与距离之差作为坐标，两中心库仑势的分母就会含有 $\xi^2-\eta^2$，正好能与拉普拉斯算符中的同一因子一起消去。先利用绕核轴的旋转对称性分离方位角，再把剩余方程整理成只依赖 $\xi$ 和只依赖 $\eta$ 的两部分。

### 写出椭圆坐标下的电子方程

令两核位于 $z=\pm R/2$，电子到正、负两个焦点的距离依次为 $r_1,r_2$。定义长旋转椭球坐标

$$
\xi=\frac{r_1+r_2}{R},\qquad
\eta=\frac{r_2-r_1}{R},
\qquad
1\le\xi<\infty,\qquad -1\le\eta\le1,
$$

第三个坐标 $\varphi$ 是绕核轴的方位角。若 $\rho$ 为到核轴的距离，则

$$
z=\frac R2\xi\eta,\qquad
\rho=\frac R2\sqrt{(\xi^2-1)(1-\eta^2)}.
$$

由这些关系计算坐标线元的尺度因子，得

$$
h_\xi=\frac R2\sqrt{\frac{\xi^2-\eta^2}{\xi^2-1}},\qquad
h_\eta=\frac R2\sqrt{\frac{\xi^2-\eta^2}{1-\eta^2}},\qquad
h_\varphi=\rho.
$$

将它们代入正交曲线坐标的拉普拉斯公式，有

$$
\nabla^2=
\frac{4}{R^2(\xi^2-\eta^2)}
\left\{
\partial_\xi\!\left[(\xi^2-1)\partial_\xi\right]
+\partial_\eta\!\left[(1-\eta^2)\partial_\eta\right]
\right\}
+\frac{4}{R^2(\xi^2-1)(1-\eta^2)}\,\partial_\varphi^2.
$$

方位角项的系数就是 $1/\rho^2$，因此分子上必须有因子 $4$。体系由两个质子和一个电子组成，电荷为 $+|e|$，所以英文题面中的 $\mathrm H_2^-$ 应为 $\mathrm H_2^+$。

记 $E$ 为固定核距下的电子本征能。原子单位下的薛定谔方程及库仑势所需的组合为

$$
\nabla^2\psi+2\left(E+\frac1{r_1}+\frac1{r_2}\right)\psi=0,
\qquad
\frac1{r_1}+\frac1{r_2}=\frac{4\xi}{R(\xi^2-\eta^2)}.
$$

若要计入核间排斥，只需在求得的电子能量上加 $1/R$。

### 分离方位角与两个椭圆坐标

取 $\psi=X(\xi)Y(\eta)e^{i\Lambda\varphi}$。波函数对 $\varphi$ 单值，故 $\Lambda$ 为整数。将乘积形式代入方程，乘以 $R^2(\xi^2-\eta^2)/(4\psi)$，再用恒等式

$$
\frac{\xi^2-\eta^2}{(\xi^2-1)(1-\eta^2)}
=\frac{1}{\xi^2-1}+\frac{1}{1-\eta^2},
$$

整理得

$$
\begin{aligned}
0={}&
\frac{1}{X}\frac{\mathrm d}{\mathrm d\xi}
\left[(\xi^2-1)\frac{\mathrm dX}{\mathrm d\xi}\right]
+\frac{ER^2}{2}\xi^2+2R\xi-\frac{\Lambda^2}{\xi^2-1}\\
&+\frac{1}{Y}\frac{\mathrm d}{\mathrm d\eta}
\left[(1-\eta^2)\frac{\mathrm dY}{\mathrm d\eta}\right]
-\frac{ER^2}{2}\eta^2-\frac{\Lambda^2}{1-\eta^2}.
\end{aligned}
$$

第一行只依赖 $\xi$，第二行只依赖 $\eta$。令它们分别等于 $-A$ 和 $A$，便得到两个常微分方程

$$
\frac{\mathrm d}{\mathrm d\xi}
\left[(\xi^2-1)\frac{\mathrm d X}{\mathrm d\xi}\right]
+\left(\frac{ER^2}{2}\xi^2+2R\xi+A-\frac{\Lambda^2}{\xi^2-1}\right)X=0,
$$

$$
\frac{\mathrm d}{\mathrm d\eta}
\left[(1-\eta^2)\frac{\mathrm d Y}{\mathrm d\eta}\right]
+\left(-\frac{ER^2}{2}\eta^2-A-\frac{\Lambda^2}{1-\eta^2}\right)Y=0.
$$

能量项中的 $R^2$ 来自消去拉普拉斯算符公共因子的步骤，中文材料中的 $ER$ 少了一个 $R$。对束缚态，要求端点处的波函数正则，并要求 $X$ 在 $\xi\to\infty$ 时衰减。这些条件共同确定 $E$ 和分离参数 $A$。电子谱项可用 $|\Lambda|$ 和两个椭圆量子数 $n_\xi,n_\eta$ 标记，后两者分别数出 $X$ 和 $Y$ 在各自区间内部的节点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Schrödinger's equation for an electron in the field of two protons at rest is (using atomic units)

$$
\triangle \psi + 2 \left(E + \frac {1}{r _ {1}} + \frac {1}{r _ {2}}\right) \psi = 0
$$

The elliptic coordinates $\xi, \eta$ are defined by

$$
\xi = (r _ {1} + r _ {2}) / R, \quad \eta = (r _ {2} - r _ {1}) / R; \quad 1 \leqslant \xi \leqslant \infty , - 1 \leqslant \eta \leqslant 1,
$$

and the third coordinate $\phi$ is the angle of rotation about an axis passing through the two nuclei at a distance $R$ apart. (See Mechanics, §48.) The Laplacian operator in these coordinates is

$$
\triangle = \frac {4}{R ^ {2} (\xi^ {2} - \eta^ {2})} \left[ \frac {\partial}{\partial \xi} (\xi^ {2} - 1) \frac {\partial}{\partial \xi} + \frac {\partial}{\partial \eta} (1 - \eta^ {2}) \frac {\partial}{\partial \eta} \right] + \frac {1}{R ^ {2} (\xi^ {2} - 1) (1 - \eta^ {2})} \frac {\partial^ {2}}{\partial \phi^ {2}}.
$$

Putting

$$
\psi = X (\xi) Y (\eta) e ^ {i \Lambda \phi},
$$

we obtain for X and Y the equations

$$
\frac {\mathrm{d}}{\mathrm{d} \xi} \biggl [ (\xi^ {2} - 1) \frac {\mathrm{d} X}{\mathrm{d} \xi} \biggr ] + \biggl (\frac {1}{2} E R ^ {2} \xi^ {2} + 2 R \xi + A - \frac {\Lambda^ {2}}{\xi^ {2} - 1} \biggr) \lambda = 0,
$$

$$
\frac {\mathrm{d}}{\mathrm{d} \eta} \biggl [ (1 - \eta^ {2}) \frac {\mathrm{d} Y}{\mathrm{d} \eta} \biggr ] + \biggl (- \frac {1}{2} E R ^ {2} \eta^ {2} - A - \frac {\Lambda^ {2}}{1 - \eta^ {2}} \biggr) Y = 0,
$$

where A is the separation parameter.

Each electron term $E(R)$ is described by three quantum numbers: $\Lambda$ , and two "elliptical quantum numbers" $n_{\xi}$ , $n_{\eta}$ which determine the number of zeros of the functions $X(\xi)$ and $Y(\eta)$ .

[Source: Quantum Mechanics, §78, Problem 1, English PDF p. 316.]

---
