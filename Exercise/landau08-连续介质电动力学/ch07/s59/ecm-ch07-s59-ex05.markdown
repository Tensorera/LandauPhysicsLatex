## 题面

> [中文第 8 卷 · §59 · 第 5 题 · 原书 PDF 第 275 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s59-problems.tex) / [英文第 8 卷 · §59 · 第 5 题 · 原书 PDF 第 221 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s59-problems.tex)

把单轴金属晶体切成平面，使表面法线与晶体的对称主轴成 $\theta$ 角。考虑温差电效应，求该表面的阻抗（M. I. 卡冈诺夫、V. M. 楚克尔尼克，1958）。

采用高斯单位制，在正常趋肤效应的磁准静态近似下，将金属视为占据半空间。设电阻率、热导率和温差电系数张量均为对称的单轴张量。分别讨论等温表面和绝热表面，并求出两个独立切向极化的阻抗。

## 解答

### 解题思路

取 $x$ 轴沿晶体主轴在表面上的投影。沿 $x$ 的电流可通过温差电系数 $\alpha_{xz}$ 产生法向热流，温度梯度又会改变切向电场。先求两种耦合衰减模，再用表面的热边界条件确定它们的比例。

### 坐标、输运关系与场方程

取金属占据 $z>0$，$z$ 轴沿内法线 $\hat{\mathbf z}$，晶体主轴的单位矢量为 $\mathbf n=(\sin\theta,0,\cos\theta)$。任一对称单轴张量 $X$ 都可写成 $X_{ij}=X_\perp\delta_{ij}+(X_\parallel-X_\perp)n_i n_j$。所需分量为

$$
\begin{aligned}
\rho_{xx}&=\rho_\parallel\sin^2\theta+\rho_\perp\cos^2\theta,
&\rho_{yy}&=\rho_\perp,\\
\kappa_{zz}&=\kappa_\parallel\cos^2\theta+\kappa_\perp\sin^2\theta,
&\alpha_{xz}&=\alpha_{zx}
=(\alpha_\parallel-\alpha_\perp)\sin\theta\cos\theta .
\end{aligned}
$$

这些张量的 $xy$ 和 $yz$ 分量均为零。以下省略共同的时间因子 $e^{-i\omega t}$，取 $\omega>0$，撇号表示对 $z$ 求导。定义表面阻抗张量为 $\mathbf E_t=\boldsymbol{\zeta}(\mathbf H_t\times\hat{\mathbf z})$。

先令表面磁场沿 $y$ 轴。由对称性，$H_y$ 所激发的电磁场与另一切向极化解耦。在本节采用的非磁性近似下，$\mathbf B=\mathbf H$。安培定律和法拉第定律给出

$$
-H_y'=\frac{4\pi}{c}j_x,\qquad j_y=j_z=0,\qquad
E_x'=\frac{i\omega}{c}H_y.
$$

在这个极化中 $E_y'=0$，而扰动在深处消失，所以 $E_y=0$。记平均温度为 $\bar T$，温度扰动的复振幅为 $\tau$，单位体积热容量为 $C$。线性化时，在输运系数和热电热流中用 $\bar T$，焦耳热是场振幅的二阶量。于是

$$
E_x=\rho_{xx}j_x+\alpha_{xz}\tau',\qquad
q_z=\bar T\alpha_{xz}j_x-\kappa_{zz}\tau',\qquad
q_z'=i\omega C\tau.
$$

法向电场由 $E_z=\rho_{zx}j_x+\alpha_{zz}\tau'$ 给出。表面电荷允许 $E_z$ 在界面两侧跳变，求切向阻抗时无需为它另加连续条件。

### 两种衰减模

令 $E_T=-\alpha_{xz}\tau'$，并定义

$$
k^2=\frac{4\pi i\omega}{c^2\rho_{xx}},\qquad
a=\frac{\bar T\alpha_{xz}^2}{\rho_{xx}\kappa_{zz}},\qquad
b=\frac{c^2 C\rho_{xx}}{4\pi\kappa_{zz}}.
$$

