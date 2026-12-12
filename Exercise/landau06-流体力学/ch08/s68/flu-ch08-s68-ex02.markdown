## 题面

> [中文第 6 卷 · §68 · 第 2 题 · 原书 PDF 第 315 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s68-problems.tex) / [英文第 6 卷 · §68 · 第 2 题 · 原书 PDF 第 278 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s68-problems.tex)

介质作定常运动，速度分布为 $u_x=u(z)$、$u_y=u_z=0$。沿用上一题的条件，介质本身的声速 $c$ 为常量，$|u|\ll c$，流速显著变化的尺度远大于声波波长。求声线的形状。

## 解答

### 解题思路

剪切流的旋度沿 $y$ 轴，所以声线切向的 $y$ 分量保持不变。将 $x$ 分量方程中的 $n_z$ 写成 $\mathrm dz/\mathrm dl$，便可直接求出切向与高度的关系，再由单位长度条件求轨迹和折返点。

### 切向分量与声线轨迹

设 $l$ 为声线弧长，$\boldsymbol n=\mathrm d\boldsymbol r/\mathrm dl$ 为单位切向。对给定的流场，

$$
\nabla\times\boldsymbol u=(0,u'(z),0),
\qquad u'(z)=\frac{\mathrm du}{\mathrm dz}.
$$

将它代入上一题的一阶曲率方程，得

$$
\frac{\mathrm dn_x}{\mathrm dl}=\frac{u'(z)}{c}n_z,\qquad
\frac{\mathrm dn_y}{\mathrm dl}=0,\qquad
\frac{\mathrm dn_z}{\mathrm dl}=-\frac{u'(z)}{c}n_x.
$$

设声线从 $(x_0,y_0,z_0)$ 出发，初始切向为 $\boldsymbol n_0=(n_{x0},n_{y0},n_{z0})$。用 $n_z=\mathrm dz/\mathrm dl$ 积分，得到

$$
\boxed{
n_y=n_{y0},\qquad
n_x=n_{x0}+\frac{u(z)-u(z_0)}{c}.
}
$$

因此，守恒的分量是声线的 $n_y$，其常数为 $n_{y0}$。写 $\Delta u=u(z)-u(z_0)$，由 $\boldsymbol n^2=1$，保留一阶项得

$$
n_z^2\simeq n_{z0}^2-2n_{x0}\frac{\Delta u}{c}.
$$

在高度单调变化的一段声线上，取 $n_z$ 为右端平方根，符号由声线上升或下降决定。轨迹可以写成

$$
\begin{aligned}
x(z)&=x_0+\int_{z_0}^{z}\frac{n_{x0}+[u(\zeta)-u(z_0)]/c}{n_z(\zeta)}\,\mathrm d\zeta,\\
y(z)&=y_0+\int_{z_0}^{z}\frac{n_{y0}}{n_z(\zeta)}\,\mathrm d\zeta.
\end{aligned}
$$

经过水平切点时，可直接用弧长方程延拓声线；在下降段取 $n_z<0$。

### 顺风和逆风时的弯曲

设 $u(0)=0$、$u'(z)>0$。在 $z>0$，风沿 $+x$ 方向。逆风时 $n_x<0$，有 $\mathrm d^2z/\mathrm dl^2=-u'n_x/c>0$，声线向上弯曲。顺风时 $n_x>0$，曲率的竖直分量为负，声线向下弯曲。

对从 $z_0=0$ 近水平向上发出的顺风声线，若风速随高度增大到足以使声线折返，则在最高点 $z_{\max}$ 有 $n_z=0$。水平切向的条件是竖直分量为零，英文材料中的 $n_x=0$ 与此几何条件矛盾。用一阶的 $n_z^2$ 公式得到

$$
\boxed{2n_{x0}\frac{u(z_{\max})}{c}=n_{z0}^2.}
$$

因此，只要风速在适用高度范围内达到 $c n_{z0}^2/(2n_{x0})$，首次达到该值的高度就是这一近似下的最高点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Expanding equation (1), Problem 1, we find $\mathrm{dn}_x / \mathrm{dl} = (n_z / c) \, \mathrm{du} / dz$ , $\mathrm{dn}_y / \mathrm{dl} = 0$ ; the equation for $n_z$ need not be written down, since $\mathfrak{n}^2 = 1$ . The second equation gives $n_y = \text{constant} \equiv n_{x,0}$ . In the first equation we write $n_z = dz / dl$ , and then we have by integration $n_x = n_{x,0} + u(z) / c$ . These formulae give the required solution. Let us assume that the velocity $u$ is zero for $z = 0$ and increases upwards $(\mathrm{du} / dz > 0)$ . If the sound is propagated "against the wind" ( $n_x < 0$ ), its path is curved upwards; if it is propagated "with the wind" ( $n_x > 0$ ), its path is curved downwards. In the latter case a ray leaving the point $z = 0$ at a small angle to the $x$ -axis (i.e. with $n_{x,0}$ close to unity) rises only to a finite altitude $z = z_{\max}$ , which can be calculated as follows. At the altitude $z_{\max}$ the ray is horizontal, i.e. $n_x = 0$ . Hence we have

$$
n _ {x} ^ {2} + n _ {y} ^ {2} \cong n _ {x, 0} ^ {2} + n _ {y, 0} ^ {2} + 2 n _ {x, 0} u / c = 1,
$$

so that $2n_{x,0}u(z_{\max}) / c = n_{z,0}^2$ , whence we can determine $z_{\max}$ from the given function $u(z)$ and the initial direction $\mathbf{n}_0$ of the ray.

---
