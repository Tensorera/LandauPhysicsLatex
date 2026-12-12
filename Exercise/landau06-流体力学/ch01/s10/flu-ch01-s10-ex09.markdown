## 题面

> [中文第 6 卷 · §10 · 第 9 题 · 原书 PDF 第 43 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex) / [英文第 6 卷 · §10 · 第 9 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex)

求不可压缩理想流体从平面固壁上的无穷长直缝流出时，稳态射流的形状。缝宽为 $a$。在垂直于缝的截面内，固壁位于 $y=0$，缝口为 $-a/2\le x\le a/2$，上游流体位于 $y>0$。远离壁面的上游流体趋于静止，压强为 $p_0$。以射流外部的均匀压强为零，忽略重力和表面张力。

图 5(a) 中，$B$、$B'$ 是右、左缝缘，$AB$、$A'B'$ 是两侧固壁，$BC$、$B'C'$ 是两支自由边界。图 5(b)、(c)、(d) 中的字母与图 5(a) 中的点相对应。

## 解答

### 解题思路

自由边界上的压强已知，伯努利方程便给出那里的速率；在固壁上已知的则是速度方向。取复速度的对数，把这两种条件化为直线边界，就能用共形变换求出自由面上的速度方向，再沿流线积分得到坐标。

### 建立两个复平面上的边界条件

设流体密度为 $\rho$，射流远下游的宽度为 $a_1$。由伯努利方程，自由面上有

$$
\frac12\rho v_1^2=p_0,
\qquad v_1=\sqrt{\frac{2p_0}{\rho}}.
$$

令 $q=a_1v_1$ 为沿缝单位长度的体积流率，相应的质量流率为 $Q=\rho q$。取复坐标 $z=x+\mathrm i y$，复势为 $w=\varphi+\mathrm i\psi$，于是

$$
\frac{\mathrm dw}{\mathrm dz}=v_x-\mathrm i v_y
=v e^{-\mathrm i\theta},
$$

其中 $v$ 是速率，$\theta$ 是速度方向角。固壁和接续的自由边界分别组成两条流线。取 $ABC$ 上 $\psi=0$，则 $A'B'C'$ 上 $\psi=-q$。对称性使两缝缘的速度势相等，取它们为 $\varphi=0$。沿两条边界，$\varphi$ 随流向从上游的 $-\infty$ 增至下游的 $+\infty$，因此 $w$ 平面中的流域是 $-q<\operatorname{Im}w<0$ 的无限长带形区域。

远下游速度沿 $-y$ 方向，复速度为 $\mathrm i v_1=v_1e^{\mathrm i\pi/2}$。英文材料中说明这一复速度的文字把相位写坏了，由 $v_x-\mathrm i v_y$ 的定义可直接确定相位。取对数变量

$$
\zeta=-\log\left(\frac{1}{\mathrm i v_1}
\frac{\mathrm dw}{\mathrm dz}\right)
=\ln\frac{v_1}{v}+\mathrm i\left(\frac{\pi}{2}+\theta\right).
$$

自由面上 $v=v_1$，对应 $\operatorname{Re}\zeta=0$。右壁 $AB$ 上流体向左，取 $\theta=-\pi$，对应 $\operatorname{Im}\zeta=-\pi/2$；左壁 $A'B'$ 上 $\theta=0$，对应 $\operatorname{Im}\zeta=\pi/2$。上游 $v\to0$ 对应 $\operatorname{Re}\zeta\to+\infty$。因此要把 $w$ 的无限长带形区域映到 $\operatorname{Re}\zeta>0$、$|\operatorname{Im}\zeta|<\pi/2$ 的半无限长带形区域。

### 用上半平面连接两个带形区域

取辅助复变量 $u$，使流域对应 $u$ 的上半平面。选取映射

$$
w=-\frac{q}{\pi}\log u,
\qquad 0<\arg u<\pi.
$$

这样，正实轴和负实轴分别映到 $\psi=0$ 和 $\psi=-q$。$u=1,-1$ 分别对应两缝缘 $B,B'$，$u=0$ 对应远下游的 $C,C'$，$u\to+\infty,-\infty$ 分别对应上游的 $A,A'$。

另一个映射可从半带形区域直接写成

$$
u=\mathrm i\sinh\zeta,
\qquad
\zeta=-\mathrm i\arcsin u.
$$

若 $\zeta=X+\mathrm iY$，则 $\operatorname{Im}u=\sinh X\cos Y>0$。边界 $X=0$ 映到 $-1\le u\le 1$，而 $Y=-\pi/2$ 和 $Y=\pi/2$ 分别映到 $u\ge1$ 和 $u\le-1$。反函数取与这些边界对应的分支。

### 积分得到自由边界和收缩比

在右自由面 $BC$ 上，$u$ 从 $1$ 减至 $0$，且 $\zeta=\mathrm i(\pi/2+\theta)$，因此

$$
u=-\cos\theta,\qquad
\varphi=-\frac{q}{\pi}\ln(-\cos\theta),
\qquad -\pi\le\theta<-\frac{\pi}{2}.
$$

沿该面 $\mathrm dw=\mathrm d\varphi$，结合 $\mathrm dw/\mathrm dz=v_1e^{-\mathrm i\theta}$，得

$$
\mathrm dx+\mathrm i\,\mathrm dy
=\frac{a_1}{\pi}e^{\mathrm i\theta}\tan\theta\,\mathrm d\theta.
$$

令 $\beta=\theta+\pi$，则 $\beta$ 从 $0$ 增至 $\pi/2$，并且

