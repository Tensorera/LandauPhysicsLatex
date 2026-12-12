## 题面

> [中文第 2 卷 · §59 · 第 1 题 · 原书 PDF 第 180 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s59-problems.tex) / [英文第 2 卷 · §59 · 第 1 题 · 原书 PDF 第 160 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s59-problems.tex)

求光线与焦散面相切的切点附近的光强分布。

## 解答

### 解题思路

在普通焦散的切点，两条几何光线对应的驻相点合并，因此须在衍射相位中保留沿合并方向的三次项。先求光程对光线转角和观测点法向位移的依赖，再把积分化为艾里积分。

### 切点附近的光程

按图10的记号，在切点 $O$ 的上游取一段波面 $ab$，中心光线从波面上的 $Q$ 点出发并在 $O$ 点与焦散面相切，记 $QO=D$。在所考察的截面内，焦散线 $a'b'$ 是波面曲线 $ab$ 的渐屈线，即波面各点曲率中心的轨迹。设焦散线在 $O$ 处的曲率半径为 $\rho>0$，取指向曲率中心的单位法线为 $\boldsymbol N$，观测点为 $P=O+x\boldsymbol N$。

附近的光线从波面上的 $Q'$ 出发并切于 $O'$。用有符号转角 $\theta$ 标记该光线，取 $\theta>0$ 时 $Q'O'$ 变短。记 $O'$ 处沿传播方向的单位切矢为 $\boldsymbol T(\theta)$，于是 $\boldsymbol N\cdot\boldsymbol T(\theta)=-\sin\theta$。再令 $\rho(u)$ 为转角 $u$ 处的局部曲率半径，$\rho(0)=\rho$。渐屈线的性质给出

$$
Q'O'=D-\int_0^\theta \rho(u)\,\mathrm du,
\qquad
O-O'=\int_0^\theta \rho(u)\boldsymbol T(u)\,\mathrm du.
$$

将 $Q'P$ 的位移矢量沿 $\boldsymbol T(\theta)$ 投影。由于 $D$ 足够大，距离 $R=|Q'P|$ 可由这个纵向投影求得所需的低阶项，横向偏移对距离的修正从二阶才开始。于是

$$
\begin{aligned}
R
&\simeq D-x\sin\theta
+\int_0^\theta \rho(u)\bigl(\cos(\theta-u)-1\bigr)\,\mathrm du\\
&\simeq D-x\theta-\frac{\rho}{6}\theta^3.
\end{aligned}
$$

最后一项来自 $-\rho\int_0^\theta(\theta-u)^2\,\mathrm du/2$。几何光线对应 $\partial R/\partial\theta=0$，即 $\theta^2\simeq-2x/\rho$。因此 $x<0$ 一侧有两条局部几何光线，$x>0$ 一侧是这对光线的影区。

### 艾里分布及其归一化

在短波近似下，衍射积分的主要贡献来自切点对应的小角区域。沿 $\theta$ 方向，把缓慢变化的振幅、距离因子和积分测度中的平滑因子取为局部常量。若保留波面上的另一个横向积分，它在普通折叠焦散处仍可用非退化的驻相近似，其因子也并入振幅。略去公共相位 $\mathrm{e}^{\mathrm{i}kD}$，其中 $k=2\pi/\lambda$，得到

$$
u(P)\propto
\int_{-\infty}^{\infty}
\exp\!\left[-\mathrm{i}k\left(x\theta+\frac{\rho}{6}\theta^3\right)\right]
\,\mathrm d\theta.
$$

令 $\xi=(k\rho/2)^{1/3}\theta$，并定义自然的法向长度尺度 $\ell=(\rho/2k^2)^{1/3}$、无量纲距离 $t=x/\ell$。相位化为 $-(t\xi+\xi^3/3)$，正负 $\xi$ 的积分相加得到余弦积分。因此

$$
u(P)\propto \Phi(t),
\qquad
\Phi(t)=\frac{1}{\sqrt{\pi}}\int_0^\infty
\cos\!\left(\frac{\xi^3}{3}+t\xi\right)\,\mathrm d\xi
=\sqrt{\pi}\,\operatorname{Ai}(t).
$$

