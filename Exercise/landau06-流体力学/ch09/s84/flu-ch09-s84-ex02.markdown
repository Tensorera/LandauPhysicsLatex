## 题面

> [中文第 6 卷 · §84 · 第 2 题 · 原书 PDF 第 383 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch09-ex-s84-problems.tex) / [英文第 6 卷 · §84 · 第 2 题 · 原书 PDF 第 335 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch09-ex-s84-problems.tex)

一列平面声波从静止的均匀可压缩介质入射到切向间断面上。取未扰动间断面为 $z=0$，下侧 $z<0$ 的介质 2 静止，上侧 $z>0$ 的介质 1 沿 $x$ 轴以速度 $v$ 运动。两侧为同一介质，未扰动密度和声速分别为 $\rho$ 和 $c$。求间断面所反射和折射的声波强度。

## 解答

### 解题思路

入射、反射和折射波在界面上有相同的频率和切向波矢，因此只需确定折射波的法向波数以及两列出射波的压强振幅。用压强和界面位移的连续性求振幅，再用法向能流求强度；折射波的波数符号由群速度的方向决定。

### 振幅与折射波的辐射条件

设入射波的频率为 $\omega>0$，波矢与 $+z$ 轴的夹角为 $\theta$，其沿面的投影 $\mathbf q$ 与流速方向的夹角为 $\varphi$。对斜入射 $0<\theta<\pi/2$，有

$$
q=\frac{\omega}{c}\sin\theta,\qquad
k_x=q\cos\varphi,\qquad k_y=q\sin\varphi,\qquad
k_z=\frac{\omega}{c}\cos\theta>0.
$$

把入射压强振幅归一为 1。令 $A$、$B$ 分别为反射、折射压强振幅，$\kappa$ 为折射波的法向波数。两侧压强扰动为

$$
\begin{aligned}
p'_2
&=e^{\mathrm i(k_xx+k_yy-\omega t)}
   \left(e^{\mathrm i k_z z}+A e^{-\mathrm i k_z z}\right),\\
p'_1
&=B e^{\mathrm i(k_xx+k_yy+\kappa z-\omega t)}.
\end{aligned}
$$

记上侧随流频率为 $\Omega=\omega-vk_x$，马赫数为 $M=v/c$。上侧的对流波动方程给出

$$
\Omega^2=c^2(q^2+\kappa^2),\qquad
\kappa^2=\frac{\omega^2}{c^2}
\left[(1-M\sin\theta\cos\varphi)^2-\sin^2\theta\right].
\tag{1}
$$

若 $\kappa$ 为实数，折射波须向上侧远处传播，故法向群速度满足

$$
U_z=\frac{\partial\omega}{\partial\kappa}
=\frac{c^2\kappa}{\Omega}>0.
\tag{2}
$$

所以 $\kappa$ 与 $\Omega$ 同号。若 $\kappa^2<0$，取 $\operatorname{Im}\kappa>0$，使折射场随 $z$ 增大而衰减。

令 $\zeta_0$ 为界面位移振幅。由运动学条件和法向欧拉方程，两侧在 $z=0$ 处有

$$
\mathrm i\kappa B=\rho\Omega^2\zeta_0,\qquad
\mathrm i k_z(1-A)=\rho\omega^2\zeta_0.
$$

其中 $1-A$ 来自反射波法向波数的反号。压强连续给出 $B=1+A$。定义

$$
Y_1=\frac{\kappa}{\Omega^2},\qquad
Y_2=\frac{k_z}{\omega^2},
$$

消去 $\zeta_0$ 后有 $Y_1 B=Y_2(1-A)$，从而

$$
\boxed{
A=\frac{Y_2-Y_1}{Y_2+Y_1},\qquad
B=\frac{2Y_2}{Y_2+Y_1}.
}
\tag{3}
$$

当 $\Omega=0$ 时直接用未除以 $\Omega^2$ 的边界方程。此时 $\kappa=\mathrm i q$，故 $B=0$、$A=-1$。垂直入射可直接取 $q=0$，得到 $\Omega=\omega$、$\kappa=k_z=\omega/c$，于是 $A=0$、$B=1$。

### 反射与折射的法向能流

用 $+z$ 为法向能流的正方向。静止侧入射波的时间平均法向能流为

$$
I_{\rm in}=\frac{k_z}{2\rho\omega}.
$$

反射波沿 $-z$ 方向传能，其强度为 $I_{\rm in}|A|^2$。在运动侧，线性欧拉方程给出折射波的法向速度振幅 $v'_z=\kappa B/(\rho\Omega)$。设 $\boldsymbol\xi$ 为流体位移，$\mathbf v'=(\partial_t+v\partial_x)\boldsymbol\xi$，故法向位移的实验室时间导数振幅为 $\partial_t\xi_z=(\omega/\Omega)v'_z$。

