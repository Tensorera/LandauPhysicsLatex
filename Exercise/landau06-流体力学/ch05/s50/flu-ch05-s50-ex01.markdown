## 题面

> [中文第 6 卷 · §50 · 第 1 题 · 原书 PDF 第 234 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s50-problems.tex) / [英文第 6 卷 · §50 · 第 1 题 · 原书 PDF 第 211 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s50-problems.tex)

厚度为 $2l$ 的物质层夹在两个平行平面之间，两平面均保持在温度 $T_0$。层内分布着式（50.11）所给的体积热源，其单位体积、单位时间的放热量为 $Q_0\exp[\alpha(T-T_0)]$，其中 $Q_0>0$、$\alpha>0$，热导率 $\varkappa$ 为常量。求定常温度分布存在的条件（Д. А. 弗兰克-卡梅涅茨基，1939）。

## 解答

### 解题思路

发热使温度曲线向下弯，两壁等温，因此可以从层中央的最高温度出发描述整条曲线。把边界条件改写成发热参数与最高温度的关系，再找这个发热参数能达到的最大值。

### 用最高温度参数化定常解

从一侧平面起沿法线取坐标 $x$。定常时，导热带走的热量与局部发热相平衡，因此

$$
\varkappa\frac{\mathrm d^2T}{\mathrm dx^2}
+Q_0e^{\alpha(T-T_0)}=0,\qquad T(0)=T(2l)=T_0.
$$

令 $\tau=\alpha(T-T_0)$、$\xi=x/l$，并用撇号表示对 $\xi$ 求导，得到

$$
\tau''+\lambda e^\tau=0,\qquad
\lambda=\frac{\alpha Q_0l^2}{\varkappa},\qquad
\tau(0)=\tau(2)=0.
$$

由于 $\tau''<0$，曲线有唯一的最高点。把曲线关于最高点反射，反射前后的曲线在该点具有相同的温度和零斜率。由常微分方程初值解的唯一性，两侧曲线互为镜像。两壁温度相等，最高点因而位于 $\xi=1$。记 $\tau(1)=\tau_0$。

将方程乘以 $2\tau'$ 并积分，再用 $\tau'(1)=0$ 确定积分常数，得