设几何光学在亮区给出的两条光线强度之和为 $I_{\rm geom}(x)\simeq A/\sqrt{-x}$。这里 $A$ 是强度奇异项的系数。该幂律也可由两条射线的驻相曲率看出：在各驻相点，$|\partial^2 R/\partial\theta^2|\simeq\rho|\theta|\propto\sqrt{-x}$，单条光线的强度与这个曲率的倒数成正比。

在 $-t\gg1$ 时，艾里函数的渐近式为

$$
\Phi(t)\simeq (-t)^{-1/4}
\sin\!\left(\frac23(-t)^{3/2}+\frac{\pi}{4}\right).
$$

若写 $I=C\Phi^2(x/\ell)$，对快速振荡取平均便有 $\overline I\simeq C\sqrt{\ell}/(2\sqrt{-x})$。与几何光学匹配，得到 $C=2A/\sqrt{\ell}$。所以普通焦散处的局部强度分布为

$$
\boxed{
I(x)=\frac{2A}{\sqrt{\ell}}\,\Phi^2\!\left(\frac{x}{\ell}\right),
\qquad
\ell=\left(\frac{\rho}{2k^2}\right)^{1/3}.
}
$$

### 影区、亮区与峰值

在影区 $x\gg\ell$，用 $\Phi(t)\simeq \mathrm e^{-2t^{3/2}/3}/(2t^{1/4})$，得到指数衰减

$$
I(x)\simeq \frac{A}{2\sqrt{x}}
\exp\!\left[-\frac43\left(\frac{x}{\ell}\right)^{3/2}\right].
$$

在亮区 $-x\gg\ell$，两条光线干涉，强度为

$$
I(x)\simeq \frac{2A}{\sqrt{-x}}
\sin^2\!\left[\frac23\left(\frac{-x}{\ell}\right)^{3/2}
+\frac{\pi}{4}\right],
\qquad
\overline I(x)\simeq \frac{A}{\sqrt{-x}}.
$$

这两个渐近式都要求观测点仍处于局部焦散近似适用的范围。艾里函数的最大峰位于 $t\simeq-1.019$，此处 $\Phi\simeq0.949$，故最亮条纹在亮区的 $x\simeq-1.019\,\ell$ 处。由强度公式计算，

$$
I_{\max}\simeq 2.02\,A k^{1/3}\rho^{-1/6},
\qquad
I(0)\simeq 0.89\,A k^{1/3}\rho^{-1/6},
$$

其中切点处用了 $\Phi(0)\simeq0.629$。固定入射条件和焦散几何时，峰值与切点强度都按 $\lambda^{-1/3}$ 增大，法向条纹尺度则按 $\lambda^{2/3}$ 缩小。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: To solve the problem, we use formula (59.2), taking the integral in it over any wave surface which is sufficiently far from the point of tangency of the ray to the caustic. In Fig. 10, ab is a section of this wave surface, and $a'b'$ is a section of the caustic; $a'b'$ is the evolute of the curve

FIG. 10. [English PDF p. 160]

ab. We are interested in the intensity distribution in the neighborhood of the point O where the ray QO is tangent to the caustic; we assume the length D of the segment QO of the ray to be large. We denote by x the distance from the point O along the normal to the caustic, and assume positive values x for points on the normal in the direction of the center of curvature.

The integrand in (59.2) is a function of the distance R from the arbitrary point $Q'$ on the wave surface to the point P. From a well-known property of the evolute, the sum of the length of the segment $Q'O'$ of the tangent at the point $O'$ and the length of the arc $OO'$ is equal to the length QO of the tangent at the point O. For points O and $O'$ which are near to each other we have $OO' = \theta\varrho$ ( $\varrho$ is the radius of curvature of the caustic at the point O). Therefore the length $Q'O' = D - \theta\varrho$ . The distance $Q'O$ (along a straight line) is approximately (the angle $\theta$ is assumed to be small)

$$
Q ^ {\prime} O \cong Q ^ {\prime} O ^ {\prime} + \varrho \sin \theta = D - \theta \varrho + \varrho \sin \theta \cong D - \varrho \frac {\theta^ {3}}{6}.
$$

Finally, the distance $R = Q'P$ is equal to $R \cong Q'O - x\sin \theta \cong Q'O - x\theta$ , that is,

$$
R \cong D - x \theta - \frac {1}{6} \varrho \theta^ {3}.
$$

Substituting this expression in (59.2), we obtain

