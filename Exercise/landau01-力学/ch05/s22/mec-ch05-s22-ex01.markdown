## 题面

> [中文第 1 卷 · §22 · 第 1 题 · 原书 PDF 第 79 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s22-problems.tex) / [英文第 1 卷 · §22 · 第 1 题 · 原书 PDF 第 91 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s22-problems.tex)

无阻尼线性振动系统的质量参数为 $m$，固有角频率为 $\omega>0$。初始时刻 $t=0$，系统静止在平衡位置，即 $x(0)=\dot x(0)=0$。试分别求下列外力作用下的振动。

(a) $F(t)=F_0$，其中 $F_0$ 为常数。

(b) $F(t)=at$，其中 $a$ 为常数。

(c) $F(t)=F_0\mathrm e^{-\alpha t}$。

(d) $F(t)=F_0\mathrm e^{-\alpha t}\cos\beta t$。

提示：第 (d) 问可将外力写成复数形式 $F_0\mathrm e^{(-\alpha+\mathrm i\beta)t}$，求解后取实部。

## 解答

### 解题思路

对每种外力，先选取一个时间形式与外力相应的特解，然后加上固有频率的齐次解。用初始位移和初始速度分别确定齐次解的余弦、正弦系数。

### 运动方程和初始条件

运动方程为 $m(\ddot x+\omega^2x)=F(t)$。若 $x_{\mathrm p}(t)$ 是一个特解，则满足零初值的完整解为

$$
x(t)=x_{\mathrm p}(t)-x_{\mathrm p}(0)\cos\omega t
-\frac{\dot x_{\mathrm p}(0)}{\omega}\sin\omega t.
$$

其中余弦项在 $t=0$ 抵消特解的位移，正弦项的导数在 $t=0$ 抵消特解的速度。

### (a) 恒定外力

取常数特解 $x_{\mathrm p}=F_0/(m\omega^2)$，其速度为零，于是

$$
\boxed{x(t)=\frac{F_0}{m\omega^2}(1-\cos\omega t)}.
$$

系统以 $F_0/(m\omega^2)$ 为新的平衡位置做简谐振动。

### (b) 线性增长的外力

取 $x_{\mathrm p}=at/(m\omega^2)$。它的二阶导数为零，初始位移为零，初始速度为 $a/(m\omega^2)$。因此

$$
\boxed{x(t)=\frac{a}{m\omega^3}(\omega t-\sin\omega t)}.
$$

### (c) 指数外力

设 $x_{\mathrm p}=C\mathrm e^{-\alpha t}$。代入运动方程得到 $m(\omega^2+\alpha^2)C=F_0$，且 $x_{\mathrm p}(0)=C$、$\dot x_{\mathrm p}(0)=-\alpha C$。故

$$
\boxed{
x(t)=\frac{F_0}{m(\omega^2+\alpha^2)}
\left(\mathrm e^{-\alpha t}-\cos\omega t+\frac{\alpha}{\omega}\sin\omega t\right).
}
$$

### (d) 指数调制的余弦外力

令 $\lambda=-\alpha+\mathrm i\beta$，先解复方程 $\ddot z+\omega^2z=(F_0/m)\mathrm e^{\lambda t}$。当 $\omega^2+\lambda^2\ne0$ 时，特解为 $z_{\mathrm p}=F_0\mathrm e^{\lambda t}/(m(\omega^2+\lambda^2))$，故零初值解为

$$
z(t)=\frac{F_0}{m(\omega^2+\lambda^2)}
\left(\mathrm e^{\lambda t}-\cos\omega t-\frac{\lambda}{\omega}\sin\omega t\right).
$$

记 $A=\omega^2+\alpha^2-\beta^2$、$B=2\alpha\beta$，则 $1/(\omega^2+\lambda^2)=(A+\mathrm iB)/(A^2+B^2)$。取实部时，指数项给出 $\mathrm e^{-\alpha t}(A\cos\beta t-B\sin\beta t)$，固有频率的正弦项系数来自 $\alpha A+\beta B=\alpha(\omega^2+\alpha^2+\beta^2)$。于是

$$
\boxed{
\begin{aligned}
x(t)=\frac{F_0}{m(A^2+B^2)}
\Bigg[&
\mathrm e^{-\alpha t}(A\cos\beta t-B\sin\beta t)
-A\cos\omega t\\
&+\frac{\alpha}{\omega}(\omega^2+\alpha^2+\beta^2)
\sin\omega t\Bigg].
\end{aligned}
}
$$

当 $\beta=0$ 时，上式回到第 (c) 问。当 $\alpha=0$ 且 $|\beta|=\omega$ 时，外力为 $F_0\cos\omega t$，发生共振。此时利用 $(\mathrm d^2/\mathrm dt^2+\omega^2)(t\sin\omega t)=2\omega\cos\omega t$，可直接得到满足零初值的解

$$
\boxed{x(t)=\frac{F_0}{2m\omega}\,t\sin\omega t}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. (a) $x = (F_{0}/m\omega^{2})(1 - \cos \omega t)$ . The action of the constant force results in a displacement of the position of equilibrium about which the oscillations take place.

(b) $x = (a/m\omega^3)(\omega t-\sin\omega t)$.

(c) $x=[F_0/m(\omega^2+\alpha^2)][\exp(-\alpha t)-\cos\omega t+(\alpha/\omega)\sin\omega t]$.

(d)

$$
x=\frac{F_0\{-(\omega^2+\alpha^2-\beta^2)\cos\omega t+(\alpha/\omega)(\omega^2+\alpha^2+\beta^2)\sin\omega t+\exp(-\alpha t)[(\omega^2+\alpha^2-\beta^2)\cos\beta t-2\alpha\beta\sin\beta t]\}}{m[(\omega^2+\alpha^2-\beta^2)^2+4\alpha^2\beta^2]}.
$$

This last case is conveniently treated by writing the force in the complex form

$$
F = F _ {0} \exp [ (- \alpha + i \beta) t ].
$$

[Source: Mechanics, §22, Problem 1, English PDF p. 91.]

---