这里 $a$ 和 $b$ 都无量纲，且 $k$ 取虚部为正的根。由 $j_x=(E_x+E_T)/\rho_{xx}$ 以及 $E_x''=(i\omega/c)H_y'$，得第一个场方程。再利用

$$
q_z=\frac{\kappa_{zz}}{\alpha_{xz}}
\bigl[aE_x+(1+a)E_T\bigr],\qquad
q_z''=-\frac{i\omega C}{\alpha_{xz}}E_T
$$

消去热流，得第二个场方程。两式合写为

$$
\begin{aligned}
E_x''+k^2(E_x+E_T)&=0,\\
(1+a)E_T''+k^2\bigl[(b-a)E_T-aE_x\bigr]&=0.
\end{aligned}
$$

含 $1/\alpha_{xz}$ 的中间步骤适用于有耦合的情形。若 $\alpha_{xz}=0$，电磁方程直接退化为 $E_x''+k^2 E_x=0$。

把单个衰减模写成 $e^{ik_jz}$，令 $\lambda_j=k_j^2/k^2$。第一式给出该模中 $E_T=(\lambda_j-1)E_x$，代入第二式得

$$
(1+a)\lambda_j^2-(1+b)\lambda_j+b=0,
\qquad
\lambda_{1,2}=
\frac{1+b\pm\sqrt{(1-b)^2-4ab}}{2(1+a)}.
$$

$k_j$ 均取虚部为正的根。记两模的 $E_x$ 振幅为 $A_1,A_2$，则

$$
E_x(z)=\sum_{j=1}^2 A_j e^{ik_jz},\qquad
E_T(z)=\sum_{j=1}^2(\lambda_j-1)A_j e^{ik_jz}.
$$

由 $H_y=cE_x'/(i\omega)$，表面阻抗为

$$
\zeta_{xx}=\frac{E_x(0)}{H_y(0)}
=\frac{\omega}{c}\frac{A_1+A_2}{k_1A_1+k_2A_2},
\qquad \zeta_{yx}=0.
$$

### 等温边界与绝热边界

令 $x_j=k_j/k$。由特征方程的根与系数关系，并取上述衰减分支，

$$
p=x_1x_2=\sqrt{\frac{b}{1+a}},\qquad
s=x_1+x_2=\sqrt{\frac{1+b}{1+a}+2p}.
$$

无温差电耦合时，这一极化的阻抗是

$$
\zeta_x^{(0)}=\frac{\omega}{ck}
=(1-i)\sqrt{\frac{\omega\rho_{xx}}{8\pi}}.
$$

**等温边界。** 每一模的温度振幅由 $E_T=-\alpha_{xz}\tau'$ 得出，故 $\tau(0)=0$ 给出 $f_1A_1+f_2A_2=0$，其中 $f_j=(x_j^2-1)/x_j$。因此

$$
\frac{\zeta_{xx}^{\mathrm{(is)}}}{\zeta_x^{(0)}}
=\frac{f_2-f_1}{x_1 f_2-x_2 f_1}
=\frac{(x_2-x_1)(1+1/p)}{(x_2-x_1)s/p}
=\frac{1+p}{s}.
$$

**绝热边界。** 代入各模的 $E_T$，可将 $q_z(0)=0$ 写为 $g_1A_1+g_2A_2=0$，其中 $g_j=(1+a)x_j^2-1$。于是

$$
\frac{\zeta_{xx}^{\mathrm{(ad)}}}{\zeta_x^{(0)}}
=\frac{g_2-g_1}{x_1g_2-x_2g_1}
=\frac{(1+a)s}{1+(1+a)p}.
$$

两式在两根重合时取连续极限。此时两个指数解的差除以根之差，极限中产生带 $z$ 因子的第二个衰减解。

对普通金属常用的 $a\ll 1$ 情形，记 $t=\sqrt b$。展开得 $p=t(1-a/2)+O(a^2)$，$s=1+t-a(1+t+t^2)/[2(1+t)]+O(a^2)$，因而

$$
\begin{aligned}
\zeta_{xx}^{\mathrm{(is)}}
&=\zeta_x^{(0)}
\left[1+\frac{a}{2(1+\sqrt b)^2}+O(a^2)\right],\\
\zeta_{xx}^{\mathrm{(ad)}}
&=\zeta_x^{(0)}
\left[1+\frac{a(1+2\sqrt b)}{2(1+\sqrt b)^2}+O(a^2)\right].
\end{aligned}
$$

