## 题面

> [中文第 7 卷 · §25 · 第 10 题 · 原书 PDF 第 132 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex) / [英文第 7 卷 · §25 · 第 10 题 · 原书 PDF 第 128 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex)

无限深的不可压缩液体表面覆盖着一块弹性薄板。忽略重力，求波沿薄板及其下方液体表层共同传播时，波矢量与频率之间的关系。

## 解答

### 解题思路

薄板的弯曲提供回复力，液体的压强由液体运动决定。先求随深度衰减的液体速度势，再用液体与薄板的法向速度相等这一条件，把压强写成板位移的函数。

### 液体运动与界面压强

取未扰动板面为 $z=0$，液体占据 $z<0$，$x$ 轴沿波矢量 $\mathbf k$，记 $k=|\mathbf k|>0$。设 $\zeta(x,t)$ 为板向上的位移，$\rho$ 为液体密度。在线性无黏势流近似下，液体速度为 $\mathbf v=\nabla\varphi$。不可压缩条件 $\nabla\cdot\mathbf v=0$ 给出

$$
\partial_x^2\varphi+\partial_z^2\varphi=0.
$$

取板位移为 $\zeta=\zeta_0 e^{\mathrm i(kx-\omega t)}$，实际位移取其实部。液体与板具有相同的水平波数和频率，速度势振幅沿 $z$ 满足 $\partial_z^2\varphi=k^2\varphi$。要求扰动在 $z\to-\infty$ 时衰减，故

$$
\varphi=\varphi_0 e^{\mathrm i(kx-\omega t)}e^{kz}.
$$

液体不能穿过板。把法向速度连续条件线性化到 $z=0$，得到

$$
\partial_t\zeta=\left.\partial_z\varphi\right|_{z=0},
\qquad
k\varphi_0=-\mathrm i\omega\zeta_0.
$$

线性化液体运动方程给出扰动压强 $p=-\rho\,\partial_t\varphi$。液体位于板的下方，正的 $p$ 对板施加向上的力。因此板底压强的振幅为

$$
p_0=\mathrm i\rho\omega\varphi_0
=\frac{\rho\omega^2}{k}\,\zeta_0.
$$

### 薄板方程与色散关系

设板的体密度为 $\rho_0$，厚度为 $h$，杨氏模量为 $E$，泊松比为 $\sigma$。它的面密度为 $\rho_0 h$，弯曲刚度为 $D=Eh^3/[12(1-\sigma^2)]$。单位面积上的竖直运动方程为

$$
\rho_0 h\,\partial_t^2\zeta
=-D\,\partial_x^4\zeta+p|_{z=0}.
$$

代入行波和压强振幅，约去非零的 $\zeta_0$，得到

$$
-\rho_0 h\,\omega^2=-Dk^4+\frac{\rho\omega^2}{k}.
$$

于是色散关系为

$$
\boxed{\omega^2
=\frac{Dk^4}{\rho_0 h+\rho/k}
=\frac{Eh^3}{12(1-\sigma^2)}
\frac{k^5}{\rho+\rho_0 hk},
\qquad k=|\mathbf k|.}
$$

$\rho/k$ 与板的面密度量纲相同，是随板运动的液体产生的附加惯性。在长波极限 $\rho_0 hk\ll\rho$，有 $\omega^2\simeq Dk^5/\rho$。令液体密度趋于零，则恢复自由薄板的关系 $\omega^2=Dk^4/(\rho_0 h)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the plane of the plate as z = 0, and the x-axis in the direction of propagation of the wave; let the fluid be in z < 0. The equation of motion of the plate alone would be

$$
\rho_ {0} h \frac {\partial^ {2} \zeta}{\partial t ^ {2}} = - \frac {E h ^ {3}}{1 2 (1 - \sigma^ {2})} \frac {\partial^ {4} \zeta}{\partial x ^ {4}},
$$

where $\rho_{0}$ is the volume density of the plate. When the fluid is present, the right-hand side of this equation must also include the force exerted by the fluid on unit area of the plate, i.e. the pressure p of the fluid. The pressure in the wave, however, can be expressed in terms of the velocity potential by $p = -\rho\partial\phi/\partial t$ (we neglect gravity). Hence we obtain

$$
\rho_ {0} h \frac {\partial^ {2} \zeta}{\partial t ^ {2}} = - \frac {E h ^ {3}}{1 2 (1 - \sigma^ {2})} \frac {\partial^ {4} \zeta}{\partial x ^ {4}} - \left[ \rho \frac {\partial \phi}{\partial t} \right] _ {z = 0}.\tag{1}
$$

Next, the normal component of the fluid velocity at the surface must be equal to that of the plate, whence

$$
\partial \zeta / \partial t = [ \partial \phi / \partial z ] _ {z = 0}.\tag{2}
$$

The potential $\phi$ must satisfy everywhere in the fluid the equation

$$
\frac {\partial^ {2} \phi}{\partial x ^ {2}} + \frac {\partial^ {2} \phi}{\partial z ^ {2}} = 0.\tag{3}
$$

We seek $\zeta$ in the form of a travelling wave $\zeta = \zeta_{0}e^{ikx - i\omega t}$ ; accordingly, we take as the solution of equation (3) the surface wave $\phi = \phi_{0}e^{i(kx - \omega t)}e^{kz}$ , which is damped in the interior of the fluid. Substituting these expressions in (1) and (2), we obtain two equations for $\phi_{0}$ and $\zeta_{0}$ , and the compatibility condition is

$$
\omega^ {2} = \frac {E h ^ {3}}{1 2 (1 - \sigma^ {2})} \cdot \frac {k ^ {5}}{\rho + h \rho_ {0} k}.
$$

---
