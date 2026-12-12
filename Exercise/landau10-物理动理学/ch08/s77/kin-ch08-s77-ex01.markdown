## 题面

> [中文第 10 卷 · §77 · 第 1 题 · 原书 PDF 第 316 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch08-ex-s77-problems.tex) / [英文第 10 卷 · §77 · 第 1 题 · 原书 PDF 第 336 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch08-ex-s77-problems.tex)

求玻色液体在 $\omega\gg\nu$ 时的声吸收系数，其中 $\omega$ 是声波的角频率，$\nu$ 是准粒子的碰撞频率。设温度足够低，准粒子几乎全为声子。（А. Ф. Андреев、И. М. Халатников，1963 年。）

## 解答

### 解题思路

先用零温声波的密度扰动和超流速度求出热声子的分布响应，再把响应代回液体方程。若声子沿波矢方向的速度分量等于声波相速，响应就会出现共振极点，其虚部决定声波沿传播方向的衰减。

### 液体方程与声子的分布响应

以下取 $k_{\mathrm B}=1$。用 $\rho$ 表示平衡质量密度，$n(\varepsilon)=(e^{\varepsilon/T}-1)^{-1}$ 表示平衡声子分布，$\boldsymbol v=\partial\varepsilon/\partial\boldsymbol p$ 表示声子群速度。记 $\mathrm d\Gamma=\mathrm d^3p/(2\pi\hbar)^3$，$\varepsilon_\rho$ 和 $\varepsilon_{\rho\rho}$ 为固定 $\boldsymbol p$ 时能量对密度的一阶和二阶导数。

设扰动正比于 $e^{\mathrm i(kz-\omega t)}$，$v_s$ 为超流速度扰动沿波矢的分量，$x=\cos\theta$，其中 $\theta$ 是 $\boldsymbol p$ 与波矢的夹角。声子在实验室系中的能量扰动为 $\delta\varepsilon=\varepsilon_\rho\delta\rho+pxv_s$。在无碰撞动理方程中，力项为 $-\nabla\delta\varepsilon\cdot\partial n/\partial\boldsymbol p$，所以取因果响应 $\omega\to\omega+\mathrm i0$ 后有

$$
\left(vx-\frac{\omega}{k}-\mathrm i0\right)\delta n
=
\frac{\partial n}{\partial\varepsilon}\,vx
\left(\varepsilon_\rho\delta\rho+pxv_s\right).
$$

质量流密度的一阶扰动由超流质量流和声子动量密度相加得到。超流加速度由单位质量化学势的梯度决定。零温时 $\mathrm d(\mu_0/m)=\mathrm dP_0/\rho=(u_0^2/\rho)\mathrm d\rho$，其中 $u_0$ 是零温声速，$P_0$、$\mu_0$ 分别为零温压强和每粒子化学势，$m$ 是液体粒子的质量。令 $U=\omega/k$，两条液体方程为

$$
\begin{aligned}
U\delta\rho-\rho v_s
&=\int px\,\delta n\,\mathrm d\Gamma,\\
Uv_s-\frac{u_0^2}{\rho}\delta\rho
&=\int\left(n\varepsilon_{\rho\rho}\delta\rho+
\varepsilon_\rho\delta n\right)\mathrm d\Gamma .
\end{aligned}
$$

省去热声子积分，得到 $U=u_0$ 和 $v_s=u_0\delta\rho/\rho$。因此在计算声子对色散关系的一阶修正时，可用

$$
\frac{\delta n}{\delta\rho}
=
\frac{\partial n}{\partial\varepsilon}
\frac{vx}{vx-U-\mathrm i0}
\left(\varepsilon_\rho+\frac{pu_0}{\rho}x\right).
$$

### 共振积分与吸收系数

从两条液体方程消去 $v_s$，得到

$$
U^2-u_0^2
=
\rho\int n\varepsilon_{\rho\rho}\,\mathrm d\Gamma
+
\int\left(Upx+\rho\varepsilon_\rho\right)
\frac{\delta n}{\delta\rho}\,\mathrm d\Gamma .
$$

保留声子谱的首个非线性项，写成 $\varepsilon=u_0p(1+\alpha p^2)$，于是 $v=u_0(1+3\alpha p^2)$。在低温下，典型热声子动量为 $p\sim T/u_0$，共振集中在 $x\simeq 1$。用 $\varepsilon_\rho\simeq p\,\mathrm du_0/\mathrm d\rho$，在光滑分子中取 $x=1$，在分母中保留色散曲率。这样可得到虚部的首项和实部的对数项。上式第一项没有共振分母，只给实部的非对数修正。于是

