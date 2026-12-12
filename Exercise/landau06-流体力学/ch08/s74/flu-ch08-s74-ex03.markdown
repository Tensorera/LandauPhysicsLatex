## 题面

> [中文第 6 卷 · §74 · 第 3 题 · 原书 PDF 第 338 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex) / [英文第 6 卷 · §74 · 第 3 题 · 原书 PDF 第 298 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex)

半径为 $R$ 的球体以任意角频率 $\omega$ 作小幅简谐径向脉动，球面上各点的径向速度相同。求总声辐射功率。

## 解答

### 解题思路

球面各处同步向外或向内运动，产生球对称的单极声波。向外球面波的径向导数同时含有相位导数和 $1/r$ 的导数，在球面上应保留两项，才能得到适用于任意 $kR$ 的振幅。

### 确定速度势并计算功率

设 $\rho$ 为平衡密度，$c$ 为声速，$k=\omega/c$，将球面径向速度写成 $u(t)=u_0e^{-i\omega t}$，取实部表示实际速度。向外球面波可写为

$$
\varphi(r,t)=\frac{A u_0}{r}e^{ik(r-R)-i\omega t}.
$$

在平衡球面 $r=R$ 上，流体的径向速度满足

$$
\left.\partial_r\varphi\right|_{r=R}
=\frac{A(ikR-1)}{R^2}u(t)=u(t),
\qquad
A=\frac{R^2}{ikR-1}.
$$

在远场，$v_r\simeq ik\varphi$，$p'=-\rho\,\partial_t\varphi\simeq\rho c v_r$。周期平均能流密度为 $\rho c k^2 |A u_0|^2/(2r^2)$，且在整个球面上相同。乘以 $4\pi r^2$，得到

$$
\boxed{I=2\pi\rho c |u_0|^2\frac{k^2R^4}{1+k^2R^2}.}
$$

当 $kR\ll1$ 时，$I\simeq 2\pi\rho\omega^2R^4|u_0|^2/c$。当 $kR\gg1$ 时，$I\simeq2\pi\rho cR^2|u_0|^2$，等于球面积乘以局部平面行波的平均能流密度 $\rho c|u_0|^2/2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek a solution of the form $\phi = (au/r)e^{ik(r-R)}$ , $R$ being the equilibrium radius of the sphere, and determine the constant $a$ from the condition $[\partial\phi/\partial r]_{r=R} = u = u_0 e^{-i\omega t}$ (where $u$ is the radial velocity of points on the surface of the sphere):

$$
a = R ^ {2} / (i k R - 1).
$$

<!-- Source PDF p. 299 -->

The intensity is $I = 2\pi \rho c|u_0|^2 k^2 R^4 / (1 + k^2 R^2)$ . For $kR \ll 1$ , $I = 2\pi \rho \omega^2 R^4 |u_0|^2 / c$ , in accordance with (74.10), while for $kR \gg 1$ , $I = 2\pi \rho c R^2 |u_0|^2$ , in accordance with (74.4).

---
