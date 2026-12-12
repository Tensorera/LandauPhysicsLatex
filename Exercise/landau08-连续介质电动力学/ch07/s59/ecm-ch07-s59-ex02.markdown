## 题面

> [中文第 8 卷 · §59 · 第 2 题 · 原书 PDF 第 273 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s59-problems.tex) / [英文第 8 卷 · §59 · 第 2 题 · 原书 PDF 第 220 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s59-problems.tex)

求半径为 $a$ 的各向同性导电圆柱在均匀周期外磁场中的磁极化率，外磁场与柱轴垂直。圆柱按无限长处理，求单位长度的响应。与第 1 题一样，采用高斯单位制和磁准静态近似，磁导率取为 $1$，电导率为 $\sigma$，外场写成 $\operatorname{Re}(\mathbf H_0e^{-i\omega t})$。

## 解答

### 解题思路

无限长圆柱的磁场沿柱轴不变，球内的径向方程在这里变为二维贝塞尔方程。把圆柱外的感应场写成二维偶极场，即可用柱面上磁场的两个分量求出单位长度的磁偶极矩。

### 构造磁场并匹配柱面

设 $r$ 是到柱轴的距离，$\mathbf n$ 是截面内的径向单位矢量。沿用 $k=(1+i)/\delta$ 和 $\delta=c/\sqrt{2\pi\sigma\omega}$。轴上正则的径向标量解为