$$
U^2-u_0^2\simeq
\frac{A u_0^2}{\rho}
\int \frac{p^2}{x-1+3\alpha p^2-\mathrm i0}
\frac{\partial n}{\partial\varepsilon}\,\mathrm d\Gamma,
\qquad
A=\left(1+\frac{\rho}{u_0}\frac{\mathrm du_0}{\mathrm d\rho}\right)^2.
$$

当 $\alpha>0$ 且 $3\alpha p^2\ll1$ 时，极点 $x=1-3\alpha p^2$ 位于积分区间内。用 $1/(y-\mathrm i0)=\operatorname{PV}(1/y)+\mathrm i\pi\delta(y)$，其中 $\operatorname{PV}$ 表示主值，得到

$$
\frac12\int_{-1}^{1}\frac{\mathrm dx}{x-1+3\alpha p^2-\mathrm i0}
=
\frac12\ln\frac{3\alpha p^2}{2-3\alpha p^2}
+\frac{\mathrm i\pi}{2}.
$$

径向积分用声子的正常密度 $\rho_{\mathrm n}$ 表示。它由小漂移速度引起的声子动量密度求得，各向同性给出角平均因子 $1/3$。在径向积分中取 $\varepsilon=u_0p$ 已足以求首项，

$$
\begin{aligned}
\rho_{\mathrm n}
&=-\frac13\int p^2\frac{\partial n}{\partial\varepsilon}\,\mathrm d\Gamma\\
&=\frac{T^4}{6\pi^2\hbar^3u_0^5}
\int_0^\infty y^4\frac{e^y}{(e^y-1)^2}\,\mathrm dy
=\frac{2\pi^2T^4}{45\hbar^3u_0^5},
\end{aligned}
$$

其中 $y=u_0p/T$，积分分部后等于 $4\int_0^\infty y^3/(e^y-1)\,\mathrm dy=4\pi^4/15$。实部只保留大对数时，可在对数内部用 $p\sim T/u_0$，这只会改变非对数项。因而

$$
U^2-u_0^2\simeq
\frac{3A u_0^2\rho_{\mathrm n}}{2\rho}
\left(\ln\frac{u_0^2}{\alpha T^2}-\mathrm i\pi\right).
$$

取实频率 $\omega>0$，写 $k=\omega/(u_0+\delta u)+\mathrm i\gamma$，则振幅沿 $+z$ 方向按 $e^{-\gamma z}$ 衰减。展开得 $U^2-u_0^2\simeq 2u_0(\delta u-\mathrm i u_0^2\gamma/\omega)$。中文 OCR 的对应式漏了虚数单位和一个 $u_0$，后者可由 $\gamma$ 的逆长度量纲核对。最终得到

$$
\boxed{
\gamma=\frac{3\pi\omega}{4u_0}\frac{\rho_{\mathrm n}}{\rho}A,
\qquad
\delta u\simeq\frac{3u_0}{4}\frac{\rho_{\mathrm n}}{\rho}A
\ln\frac{u_0^2}{\alpha T^2}
\quad(\alpha>0).
}
$$

材料中列出的 $3\pi\omega A\rho_{\mathrm n}/(4\rho)$ 具有逆时间量纲，对应实波数时的振幅时间衰减率 $-\operatorname{Im}\omega=u_0\gamma$。若按声强定义空间吸收系数，则为 $2\gamma$。

这里取的是可分辨色散曲率的无碰撞极限。对典型热声子，若用 $\nu$ 估计共振宽度，要求 $\nu/\omega\ll\alpha(T/u_0)^2$ 才能把共振视为位于积分端点内的锐极点。普通压强下的液氦是材料所指的正曲率例子，中文 OCR 的“液氨”应为“液氦”。若低动量声子谱的 $\alpha<0$，则其群速度低于 $u_0$，角积分没有共振极点，上述低温阶的无碰撞吸收为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Under the conditions stated, we can neglect the collision integral in (77.1). We put $\rho = \rho_0 + \delta \rho$ , $n = n_0 + \delta n$ (where $\delta p$ and $\delta n$ are small corrections to the equilibrium density of the liquid and the equilibrium phonon distribution function), and linearize equations (77.1), (77.6) and (77.12) with respect to the small quantities $\delta p$ , $\delta n$ and $v_c$ . Assuming all these proportional to $\exp(-i\omega t + ik.x)$ , we find

