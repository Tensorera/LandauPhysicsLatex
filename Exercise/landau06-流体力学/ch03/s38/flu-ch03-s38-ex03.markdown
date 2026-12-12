## 题面

> [中文第 6 卷 · §38 · 第 3 题 · 原书 PDF 第 187 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch03-ex-s38-problems.tex) / [英文第 6 卷 · §38 · 第 3 题 · 原书 PDF 第 168 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch03-ex-s38-problems.tex)

当横向绕过无穷长物体的流动产生升力时，求物体后方远尾迹的弯曲规律。沿用上一题的约定，$x$ 轴沿速度为 $U$ 的均匀来流，物体沿 $z$ 轴，$f_y$ 为单位物体长度所受的有向升力，$\rho$ 为流体密度。将远处的窄尾迹视为一个间断面。

## 解答

### 解题思路

稳态间断面外侧的总速度必须与该面相切，因此尾迹斜率等于横向速度与轴向总速度之比。上一题的升力项给出一个随下游距离按 $1/x$ 衰减的横向速度。

### 远尾迹的斜率与形状

在 $xy$ 平面内将尾迹写成 $y=y(x)$。由于流体不穿过所取的稳态间断面，外侧速度 $U\boldsymbol e_x+\boldsymbol u$ 满足

$$
\frac{\mathrm dy}{\mathrm dx}=\frac{u_y}{U+u_x}.
$$

由上一题的远场解，$u_r=f_x/(2\pi\rho Ur)$，$u_\varphi=-f_y/(2\pi\rho Ur)$，其中 $f_x$ 是单位长度阻力。用 $\sin\varphi=y/r$、$\cos\varphi=x/r$ 投影，得到

$$
u_y=u_r\sin\varphi+u_\varphi\cos\varphi
=\frac{f_xy-f_yx}{2\pi\rho U(x^2+y^2)}.
$$

在远下游，$|y|/x\ll1$ 且 $|u_x|\ll U$。保留斜率的主导项，得到

$$
\frac{\mathrm dy}{\mathrm dx}\simeq-\frac{f_y}{2\pi\rho U^2x}.
$$

从远尾迹上的参考位置 $x_0$ 积分，得

$$
y(x)-y(x_0)\simeq-\frac{f_y}{2\pi\rho U^2}\ln\frac{x}{x_0}.
$$

因此尾迹向物体所受升力的反方向偏移，偏移量随下游距离按对数增长。由此得到的 $|y|/x$ 随 $x$ 增大而趋于零，与远尾迹近似一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If there is a lift force, the wake (regarded as a surface of discontinuity) is curved in the $xy$ -plane. The function $y = y(x)$ which determines this is given by the equation $\mathrm{d}x / (u_x + U) = \mathrm{d}y / u_y$ . Substituting, by (3), $u_y \cong -f_y / 2\pi\rho Ux$ and neglecting $u_x$ in comparison with $U$ , we obtain

$$
\mathrm{d} y / \mathrm{d} x = - f _ {y} / 2 \pi \rho U ^ {2} x,
$$

whence

$$
y = \text { constant } - (f _ {y} / 2 \pi \rho U ^ {2}) \log x.
$$

---
