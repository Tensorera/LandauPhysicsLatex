## 题面

> [中文第 6 卷 · §99 · 第 5 题 · 原书 PDF 第 437 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex) / [英文第 6 卷 · §99 · 第 6 题 · 原书 PDF 第 384 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex)

利用伯格斯方程（§93）求稀疏波与静止气体之间的弱间断在耗散作用下的结构。

## 解答

### 解题思路

在随无耗散波前移动的坐标系中，待求的速度剖面应在静止气体一侧趋于零，在稀疏波一侧接上无耗散的线性斜坡。用 Cole–Hopf 变换把伯格斯方程化为热方程，再用这两个匹配条件选出正确的高斯积分。

### 无耗散波前附近的速度

设静止气体在左侧，稀疏波在右侧，未扰动气体的密度和声速为 $\rho_0,c_0$。左行简单波满足 $\mathrm dv=-(c/\rho)\,\mathrm d\rho$，因此在波前附近

$$
\rho-\rho_0=-\frac{\rho_0}{c_0}v+O(v^2).
$$

令 $c'_0=(\mathrm dc/\mathrm d\rho)_0$ 为沿等熵线取的导数。将 $c=c_0+c'_0(\rho-\rho_0)+O((\rho-\rho_0)^2)$ 代入稀疏扇内的 $x/t=v-c$，得到

$$
\frac{x}{t}=-c_0+\alpha v+O(v^2),
\qquad
\alpha=1+\frac{\rho_0}{c_0}c'_0.
$$

括号中的系数必须乘以 $v$，这样才能在 $v=0$ 处还原静止气体中的左行波速 $-c_0$。取 $\zeta=x+c_0t$、$u=\alpha v$。在题设采用的弱非线性近似下，设 $\alpha\ne0$，则无耗散解为左侧 $u=0$、右侧 $u=\zeta/t$。引入有效扩散系数 $\mu=ac_0^3>0$，其中 $a$ 是 §93 中的声衰减系数，伯格斯方程为

$$
u_t+u u_\zeta=\mu u_{\zeta\zeta}.
$$

### 求耗散层的自相似解

扩散层的宽度量级为 $\sqrt{\mu t}$，取相似变量 $\eta=\zeta/(2\sqrt{\mu t})$。用变换

$$
u=-2\mu\frac{\partial}{\partial\zeta}\ln\Phi
$$

代入伯格斯方程，并对 $\zeta$ 积分。积分产生的纯时间函数可吸收到 $\Phi$ 的时间因子中，取该因子使 $\Phi$ 满足 $\Phi_t=\mu\Phi_{\zeta\zeta}$。令 $\Phi=F(\eta)$，则

$$
-\frac{\eta}{2t}F'=\frac{1}{4t}F'',
\qquad
F''+2\eta F'=0.
$$

故 $F'$ 正比于 $\exp(-\eta^2)$。若 $F$ 在 $\eta\to+\infty$ 时趋于非零常数，$u$ 就会趋于零，无法接上右侧斜坡。取在右侧趋于零且处处为正的解

$$
F(\eta)=\int_\eta^\infty \mathrm e^{-s^2}\,\mathrm ds.
$$

于是速度剖面为

$$
v(\zeta,t)=
\frac{\sqrt{\mu}}{\alpha\sqrt t}\,
\frac{\exp(-\eta^2)}
{\displaystyle\int_\eta^\infty \exp(-s^2)\,\mathrm ds},
\qquad
\eta=\frac{\zeta}{2\sqrt{\mu t}}.
$$

### 两侧匹配

当 $\eta\to-\infty$ 时，分母趋于 $\sqrt{\pi}$，分子趋于零，故 $v\to0$。当 $\eta\to+\infty$ 时，高斯尾积分满足

$$
\int_\eta^\infty \mathrm e^{-s^2}\,\mathrm ds
\sim \frac{\mathrm e^{-\eta^2}}{2\eta},
\qquad
\alpha v\sim 2\eta\sqrt{\frac{\mu}{t}}=\frac{\zeta}{t}.
$$

因此，原来速度连续而斜率跳变的位置被展宽成平滑过渡层。右侧的渐近式用于和波前附近的弱振幅稀疏波匹配，适用范围仍要求 $|v|\ll c_0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the gas at rest be to the left of the discontinuity, and the rarefaction wave to the right, so that the discontinuity moves to the left. Neglecting dissipation, we have in the first region v = 0. In the second, the flow is described by (99.5) and (99.6) with the sign of c reversed, and v is small near the discontinuity; as far as terms of the first order in v, we have

$$
x / t = v - c \cong - c _ {0} + \left(1 + \frac {\rho_ {0}}{c _ {0}} \frac {\mathrm{d} c _ {0}}{\mathrm{d} \rho_ {0}}\right) = - c _ {0} + \alpha_ {0} v,
$$

where $\alpha$ is defined by (102.2), and the suffix 0, which denotes values for $v = 0$ , will be omitted henceforward. As far as second-order small terms the velocity in the wave propagated to the left obeys equation (6) in §93, Problem 1, or Burgers' equation

$$
\frac {\partial u}{\partial t} + u \frac {\partial u}{\partial \zeta} = \mu \frac {\partial^ {2} u}{\partial \zeta^ {2}},
$$

where $\mu = ac^3$ and the unknown $u = \alpha v$ is expressed as a function of $t$ and $\zeta = x + ct$ ; $\zeta$ measures the distance from the weak discontinuity at any instant. We have to find a continuous solution of this equation with the boundary conditions $u = \zeta / t$ for $\zeta \to \infty$ , $u = 0$ for $\zeta \to -\infty$ , corresponding to flow without dissipation. According to the expression (96.1) for the expansion of a weak discontinuity, $t$ should appear in the solution combined with $\zeta$ as $z = \zeta / \sqrt{t}$ . Such a solution can satisfy the specified boundary conditions if

$$
u (t, \zeta) = (1 / \zeta) \psi (\zeta / \sqrt {t}).
$$

The function $\psi$ is related to $\phi$ in §93, Problem 2, by

$$
- 2 \mu \log \phi = \int \psi (z) d \zeta / \zeta = \int \psi (z) d z / z
$$

so that $\psi$ depends only on $z$ , with

$$
\psi (z) = - 2 \mu z d \log \phi (z) / d z.
$$

Equation (3) in that Problem becomes $2\mu \phi'' = -z\phi'$ , whence

$$
\phi (z) = \int e ^ {- z ^ {2} / 4 \mu} d z.
$$

The solution which satisfies the boundary conditions is

$$
u (z, \zeta) = \frac {2 \mu z}{\zeta} \left[ e ^ {z ^ {2} / 4 \mu} \int_ {z} ^ {\infty} e ^ {- z ^ {2} / 4 \mu} d z \right] ^ {- 1},
$$

<!-- Source PDF p. 385 -->

or finally

$$
v (\zeta , t) = \sqrt {\frac {\mu}{\alpha^ {2} t}} \left[ e ^ {\zeta^ {2} / 4 \mu t} \int_ {\zeta / 2 \sqrt {(\mu t)}} ^ {\infty} e ^ {- z ^ {2}} d z \right] ^ {- 1},
$$

which gives the structure of the weak discontinuity.

---
