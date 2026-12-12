## 题面

> [中文第 6 卷 · §25 · 第 2 题 · 原书 PDF 第 119 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s25-problems.tex) / [英文第 6 卷 · §25 · 第 2 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s25-problems.tex)

求高黏度液体表面的重力波流动。题给高黏度条件为 $\nu\gtrsim\omega\lambda^2$，其中 $\nu$ 为运动黏度，$\lambda$ 为波长，$\omega$ 表示运动的特征角频率。按深液情形处理，液体占据静止自由面以下的半空间，扰动随深度增加而衰减。恢复力取重力，自由面不计表面张力和外界切应力。

## 解答

### 解题思路

黏度很大时，涡量扩散会改变整个速度场。可把流动分成由压强驱动的无旋部分和携带涡量的黏性部分，再用自由面的运动学条件与两条应力条件同时确定两部分的比例和复频率。

### 深液中的两种速度分量

取 $x$ 沿传播方向，$z$ 竖直向上，静止自由面为 $z=0$，液体在 $z<0$。设 $k=2\pi/\lambda>0$，各扰动量共享因子 $\mathrm e^{\mathrm i kx-\mathrm i\omega t}$，其中 $\omega$ 待定，实际场取实部。令 $p'$ 表示相对于静水压强 $p_{\rm atm}-\rho gz$ 的扰动，$\rho$ 是液体密度。线性不可压缩方程为

$$
\partial_t\boldsymbol v=-\frac{1}{\rho}\nabla p'+\nu\nabla^2\boldsymbol v,
\qquad
\nabla\cdot\boldsymbol v=0.
$$

取散度得 $\nabla^2p'=0$，所以随深度衰减的压强振幅正比于 $\mathrm e^{kz}$。设 $W(z)$ 为竖直速度振幅，则由不可压缩条件，水平速度振幅为 $\mathrm i W'(z)/k$。竖直动量方程的压强驱动解正比于 $\mathrm e^{kz}$，齐次解满足 $W''=(k^2-\mathrm i\omega/\nu)W$。因此

$$
W(z)=U\mathrm e^{kz}+V\mathrm e^{mz},
\qquad
m=\sqrt{k^2-\frac{\mathrm i\omega}{\nu}},
\qquad \operatorname{Re}m>0,
$$