$$
(\mathbf {k} \cdot \mathbf {v} - \omega) \delta n = \frac {\partial n}{\partial \epsilon} \mathbf {v} \cdot \mathbf {k} \left(\frac {\partial \epsilon}{\partial \rho} \delta \rho + p \cdot \mathbf {v},\right),\tag{1}
$$

$$
\omega \delta p - {\bf k} \cdot {\bf v}, \rho = \int {\bf k} \cdot p   \delta n   d ^ {3} p / (2 \pi \hbar) ^ {3}\tag{2}
$$

$$
\omega \mathbf {v} _ {1} - \mathbf {k} u _ {0} ^ {2} \delta \rho / \rho = \mathbf {k} \int \left\{n (\partial^ {2} \epsilon / \partial \rho^ {2}) \delta \rho + (\partial \epsilon / \partial \rho) \delta n \right\} d ^ {3} p / (2 \pi \hbar) ^ {3}.\tag{3}
$$

Here we have used the thermodynamic relations

$$
d (\mu_ {0} / m) = d P _ {0} / \rho = u _ {0} ^ {2} d \rho / \rho ,
$$

where $u_{0}$ is the speed of sound at $T = 0$ : the subscript 0 to $\rho$ and $n$ is omitted here and henceforward. Since the number of phonons is small at temperatures near zero, the expressions on the right of equations (1)-(3) are small corrections. Omitting them altogether, we have from (2) and (3)

$$
\omega = u _ {0} k, \quad \mathbf {v} _ {1} \sim u _ {0} (\delta p / p) \mathbf {k} / k.\tag{4}
$$

<!-- Source PDF p. 337 -->

In the next approximation we substitute these on the right of (1):

$$
\delta n = \frac {\partial n}{\partial \epsilon} \frac {v \cos \theta}{v \cos \theta - \omega / k} \left(\frac {\partial \epsilon}{\partial \rho} + \frac {\rho u _ {0}}{\rho} \cos \theta\right) \delta \rho ,\tag{5}
$$

where $\theta$ is the angle between p and k. The phonon dispersion relation is written

$$
\epsilon (p) = u _ {0} p (1 + \alpha p ^ {2}), \quad v = \partial \epsilon / \partial p = u _ {0} (1 + 3 \alpha p ^ {2}),
$$

including the next term after the linear one in the expansion; for liquid helium at ordinary pressures, $\alpha > 0$ , which means that the phonons are unstable with respect to spontaneous decay.

The presence of a "resonance" denominator in (5) leads (see below) to a large logarithmic factor in the integration. We use only logarithmic accuracy and neglect on the right of (3) the term in $\delta p$ , which does not have such a denominator. Then, eliminating v, from (2) and (3), we finally arrive at the dispersion relation

$$
\frac {\omega^ {2}}{k ^ {2}} - u _ {0} ^ {2} = A \frac {u _ {0} ^ {2}}{\rho} \int \frac {p ^ {2}}{\cos \theta - 1 + 3 \alpha p ^ {2} - i 0} \frac {\partial n}{\partial \epsilon} \frac {d ^ {4} p}{(2 \pi \hbar) ^ {3}},\tag{6}
$$

where

$$
A = \left(1 + \frac {\rho}{u _ {0}} \frac {d u _ {0}}{d \rho}\right) ^ {2}.
$$

The imaginary part of the integral with respect to $\cos \theta$ is determined by passing round the pole (which is in the range of integration $\alpha >0$ ). The real part is calculated with logarithmic accuracy by cutting off the integration at the lower limit $1 - \cos \theta \sim \alpha p^2\sim \alpha T^2 / 1m^2$ and at the upper limit $1 - \cos \theta \sim 1$ . The left-hand side of equation (6) is written as $2u_{d} / 8u - u_{d}\gamma (\omega)$ , where $\gamma$ is the absorption coefficient and $\delta u$ the correction to the speed of output ( $u = u_{d} + \delta u$ ). Calculation of the integral gives

$$
\delta u = (3 \rho_ {u} u _ {0} A / 4 \rho) \log (u _ {0} ^ {2} / \alpha T ^ {2}), \quad \gamma = 3 \pi \omega \rho_ {u} A / 4 \rho ,\tag{7}
$$

where $\mu_{\mathrm{e}} = 2\pi^{2}T^{4} / 45h^{3}u_{0}$ is the phonon part of the normal density of the liquid. The frequency and temperature dependences of $\gamma$ are, of course, the same as those found in §73.

---
