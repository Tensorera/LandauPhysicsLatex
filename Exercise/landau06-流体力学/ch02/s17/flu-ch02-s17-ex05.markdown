## 题面

> [中文第 6 卷 · §17 · 第 5 题 · 原书 PDF 第 75 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex) / [英文第 6 卷 · §17 · 第 5 题 · 原书 PDF 第 66 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex)

一层厚度为 $h$ 的流体覆在静止斜面上，上边界为自由面。斜面与水平面的夹角为 $\alpha$，厚度沿斜面法线量取。求流体层在重力作用下的流动（图 6）。

## 解答

### 解题思路

把重力分解为沿斜面和垂直斜面的两个分量。沿斜面分量驱动流动，法向分量决定压强。积分速度方程时，用固壁处速度为零和自由面上切应力为零来确定两个常数。

### 速度和压强

按图 6 的取向，以斜面为 $xy$ 平面，$x$ 轴沿最大坡度指向下坡，$z$ 轴垂直斜面指向流体。设流体密度为 $\rho$、动力黏度为 $\eta$、重力加速度大小为 $g$。对于厚度均匀的定常流，取 $\boldsymbol v=v(z)\boldsymbol e_x$。自由面 $z=h$ 上的大气压 $p_0$ 均匀，并忽略空气施加的切应力。法向动量平衡与自由面压强条件给出

$$
\frac{\mathrm dp}{\mathrm dz}=-\rho g\cos\alpha,
\qquad
p(h)=p_0,
\qquad
p(z)=p_0+\rho g(h-z)\cos\alpha.
$$

压强只随 $z$ 变化。沿斜面的动量方程及边界条件为

$$
\eta v''+\rho g\sin\alpha=0,
\qquad
v(0)=0,
\qquad
\eta v'(h)=0.
$$

从自由面向下积分得到 $v'(z)=\rho g\sin\alpha\,(h-z)/\eta$，再从固壁积分，得到

$$
v(z)=\frac{\rho g\sin\alpha}{2\eta}\,z(2h-z).
$$

速度从固壁向上增大，在自由面达到最大值 $\rho g h^2\sin\alpha/(2\eta)$，此处剪切率为零。

### 单位宽度的流量

沿 $y$ 方向取单位宽度，令 $\nu=\eta/\rho$。通过这段宽度的质量流量为

$$
Q=\rho\int_0^h v(z)\,\mathrm dz
=\frac{\rho^2 g\sin\alpha}{2\eta}
\left[hz^2-\frac{z^3}{3}\right]_0^h
=\frac{\rho g h^3\sin\alpha}{3\nu}.
$$

单位宽度的体积流量为 $Q/\rho=g h^3\sin\alpha/(3\nu)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the fixed plane as the $xy$ -plane, with the $x$ -axis in the direction of flow (Fig. 6). We seek a solution depending only on $z$ . The Navier-Stokes equations with $v_x = v(z)$ in a gravitational field are

$$
\eta \frac {\mathrm{d} ^ {2} v}{\mathrm{d} z ^ {2}} + \rho g \sin \alpha = 0, \quad \frac {\mathrm{d} p}{\mathrm{d} z} + \rho g \cos \alpha = 0.
$$

<!-- Source figure: PDF p. 66, v06_0001_0160, block 1254, bbox [416, 798, 625, 913] -->
FIG. 6

<!-- Source PDF p. 67 -->

At the free surface $(z = h)$ we must have $\sigma_{xz} = \eta \mathrm{d}v / \mathrm{d}z = 0$ , $\sigma_{zz} = -p = -p_0$ ( $p_0$ being the atmospheric pressure). For $z = 0$ we must have $v = 0$ . The solution satisfying these conditions is

$$
p = p _ {0} + \rho g (h - z) \cos \alpha , \quad v = \frac {\rho g \sin \alpha}{2 \eta} z (2 h - z).
$$

The discharge, per unit length in the y-direction, is

$$
Q = \rho \int_ {0} ^ {h} v \mathrm{d} z = \frac {\rho g h ^ {3} \sin \alpha}{3 v}.
$$

---
