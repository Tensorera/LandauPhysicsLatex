## 题面

> [中文第 6 卷 · §24 · 第 8 题 · 原书 PDF 第 116 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex) / [英文第 6 卷 · §24 · 第 8 题 · 原书 PDF 第 103 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex)

一个半径为 $R$ 的球和周围黏性流体起初均静止。从 $t=0$ 开始，球沿固定方向以恒定加速度 $\alpha$ 运动，速度为 $u(t)=\alpha t$。用第7题的线性阻力公式求流体作用于球的阻力。

## 解答

### 解题思路

把起动前的零速度和起动后的线性速度一起代入第7题。速度在起动时连续，所以历史积分只需对从 $0$ 到 $t$ 的恒定加速度积分。

### 匀加速运动的阻力

以运动方向为正，记流体力为 $-F$，并记 $\nu=\eta/\rho$。当 $t<0$ 时，$u=\dot u=0$。当 $t>0$ 时，$u=\alpha t$、$\dot u=\alpha$。因为速度在 $t=0$ 处没有跃变，其导数没有冲量项。对 $t>0$，历史积分为

$$
\int_{-\infty}^{t}\frac{\dot u(\tau)}{\sqrt{t-\tau}}\,d\tau
=\alpha\int_0^t\frac{d\tau}{\sqrt{t-\tau}}
=2\alpha\sqrt t.
$$

代入第7题的结果，得到

$$
\begin{aligned}
F(t)
&=6\pi\eta R\alpha t+\frac{2\pi}{3}\rho R^3\alpha
+\frac{12\pi\eta R^2\alpha\sqrt t}{\sqrt{\pi\nu}}\\
&=2\pi\rho R^3\alpha
\left(\frac13+\frac{3\nu t}{R^2}
+\frac6R\sqrt{\frac{\nu t}{\pi}}\right),
\qquad t>0.
\end{aligned}
$$

在 $t\to0^+$ 时，斯托克斯项和历史项均趋于零，阻力从附加质量乘以加速度的有限值开始。流体对球的力沿运动方向为 $-F(t)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Putting, in formula (4) of Problem 7, u = 0 for t < 0 and u = $\alpha t$ for t > 0 we have for t > 0

$$
F = 2 \pi \rho R ^ {3} \alpha \left[ \frac {1}{3} + \frac {3 v t}{R ^ {2}} + \frac {6}{R} \sqrt {\frac {t v}{\pi}} \right].
$$

<!-- Source footnote, PDF p. 100 -->
† In all the Problems to this section k and δ are defined as in (24.4).

---
