## 题面

> [中文第 1 卷 · §11 · 第 1 题 · 原书 PDF 第 39 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch03-ex-s11-problems.tex) / [英文第 1 卷 · §11 · 第 1 题 · 原书 PDF 第 53 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch03-ex-s11-problems.tex)

质量为 $m$ 的质点悬于长度为 $l$ 的摆线上，在重力加速度为 $g$ 的均匀重力场中作平面单摆振动。求振动周期与最大摆角之间的函数关系。

## 解答

### 解题思路

最大摆角处的角速度为零，可用这一点确定机械能，再把从最低点到最大摆角所用的时间写成周期的四分之一。对积分作半角代换，可将根号中在转折点消失的因子约去，得到标准的椭圆积分。

### 从能量守恒到周期积分

设 $\varphi$ 是摆线相对竖直向下方向的有符号摆角，$\varphi_0>0$ 是最大摆角，以悬点的高度为势能零点。在定长约束下，机械能为

$$
E=\frac{ml^2}{2}\dot\varphi^2-mgl\cos\varphi
=-mgl\cos\varphi_0.
$$

从最低点向正向转折点运动时，$\dot\varphi>0$。能量方程给出

$$
\dot\varphi
=\sqrt{\frac{2g}{l}}\sqrt{\cos\varphi-\cos\varphi_0}.
$$

由于势能关于 $\varphi=0$ 对称，且往返同一段的速率相同，周期为

$$
\begin{aligned}
T
&=4\sqrt{\frac{l}{2g}}\int_0^{\varphi_0}
\frac{\mathrm d\varphi}{\sqrt{\cos\varphi-\cos\varphi_0}}\\
&=2\sqrt{\frac{l}{g}}\int_0^{\varphi_0}
\frac{\mathrm d\varphi}
{\sqrt{\sin^2(\varphi_0/2)-\sin^2(\varphi/2)}}.
\end{aligned}
$$

### 椭圆积分与小振幅极限

令 $k=\sin(\varphi_0/2)$，作代换 $\sin(\varphi/2)=k\sin\xi$。当 $\varphi$ 从 $0$ 变到 $\varphi_0$ 时，$\xi$ 从 $0$ 变到 $\pi/2$，并且

$$
\mathrm d\varphi=\frac{2k\cos\xi}{\sqrt{1-k^2\sin^2\xi}}\,\mathrm d\xi,
\qquad
\sqrt{k^2-\sin^2(\varphi/2)}=k\cos\xi.
$$

约去公共因子，得到

$$
T=4\sqrt{\frac{l}{g}}\,
K\left(\sin\frac{\varphi_0}{2}\right),
\qquad
K(k)=\int_0^{\pi/2}\frac{\mathrm d\xi}{\sqrt{1-k^2\sin^2\xi}},
$$

其中 $K(k)$ 为第一类完全椭圆积分，$k$ 是其模数。小振幅时，展开被积函数为 $1+\tfrac12 k^2\sin^2\xi+O(k^4)$。利用 $\int_0^{\pi/2}\sin^2\xi\,\mathrm d\xi=\pi/4$ 和 $k=\varphi_0/2+O(\varphi_0^3)$，得到以弧度计的振幅展开式

$$
T=2\pi\sqrt{\frac{l}{g}}\left(1+\frac{\varphi_0^2}{16}+O(\varphi_0^4)\right).
$$

**适用范围。** 对实际只能施加拉力的摆线，张力为 $m(l\dot\varphi^2+g\cos\varphi)$，在转折点取最小值 $mg\cos\varphi_0$。因此保持定长圆弧运动要求 $\varphi_0\leq\pi/2$，等号是转折点张力恰为零的临界情形。若采用可承受拉力和压力的刚性定长约束，上述周期公式适用于 $0<\varphi_0<\pi$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The energy of the pendulum is $E = \frac{1}{2}ml^{2}\phi^{2} - mgl \cos \phi = -mgl \cos \phi_{0}$ , where $\phi$ is the angle between the string and the vertical, and $\phi_{0}$ the maximum value of $\phi$ . Calculating the period as the time required to go from $\phi = 0$ to $\phi = \phi_{0}$ , multiplied by four, we find

$$
\begin{array}{l} T = 4 \sqrt {\frac {l}{2 g}} \int_ {0} ^ {\phi_ {0}} \frac {\mathrm{d} \phi}{\sqrt {(\cos \phi - \cos \phi_ {0})}} \\ = 2 \sqrt {\frac {l}{g}} \int_ {0} ^ {\phi_ {0}} \frac {\mathrm{d} \phi}{\sqrt {(\sin^ {2} \frac {l}{2} \phi_ {0} - \sin^ {2} \frac {l}{2} \phi)}}. \end{array}
$$

The substitution $\sin \xi = \sin \frac{1}{2}\phi /\sin \frac{1}{2}\phi_0$ converts this to $T = 4\sqrt{(l / g)} K(\sin \frac{1}{2}\phi_0)$ , where

$$
K (k) = \int_ {0} ^ {\frac {1}{2} \pi} \frac {\mathrm{d} \xi}{\sqrt {(1 - k ^ {2} \sin^ {2} \xi)}}
$$

is the complete elliptic integral of the first kind. For $\sin \frac{1}{2}\phi_0\approx \frac{1}{2}\phi_0\leqslant 1$ (small oscillations), an expansion of the function $K$ gives

$$
T = 2 \pi \sqrt {(l / g)} (1 + \frac {1}{1 6} \phi_ {0} ^ {2} + \dots).
$$

The first term corresponds to the familiar formula.

[Source: Mechanics, §11, Problem 1, English PDF pp. 53–54.]

---
