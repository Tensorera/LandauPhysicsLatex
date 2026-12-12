## 题面

> [中文第 8 卷 · §5 · 第 5 题 · 原书 PDF 第 60 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex) / [英文第 8 卷 · §5 · 第 5 题 · 原书 PDF 第 47 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex)

求重力场中沿液态导体的带电平面自由表面传播的小振幅波的频率与波长之间的关系，并求平液面的稳定性条件（雅·伊·弗伦克尔，1935）。采用高斯单位制。取深液体、不可压缩、无黏且表面上方为真空的情形，计入表面张力。

## 解答

### 解题思路

导体表面必须是等势面。先求液面起伏引起的电场变化，再将相应的电压力与重力、表面张力一起代入液面的动力学边界条件。色散关系中 $\omega^2$ 的符号直接给出各个波长的稳定性。

### 起伏液面上的电压力

取平衡液面为 $z=0$，$z$ 轴向上，液体占据 $z<0$。设波沿 $x$ 轴传播，液面位移为 $\zeta=\zeta_0e^{\mathrm i(kx-\omega t)}$，其中 $k=2\pi/\lambda>0$，实际位移取实部。记平液面的面电荷密度为 $\sigma_0$，则其上方电场的竖直分量为 $E_0=4\pi\sigma_0$。上方电势写成 $\varphi=-E_0z+\varphi_1$。

真空中的修正 $\varphi_1$ 满足拉普拉斯方程，并在 $z\to+\infty$ 时衰减。将等势条件 $\varphi(x,\zeta,t)=0$ 线性化，得到

$$
\varphi_1(x,0,t)=E_0\zeta,\qquad
\varphi_1(x,z,t)=E_0\zeta e^{-kz}.
$$

于是 $\delta E_z=-\partial_z\varphi_1|_{z=0}=kE_0\zeta$。电压力 $E^2/(8\pi)$ 沿外法线，常数部分已由平衡压力抵消，它的一阶增量为

$$
\delta p_{\rm e}=\frac{E_0\,\delta E_z}{4\pi}
=4\pi\sigma_0^2 k\zeta.
$$

波峰处的向外电压力随抬升而增大，因此电场削弱恢复力。

### 色散关系

设 $\rho$ 为液体密度，$\alpha$ 为表面张力系数，$g$ 为重力加速度。小振幅无旋流动的速度为 $\nabla\Phi$，速度势 $\Phi$ 在液体内部满足拉普拉斯方程。深液体要求扰动向下衰减，因此

$$
\Phi=Ae^{\mathrm i(kx-\omega t)}e^{kz},\qquad z<0.
$$

液体在下方决定了指数为 $+kz$。给定材料的推导中写成 $-kz$，该符号会使速度扰动随深度增长。

运动学条件要求液面和流体具有相同的竖直速度，即 $\partial_t\zeta=\partial_z\Phi|_0$。线性伯努利方程给出液面处的液体压力增量 $-\rho g\zeta-\rho\partial_t\Phi|_0$。液面内外的压力差由毛细压力 $-\alpha\partial_x^2\zeta$ 和向外的电压力共同决定，因此

$$
\rho\left.\partial_t\Phi\right|_0+\rho g\zeta
-\alpha\partial_x^2\zeta-\delta p_{\rm e}=0.
$$

由运动学条件，$kA=-\mathrm i\omega\zeta_0$，所以 $\partial_t\Phi|_0=-(\omega^2/k)\zeta$。代入得

$$
\boxed{\omega^2=gk-\frac{4\pi\sigma_0^2}{\rho}k^2+\frac{\alpha}{\rho}k^3},
\qquad k=\frac{2\pi}{\lambda},\qquad f=\frac{\omega}{2\pi}.
$$

$\sigma_0=0$ 时，结果回到深液体的重力–毛细波关系。

### 平液面的稳定性

对所有 $k>0$ 都有正的 $\omega^2$，要求二次式

$$
Q(k)=\alpha k^2-4\pi\sigma_0^2 k+\rho g
$$

始终为正。对于 $g>0$、$\alpha>0$，其最小值为 $\rho g-4\pi^2\sigma_0^4/\alpha$，由此得到严格的线性稳定条件

$$
\boxed{\sigma_0^4<\frac{\rho g\alpha}{4\pi^2}}.
$$

等号成立时，$k=\sqrt{\rho g/\alpha}$ 的模态频率为零，处于线性临界状态。超过阈值时，$Q(k)$ 的两个正根之间有 $\omega^2<0$，相应的模态含有随时间指数增长的解。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the wave be propagated along the $x$ -axis, with the $z$ -axis vertically upwards. The vertical displacement of points on the surface of the liquid is $i\xi = ae^{i(kx - wt)}$ . When the surface is at rest. The field above it is $E_{x} = E = 4n\sigma_{0}$ , and its potential $\phi = -4n\sigma_{0}z$ , where $\sigma_{0}$ is the surface charge density. The potential of the field above the oscillating surface can be written as $\phi = -4n\sigma_{0}z + \phi_{1}$ , with $\phi_{1} = \text{constant} \times e^{i(kx - wt)}e^{-kx}$ , $\phi_{1}$ being a small correction which satisfies the equation $\triangle \phi_{1} = 0$ and vanishes for $z \to \infty$ . On the surface itself, the potential must have a constant value, which we take to be zero, and so $\phi_{1} = 4n\sigma_{0}z$ for $z = 0$ .

According to (5.1), an additional negative pressure acts on the charged surface of the liquid; this pressure is, as far as terms of the first order in $\phi_{1}$ , $E^{2}/8\pi \cong E_{\tau}^{2}/8\pi \cong 2\pi\sigma_{0}^{2} + [k\sigma_{0}\phi_{1}]_{\kappa=0} = 2\pi\sigma_{0}^{2} + 4\pi\sigma_{0}^{2}k\zeta$ . The constant term $2\pi\sigma_{0}^{2}$ is of no importance, since it can be included in the constant external pressure.

The consideration of the hydrodynamical motion in the wave is entirely analogous to the theory of capillary waves (FM, §61), differing only by the presence of the additional pressure mentioned above. At the surface of the liquid we have the boundary condition $\rho\zeta_{t}^{2}+p[\Phi/\partial t]_{n=0}-\omega z^{\zeta}/\partial x^{2}-4\pi\sigma_{0}\cdot k_{s}^{2}=0$ , where $\alpha$ is the surface-tension coefficient, $\rho$ the density of the liquid, and $\Phi$ its velocity potential. $\Phi$ and $\zeta$ are also related by $\partial\zeta/\partial t=[\partial\Phi/\partial z]_{n=0}$ . Substituting in these two relations $\zeta=ae^{(ikx-\omega t)}$ and $\Phi=Ae^{ikx-\omega t}e^{-kz}$ ( $\Phi$ satisfies the equation $\triangle\Phi=0$ ) and eliminating $a$ and $A$ , we find the required relation between $k$ and $\omega$ :

$$
\omega^ {2} = k (g \rho - 4 \pi \sigma_ {0} ^ {2} k + \alpha k ^ {2}) / \rho .\tag{1}
$$

If the surface of the liquid is to be stable, the frequency $\omega$ must be real for all values of $k$ (since otherwise there would be complex $\omega$ with a positive imaginary part, and the factor $e^{-i\omega t}$ would increase indefinitely). The condition for the right-hand side of (1) to be positive is $(4\pi \sigma_0^2)^2 - 4g\rho \alpha < 0$ , or $\sigma_0^4 < g\rho \alpha / 4\pi^2$ . This is the condition for stability.

---