实验室系的二阶波能方程可由位移形式的欧拉方程 $\rho(\partial_t+v\partial_x)^2\boldsymbol\xi=-\nabla p'$ 点乘 $\partial_t\boldsymbol\xi$ 得到。压强项产生能流 $p'\partial_t\boldsymbol\xi$，背景流携带的能流平行于界面。因此折射波的时间平均法向能流为

$$
I_{\rm tr}
=\frac12\operatorname{Re}\!\left[B(\partial_t\xi_z)^*\right]
=\frac{\omega\,\operatorname{Re}\kappa}{2\rho\Omega^2}|B|^2.
\tag{4}
$$

对传播波，式（4）也可写成 $I_{\rm tr}=U_z(\omega/\Omega)|B|^2/(2\rho c^2)$。其中 $|B|^2/(2\rho c^2)$ 是随流静止系中声波的平均能量密度，$\omega/\Omega$ 把它换算为实验室系中的波能量密度。因此即使 $U_z>0$，当 $\Omega<0$ 时，实验室系波能流仍为负。

反射强度比 $\mathcal R$ 和带符号的折射强度比 $\mathcal T$ 为

$$
\boxed{
\mathcal R=|A|^2,\qquad
\mathcal T=\frac{I_{\rm tr}}{I_{\rm in}}
=\frac{\operatorname{Re}Y_1}{Y_2}|B|^2.
}
\tag{5}
$$

在振幅有限时，把式（3）代入即得 $\mathcal R+\mathcal T=1$，因为 $|Y_2+Y_1|^2-|Y_2-Y_1|^2=4Y_2\operatorname{Re}Y_1$。

### 三种反射情形

令 $m=M\cos\varphi$。由式（1）和式（2）可分出三个区间。

1. **部分反射与正能量折射。** 当 $m<\csc\theta-1$ 时，$\Omega>cq$，所以 $\kappa>0$、$Y_1>0$。于是 $\mathcal R<1$，$\mathcal T>0$。
2. **全反射。** 当 $\csc\theta-1<m<\csc\theta+1$ 时，$|\Omega|<cq$，折射场沿法向衰减，平均法向能流为零，故 $\mathcal R=1$。在两端的临界角上 $\kappa=0$，法向能流也为零，此时 $A=1$、$B=2$。
3. **增强反射。** 当 $m>\csc\theta+1$ 时，$\Omega<-cq$，出射条件要求 $\kappa<0$。于是 $\mathcal T<0$，在式（3）分母非零时有 $\mathcal R>1$。超出入射强度的反射能流由运动介质提供。由于 $\csc\theta>1$，这一情形只可能在 $M>2$ 时出现。

### 共振入射角与自发辐射

在增强反射区，$Y_1+Y_2$ 可能为零。令 $x=\omega/(cq)=\csc\theta$，于是出射条件为 $x>1$ 且 $m-x>1$。把 $\kappa$ 和 $k_z$ 代入 $Y_1+Y_2=0$，得到

$$
\frac{\sqrt{x^2-1}}{x^2}
=\frac{\sqrt{(m-x)^2-1}}{(m-x)^2}.
$$

两边均为正，平方并整理可得

$$
\left(\frac1{x^2}-\frac1{(m-x)^2}\right)
\left(1-\frac1{x^2}-\frac1{(m-x)^2}\right)=0.
$$

第一个因式给出 $x=m/2$，在 $m>2$ 时满足出射条件，对应 $\sin\theta=2/m$。第二个因式给出

$$
x=\frac m2\pm\sqrt{\frac{m^2}{4}+1-\sqrt{1+m^2}},
\qquad
\sin\theta=\frac1x .
$$

这两个角在 $m>2\sqrt2$ 时与第一个角相异，并满足 $x>1$、$m-x>1$。在 $m=2\sqrt2$ 时三者重合。阈值作用于投影马赫数 $m=M\cos\varphi$；仅由 $M>2\sqrt2$ 可以断定存在满足条件的方向。

在共振角上，给定非零入射振幅的理想定常线性方程没有有限解。把入射振幅置零，边界条件却允许两侧都有非零出射波。静止侧出射波的正波能与运动侧出射波的负波能等量，界面波纹因而可以在理想线性模型中以实频率持续辐射。定频散射解还要求初始条件中的不稳定表面模态在考察时段内保持足够小，否则它的增长会破坏线性散射描述。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the coordinate axes as in Problem 1, the velocity v (in medium 1; z > 0) being in the x-direction. Let the sound wave be incident from the medium at rest (medium 2; z < 0), the direction of its wave vector k being specified by the angle $\theta$ between k and the z-axis and the angle $\phi$ between the projection q of k on the xy-plane and the velocity v:

$$
k _ {x} = q \cos \phi , \quad k _ {y} = q \sin \phi , \quad k _ {z} = (\omega / c) \cos \theta ,
$$

$$
q = (\omega / c) \sin \theta = k \sin \theta ,
$$

with $0 < \theta < \frac{1}{2}\pi$ (the wave is incident in the positive $z$ -direction). In medium 2, we seek the pressure in the form

