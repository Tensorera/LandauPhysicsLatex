## 题面

> [中文第 6 卷 · §24 · 第 2 题 · 原书 PDF 第 113 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex) / [英文第 6 卷 · §24 · 第 2 题 · 原书 PDF 第 100 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex)

一块平板在自身平面内作简谐振动，板上覆盖一层厚度为 $h$ 的黏性液体，液体的上表面为自由面。求液体作用于平板的摩擦力。沿用式（24.4）的 $k$ 和 $\delta$。

## 解答

### 解题思路

平板给定了液体在底部的切向速度，自由面则给定了顶部的切向应力。以自由面为坐标参考写出满足零剪应力的解，再用板速定出振幅。

### 自由面条件与平板剪应力

取 $x=0$ 为平板，$x=h$ 为自由面，$y$ 轴沿振动方向。记板速为 $u(t)=u_0e^{-i\omega t}$，液体的切向速度为 $v(x,t)=V(x)e^{-i\omega t}$。由 $\partial_t v=\nu\partial_x^2v$ 得

$$
V''+k^2V=0.
$$

平板上满足无滑移条件 $V(0)=u_0$。自由面上外界切向应力为零，因此 $\eta V'(h)=0$。一般解写成 $C\cos[k(h-x)]+D\sin[k(h-x)]$，在 $x=h$ 处求导得到 $-kD=0$，故

$$
v(x,t)=u(t)\frac{\cos[k(h-x)]}{\cos(kh)}.
$$

从平板指向液体的法向为 $+\mathbf e_x$，所以液体作用于平板的单位面积切向力为

$$
P_y=\left.\eta\frac{\partial v}{\partial x}\right|_{x=0}
=\eta k u(t)\tan(kh).
$$

实际力取实部。当 $h/\delta\ll1$ 时，$P_y\simeq\eta k^2hu=i\omega\rho h u=-\rho h\,\dot u$。这时液层近似随板一起加速，领先项正是单位面积液层对平板的惯性反力。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The boundary condition at the solid plane is v = u for x = 0, and that at the free surface is $\sigma_{xy} = \eta \partial v / \partial x = 0$ for x = h. We find the velocity

$$
v = u \frac {\cos k (h - x)}{\cos k h}.
$$

The frictional force is

$$
P _ {y} = \eta (\partial v / \partial x) _ {x = 0} = \eta k u \tan k h.
$$

<!-- Source footnote, PDF p. 100 -->
† In all the Problems to this section k and δ are defined as in (24.4).

---