中文材料的绝热式把 $a(1+2\sqrt b)$ 写成了相加。热电耦合消失时两式都必须回到 $\zeta_x^{(0)}$，这个极限也可用来核对乘积。英文材料中 $a$ 的定义一处写成 $\alpha_{xx}^2$，但耦合来自法向温度梯度和切向电流，两个输运方程给出的是 $\alpha_{xz}\alpha_{zx}=\alpha_{xz}^2$。当 $\theta=0$ 或 $\pi/2$ 时，$\alpha_{xz}=0$，两种边界的热电修正均消失。

### 磁场沿 $x$ 轴

这时 $j_x=j_z=0$，只有 $j_y= cH_x'/(4\pi)$。由于 $\alpha_{zy}=0$，$j_y$ 不产生法向热流。温度方程是无源的，在等温或绝热边界以及深处扰动消失的条件下都有 $\tau=0$。于是 $E_x=0$，$E_y=\rho_{yy}j_y$，且 $E_y'=-i\omega H_x/c$。按所取的阻抗定义，

$$
\zeta_{yy}=-\frac{E_y(0)}{H_x(0)}
=(1-i)\sqrt{\frac{\omega\rho_{yy}}{8\pi}},
\qquad \zeta_{xy}=0.
$$

中英材料把 $\rho_{yy}$ 写进了两种极化共用的无耦合阻抗。沿 $x$ 的电流实际由 $\rho_{xx}$ 决定，沿 $y$ 的电流由 $\rho_{yy}$ 决定。只有 $\rho_{xx}=\rho_{yy}$ 时，两个基准阻抗才相同。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the crystal surface as the $xy$ -plane, and the $z$ -axis along the inward normal to the surface; let the principal axis of symmetry of the crystal be in the $xz$ -plane at an angle $\theta$ to the $z$ -axis. Let the magnetic field on the surface be in the $y$ -direction: $H_{y} = H_{0}e^{-i\omega t}$ . Then it is in this direction everywhere within the metal also. Since all quantities depend only on $z$ (and on the time as $e^{-i\omega t}$ ), we find that Maxwell's equations (58.1), (58.4) become

$$
- H _ {y} ^ {\prime} = 4 \pi j _ {x} / c, \quad j _ {y} = j _ {z} = 0, \quad E _ {x} ^ {\prime} = i \omega H _ {y} / c,\tag{1}
$$

and $E_{y}^{\prime} = 0$ , whence $E_{y} = 0$ ; the prime denotes differentiation with respect to $z$ . To take account of the thermoelectric effect, we must include also the equation of thermal conduction, $C\bar{c}T / \partial t + \mathrm{div}\mathbf{q} = 0$ , or

$$
- i \omega C \tau + q _ {z} ^ {\prime} = 0,
$$

$$
\begin{array}{c} \text {where} \tau \\ \text {vol.} \end{array}\tag{2}
$$

where $\tau$ is a variable increment of the mean temperature: $T = \overline{T} +\tau ,C$ the specific heat of the metal per unit volume, and q the heat flux density, j and q are related to the field E and the temperature gradient by (26.12). The tensors $\rho_{ik} = \sigma^{-1}_{ik}$ and $\kappa_{ik}$ are symmetrical. We shall suppose the symmetry of the crystal to be such that $\alpha_{ik}$ and symmetrical also. With the above choice of the $x,y$ and $z$ axes, we have

$$
\begin{array}{r l} & {\rho_ {x x} = \rho_ {\parallel} \sin^ {2} \theta + \rho_ {\perp} \cos^ {2} \theta , \rho_ {y y} = \rho_ {\perp},} \\ & {\rho_ {z z} = \rho_ {\parallel} \cos^ {2} \theta + \rho_ {\perp} \sin^ {2} \theta , \rho_ {x y} = \rho_ {y z} = 0,} \\ & {\rho_ {x z} = (\rho_ {\parallel} - \rho_ {\perp}) \sin \theta \cos \theta ,} \end{array}
$$

