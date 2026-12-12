## 题面

> [中文第 7 卷 · §25 · 第 7 题 · 原书 PDF 第 131 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex) / [英文第 7 卷 · §25 · 第 7 题 · 原书 PDF 第 127 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex)

确定四边简支、边长分别为 $a$ 和 $b$ 的矩形薄板的固有频率和振型。

## 解答

### 解题思路

简支边上的挠度和法向弯矩都为零。沿两条边分别选取正弦驻波，它们的乘积能同时满足四边的条件；再利用这个乘积是平面拉普拉斯算符的本征函数，求出弯曲振动频率。

### 薄板方程与简支条件

取板的边沿 $x,y$ 轴，区域为 $0\le x\le a$、$0\le y\le b$。设板厚为 $h$，$\zeta(x,y,t)$ 为中面挠度，$\rho$ 为质量密度，$E$ 为杨氏模量，$\sigma$ 为泊松比。均匀各向同性薄板的弯曲刚度和自由振动方程为

$$
D=\frac{Eh^3}{12(1-\sigma^2)},\qquad
\rho h\,\zeta_{tt}+D\Delta^2\zeta=0,\qquad
\Delta=\partial_x^2+\partial_y^2.
$$

在平行于 $y$ 轴的简支边上，$\zeta=0$，法向弯矩 $M_x=-D(\zeta_{xx}+\sigma\zeta_{yy})$ 也为零。由于挠度沿整条边恒为零，沿边的二阶导数 $\zeta_{yy}$ 为零，故弯矩条件化为 $\zeta_{xx}=0$。在平行于 $x$ 轴的简支边上，用 $M_y=-D(\zeta_{yy}+\sigma\zeta_{xx})$ 同样得到 $\zeta_{yy}=0$。边界条件合写为

$$
\begin{aligned}
x=0,a &:\qquad \zeta=0,\quad \zeta_{xx}=0,\\
y=0,b &:\qquad \zeta=0,\quad \zeta_{yy}=0.
\end{aligned}
$$

### 振型与固有频率

令 $\zeta=\zeta_0(x,y)\cos(\omega t+\alpha)$，则 $D\Delta^2\zeta_0=\rho h\,\omega^2\zeta_0$。取双正弦振型

$$
\zeta_{0,mn}(x,y)=A_{mn}\sin\frac{m\pi x}{a}\sin\frac{n\pi y}{b},
\qquad m,n=1,2,\ldots .
$$

它在四边的挠度为零，法向二阶导数也是挠度的常数倍，因而同时为零。这组双正弦函数构成矩形区域的傅里叶正弦基。令 $Q_{mn}=(m\pi/a)^2+(n\pi/b)^2$，则 $\Delta\zeta_{0,mn}=-Q_{mn}\zeta_{0,mn}$，从而 $\Delta^2\zeta_{0,mn}=Q_{mn}^2\zeta_{0,mn}$。代回振动方程，取角频率的正根，得到

$$
\boxed{
\omega_{mn}
=\sqrt{\frac{D}{\rho h}}\,Q_{mn}
=h\sqrt{\frac{E}{12\rho(1-\sigma^2)}}\,\pi^2
\left(\frac{m^2}{a^2}+\frac{n^2}{b^2}\right)
}.
$$

基频对应 $m=n=1$。若不同的指标对给出同一个 $Q_{mn}$，相应振型具有相同的固有频率，可在这一频率下线性叠加。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Equation (25.6), on substituting $\zeta = \zeta_{0}(x, y) \cos(\omega t + \alpha)$ , becomes

$$
\triangle^ {2} \zeta_ {0} - \kappa^ {4} \zeta_ {0} = 0,
$$

where $\kappa^4 = 12\rho (1 - \sigma^2)\omega^2 / Eh^2$ . We take the co-ordinate axes along the sides of the plate. The boundary conditions (12.11) become $\zeta = \partial^2\zeta /\partial x^2 = 0$ for $x = 0$ and $a$ ,

$$
\zeta = \partial^ {2} \zeta / \partial y ^ {2} = 0
$$

for $y = 0$ and $b$ . The solution which satisfies these conditions is

$$
\zeta_ {0} = A \sin (m \pi x / a) \sin (n \pi y / b),
$$

where m and n are integers. The frequencies are given by

$$
\omega = h \sqrt {\frac {E}{1 2 \rho (1 - \sigma^ {2})}} \pi^ {2} \left[ \frac {m ^ {2}}{a ^ {2}} + \frac {n ^ {2}}{b ^ {2}} \right].
$$

---
