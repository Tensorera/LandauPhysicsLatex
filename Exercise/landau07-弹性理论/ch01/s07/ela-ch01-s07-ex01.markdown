## 题面

> [中文第 7 卷 · §7 · 第 1 题 · 原书 PDF 第 32 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 1 题 · 原书 PDF 第 30 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

求一根长为 $l$ 的均匀各向同性细长杆竖直立在支承面上时，由自重引起的形变。杆的侧面和上端面均无外加面力。

## 解答

### 解题思路

先在任一高度横切杆，利用截面上方杆段的重量求轴向应力。再由胡克定律求应变，积分时用零剪应变确定竖直位移在同一截面内如何变化。

### 自重产生的应力和应变

取 $z$ 轴沿杆轴向上，下端面为 $z=0$。设 $\rho$ 为密度，$g$ 为重力加速度的大小，$E$ 为杨氏模量，$\nu$ 为泊松比。取拉应力为正，体力密度的竖直分量为 $-\rho g$，因此竖直平衡方程为 $\partial_i\sigma_{zi}=\rho g$，其中指标 $i$ 求和。

在远离底部支承的杆段，取仅有 $\sigma_{zz}$ 的应力场。它使平行于杆轴的侧面所受面力 $\boldsymbol{\sigma}\mathbf n$ 为零。平衡方程及上端条件给出

$$
\frac{\mathrm d\sigma_{zz}}{\mathrm dz}=\rho g,\qquad
\sigma_{zz}(l)=0,\qquad
\sigma_{zz}(z)=-\rho g(l-z).
$$

这个压应力的大小等于截面上方杆段的重量除以截面积。记 $\varepsilon_{ij}$ 为小应变张量，则单轴应力下的胡克定律给出

$$
\varepsilon_{zz}=-\frac{\rho g}{E}(l-z),\qquad
\varepsilon_{xx}=\varepsilon_{yy}=\frac{\nu\rho g}{E}(l-z),\qquad
\varepsilon_{xy}=\varepsilon_{xz}=\varepsilon_{yz}=0.
$$

对通常的 $\nu>0$ 材料，杆轴向缩短，截面横向膨胀，越靠下的杆段效应越明显。

### 位移与底部边界

去掉整体平移和转动后，横向位移可取为

$$
u_x=\frac{\nu\rho g}{E}(l-z)x,\qquad
u_y=\frac{\nu\rho g}{E}(l-z)y.
$$

由 $2\varepsilon_{xz}=\partial_z u_x+\partial_x u_z=0$ 和 $2\varepsilon_{yz}=\partial_z u_y+\partial_y u_z=0$，得到

$$
\partial_x u_z=\frac{\nu\rho g}{E}x,\qquad
\partial_y u_z=\frac{\nu\rho g}{E}y.
$$

再由 $\partial_z u_z=\varepsilon_{zz}$ 积分，取底面中心为位移参考点，得到

$$
u_z=-\frac{\rho g}{2E}
\left[l^2-(l-z)^2-\nu(x^2+y^2)\right].
$$

若整个底面与刚性平面保持接触，就应满足 $u_z(x,y,0)=0$。上式却给出 $u_z(x,y,0)=\nu\rho g(x^2+y^2)/(2E)$，当 $\nu\ne 0$ 时只在底面中心为零。因此，这个位移场描述远离支承处的形变。要满足底面上的逐点约束，须在下端附近计入随截面位置变化的附加应力。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the $z$ -axis along the axis of the rod, and the $xy$ -plane in the plane of its lower end. The equations of equilibrium are $\partial \sigma_{xi} / \partial x_i = \partial \sigma_{yi} / \partial x_i = 0$ , $\partial \sigma_{zz} / \partial x_i = \rho g$ . On the sides of the rod all the components $\sigma_{ik}$ except $\sigma_{zz}$ must vanish, and on the upper end $(z = l)$ $\sigma_{xz} = \sigma_{yz} = \sigma_{zz} = 0$ . The solution of the equations of equilibrium satisfying these conditions is $\sigma_{zz} = -\rho g(l - z)$ , with all other $\sigma_{ik}$ zero. From $\sigma_{ik}$ we find $u_{ik}$ to be $u_{xx} = u_{yy} = \sigma \rho g(l - z) / E$ , $u_{zz} = -\rho g(l - z) / E$ , $u_{xy} = u_{xz} = u_{yz} = 0$ , and hence by integration we have the components of the displacement vector, $u_x = \sigma \rho g(l - z)x / E$ , $u_y = \sigma \rho g(l - z)y / E$ , $u_z = -(\rho g / 2E)\{l^2 - (l - z)^2 - \sigma(x^2 + y^2)\}$ . The expression for $u_z$ satisfies the boundary condition $u_z = 0$ only at one point on the lower end of the rod. Hence the solution obtained is not valid near the lower end.

---