where $\rho_{1}$ and $\rho_{\perp}$ are the principal values of the tensor $\rho_{ik}$ along the crystal axis and in the plane perpendicular to it; similar expressions are valid for $\kappa_{ik}$ and $\alpha_{ik}$ . Then, from (26,12),

$$
\begin{array}{r} E _ {x} = \rho_ {x x} j _ {x} + \alpha_ {x z} \tau^ {\prime}, q _ {z} = T \alpha_ {z x} j _ {x} - \kappa_ {z z} \tau^ {\prime}, \\ E _ {z} = \rho_ {z x} j _ {x} + \alpha_ {z z} \tau^ {\prime}. \end{array}\tag{3}
$$

Elimination of $H_{y}$ from equations (1)-(3) gives

$$
E _ {x} ^ {\prime \prime} + k ^ {2} (E _ {x} + E _ {T}) = 0,\tag{4}
$$

$^{h}E_{I}=-\alpha_{xz}\tau^{\prime}$ and the parameters

$$
(1 + a) E _ {T} ^ {\prime \prime} + k ^ {2} [ (b - a) E _ {T} - a E _ {x} ] = 0,
$$

$$
k ^ {2} = 4 \pi i \omega / c ^ {2} \rho_ {x x}, a = T \alpha_ {x x} ^ {2} / \rho_ {x x} \kappa_ {z z}, b = c ^ {2} C \rho_ {x x} / 4 \pi \kappa_ {z z}.
$$

<!-- Source PDF p. 222 -->

The solution of these two equations for the half-space $z > 0$ occupied by the metal is

$$
E _ {x} = A e ^ {i k _ {1} z} + B e ^ {i k _ {2} z},
$$

$$
E _ {T} = - (1 - k _ {1} ^ {2} / k ^ {2}) A e ^ {i k _ {1} z} - (1 - k _ {2} ^ {2} / k ^ {2}) B e ^ {i k _ {2} z},
$$

where

$$
k _ {1, 2} = k \left[ \frac {1 + b \pm \sqrt {\{(1 - b) ^ {2} - 4 a b \}}}{2 (1 + a)} \right] ^ {\frac {1}{2}};
$$

the imaginary parts of $k_{1}$ and $k_{2}$ must be positive.

The imaginary parts of $k_{1}$ and $k_{2}$ must be positive. The relation between the coefficients $A$ and $B$ is found from the boundary conditions for the temperature; formula (4) gives the field $E_{z}$ in the metal; the normal component of $\mathbf{E}$ is not required to be continuous at the surface of the conductor. According to the definition (59.7a), the surface impedance is

$$
\begin{array}{r l} \zeta_ {x x} & = [ E _ {x} / H _ {y} ] _ {z = 0} \\ & = \frac {\omega}{c} \frac {A + B}{k _ {1} A + k _ {2} B}, \\ \zeta_ {y x} & = 0. \end{array}
$$

The final expressions are as follows for the impedance when $a \ll 1$ (as is in fact true for ordinary metals) in two cases. With an isothermal boundary ( $\tau = 0$ ),

$$
\zeta_ {x x} ^ {(i s)} = \zeta_ {0} [ 1 + a / 2 (1 + \sqrt {b}) ^ {2} ];
$$

with an adiabatic boundary $(q_{z}=0)$ ,

$$
\zeta_ {x x} ^ {(a \ell)} = \zeta_ {0} [ 1 + a (1 + 2 \sqrt {b}) / 2 (1 + \sqrt {b}) ^ {2} ],
$$

where $\zeta_0 = (\omega \rho_{yy} / 8\pi)^{\frac{1}{2}}(1 - i)$ is the impedance when the thermoelectric effect is neglected. The parameter $a$ , and therefore the correction to the impedance, are zero when $\theta = \frac{1}{2}\pi$ or $\theta = 0$ , i.e. when the principal axis is either in the plane of the surface or perpendicular to it.

If the field $\mathbf{H}$ is in the $x$ -direction, then $E_{x} = 0$ , $j_{x} = j_{y} = 0$ , and there is no temperature gradient, so that $\zeta_{yy} = \zeta_0$ .

---