$$
u _ {p} \sim \int_ {- \infty} ^ {+ \infty} e ^ {- i k x \theta - i \frac {k Q}{6} \theta^ {3}} d \theta = 2 \int_ {0} ^ {\infty} \cos \left(k x \theta + \frac {k Q}{6} \theta^ {3}\right) d \theta
$$

(the slowly varying factor $1 / D$ in the integrand is unimportant compared with the exponential factor, so we assume it constant). Introducing the new integration variable $\xi = (k\varrho /2)^{1 / 3}\theta$ , we get

$$
u _ {p} \sim \Phi \left(x \left(\frac {2 k ^ {2}}{\varrho}\right) ^ {1 / 3}\right),
$$

where $\Phi(t)$ is the Airy function.†

For the intensity $I \sim |u_p|^2$ , we write:

$$
I = 2 A \left(\frac {2 k ^ {2}}{\varrho}\right) ^ {1 / 6} \Phi^ {2} \left(x \left(\frac {\overline {{{{2 k ^ {2}}}}}}{\varrho}\right) ^ {1 / 3}\right)
$$

(concerning the choice of the constant factor, cf. below).

For large positive values of x, we have from this the asymptotic formula

$$
I \approx \frac {A}{2 \sqrt {x}} \exp \left\{- \frac {4 x ^ {3 / 2}}{3} \sqrt {\frac {2 k ^ {2}}{\varrho}} \right\},
$$

† The Airy function $\Phi(t)$ is defined as

$$
\Phi (t) = \frac {1}{\sqrt {\pi}} \int_ {0} ^ {\infty} \cos \left(\frac {\xi^ {3}}{3} + \xi t\right) d \xi .\tag{1}
$$

(see Quantum Mechanics, Mathematical Appendices, § b). For large positive values of the argument, the asymptotic expression for $\Phi(t)$ is

$$
\Phi (t) \approx \frac {1}{2 t ^ {1 / 4}} \exp \left(- \frac {2}{3} t ^ {3 / 2}\right),\tag{2}
$$

that is, $\Phi(t)$ goes exponentially to zero. For large negative values of $t$ , the function $\Phi(t)$ oscillates with decreasing amplitude according to the law:

$$
\Phi (t) \approx \frac {1}{(- t) ^ {1 / 4}} \sin \left(\frac {2}{3} (- t) ^ {3 / 2} + \frac {\pi}{4}\right).\tag{3}
$$

The Airy function is related to the MacDonald function (modified Hankel function) of order 1/3:

$$
\Phi (t) = \sqrt {t / 3 \pi} K _ {1 / 3} (\frac {2}{3} t ^ {3 / 2}).\tag{4}
$$

Formula (2) corresponds to the asymptotic expansion of $K_{\nu}(t)$ :

$$
K _ {v} (t) \approx \sqrt {\frac {\pi}{2 t}} e ^ {- t}.
$$

that is, the intensity drops exponentially (shadow region). For large negative values of $x$ , we have

$$
I \approx \frac {2 A}{\sqrt {- x}} \sin^ {2} \left\{\frac {2 (- x) ^ {3 / 2}}{3} \sqrt {\frac {2 k ^ {2}}{\varrho}} + \frac {\pi}{4} \right\},
$$

that is, the intensity oscillates rapidly; its average value over these oscillations is

$$
\bar {I} = \frac {A}{\sqrt {- x}}.
$$

From this meaning of the constant A is clear—it is the intensity far from the caustic which would be obtained from geometrical optics neglecting diffraction effects.

The function $\Phi(t)$ attains its largest value, 0.949, for t = -1.02; correspondingly, the maximum intensity is reached at $x(2k^{2}/\varrho)^{1/3} = -1.02$ , where

$$
I = 2. 0 3 A k ^ {1 / 3} \varrho^ {- 1 / 6}.
$$

At the point where the ray is tangent to the caustic $(x = 0)$ , we have $I = 0.89\,Ak^{1/3}\,q^{-1/6}$ [since $\Phi(0) = 0.629$ ].

Thus near the caustic the intensity is proportional to $k^{1/3}$ , that is, to $\lambda^{-1/3} (\lambda$ is the wavelength). For $\lambda \to 0$ , the intensity goes to infinity, as it should (see § 54).

[Source: The Classical Theory of Fields, §59, Problem 1, English PDF pp. 160–162.]

---
