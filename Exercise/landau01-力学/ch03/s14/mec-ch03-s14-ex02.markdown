## 题面

> [中文第 1 卷 · §14 · 第 2 题 · 原书 PDF 第 48 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch03-ex-s14-problems.tex) / [英文第 1 卷 · §14 · 第 2 题 · 原书 PDF 第 61 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch03-ex-s14-problems.tex)

一个顶角为 $2\alpha$ 的圆锥竖直放置，顶点向下。质点在重力场中沿圆锥表面运动。试积分它的运动方程。

## 解答

### 解题思路

用质点到锥顶的距离 $r$ 和绕竖直轴的方位角 $\varphi$ 描述位置。先由竖直角动量写出 $\dot\varphi$，便可把方位运动的动能并入径向有效势。

### 运动积分

取锥顶为原点、竖直向上为极轴。上伸锥面的半顶角满足 $0<\alpha<\pi/2$，质点高度为 $r\cos\alpha$，到轴的距离为 $r\sin\alpha$。因此

$$
L=\frac m2\bigl(\dot r^2+r^2\sin^2\alpha\,\dot\varphi^2\bigr)
-mgr\cos\alpha.
$$

由 $\varphi$ 的循环性及能量守恒，

$$
\begin{aligned}
M_z&=mr^2\sin^2\alpha\,\dot\varphi,\\
E&=\frac m2\dot r^2+U_{\mathrm{eff}}(r),&
U_{\mathrm{eff}}(r)&=\frac{M_z^2}{2mr^2\sin^2\alpha}+mgr\cos\alpha.
\end{aligned}
$$

在 $r$ 单调变化的区段取 $s=\operatorname{sgn}\dot r$。解出 $\dot r$，并将 $\dot\varphi$ 乘以 $\mathrm dt/\mathrm dr$，得到

$$
\begin{aligned}
t-t_0&=s\int_{r_0}^{r}
\frac{\mathrm d\rho}{\sqrt{2[E-U_{\mathrm{eff}}(\rho)]/m}},\\
\varphi-\varphi_0&=\frac{sM_z}{\sqrt{2m}\sin^2\alpha}
\int_{r_0}^{r}
\frac{\mathrm d\rho}{\rho^2\sqrt{E-U_{\mathrm{eff}}(\rho)}}.
\end{aligned}
$$

### 转折圆与特殊运动

设 $A=M_z^2/(2m\sin^2\alpha)$、$B=mg\cos\alpha$。当 $M_z\ne0$ 时，$U_{\mathrm{eff}}=A/r^2+Br$ 在 $r\to0$ 和 $r\to\infty$ 时均趋于无穷大，并在 $r_c=(2A/B)^{1/3}$ 处有唯一极小值。因此当 $E>U_{\mathrm{eff}}(r_c)$ 时，转折方程

$$
Br^3-Er^2+A=0
$$

恰有两个正根。它们确定锥面上两个水平圆，$r$ 在两根间往返，每到一个转折点便反转 $s$。当 $E=U_{\mathrm{eff}}(r_c)$ 时，质点沿 $r=r_c$ 的水平圆匀速转动。

当 $M_z=0$ 时，质点在 $r>0$ 的区段沿一条母线运动。此时径向方程直接给出

$$
r(t)=r_0+\dot r_0(t-t_0)-\frac12g\cos\alpha\,(t-t_0)^2.
$$

这个解适用到锥顶。锥顶是约束面的奇点，到达后的运动取决于怎样规定质点与锥顶的相互作用。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In spherical co-ordinates, with the origin at the vertex of the cone and the polar axis vertically upwards, the Lagrangian is $\frac{1}{2}m(r^{2}+r^{2}\phi^{2}\sin^{2}\alpha)-mgr\cos\alpha$ . The coordinate $\phi$ is cyclic, and $M_{z}=mr^{2}\phi\sin^{2}\alpha$ is again conserved. The energy is

$$
E = \frac {1}{2} m \dot {r} ^ {2} + \frac {1}{2} M _ {z} ^ {2 /} m r ^ {2} \sin^ {2} x + m g r \cos \alpha .
$$

By the same method as in Problem 1, we find

$$
\begin{array}{r l} t & = \int \frac {\mathrm{d} r}{\sqrt [ 4 ]{\left\{2 \left[ E - U _ {\text {eff}} (r) \right] m _ {j} ^ {2} \right.}}, \\ \phi & = - \frac {M _ {z}}{\sqrt [ 4 ]{(2 m) \sin^ {2} x}} \int \frac {\mathrm{d} r}{r ^ {2} \sqrt [ 4 ]{\left[ E - U _ {\text {eff}} (r) \right]}}, \\ U _ {\text {eff}} (r) & = \frac {M _ {z} ^ {2}}{2 m r ^ {2} \sin^ {2} x} + m g r \cos x. \end{array}
$$

The condition $E = U_{\mathrm{eff}}(r)$ is (if $M_{\varepsilon} \neq 0$ ) a cubic equation for $r$ , having two positive roots; these define two horizontal circles on the cone, between which the path lies.

[Source: Mechanics, §14, Problem 2, English PDF p. 61.]

---