$$
f(r)=J_0(kr),
\qquad f''+\frac{f'}r+k^2 f=0,
$$

其中 $J_\nu$ 是第一类贝塞尔函数。球内构造在这里仍适用，柱内场应写成 $\mathbf H^{(i)}=\beta\nabla\times\nabla\times(f\mathbf H_0)$。可把旋度视为对沿轴坐标无依赖的三维场取旋度。中文式首项漏掉了一次旋度，单次旋度得到的是轴向矢量。展开双旋度，并用径向方程消去 $f''$，有

$$
\mathbf H^{(i)}_n=-\beta\frac{f'}r\mathbf H_{0n},
\qquad
\mathbf H^{(i)}_t=\beta\left(\frac{f'}r+k^2 f\right)\mathbf H_{0t}.
$$

这里 $\mathbf H_{0n}=\mathbf n(\mathbf n\cdot\mathbf H_0)$，$\mathbf H_{0t}=\mathbf H_0-\mathbf H_{0n}$。

记截面积为 $S=\pi a^2$，单位长度的磁偶极矩为 $\boldsymbol{\mathcal M}=S\alpha_\perp\mathbf H_0$。柱外的二维偶极势为 $2\boldsymbol{\mathcal M}\cdot\mathbf n/r$。系数 $2$ 可由沿轴叠加三维偶极势得到，积分核满足 $\int_{-\infty}^{\infty}(r^2+z^2)^{-3/2}\,\mathrm dz=2/r^2$。对偶极势取负梯度并加上均匀外场，得

$$
\mathbf H^{(e)}
=\mathbf H_0+\frac{2S\alpha_\perp}{r^2}
\bigl[2\mathbf n(\mathbf n\cdot\mathbf H_0)-\mathbf H_0\bigr].
$$

令 $b=2S\alpha_\perp/a^2=2\pi\alpha_\perp$。柱面两侧磁导率相同，且无面电流，故法向、切向 $H$ 的连续条件分别为

$$
-\beta\frac{f'(a)}a=1+b,
\qquad
\beta\left(\frac{f'(a)}a+k^2 f(a)\right)=1-b.
$$

两式相加得 $\beta k^2 f(a)=2$。代回第一式并用 $f'(a)=-kJ_1(ka)$，得到单位长度的磁极化率 $S\alpha_\perp$，其中

$$
\boxed{\alpha_\perp=-\frac{1}{2\pi}
\left[1-\frac{2}{ka}\frac{J_1(ka)}{J_0(ka)}\right].}
$$

### 低频与强趋肤极限

令 $x=ka$。当 $\delta\gg a$ 时，展开 $J_0$ 和 $J_1$ 并相除，得到

$$
\frac{J_1(x)}{J_0(x)}
=\frac{x}{2}+\frac{x^3}{16}+\frac{x^5}{96}+O(x^7),
\qquad
\alpha_\perp=\frac{x^2}{16\pi}+\frac{x^4}{96\pi}+O(x^6).
$$

代入 $x^2=2i(a/\delta)^2$，有

$$
\alpha_\perp'\sim-\frac{1}{24\pi}\left(\frac{a}{\delta}\right)^4
=-\frac{\pi a^4\sigma^2\omega^2}{6c^4},
\qquad
\alpha_\perp''\sim\frac{1}{8\pi}\left(\frac{a}{\delta}\right)^2
=\frac{a^2\sigma\omega}{4c^2}.
$$

当 $\delta\ll a$ 时，$x$ 沿复平面第一象限的 $\arg x=\pi/4$ 射线增大。贝塞尔函数渐近式中，占主导的指数项正比于 $e^{-i(x-\nu\pi/2-\pi/4)}$，故 $J_1(x)/J_0(x)=i+O(1/x)$。利用 $2i/x=(1+i)\delta/a$，得

$$
\begin{aligned}
\alpha_\perp'&=-\frac{1}{2\pi}\left(1-\frac{\delta}{a}\right)
+O\bigl((\delta/a)^2\bigr),\\
\alpha_\perp''&=\frac{\delta}{2\pi a}
+O\bigl((\delta/a)^2\bigr),
\end{aligned}
\qquad
\frac{\delta}{a}=\frac{c}{a\sqrt{2\pi\sigma\omega}}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. This problem is the "two-dimensional analogue" of Problem 1. In what follows all vector operations are two-dimensional operations in a plane perpendicular to the axis of the cylinder, and $r$ is the position vector in that plane. The field inside the cylinder is of the form

$$
\begin{array}{l} \mathbf {H} ^ {(i)} = \beta \operatorname{curl} \operatorname{curl} (f \mathfrak {H}) \\ = \beta \left(\frac {f ^ {\prime}}{r} + k ^ {2} f\right) \mathfrak {H} - \beta \left(\frac {2 f ^ {\prime}}{r} + k ^ {2} f\right) (\mathfrak {n} \cdot \mathfrak {H}) \mathfrak {n}, \end{array}
$$

where $f = J_0(kr)$ is the symmetrical solution of the two-dimensional equation $\triangle f + k^2 f = 0$ which is finite for $r = 0$ . The field outside the cylinder is

$$
\begin{array}{l} \mathbf {H} ^ {(e)} = - 2 V \alpha \operatorname{grad} [ (\mathfrak {H} \cdot \operatorname{grad}) \log r ] + \mathfrak {H} \\ = \frac {2 V \alpha}{r ^ {2}} [ 2 (\mathfrak {n} \cdot \mathfrak {H}) \mathfrak {n} - \mathfrak {H} ] + \mathfrak {H}, \end{array}
$$

where $V = \pi a^2$ . The magnetic moment per unit length of the cylinder is $V\alpha \mathfrak{H}$ (see §3, Problem 2). From the condition $\mathbf{H}^{(i)} = \mathbf{H}^{(e)}$ for $r = a$ , as in Problem 1, we obtain

$$
\alpha = - \frac {1}{2 \pi} \left[ 1 - \frac {2}{k a} \frac {J _ {1} (k a)}{J _ {0} (k a)} \right],
$$

using the relation $J_{0}^{\prime}(kr) = -kJ_{1}(kr)$ .

For $\delta \gg a$ , expanding the Bessel functions in powers of $ka$ , we have

$$
\alpha^ {\prime} = - \frac {1}{2 4 \pi} \left(\frac {a}{\delta}\right) ^ {4} = - \frac {\pi a ^ {4} \sigma^ {2} \omega^ {2}}{6 c ^ {4}},
$$

$$
\alpha^ {\prime \prime} = \frac {1}{8 \pi} \biggl (\frac {a}{\delta} \biggr) ^ {2} = \frac {a ^ {2} \sigma \omega}{4 c ^ {2}}.
$$

For $\delta \ll a$ , we use the asymptotic expressions for the Bessel functions, obtaining

$$
\alpha^ {\prime} = - \frac {1}{2 \pi} \left(1 - \frac {\delta}{a}\right) = - \frac {1}{2 \pi} \left(1 - \frac {c}{a \sqrt {(2 \pi \sigma \omega)}}\right),
$$

$$
\alpha^ {\prime \prime} = \frac {1}{2 \pi} \frac {\delta}{a} = \frac {c}{2 \pi a \sqrt {(2 \pi \sigma \omega)}}.
$$

---
