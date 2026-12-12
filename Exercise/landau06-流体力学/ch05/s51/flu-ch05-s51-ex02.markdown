## 题面

> [中文第 6 卷 · §51 · 第 2 题 · 原书 PDF 第 238 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s51-problems.tex) / [英文第 6 卷 · §51 · 第 2 题 · 原书 PDF 第 214 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s51-problems.tex)

在无穷大介质中，密度 $\rho$ 为常量，比热容 $c_p=c_*T^p$，热导率 $\varkappa=\varkappa_*T^q$。以零温为零焓基准，单位体积的焓为 $W=\rho\int_0^T c_p(s)\,\mathrm ds$，热扩散率可写成 $\chi=aW^n$。初始时刻在整个平面 $x=0$ 上瞬时释放热量，单位面积释放的热量为 $Q$，空间其余各处的初温为零。求此后各时刻的温度分布。

## 解答

### 解题思路

平面热源使问题变成关于法向坐标 $x$ 的一维扩散。先用守恒的单位面积总焓 $Q$ 和扩散时间确定分布的尺度，再求无量纲剖面，并用总焓固定其积分常数。

### 建立相似方程

设 $p>-1$，记 $C=\rho c_* /(p+1)$，则 $W=CT^{p+1}$、$n=(q-p)/(p+1)$，且 $a>0$。对 $t>0$，

$$
\partial_t W=a\,\partial_x(W^n\partial_xW),\qquad
W(x,0)=Q\delta(x).
$$

初始条件是对焓而言的。若热量始终保留在介质中，则 $\int_{-\infty}^{\infty}W\,\mathrm dx=Q$。设扩散宽度为 $L(t)$，则焓的尺度为 $Q/L$。用扩散时间 $L^2/[a(Q/L)^n]$ 与 $t$ 配平，对于 $n>-2$ 得到

$$
L(t)=(aQ^nt)^{1/(2+n)},\qquad
\xi=\frac{x}{L(t)},\qquad
W=\frac{Q}{L(t)}f(\xi),\qquad \int_{\mathbb R}f(\xi)\,\mathrm d\xi=1.
$$