$$
\widehat v_x(z)=\frac{\mathrm i}{k}
\left(kU\mathrm e^{kz}+mV\mathrm e^{mz}\right),
\qquad
\frac{\widehat p'(z)}{\rho}
=\frac{\mathrm i\omega}{k}U\mathrm e^{kz}.
$$

指数的符号与液体在 $z<0$ 一致。若取英文材料中的 $z>0$，这些指数会向液体深处增长。

### 自由面条件与色散关系

设液面位移的复振幅为 $Z$。运动学条件给出 $-\mathrm i\omega Z=W(0)$。切向应力在 $z=0$ 处为零，故 $W''(0)+k^2W(0)=0$。这里的切向分量是 $\sigma_{xz}$。法向应力条件还要计入静水压强在实际液面 $z=\zeta$ 处的一阶变化，故

$$
\frac{\widehat p'(0)}{\rho}-gZ-2\nu W'(0)=0.
$$

代入速度和压强，并对非零的 $\omega$ 用运动学条件消去 $Z$，得到

$$
\begin{aligned}
2k^2U+(m^2+k^2)V&=0,\\
\left(\frac{\omega^2}{k}-g+2\mathrm i\nu\omega k\right)U
+\left(-g+2\mathrm i\nu\omega m\right)V&=0.
\end{aligned}
$$

令 $s=m/k$、$b=\omega/(\nu k^2)$、$G=g/(\nu^2 k^3)$、$Q=1+s^2=2-\mathrm i b$。两式的系数行列式除去公共因子后为

$$
(b^2+2\mathrm i b-G)Q-2(-G+2\mathrm i b s)
=\mathrm i b\bigl(Q^2+G-4s\bigr).
$$

由此得到色散关系

$$
\boxed{
\left(2-\frac{\mathrm i\omega}{\nu k^2}\right)^2
+\frac{g}{\nu^2 k^3}
=4\sqrt{1-\frac{\mathrm i\omega}{\nu k^2}}
}.
$$

平方根取 $\operatorname{Re}s>0$ 的支。对每个满足该条件的根，切应力条件给出 $V=-2U/Q$。给定表面位移振幅 $Z$，速度场的归一化形式为

$$
W(z)=-\mathrm i\omega Z\,
\frac{Q\mathrm e^{kz}-2\mathrm e^{mz}}{Q-2},
\qquad
\widehat v_x(z)=\frac{\mathrm i}{k}W'(z).
$$

这里 $\operatorname{Re}\omega$ 给出有符号的振荡角频率，正的振幅阻尼率为 $-\operatorname{Im}\omega$。

### 高黏度下的两种衰减流动

强黏性极限 $\nu k^2\gg\sqrt{gk}$ 对应 $G\ll1$。写 $a=\mathrm i\omega/(\nu k^2)$。对慢模态，$|a|\ll1$，色散式变为 $(2-a)^2+G=4\sqrt{1-a}$。把两侧展开到一阶，得到 $G=2a+O(a^2)$，从而

$$
\boxed{\omega_{\rm slow}\simeq-\frac{\mathrm i g}{2\nu k}}.
$$

这一模态的液面没有周期振荡，起伏在重力作用下缓慢消退。用 $Q=2-a$、$m=k(1-a/2+O(a^2))$ 展开速度场，在 $|kz|$ 有限处的首阶结果为

$$
W(z)\simeq W(0)(1-kz)\mathrm e^{kz},
\qquad
\widehat v_x(z)\simeq-\mathrm i kz\,W(0)\mathrm e^{kz},
\qquad
W(0)\simeq-\frac{g}{2\nu k}Z.
$$

快模态可由 $G=0$ 时的方程看出。此时 $(1+s^2)^2-4s=(s-1)(s^3+s^2+3s-1)$。$s=1$ 对应慢模态的极限，三次式另有一个位于 $(0,1)$ 内的实根 $s_0\simeq0.296$，给出

$$
\omega_{\rm fast}\simeq-\mathrm i(1-s_0^2)\nu k^2.
$$

这个模态也是非周期流动，其速度场由上面的双指数表达式给出，衰减时间远短于慢模态。三次式的另外两根实部为负。随 $G>0$ 变化，四次式 $(1+s^2)^2-4s+G$ 的根不能穿过虚轴，因为代入 $s=\mathrm i y$ 后虚部为 $-4y$，而 $y=0$ 时实部为 $1+G>0$。因此深度衰减条件选出两个根，且自由面无外部做功、黏性耗散使这两个模态在时间上衰减。

作为低黏度检验，可将色散式写成 $\omega^2=gk-4\mathrm i\nu k^2\omega+4\nu^2k^4(1-s)$。当 $\nu k^2\ll\sqrt{gk}$ 时，在 $\omega=\pm\sqrt{gk}$ 附近保留首阶黏性修正，得 $\omega\simeq\pm\sqrt{gk}-2\mathrm i\nu k^2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The calculation of the damping coefficient as shown above is valid only when this coefficient is small ( $\gamma \ll \omega$ ), so that the motion may be regarded as that of an ideal fluid to a first approximation. For arbitrary viscosity we seek a solution of the equations of motion

$$
\frac {\partial v _ {x}}{\partial t} = \nu \left(\frac {\partial^ {2} v _ {x}}{\partial x ^ {2}} + \frac {\partial^ {2} v _ {x}}{\partial z ^ {2}}\right) - \frac {1}{\rho} \frac {\partial p}{\partial x},
$$

$$
\frac {\partial v _ {z}}{\partial t} = \nu \left(\frac {\partial^ {2} v _ {z}}{\partial x ^ {2}} + \frac {\partial^ {2} v _ {z}}{\partial z ^ {2}}\right) - \frac {1}{\rho} \frac {\partial p}{\partial z} - g,
$$

$$
\frac {\partial v _ {x}}{\partial x} + \frac {\partial v _ {z}}{\partial z} = 0
$$

which depends on t and x as $e^{-i\omega t + ikx}$ , and diminishes in the interior of the fluid (z > 0). We find

$$
v _ {x} = e ^ {- i \omega t + i k x} (A e ^ {k z} + B e ^ {m z}), \quad v _ {z} = e ^ {- i \omega t + i k x} (- i A e ^ {k z} - \frac {i k}{m} B e ^ {m z}),
$$

$$
p / \rho = e ^ {- i \omega t + i k x} \omega A e ^ {k z} / k - g z, \quad \text { where } \quad m = \sqrt {(k ^ {2} - i \omega / v)}.
$$

The boundary conditions at the fluid surface are

$$
\sigma_ {z z} = - p + 2 \eta \partial v _ {z} / \partial z = 0, \quad \sigma_ {x z} = \eta \left(\frac {\partial v _ {x}}{\partial z} + \frac {\partial v _ {z}}{\partial x}\right) = 0 \text {   for   } z = \zeta .
$$

In the second condition we can immediately put z = 0 instead of $z = \zeta$ . The first condition, however, should be differentiated with respect to t, after which we replace $g\partial\zeta/\partial t$ by $gv_{z}$ and then put z = 0. The condition that the resulting two homogeneous equations for A and B be compatible gives

$$
\left(2 - \frac {i \omega}{v k ^ {2}}\right) ^ {2} + \frac {g}{v ^ {2} k ^ {3}} = 4 \sqrt {\left(1 - \frac {i \omega}{v k ^ {2}}\right)}.\tag{1}
$$

This equation gives $\omega$ as a function of the wave number $k$ ; $\omega$ is complex, its real part giving the frequency of the oscillations and its imaginary part the damping coefficient. The solutions of equation (1) that have a physical meaning are those whose imaginary parts are negative (corresponding to damping of the wave); only two roots of (1) meet this requirement. If $vk^2 \ll \sqrt{(gk)}$ (the condition (25.1)), then the damping coefficient is small, and (1) gives approximately $\omega = \pm \sqrt{(gk)} - i.2vk^2$ , a result which we already know. In the opposite limiting case $vk^2 \gg \sqrt{(gk)}$ , equation (1) has two purely imaginary roots, corresponding to damped aperiodic flow. One root is $\omega = -ig / 2vk$ , while the other is much larger (of order $vk^2$ ), and therefore of no interest, since the corresponding motion is strongly damped.

---