$$
\frac{\mathrm dx}{\mathrm d\beta}=-\frac{a_1}{\pi}\sin\beta,
\qquad
\frac{\mathrm dy}{\mathrm d\beta}
=-\frac{a_1}{\pi}(\sec\beta-\cos\beta).
$$

从缝缘 $(a/2,0)$ 积分，右自由边界为

$$
\begin{aligned}
x(\beta)&=\frac a2+\frac{a_1}{\pi}(\cos\beta-1),\\
y(\beta)&=-\frac{a_1}{\pi}\left[
\ln(\sec\beta+\tan\beta)-\sin\beta\right],
\qquad 0\le\beta<\frac{\pi}{2}.
\end{aligned}
$$

左自由边界由 $x\mapsto -x$ 得到。当 $\beta\to\pi/2$ 时，$y\to-\infty$，右边界趋于 $x=a_1/2$，故

$$
\frac{a_1}{2}=\frac a2-\frac{a_1}{\pi},
\qquad
\frac{a_1}{a}=\frac{\pi}{\pi+2}\approx 0.611.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the wall be along the $x$ -axis in the $xy$ -plane, and the aperture be the segment $-\frac{1}{2} a \leqslant x \leqslant \frac{1}{2} a$ of that axis, the fluid occupying the half-plane $y > 0$ . Far from the wall $(y \to \infty)$ the fluid velocity is zero, and the pressure is $p_0$ , say.

At the free surface of the jet (BC and B'C') in Fig. 5a) the pressure p = 0, while the velocity takes the constant value $v_{i} = \sqrt{(2p_{0}/\rho)}$ , by Bernoulli's equation. The wall lines are streamlines, and continue into the free boundary of the jet. Let $\psi$ be zero on the line ABC; then, on the line A'B'C', $\psi = -Q/\rho$ , where $Q = \rho a_{1}v_{i}$ is the rate at which the fluid emerges in the jet ( $a_{1}, v_{i}$ being the jet width and velocity at infinity). The potential $\phi$ varies from $-\infty$ to $+\infty$ both along ABC and along A'B'C'; let $\phi$ be zero at B and B'. Then, in the plane of the complex variable w, the region of flow is an infinite strip of width $Q/\rho$ (Fig. 5b). (The points in Fig. 5b, c, d are named to correspond with those in Fig. 5a.)

We introduce a new complex variable, the logarithm of the complex velocity:

$$
\zeta = - \log \left[ \frac {1}{v _ {1} e ^ {\frac {1}{2} i \pi}} \frac {\mathrm{d} w}{\mathrm{d} z} \right] = \log \frac {v _ {1}}{v} + i (\frac {1}{2} \pi + \theta);\tag{1}
$$

here $v_{1}e^{i\pi x}$ is the complex velocity of the jet at infinity. On $A^{\prime}B^{\prime}$ we have $\theta=0$ ; on AB, $\theta=-\pi$ ; on BC and $B^{\prime}C^{\prime}$ , $v=v_{1}$ , while at infinity in the jet $\theta=-\frac{1}{2}\pi$ . In the plane of the complex variable $\zeta$ , therefore, the region of flow is a semi-infinite strip of width $\pi$ in the right half-plane (Fig. 5c). If we can now find a conformal transformation which carries the strip in the w-plane into the half-strip in the $\zeta$ -plane (with the points corresponding as in Fig. 5), we shall have determined w as a function of dw/dz, and w can then be found by a simple quadrature.

In order to find the desired transformation, we introduce one further auxiliary complex variable, u, such that the region of flow in the u-plane is the upper half-plane, the points B and $B'$ corresponding to $u = \pm 1$ , the points C and $C'$ to u = 0, and the infinitely distant points A and $A'$ to $u = \pm \infty$ (Fig. 5d). The dependence of w on this auxiliary variable is given by the conformal transformation which carries the upper half of the u-plane into the strip in the w-plane. With the above correspondence of points, this transformation is

$$
w = - \frac {Q}{\rho \pi} \log u.\tag{2}
$$

<!-- Source PDF p. 38 -->

<!-- Source figure: PDF p. 38, v06_0001_0160, block 639, bbox [496, 192, 689, 291] -->
FIG. 5

In order to find the dependence of $\zeta$ on $u$ , we have to find a conformal transformation of the half-strip in the $\zeta$ -plane into the upper half of the $u$ -plane. Regarding this half-strip as a triangle with one vertex at infinity, we can find the desired transformation by means of the well-known Schwarz-Christoffel formula; it is

$$
\zeta = - i \sin^ {- 1} u.\tag{3}
$$

Formulae (2) and (3) give the solution of the problem, since they furnish the dependence of $\mathrm{dw} / \mathrm{dz}$ on $w$ in parametric form.

Let us now determine the form of the jet. On BC we have $w = \phi, \zeta = i(\frac{1}{2}\pi + \theta)$ , while $u$ varies from 1 to 0. From (2) and (3) we obtain

$$
\phi = - \frac {Q}{\rho \pi} \log (- \cos \theta),\tag{4}
$$

and from (1) we have

$$
\mathrm{d} \phi / \mathrm{d} z = v _ {1} e ^ {- i \theta},
$$

or

$$
\mathrm{d} z \equiv \mathrm{d} x + i \mathrm{d} y = \frac {1}{v _ {1}} e ^ {i \theta} \mathrm{d} \phi = \frac {a _ {1}}{\pi} e ^ {i \theta} \tan \theta \mathrm{d} \theta ,
$$

whence we find, by integration with the conditions $y = 0$ , $x = \frac{1}{2} a$ for $\theta = -\pi$ , the form of the jet, expressed parametrically. In particular, the compression of the jet is $a_1 / a = \pi / (2 + \pi) = 0.61$ .

---
