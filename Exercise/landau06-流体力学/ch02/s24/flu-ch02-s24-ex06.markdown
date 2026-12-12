## 题面

> [中文第 6 卷 · §24 · 第 6 题 · 原书 PDF 第 115 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex) / [英文第 6 卷 · §24 · 第 6 题 · 原书 PDF 第 102 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex)

一个半径为 $R$ 的无限长圆柱体在黏性流体中沿垂直于柱轴的方向作简谐振动。在线性振动流动近似下，求高频极限 $\delta\ll R$ 时单位柱长所受的耗散阻力。$\delta$ 沿用式（24.4）的定义。

## 解答

### 解题思路

高频时，圆柱外大部分流体可按势流处理。势流在柱面留下的切向速度由薄黏性层降到零。求出这层的平均耗散，再把它与耗散阻力的周期平均功率相等，就能得到与柱速同相的阻力系数。

### 柱面外缘的切向速度

设柱速为 $u(t)=u_0\cos\omega t$。在随柱平移的参考系内，远处流体以速度 $-u(t)\mathbf e_x$ 运动。取横截面极坐标 $(r,\varphi)$，$\varphi$ 从 $+\mathbf e_x$ 量起。圆柱外的势流速度势可取为

$$
\Phi(r,\varphi,t)=-u(t)\left(r+\frac{R^2}{r}\right)\cos\varphi.
$$

径向速度 $\partial_r\Phi$ 在 $r=R$ 处为零，在远处则与均匀来流相符。在极角增大的切向上，柱面处的外流速度为

$$
v_{0\varphi}=\left.\frac{1}{r}\frac{\partial\Phi}{\partial\varphi}\right|_{r=R}
=2u(t)\sin\varphi.
$$

材料中的负号对应于取相反的切向。耗散只涉及切向速度幅值的平方，两种取向给出相同的力。

### 边界层耗散与阻力

令 $s=r-R$，外流切向速度的复振幅为 $U_e=2u_0\sin\varphi$。由于 $\delta\ll R$，可把边界层局部视为平面。为满足柱面无滑移，给势流加上衰减修正 $-U_e e^{iks}$，所以层内切向速度振幅约为 $U_e(1-e^{iks})$。主导剪切来自法向导数，周期平均体积耗散率为 $\eta |kU_e|^2e^{-2s/\delta}/2$。沿法向积分，得单位面积的平均耗散率

$$
\int_0^\infty\frac{\eta}{2}|kU_e|^2e^{-2s/\delta}\,ds
=\frac{\eta}{2\delta}|U_e|^2.
$$

单位柱长的表面积元为 $R\,d\varphi$。因此单位柱长的平均耗散功率为

$$
\overline{\mathcal D}
=\frac{\eta R}{2\delta}\int_0^{2\pi}4u_0^2\sin^2\varphi\,d\varphi
=\frac{2\pi\eta R}{\delta}u_0^2
=\pi R u_0^2\sqrt{2\rho\eta\omega}.
$$

设流体对单位柱长的耗散力为 $-c\,u(t)\mathbf e_x$，它从圆柱取走的平均功率为 $cu_0^2/2$。与上式相等，得到

$$
c=\frac{4\pi\eta R}{\delta}
=2\pi R\sqrt{2\rho\eta\omega},\qquad
\mathbf F_{\mathrm{流,diss}}(t)
=-2\pi R\sqrt{2\rho\eta\omega}\,u(t)\mathbf e_x.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The velocity distribution round a cylinder at rest in a transverse flow is

$$
v = \left(R ^ {2} / r ^ {2}\right) [ 2 n (\mathbf {u} \cdot \mathbf {n}) - \mathbf {u} ] - \mathbf {u};
$$

see §10, Problem 3. From this, we find as the tangential velocity at the surface of the cylinder

$$
v _ {0} = - 2 u \sin \phi ,
$$

where r and $\phi$ are polar coordinates in the transverse plane, with $\phi$ measured from the direction of u. From (24.14) we find the energy dissipated per unit length of the cylinder:

$$
\bar {\dot {E}} _ {\mathrm{kin}} = \pi u ^ {2} R \sqrt {(2 \eta \rho \omega)}.
$$

Comparison with (24.15) and (24.16) gives the result

$$
F _ {\mathrm{dis}} = 2 \pi u R \sqrt {(2 \eta \rho \omega)}.
$$

<!-- Source footnote, PDF p. 100 -->
† In all the Problems to this section k and δ are defined as in (24.4).

---
