## 题面

> [中文第 6 卷 · §24 · 第 9 题 · 原书 PDF 第 116 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex) / [英文第 6 卷 · §24 · 第 9 题 · 原书 PDF 第 103 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex)

一个半径为 $R$ 的球和周围黏性流体起初均静止。球在 $t=0$ 瞬间获得速度 $u_0$，随后沿固定方向以此速度作匀速运动。在第7题的线性流动近似下，求球所受的阻力，包括起动瞬间的阻力冲量。

## 解答

### 解题思路

瞬时起动使速度成为阶跃，因此加速度是狄拉克 $\delta$ 函数。它在附加质量项中产生瞬时冲量，在历史项中则留下随时间衰减的阻力。

### 起动后的阻力和瞬时冲量

以运动方向为正，记流体力为 $-F$。用 $H(t)$ 表示赫维赛德阶跃函数，用 $\delta_{\mathrm D}(t)$ 表示狄拉克 $\delta$ 函数，以区别于振动边界层厚度 $\delta$。则

$$
u(t)=u_0 H(t),\qquad
\dot u(t)=u_0\delta_{\mathrm D}(t).
$$

对任意 $t>0$，起动时刻 $\tau=0$ 在历史积分的内部，故

$$
\int_{-\infty}^{t}\frac{\dot u(\tau)}{\sqrt{t-\tau}}\,d\tau
=\frac{u_0}{\sqrt t}.
$$

于是起动后的普通力为

$$
F(t)=6\pi\eta R u_0
\left(1+\frac{R}{\sqrt{\pi\nu t}}\right),
\qquad t>0.
$$

附加质量项集中在 $t=0$。把它加上后，全时间的分布形式为

$$
F(t)=6\pi\eta R u_0 H(t)
+\frac{6\pi\eta R^2u_0}{\sqrt{\pi\nu}}
\frac{H(t)}{\sqrt t}
+\frac{2\pi}{3}\rho R^3u_0\,\delta_{\mathrm D}(t),
$$

其中 $H(t)/\sqrt t$ 表示 $t>0$ 时为 $t^{-1/2}$、$t<0$ 时为零的局部可积函数。历史项虽然在 $t\to0^+$ 时发散，但它在 $(0,\epsilon)$ 内的积分随 $\sqrt{\epsilon}$ 趋于零。故起动瞬间流体对球的冲量大小为

$$
J=\frac{2\pi}{3}\rho R^3u_0,
$$

方向与起动速度相反。在该线性模型内，当 $t\to\infty$ 时，历史项衰减为零，阻力趋于斯托克斯值 $6\pi\eta R u_0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We have $u = 0$ for $t < 0$ and $u = u_0$ for $t > 0$ . The derivative $\mathrm{d}u / \mathrm{d}t$ is zero except at the instant $t = 0$ , when it is infinite, but the time integral of $\mathrm{d}u / \mathrm{d}t$ is finite, and equals $u_0$ . As a result, we have for all $t > 0$

$$
F = 6 \pi \rho v R u _ {0} \left[ 1 + \frac {R}{\sqrt {(\pi v t)}} \right] + \frac {2}{3} \pi \rho R ^ {3} u _ {0} \delta (t),
$$

where $\delta(t)$ is the delta function. For $t \to \infty$ this expression tends asymptotically to the value given by Stokes' formula. The impulsive drag on the sphere at $t = 0$ is obtained by integrating the last term and is $\frac{2}{3}\pi\rho R^3 u_0$ .

<!-- Source footnote, PDF p. 100 -->
† In all the Problems to this section k and δ are defined as in (24.4).

---
