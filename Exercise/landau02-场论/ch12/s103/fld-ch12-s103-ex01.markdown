## 题面

> [中文第 2 卷 · §103 · 第 1 题 · 原书 PDF 第 370 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s103-problems.tex) / [英文第 2 卷 · §100 · 第 4 题 · 原书 PDF 第 313 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s100-problems.tex)

求一个均匀尘埃球的引力坍缩内部解。尘埃的压强为零，且球内物质在初始时刻处处静止。

英文对照另问。对尘埃状物质，即 $p=0$ 的情形，在随动参考系中求中心对称引力场方程的通解。（R. Tolman，1934）

本题取 $c=1$。

## 解答

### 解题思路

用随物质运动的径向坐标标记球壳，把问题写成各球壳的周长半径 $r(\tau,R)$ 的演化。初始均匀性确定壳内质量随初始半径的变化，初始静止条件确定每一壳的能量函数，两者结合便能看出为什么所有球壳共用同一个尺度因子。

### 球对称尘埃在随动坐标中的通解

以 $R$ 标记球壳，以 $\tau$ 表示尘埃的固有时。尘埃无压强，其流线为测地线，可选用同步随动坐标。记 $\mathrm d\Omega^2=\mathrm d\theta^2+\sin^2\theta\,\mathrm d\varphi^2$，写成

$$
\mathrm ds^2=\mathrm d\tau^2-e^\lambda\mathrm dR^2
-r^2(\tau,R)\,\mathrm d\Omega^2.
$$

其中 $2\pi r$ 是球壳大圆的周长，点和撇分别表示对 $\tau$ 和 $R$ 求偏导。在球壳坐标正则的区间内，随动系中无径向能流，爱因斯坦方程的混合分量给出 $\dot\lambda\,r'=2\dot r'$。对时间积分，再代入零径向压强方程，得到