$$
(\tau')^2=2\lambda(e^{\tau_0}-e^\tau).
$$

左半层内 $\tau'>0$。从左壁积分到中心，得

$$
1=\frac{1}{\sqrt{2\lambda}}
\int_0^{\tau_0}\frac{\mathrm d\tau}{\sqrt{e^{\tau_0}-e^\tau}}.
$$

作代换 $u=e^{(\tau_0-\tau)/2}$，积分化为

$$
\int_0^{\tau_0}\frac{\mathrm d\tau}{\sqrt{e^{\tau_0}-e^\tau}}
=2e^{-\tau_0/2}\int_1^{e^{\tau_0/2}}\frac{\mathrm du}{\sqrt{u^2-1}}
=2e^{-\tau_0/2}\operatorname{arcosh}(e^{\tau_0/2}).
$$

令 $b=\operatorname{arcosh}(e^{\tau_0/2})$，于是

$$
\tau_0=2\ln\cosh b,\qquad
\lambda=\frac{2b^2}{\cosh^2 b}.
$$

积分关系给出了每个 $b>0$ 对应的发热参数。相应的温度曲线可以显式写成

$$
\tau(\xi)=2\ln\frac{\cosh b}{\cosh[b(\xi-1)]}.
$$

它在两壁取零，且 $\tau''=-2b^2/\cosh^2[b(\xi-1)]$，代回可直接验证方程。

### 求临界发热强度

对 $\lambda(b)$ 求导，

$$
\frac{\mathrm d\lambda}{\mathrm db}
=\frac{4b}{\cosh^2 b}(1-b\tanh b).
$$

$b\tanh b$ 从零严格增大到无穷大，而 $\lambda(b)$ 在 $b\to0$ 和 $b\to\infty$ 时都趋于零。因此唯一的最大值由 $b_{\mathrm{cr}}\tanh b_{\mathrm{cr}}=1$ 决定。数值上，

$$
b_{\mathrm{cr}}\simeq1.19968,\qquad
\lambda_{\mathrm{cr}}\simeq0.87846,\qquad
\tau_{0,\mathrm{cr}}\simeq1.19.
$$

所以正热源下定常温度分布存在的条件为

$$
\boxed{\frac{\alpha Q_0l^2}{\varkappa}\leq \lambda_{\mathrm{cr}}\simeq0.87846.}
$$

低于临界值时有两支定常解，临界处两支合并，超过临界值时没有满足两壁温度条件的定常解。若 $Q_0=0$，定常解为 $T=T_0$。

### 两支定常解的线性稳定性

用热扩散时间把时间无量纲化后，小扰动 $\eta$ 满足 $\partial_t\eta=L\eta$，其中 $L=\partial_\xi^2+\lambda e^\tau$，扰动在两壁为零。沿定常解族对 $b$ 求导，得到

$$
L\frac{\partial\tau}{\partial b}=-\lambda'(b)e^\tau.
$$

层内有 $\partial_b\tau=2[\tanh b-(\xi-1)\tanh(b(\xi-1))]>0$。将上式乘以 $L$ 的最大特征值 $\sigma$ 对应的正特征函数并积分。利用 $L$ 的自伴性，等式左边与 $\sigma$ 同号，右边与 $-\lambda'(b)$ 同号。于是低中心温度支有 $\sigma<0$，线性稳定。高中心温度支有 $\sigma>0$，线性不稳定。临界处 $\sigma=0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The equation for steady heat conduction is here

$$
\kappa \mathrm{d} ^ {2} T / \mathrm{d} x ^ {2} = - Q _ {0} e ^ {\alpha (T - T _ {0})},
$$

with the boundary conditions $T = T_0$ for $x = 0$ and $x = 2l$ (2l being the thickness of the layer). We introduce the dimensionless variables $\tau = \alpha(T - T_0)$ and $\xi = x / l$ . Then

$$
\tau^ {\prime \prime} + \lambda e ^ {\tau} = 0, \quad \lambda = Q _ {0} \alpha l ^ {2} / \kappa .
$$

Integrating this equation once (after multiplying by $2\tau'$ ), we find

$$
\tau^ {\prime 2} = 2 \lambda (e ^ {\tau_ {0}} - e ^ {\tau}),
$$

where $\tau_{0}$ is a constant, which is evidently the maximum value of $\tau$ ; by symmetry, this value must be attained halfway through the layer, i.e. for $\xi = 1$ . Hence a second integration, with the condition $\tau = 0$ for $\xi = 0$ , gives

$$
\frac {1}{\sqrt {(2 \lambda)}} \int_ {0} ^ {\tau_ {0}} \frac {\mathrm{d} \tau}{\sqrt {(e ^ {\tau_ {0}} - e ^ {\tau})}} = \int_ {0} ^ {1} \mathrm{d} \xi = 1.
$$

Effecting the integration, we have

$$
e ^ {- \frac {1}{2} \tau_ {0}} \cosh^ {- 1} e ^ {\frac {1}{2} \tau_ {0}} = \sqrt {(\frac {1}{2} \lambda)}.\tag{1}
$$

The function $\lambda(\tau_0)$ determined by this equation has a maximum $\lambda = \lambda_{\mathrm{cr}}$ for a definite value $\tau_0 = \tau_{0,\mathrm{cr}}$ ; if $\lambda > \lambda_{\mathrm{cr}}$ , there is no solution satisfying the boundary conditions. The numerical values are $\lambda_{\mathrm{cr}} = 0.88$ , $\tau_{0,\mathrm{cr}} = 1.2.\dagger\dagger$

<!-- Source footnote, PDF p. 211 -->
† A more detailed discussion of related topics is given by Frank-Kamenetskii in Diffusion and Heat Transfer in Chemical Kinetics, New York 1969.

<!-- Source footnote, PDF p. 211 -->
$\ddagger$ Only the smaller of the two roots of equation (1) for $\lambda < \lambda_{\text{cr}}$ corresponds to a stable temperature distribution.

<!-- Source footnote, PDF p. 211 -->
†† The corresponding values for a spherical region (with radius $l$ ) are $\lambda_{\mathrm{cr}} = 3\cdot 32$ , $\tau_{0,\mathrm{cr}} = 1\cdot 47$ , and for an infinite cylinder $\lambda_{\mathrm{cr}} = 2\cdot 00$ , $\tau_{0,\mathrm{cr}} = 1\cdot 36$ .

---
