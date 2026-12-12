## 题面

> [中文第 1 卷 · §22 · 第 2 题 · 原书 PDF 第 80 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s22-problems.tex) / [英文第 1 卷 · §22 · 第 2 题 · 原书 PDF 第 91 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s22-problems.tex)

无阻尼线性振动系统的质量参数为 $m$，固有角频率为 $\omega$。在 $t=0$ 以前，系统一直静止在平衡位置。外力按图24所示变化，其中 $T>0$：

$$
F(t)=
\begin{cases}
0,&t<0,\\
F_0t/T,&0\le t\le T,\\
F_0,&t>T.
\end{cases}
$$

试求外力达到恒定值后，系统绕新平衡位置振动的振幅。

## 解答

### 解题思路

先求线性加载结束时的位移和速度。此后外力恒定，把该位移减去新平衡位置，再与速度一起作为自由振动的初始条件。

### 加载结束时的位移和速度

在 $0\le t\le T$ 内，$m(\ddot x+\omega^2x)=F_0t/T$。取特解 $F_0t/(mT\omega^2)$，加上正弦项抵消它在 $t=0$ 的速度，得到

$$
x(t)=\frac{F_0}{mT\omega^3}(\omega t-\sin\omega t),
\qquad
\dot x(t)=\frac{F_0}{mT\omega^2}(1-\cos\omega t).
$$

### 达到恒力后的振幅

$t>T$ 时的新平衡位置为 $x_{\mathrm e}=F_0/(m\omega^2)$。外力有限，$x$ 与 $\dot x$ 在 $t=T$ 连续，因此此后的解可写为

$$
x(t)-x_{\mathrm e}
=\bigl[x(T)-x_{\mathrm e}\bigr]\cos\omega(t-T)
+\frac{\dot x(T)}{\omega}\sin\omega(t-T).
$$

记 $K=F_0/(mT\omega^3)$，两个系数分别为 $-K\sin\omega T$ 和 $K(1-\cos\omega T)$。振幅为

$$
\begin{aligned}
a&=|K|\sqrt{\sin^2\omega T+(1-\cos\omega T)^2}\\
&=\boxed{\frac{2|F_0|}{mT\omega^3}
\left|\sin\frac{\omega T}{2}\right|}.
\end{aligned}
$$

平方根给出的是非负振幅，故正弦因子须取绝对值。$T\to0$ 时，$a\to |F_0|/(m\omega^2)$，对应突然施加恒力。随着 $T$ 增大，振幅的上界 $2|F_0|/(mT\omega^3)$ 按 $1/T$ 下降，实际振幅带有振荡因子，并在 $T$ 为固有周期的正整数倍时为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. During the interval $0 < t < T$ the oscillations are determined by the initial condition as $x = (F_0 / mT\omega^3)(\omega t - \sin \omega t)$ . For $t > T$ we seek a solution in the form

$$
x = c _ {1} \cos \omega (t - T) + c _ {2} \sin \omega (t - T) + F _ {0} / m \omega^ {2},
$$

The continuity of $x$ and $\dot{x}$ at $t = T$ gives $c_{1} = -(F_{0} / mT\omega^{3})\sin \omega T$ , $c_{2} = (F_{0} / mT\omega^{3})\times (1 - \cos \omega T)$ . The amplitude is $a = \sqrt{(c_1^2 + c_2^2)} = (2F_0 / mT\omega^3)\sin \frac{1}{2}\omega T$ . This is the smaller, the more slowly the force $F_{0}$ is applied (i.e. the greater $T$ ).

[Source: Mechanics, §22, Problem 2, English PDF p. 91.]

---
