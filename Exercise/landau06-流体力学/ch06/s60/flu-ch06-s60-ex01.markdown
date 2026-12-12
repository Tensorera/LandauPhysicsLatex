## 题面

> [中文第 6 卷 · §60 · 第 1 题 · 原书 PDF 第 279 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch06-ex-s60-problems.tex) / [英文第 6 卷 · §60 · 第 1 题 · 原书 PDF 第 248 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch06-ex-s60-problems.tex)

平面壁的一侧充满流体，一些粒子在流体中作布朗运动，碰到壁面便黏附在壁上。一个粒子在初始时刻距壁面 $x_0$，求经过时间 $t$ 后它已经黏附在壁上的概率。

## 解答

### 解题思路

粒子是否首先碰壁，只取决于垂直于壁面的坐标。用吸收边界求出尚在流体中的概率密度，流出流体区域的累计概率就是黏附概率。

### 吸收边界与镜像解

取壁面为 $x=0$，流体占据 $x>0$。设 $w(x,t)$ 为粒子尚未被吸收且其法向位置为 $x$ 的概率密度，$D$ 为扩散系数。扩散方程和初边值条件为

$$
\partial_t w=D\,\partial_x^2 w,
\qquad w(0,t)=0,
\qquad w(x,0)=\delta(x-x_0).
$$

在全直线上，位于 $x_0$ 的点源给出高斯扩散核。在 $-x_0$ 放置一个强度相反的镜像源，两核在 $x=0$ 恰好相消，而镜像源对 $x>0$ 的初值没有贡献。因此

$$
w(x,t)=\frac{1}{\sqrt{4\pi Dt}}
\left[
e^{-(x-x_0)^2/(4Dt)}
-e^{-(x+x_0)^2/(4Dt)}
\right].
$$

### 计算累计碰壁概率

沿 $+x$ 方向的概率流为 $-D\partial_xw$，而壁面处流体区域的外法线指向 $-x$。故每单位时间黏附在壁上的概率为

$$
\frac{\mathrm dW}{\mathrm dt}
=D\,\partial_x w(0,t)
=\frac{x_0}{\sqrt{4\pi D}\,t^{3/2}}
e^{-x_0^2/(4Dt)}.
$$

积分时用 $s$ 表示时间变量，并作代换 $y=x_0/(2\sqrt{Ds})$，得到

$$
\boxed{
W(t)=\int_0^t \frac{\mathrm dW}{\mathrm ds}\,\mathrm ds
=\frac{2}{\sqrt\pi}\int_{x_0/(2\sqrt{Dt})}^{\infty}e^{-y^2}\,\mathrm dy
=\operatorname{erfc}\!\left(\frac{x_0}{2\sqrt{Dt}}\right).
}
$$

对 $x_0>0$，$t\to0^+$ 时 $W\to0$，$t\to\infty$ 时 $W\to1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The probability distribution $w(x, t)$ (where x is the distance from the wall) is determined by the diffusion equation, with the boundary condition w = 0 for x = 0 and the initial condition $w = \delta(x - x_0)$ for t = 0. Such a solution is given by formula (52.4) when T is replaced by w, $\chi$ by D, and $w_0(x')$ in the integrand by $\delta(x' - x_0)$ . We then obtain

$$
w (x, t) = \frac {1}{2 \sqrt {(\pi D t)}} \left\{\exp [ - (x - x _ {0}) ^ {2} / 4 D t ] - \exp [ - (x + x _ {0}) ^ {2} / 4 D t ] \right\}.
$$

<!-- Source PDF p. 249 -->

The probability of adhering to the wall per unit time is given by the diffusion flux $D\partial w/\partial x$ for x = 0, and the required probability $W(t)$ over the time t is

$$
W (t) = D \int_ {0} ^ {t} [ \partial w / \partial x ] _ {x = 0} d t.
$$

Substituting for $w$ , we find

$$
W (t) = 1 - \operatorname{erf} \left[ x _ {0} / 2 \sqrt {(D t)} \right].
$$

---