$$
e^\lambda=\frac{r'^2}{1+f(R)},
\qquad
2r\ddot r+\dot r^{\,2}=f(R).
$$

第二式乘以 $\dot r$ 后，左边可写成 $\partial_\tau(r\dot r^{\,2})$，所以

$$
\dot r^{\,2}=f(R)+\frac{F(R)}{r}.
$$

剩下的密度方程给出

$$
8\pi k\varepsilon=\frac{F'}{r^2r'}.
$$

这里 $f$ 是壳的能量函数，$F$ 是以长度表示的壳内质量函数。事实上，$r(1+g^{ab}\partial_a r\,\partial_b r)=r(\dot r^{\,2}-f)=F$，其中 $a,b$ 只取 $\tau,R$。在与史瓦西真空相接的表面，此量等于外部引力半径。

在有质量的球壳上取 $F>0$。对坍缩支分离变量，令 $\tau_{\mathrm c}(R)$ 为该壳到达 $r=0$ 的时刻，则

$$
\tau_{\mathrm c}(R)-\tau
=\int_0^r\frac{\mathrm d\tilde r}{\sqrt{f+F/\tilde r}}.
$$

积分时 $R$ 固定。对 $f>0$ 用双曲函数代换，对 $f<0$ 用三角函数代换，分别得到

$$
\begin{aligned}
f>0:\quad&
r=\frac{F}{2f}(\cosh u-1),&
\tau_{\mathrm c}-\tau&=\frac{F}{2f^{3/2}}(\sinh u-u),\\
f<0:\quad&
r=\frac{F}{2(-f)}(1-\cos u),&
\tau_{\mathrm c}-\tau&=\frac{F}{2(-f)^{3/2}}(u-\sin u),
\qquad 0\le u\le\pi.
\end{aligned}
$$

坍缩时 $u$ 随 $\tau$ 增大而减小。对 $f=0$，积分直接给出

$$
r=\left(\frac32\sqrt F\,(\tau_{\mathrm c}-\tau)\right)^{2/3}.
$$

这些关系连同度规和密度式构成随动系中的尘埃解。若取膨胀支，可把积分中的 $\tau_{\mathrm c}-\tau$ 换成自 $r=0$ 起算的经过时间。三个径向函数 $f$、$F$ 和时间积分常数中，有一个可通过重标记球壳选定，因此只有两个独立的物理初始分布。

### 均匀且初始静止的球

取 $\tau=0$ 为静止时刻，记 $r_i(R)=r(0,R)$，$\varepsilon_i$ 为均匀的初始密度。密度方程和中心正则条件 $F(0)=0$ 给出

$$
F(R)=\frac{8\pi k\varepsilon_i}{3}\,r_i^3(R).
$$

初始静止要求 $f=-F/r_i$。于是可选取常数 $a_0>0$ 和无量纲壳坐标 $R$，使

$$
2a_0=\sqrt{\frac{3}{8\pi k\varepsilon_i}},
\qquad
r_i=2a_0\sin R,
\qquad
f=-\sin^2 R,
\qquad
F=2a_0\sin^3 R.
$$

在 $f<0$ 的参数解中令 $u=\pi-\eta$，从最大半径处开始计时。由于 $F/[2(-f)^{3/2}]=a_0$ 与球壳无关，同一固有时的各球壳共用一个 $\eta$。内部解为

$$
\boxed{
r(\tau,R)=a(\tau)\sin R,\qquad
a=a_0(1+\cos\eta),\qquad
\tau=a_0(\eta+\sin\eta),\qquad
0\le\eta<\pi.
}
$$

由 $\mathrm da/\mathrm d\tau=-\sin\eta/(1+\cos\eta)$，可见 $\eta=0$ 时物质处处静止，此后 $a$ 单调下降。代入径向度规和密度式得

$$
\begin{aligned}
\mathrm ds^2&=\mathrm d\tau^2
-a^2(\tau)\bigl(\mathrm dR^2+\sin^2 R\,\mathrm d\Omega^2\bigr),\\
8\pi k\varepsilon&=\frac{6a_0}{a^3}
=\frac{6}{a_0^2(1+\cos\eta)^3}.
\end{aligned}
$$

密度在每一固有时切片上都与 $R$ 无关，三维空间切片具有常正曲率，内部度规是闭合尘埃弗里德曼解的一部分。材料中的 $2\pi$ 是完整球面极径坐标范围的误写，完整空间的极径为 $0\le R\le\pi$，本题只取从中心到表面的球冠 $0\le R\le R_0$。若用通常的外部史瓦西区域与初始静止球相接，取 $0<R_0<\pi/2$。改用 $f=\sinh^2R$、$F=2a_0\sinh^3R$ 则得到常负曲率的均匀尘埃解，其壳方程在正半径处无法满足本题的初始静止条件。

### 球面与外部史瓦西时间

设球的初始周长半径为 $r_0=2a_0\sin R_0$，则外部引力半径及坍缩的固有时分别为

$$
r_{\mathrm g}=F(R_0)=r_0\sin^2 R_0,
\qquad
\tau_{\mathrm c}=\pi a_0=\frac{\pi r_0}{2\sin R_0}.
$$

在视界外，球面是从 $r_0$ 处静止释放的径向测地线。由史瓦西时间平移对称性及初始静止条件，

$$
\left(1-\frac{r_{\mathrm g}}{r}\right)\frac{\mathrm dt}{\mathrm d\tau}
=\sqrt{1-\frac{r_{\mathrm g}}{r_0}}=\cos R_0.
$$

令 $q=\sin^2R_0$，$b=\cot R_0$，$u_1=1+\cos\eta$。在球面上 $r=r_0u_1/2$，而 $\mathrm d\tau/\mathrm d\eta=a_0u_1$，故

$$
\frac{1}{r_{\mathrm g}}\frac{\mathrm dt}{\mathrm d\eta}
=\frac{b}{2q}\frac{u_1^2}{u_1-2q}
=\frac{b}{2q}u_1+b+\frac{2bq}{u_1-2q}.
$$

最后一项可用 $x=\tan(\eta/2)$ 积分，化为 $2b\,\mathrm dx/(b^2-x^2)$。取 $t=0$ 与 $\eta=0$ 同时，得到

$$
\frac{t}{r_{\mathrm g}}
=\ln\frac{\cot R_0+\tan(\eta/2)}{\cot R_0-\tan(\eta/2)}
+\cot R_0\left[\eta+\frac{\eta+\sin\eta}{2\sin^2R_0}\right].
$$

球面到达 $r_{\mathrm g}$ 时，$\cos^2(\eta/2)=\sin^2R_0$，即 $\eta=\pi-2R_0$。从视界外趋近这一时刻时，对数项趋于 $+\infty$，而随球面运动的尘埃经过的固有时间有限。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: From equations (6) we see that if $p = 0$ we can set $\nu = 0$ , which gives a unique choice of the time $\tau$ (in other words the reference system can be chosen to be comoving and at the same time synchronous—in accordance with the general statement on p. 293). In pace of $\mu(R, \tau)$ we introduce the function

$$
r (R, \tau) = e ^ {\mu / 2},
$$

representing the “radius”, defined so that $2\pi r$ is the circumference (of a circle with center at the origin); then the line element is

$$
d s ^ {2} = d \tau^ {2} - e ^ {\lambda} d R ^ {2} - r ^ {2} (R, \tau) (d \theta^ {2} + \sin^ {2} \theta d \varphi^ {2}).
$$

Equation (5) takes the form $\lambda r' = 2\dot{r}'$ , and is immediately integrated over the time, giving

$$
e ^ {\lambda} = \frac {r ^ {\prime 2}}{1 + f}\tag{8}
$$

where $f(R)$ is an arbitrary function subject only to the condition $1 + f > 0$ . Substituting this expression in equation (2) (substitution in (3) gives nothing new), we get:

$$
2 r \ddot {r} + \dot {r} ^ {2} - f = 0.
$$

The first integral of this equation is

$$
\dot {r} ^ {2} = f (R) + \frac {F (R)}{r},\tag{9}
$$

where $F(R)$ is another arbitrary function. Integrating once more, we get:

$$
\begin{array}{l} \tau_ {0} (R) - \tau = \frac {1}{f} \sqrt {f r ^ {2} + F r} - \frac {F}{f ^ {3 / 2}} \sinh^ {- 1} \sqrt {\frac {f r}{F}} \text { for } f > 0, \\ \tau_ {0} (R) - \tau = \frac {1}{f} \sqrt {f r ^ {2} + F r} + \frac {F}{(- f) ^ {3 / 2}} \sin^ {- 1} \sqrt {\frac {- f r}{F}} \text { for } f <   0, \\ r = \left(\frac {3}{2}\right) ^ {2 / 3} F ^ {1 / 3} (\tau_ {0} - \tau) ^ {2 / 3} \text { for } f = 0. \end{array}\tag{10}
$$

In the first two cases the dependence $r(R, \tau)$ can also be given in parametric form:

$$
\begin{array}{l} r = \frac {F}{2 f} (\cosh \eta - 1), \quad \tau_ {0} - \tau = \frac {F}{2 f ^ {3 / 2}} (\sinh \eta - \eta) \quad \text { for } \quad f > 0. \\ r = \frac {F}{- 2 f} (1 - \cos \eta), \quad \tau_ {0} - \tau = \frac {F}{2 (- f) ^ {3 / 2}} (\eta - \sin \eta) \quad \text { for } \quad f <   0 \end{array}\tag{10a}
$$

(where $\eta$ is the parameter). Substituting (8) in (4) and eliminating $f$ by using (9), we find for $\varepsilon$ :

$$
8 \pi k \varepsilon = \frac {F ^ {\prime}}{r ^ {\prime} r ^ {2}}.\tag{11}
$$

Formulas (8)-(11) give the required general solution. We note that it depends essentially not on three, but only on two arbitrary functions determining the relation between $f, F$ and $\tau_0$ , since the coordinate $R$ can still be subjected to an arbitrary transformation $R = R(R')$ . This number corresponds exactly to the maximum possible number of "physically different" arbitrary functions for this case (see p. 276): the initial centrally-symmetric distribution of the matter is fixed by two quantities (the distributions of density and of radial velocity), while a free gravitational field with central symmetry does not exist.

The overall sign in equations (10) is chosen so that the contraction of the sphere corresponds to $\tau-\tau_{0}\rightarrow-0$ . A complete solution for the collapse of the sphere requires specific inclusion of the initial conditions and “matching” on the boundary of the sphere with the Schwarzschild solution for empty space. But the limiting character of the metric inside the sphere follows immediately from the formulas given here.

For $\tau \to \tau_0(R)$ the function $r(R, \tau)$ goes to zero according to the law

$$
r ^ {2} \approx \left(\frac {3}{2}\right) ^ {4 / 3} F ^ {2 / 3} (\tau_ {0} - \tau) ^ {4 / 3},
$$

while the function $e^{\lambda}$ goes to infinity like

$$
e ^ {\lambda} \approx \left(\frac {2}{3}\right) ^ {2 / 3} \frac {\tau_ {0} ^ {\prime 2} F ^ {2 / 3}}{1 + f} \frac {1}{(\tau_ {0} - \tau) ^ {2 / 3}}.
$$

This means that all radial distances (in the comoving reference system) go to infinity, and all azimuthal distances go to zero, while all volumes also go to zero (like $\tau -\tau_0$ ).† Correspondingly, the matter density increases without limit:

$$
8 \pi k \varepsilon \approx \frac {2 F ^ {\prime}}{3 F \tau_ {0} ^ {\prime} (\tau_ {0} - \tau)}.
$$

Thus, in accordance with the remarks in the text, there is a collapse of the whole distribution in to the center.‡

In the spatial case where the function $\tau_0(R) = \text{const}$ (i.e. all the particles of the sphere reach the

center simultaneously) the metric inside the contracting sphere has a different character. In this case

$$
\begin{array}{l} r ^ {2} \approx \left(\frac {3}{2}\right) ^ {4 / 3} F ^ {2 / 3} (\tau_ {0} - \tau) ^ {4 / 3}, \\ e ^ {\lambda} \approx \left(\frac {2}{3}\right) ^ {2 / 3} \frac {F ^ {\prime 2}}{4 F ^ {4 / 3} (f + 1)} (\tau_ {0} - \tau) ^ {4 / 3}, \\ 8 \pi k \varepsilon \approx \frac {4}{3 (\tau_ {0} - \tau) ^ {2}}, \end{array}
$$

i.e. as $\tau \to \tau_0$ all distances, both tangential and radial, tend to zero according to the same law $[\sim (\tau_0 - \tau)^{2 / 3}]$ ; the matter density goes to infinity like $(\tau_0 - \tau)^{-2}$ , and in the limit its distribution tends toward uniformity.

The case $\tau_0 = \text{const}$ includes, in particular, the collapse of a completely homogeneous sphere. Assuming (for example, for $f > 0$ ) $F / 2f^{3/2} = a_0$ , $f = \sinh^2 R$ (where $a_0$ is a constant), we get the metric:

$$
d s ^ {2} = d \tau^ {2} - a ^ {2} (\tau) [ d R ^ {2} + \sinh^ {2} R (d \theta^ {2} + \sin^ {2} \theta d \varphi^ {2}) ],
$$

where the dependence $a(\tau)$ is given by the parametric equations

$$
a = a _ {0} (\cosh \eta - 1), \quad \tau_ {0} - \tau = a _ {0} (\sinh \eta - \eta).
$$

The density is

$$
8 \pi k \varepsilon = \frac {6 a _ {0}}{a ^ {3}}.
$$

This solution coincides with the metric of a universe that is completely filled with homogeneous matter (§ 109). This is an entirely natural result, since a sphere cut out of a uniform distribution of matter has central symmetry.

Original footnotes

† The geometry on “planes” passing through the center is thus like that on a cone-shaped surface which is stretching in the course of time along its generators and at the same time contracting along the circles drawn on it.

$\ddagger$ It is understood that for $\varepsilon \to \infty$ the assumption of dustlike matter is not permissible from the physical point of view; one should use the ultrarelativistic equation of state $p = \varepsilon/3$ . It appears that the general character of the contraction is to a large extent independent of the equation of state; see E. M. Lifshitz and I. M. Khalatnikov, JETP 39, 149, 1960, (Soviet Phys.—JETP, 12, 108, 1961).

[Source: The Classical Theory of Fields, §100, Problem 4, English PDF pp. 313–315.]

---