$aQ^nt$ 的量纲为长度的 $2+n$ 次方，所以 $\xi$ 无量纲，$Q/L$ 是体积焓。令 $\beta=1/(2+n)$，则 $L'/L=\beta/t$。代入方程后，时间导数产生 $-\beta(f+\xi f')$，扩散项产生 $(f^nf')'$，从而

$$
(f^nf')'+\beta(\xi f)'=0.
$$

由热源的镜面对称性，$f'(0)=0$，故积分常量为零。在 $f>0$ 的区间，

$$
f^nf'=-\beta\xi f,\qquad
f^n(\xi)=f^n(0)-\frac{n}{2(2+n)}\xi^2\quad(n\ne0).
$$

以下各情形给出 $f$ 后，实际温度统一由

$$
\boxed{T(x,t)=\left[\frac{Q}{C L(t)}f\!\left(\frac{x}{L(t)}\right)\right]^{1/(p+1)}}
$$

求出。

### $n>0$ 时的有限受热区

记 $\xi_0>0$ 为剖面降至零的位置，则

$$
f(\xi)=
\begin{cases}
\displaystyle\left[\frac{n}{2(2+n)}(\xi_0^2-\xi^2)\right]^{1/n},
&|\xi|<\xi_0,\\[4pt]
0,&|\xi|\geq\xi_0.
\end{cases}
$$

在边界上 $f^nf'=-\beta\xi f\to0$，所以把剖面延拓为外部零温满足热流匹配。令 $u=(\xi/\xi_0)^2$，归一化条件化为

$$
1=\left[\frac{n}{2(2+n)}\right]^{1/n}
\xi_0^{1+2/n}
\int_0^1 u^{-1/2}(1-u)^{1/n}\,\mathrm du.
$$

用贝塔积分，有

$$
\boxed{
\xi_0^{2+n}=\frac{2(2+n)}{n}
\left[\frac{\Gamma(3/2+1/n)}{\sqrt{\pi}\,\Gamma(1+1/n)}\right]^n.
}
$$

由 $\Gamma(z+1)=z\Gamma(z)$，也可将其化成材料中式（9）的形式。两个热前沿位于 $x=\pm x_0(t)$，其中 $x_0(t)=\xi_0(aQ^nt)^{1/(2+n)}$。固定 $t$ 时，边缘附近 $\xi_0^2-\xi^2$ 与到边界的距离成正比，故 $W\propto (x_0-|x|)^{1/n}$。

### $-2<n<0$ 时的全空间分布

令 $n=-\nu$，其中 $0<\nu<2$。把中心值写成 $f(0)^{-\nu}=\nu\xi_0^2/[2(2-\nu)]$，得到

$$
f(\xi)=\left[\frac{\nu}{2(2-\nu)}(\xi_0^2+\xi^2)\right]^{-1/\nu},
\qquad -\infty<\xi<\infty.
$$

此处 $\xi_0$ 是归一化所需的尺度参数。剖面处处为正，在远处 $W\propto |x|^{-2/\nu}$，相应的温度按 $|x|^{-2/[\nu(p+1)]}$ 衰减。以 $s=\xi/\xi_0$ 代入归一化积分，并用

$$
\int_{-\infty}^{\infty}(1+s^2)^{-1/\nu}\,\mathrm ds
=\sqrt{\pi}\,\frac{\Gamma(1/\nu-1/2)}{\Gamma(1/\nu)},
$$

可得

$$
\boxed{
\xi_0^{2-\nu}=\frac{2(2-\nu)}{\nu}
\left[\sqrt{\pi}\,\frac{\Gamma(1/\nu-1/2)}{\Gamma(1/\nu)}\right]^\nu.
}
$$

积分收敛恰好要求 $2/\nu>1$。对以上两类归一化剖面，$L(t)\to0$ 当 $t\downarrow0$。用任意有界连续试验函数 $g(x)$ 检验初值，有

$$
\int_{\mathbb R}W(x,t)g(x)\,\mathrm dx
=Q\int_{\mathbb R}f(\xi)g(L(t)\xi)\,\mathrm d\xi
\longrightarrow Qg(0).
$$

所以它们均恢复题给的平面瞬时热源。

### $n=0$ 时的高斯解

此时 $\chi=a$ 为常量，$L=\sqrt{at}$，相似方程一次积分后为 $f'=-\xi f/2$。归一化得到

$$
f(\xi)=\frac{1}{2\sqrt{\pi}}e^{-\xi^2/4},\qquad
\boxed{W(x,t)=\frac{Q}{2\sqrt{\pi at}}\exp\!\left(-\frac{x^2}{4at}\right).}
$$

这也是从 $n>0$ 取极限的结果。由归一化常数的公式和大参数伽马函数比值 $\Gamma(z+1/2)/\Gamma(z)\sim z^{1/2}$，得 $\xi_0^2\sim4/n$。将剖面写成 $f(0)(1-\xi^2/\xi_0^2)^{1/n}$，其形状因子趋于 $e^{-\xi^2/4}$，归一化给出上述高斯前因子。

### $n\leq-2$ 时的适用范围

$|x|^{-2/\nu}$ 在 $\nu\geq2$ 时不可积，因而这样的尾部无法承载有限的总热量 $Q$。同时，式中 $2-\nu$ 在 $\nu=2$ 时为零，在 $\nu>2$ 时变号，正剖面公式本身也只适用于 $0<\nu<2$。

这一限制也可从保持总焓的伸缩看出。对任意 $b>0$，变换 $W_b(x,t)=bW(bx,b^{n+2}t)$ 保持方程和点源初值。若存在由这些数据唯一决定的守恒源解，它就必须服从这个伸缩。$n=-2$ 时，伸缩不改变时间，正半轴和负半轴上的非零剖面只能各自与 $1/|x|$ 成正比，无法归一化。$n<-2$ 时，伸缩要求宽度随 $t^{1/(2+n)}$ 变化，该宽度在 $t\downarrow0$ 时发散，无法恢复集中在原点的热量。因此这一范围没有上述有限总热量的守恒源解。材料中“热量瞬间传至无穷远”的说法描述的是守恒源解失效，无法由发散的归一化积分读出某个有限的远处温度分布。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the one-dimensional case, equation (1) is

$$
\frac {\partial W}{\partial t} = a \frac {\partial}{\partial x} \left(W ^ {n} \frac {\partial W}{\partial x}\right).\tag{4}
$$

From the parameters $Q$ and $a$ and variables $x$ and $t$ at our disposal, we can form only one dimensionless combination,

$$
\zeta = x / (Q ^ {n} a t) ^ {1 / (2 + n)},\tag{5}
$$

$Q$ and $a$ have the dimensions $\mathrm{erg/cm^2}$ and $(\mathrm{cm}^2/\mathrm{sec})(\mathrm{cm}^3/\mathrm{erg})^n$ . Hence the required function $W(x,t)$ must have the form

$$
W = (Q ^ {2} / a t) ^ {1 / (2 + n)} f (\xi),\tag{6}
$$

where the dimensionless function $f(\xi)$ is multiplied by a quantity having the dimensions erg/cm³. With this substitution, equation (4) gives

$$
(2 + n) \frac {\mathrm{d}}{\mathrm{d} \xi} \left(f ^ {n} \frac {\mathrm{d} f}{\mathrm{d} \xi}\right) + \xi \frac {\mathrm{d} f}{\mathrm{d} \xi} + f = 0.
$$

This ordinary differential equation has a simple solution which satisfies the conditions of the problem, namely

$$
f (\xi) = [ \frac {1}{2} n (\xi_ {0} ^ {2} - \xi^ {2}) / (2 + n) ] ^ {1 / n},\tag{7}
$$

where $\xi_{0}$ is a constant of integration.

For n > 0, this formula gives the temperature distribution in the region between the planes $x = \pm x_{0}$ corresponding to the equation $\zeta = \pm \zeta_{0}$ ; outside this region, W = 0. Hence it follows that the heated region expands with time in a manner given by $x_{0} = constant \times t^{1/(2+n)}$ . The constant $\zeta_{0}$ is determined by the condition that the total amount of heat be constant:

$$
Q = \int_ {- x _ {0}} ^ {x _ {0}} W \mathrm{d} x = Q \int_ {- \xi_ {0}} ^ {\xi_ {0}} f (\xi) \mathrm{d} \xi ,\tag{8}
$$

whence we have

$$
\xi_ {0} ^ {2 + n} = \frac {(2 + n) ^ {1 + n} 2 ^ {1 - n}}{n \pi^ {n / 2}} \frac {\Gamma^ {n} (\frac {1}{2} + 1 / n)}{\Gamma^ {n} (1 / n)}.\tag{9}
$$

For $n = -\nu < 0$ , we write the solution in the form

$$
f (\xi) = \left[ \frac {\nu}{2 (2 - \nu)} \left(\xi_ {0} ^ {2} + \xi^ {2}\right) \right] ^ {- 1 / \nu}.\tag{10}
$$

Here the heat is distributed through all space, and at large distances $W$ decreases as $x^{-2 / v}$ . This solution is valid only for $v < 2$ ; for $v \geqslant 2$ , the normalization integral (8) (which now extends to $\pm \infty$ ) diverges, which means physically that the heat is conducted instantaneously to infinity. For $v < 2$ , the constant $\xi_0$ in (10) is given by

$$
\xi_ {0} ^ {2 - \nu} = \frac {2 (2 - \nu) \pi^ {\nu / 2}}{\nu} \frac {\Gamma^ {\nu} (1 / \nu - \frac {1}{2})}{\Gamma^ {\nu} (1 / \nu)}.\tag{11}
$$

Finally, for $n \to 0$ we have $\xi_0 \to 2 / \sqrt{n}$ , and the solution given by formulae (5)-(7) is

$$
W = \lim _ {n \rightarrow 0} \left\{\frac {Q}{2 \sqrt {(\pi a t)}} \left(1 - n \frac {x ^ {2}}{4 a t}\right) ^ {1 / n} \right\} = \frac {Q}{2 \sqrt {(\pi a t)}} \exp (- x ^ {2} / 4 a t),
$$

in agreement with formula (51.7).

---