$$
p _ {2} ^ {\prime} = \exp (i k _ {x} x + i k _ {y} y - i \omega t) [ \exp i k _ {z} z + A \exp (- i k _ {z} z) ],
$$

where A is the reflected wave amplitude, the incident wave amplitude being arbitrarily taken as unity. In medium 1, there is just the refracted wave

$$
p _ {1} ^ {\prime} = B \exp (i k _ {x} x + i k _ {y} y + i \kappa z - i \omega t),
$$

where $\kappa$ satisfies the equation

$$
(\omega - v k _ {x}) ^ {2} = c ^ {2} (k _ {x} ^ {2} + k _ {y} ^ {2} + \kappa^ {2});
$$

cf. (2). The amplitudes $A$ and $B$ are found from the continuity conditions for the pressure and the vertical displacement of the fluid particles on either side of the discontinuity: $p'_{1} = p'_{2}$ for $z = 0$ , $\zeta_{1} = \zeta_{2} \equiv \zeta$ . This gives two equations:

$$
1 + A = B, \quad \frac {\kappa}{(\omega - v k _ {x}) ^ {2}} B = \frac {k _ {z}}{\omega^ {2}} (1 - A),
$$

whence

$$
A = \frac {(\omega - v k _ {x}) ^ {2} / \kappa - \omega^ {2} / k _ {z}}{(\omega - v k _ {x}) ^ {2} / \kappa + \omega^ {2} / k _ {z}}, \quad B = \frac {2 (\omega - v k _ {x}) ^ {2} / \kappa}{(\omega - v k _ {x}) ^ {2} / \kappa + \omega^ {2} / k _ {z}},\tag{8}
$$

and the problem is thus solved. The sign of $\kappa$ ,

$$
\kappa^ {2} = (\omega / c) ^ {2} \left[ (1 - \mathbf {M} \sin \theta \cos \phi) ^ {2} - \sin^ {2} \theta \right], \quad \mathbf {M} = v / c,
$$

must be chosen in accordance with the limiting conditions for $z \rightarrow \infty$ : the velocity of the refracted wave is away from the discontinuity, i.e.

$$
U _ {z} = \partial \omega / \partial \kappa = c ^ {2} \kappa / (\omega - v k _ {x}) > 0.\tag{9}
$$

These formulae show that three types of reflection are possible.

(1) When $\mathbf{M}\cos \phi < \csc \theta - 1$ , $\kappa$ is real, and since $\omega - vk_x > 0$ it follows from (9) that $\kappa > 0$ . Then, from (8), $|A| < 1$ , and the reflected wave is weaker.

(2) When $\csc \theta - 1 < \mathbf{M} \cos \phi < \csc \theta + 1$ , $\kappa$ is imaginary and $|A| = 1$ ; there is total internal reflection of the sound wave.

(3) When $\mathbf{M}\cos \phi >\operatorname {cosec}\theta +1$ , which can occur only if $\mathbf{M} > 2,\kappa$ is again real, but we must now take $\kappa < 0$ Then, from (8), $|A| > 1$ , and the reflected wave is stronger. Moreover, the denominator of the expressions (8) may be zero for certain angles of incidence; the reflection coefficient then becomes infinite. Since this denominator is, apart from the notation, the same as the left-hand side of (3) in Problem 1, we can conclude immediately that the "resonance" angles of incidence are given by equations (5) and (6), the latter for $\mathbf{M} > \sqrt{\mathbf{8}}$ . In turn the infinite reflection (and transmission) coefficient, i.e. the non-zero amplitude of the reflected wave when the incident wave amplitude tends to zero, signifies that there can be spontaneous emission of sound by a surface of discontinuity: a perturbation (ripples) once formed on it will continue to emit sound waves indefinitely, being neither damped nor amplified; the energy carried away by the emitted sound is drawn from the whole of the medium in motion.

The energy flux density (averaged over time) in the refracted wave is

$$
\bar {q} _ {2} = U _ {2} \overline {{E}} _ {2} = \frac {c ^ {2} \kappa}{\omega - v k _ {x}} \frac {\omega}{\omega - v k _ {x}} \frac {| B | ^ {2}}{2 \rho c ^ {2}},
$$

<!-- Source PDF p. 336 -->

with $E_{2}$ from (68.3). In case 3 we have $\kappa < 0$ and therefore $\bar{q}_{2} < 0$ : energy reaches the discontinuity from the moving medium, which acts as a source of amplification. When sound is spontaneously emitted, this incoming energy is equal to the energy carried away by the wave into the medium at rest.

In the solution given here, the instability of the surface of discontinuity is not taken into account. The fact that this statement of the problem is formally correct is the result of the linear independence of the sound waves and the unstable surface waves (which are damped as $z \rightarrow \pm \infty$ ). Physical correctness demands compliance with certain special (e.g. initial) conditions such that the surface waves are sufficiently weak.

---
