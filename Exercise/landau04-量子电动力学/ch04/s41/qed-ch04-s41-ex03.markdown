## 题面

> [中文第 4 卷 · §41 · 第 3 题 · 原书 PDF 第 175 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s41-problems.tex) / [英文第 4 卷 · §41 · 第 3 题 · 原书 PDF 第 170 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s41-problems.tex)

粒子在均匀电场中运动。求粒子极化方向的变化。

## 解答

### 解题思路

取电场沿 $x$ 轴，利用横向动量守恒把运动限制在 $xy$ 平面内。分别求极化投影的方位角变化率和动量的方位角变化率，两者之差就是极化相对速度的转速。

### 极化绕轨道平面法线进动

取 $\hbar=c=1$，设 $\mathbf E=E\mathbf e_x$，$e$ 为带符号的粒子电荷，$\mu'=\mu-e/(2m)$。选 $y$ 轴使初始动量位于 $xy$ 平面，记 $\varepsilon=\sqrt{m^2+p^2}$，则

$$
\dot p_x=eE,\qquad \dot p_y=0,\qquad \mathbf v=\frac{\mathbf p}{\varepsilon}.
$$

以 $\dot{\boldsymbol{\zeta}}=\boldsymbol{\Omega}_\zeta\times\boldsymbol{\zeta}$ 定义极化角速度。纯电场中的自旋进动方程给出

$$
\boldsymbol{\Omega}_\zeta
=-\left(\frac{e}{\varepsilon+m}+2\mu'\right)\mathbf E\times\mathbf v.
$$

因此 $\zeta_z$ 恒定，而极化在 $xy$ 平面内的投影以瞬时角速度

$$
\boxed{\Omega_{\zeta,z}
=-E\frac{p_y}{\varepsilon}
\left(\frac e{\varepsilon+m}+2\mu'\right)}
$$

转动，绕 $+z$ 轴的右手转动取正。

### 极化相对于速度的转动

设 $\theta$ 是速度的方位角，$\phi$ 是从速度方向转到极化平面投影的有向角。速度与动量同向，故在 $p\ne0$ 时，

$$
\dot\theta=\frac{p_x\dot p_y-p_y\dot p_x}{p^2}
=-\frac{eE p_y}{p^2}.
$$

将它从 $\Omega_{\zeta,z}$ 中减去，并用 $p^2=(\varepsilon-m)(\varepsilon+m)$，得到

$$
\begin{aligned}
\dot\phi
&=\frac{E p_y}{\varepsilon}
\left(\frac{e\varepsilon}{p^2}-\frac{e}{\varepsilon+m}-2\mu'\right)\\
&=\boxed{\frac{E p_y}{\varepsilon}
\left(\frac{em}{p^2}-2\mu'\right)}
=\frac{2E v_y}{v^2}
\left(\frac{\mu m^2}{\varepsilon^2}-\mu'\right).
\end{aligned}
$$

给定时段内的角位移由相应角速度对实验室时间积分，积分中 $p_x(t)=p_x(0)+eEt$。中英文材料的相对角速度式均漏了因子 $E$。电场趋于零时，极化和速度的转动都应消失。若 $p_y=0$，极化保持固定，速度方向在各段直线运动中也保持固定；粒子若经过 $p=0$ 反向，该瞬间的相对方位角无定义。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the field $\mathbf{E}$ be along the $x$ -axis, and let the motion be in the $xy$ -plane (with $p_y = \text{constant}$ ). According to (41.9), the vector $\zeta$ precesses about the $z$ -axis with instantaneous angular

velocity

$$
- \left(\frac {e}{\varepsilon + m} + 2 \mu^ {\prime}\right) E \frac {p _ {\mathrm{y}}}{\varepsilon}.
$$

We again resolve $\zeta$ into components $\zeta_{1}$ (in the xy-plane) and $\zeta_{z}$ . Then

$$
\zeta_ {\parallel} = \zeta_ {1} \cos \phi , \quad \zeta_ {\perp} \cdot \mathbf {E} = - \zeta_ {1} \sin \phi \cdot v _ {\mathrm{v}} / v.
$$

From (41.11), $\zeta_{1}$ rotates relative to the direction of $\mathbf{v}$ with instantaneous angular velocity

$$
\dot {\phi} = \frac {2 v _ {\mathrm{y}}}{v ^ {2}} \left(\frac {\mu m ^ {2}}{\varepsilon^ {2}} - \mu^ {\prime}\right) = \frac {p _ {\mathrm{y}}}{\varepsilon} \left(\frac {e m}{p ^ {2}} - 2 \mu^ {\prime}\right).
$$

---
