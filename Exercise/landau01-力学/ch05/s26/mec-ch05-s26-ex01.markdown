## 题面

> [中文第 1 卷 · §26 · 第 1 题 · 原书 PDF 第 95 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s26-problems.tex) / [英文第 1 卷 · §26 · 第 1 题 · 原书 PDF 第 107 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s26-problems.tex)

求外力 $f(t)=f_0\mathrm e^{\alpha t}\cos\gamma t$ 作用下，具有线性摩擦的振子的强迫振动。

## 解答

### 解题思路

把外力写成复指数的实部。因为运动方程的系数都是常数，对复指数求导只会乘上一个常数，所以可以用同样的时间因子试探特解，再从复振幅读出振幅和相位。

### 复振幅与强迫振动

设振子质量为 $m$，无阻尼固有角频率为 $\omega_0$，摩擦力为 $-2m\lambda\dot x$。令 $s=\alpha+\mathrm i\gamma$，先解复方程
$$
\ddot z+2\lambda\dot z+\omega_0^2 z=\frac{f_0}{m}\mathrm e^{st}.
$$
设 $z=C\mathrm e^{st}$，代入并约去指数因子，得到
$$
\begin{aligned}
(s^2+2\lambda s+\omega_0^2)C&=\frac{f_0}{m},\\
s^2+2\lambda s+\omega_0^2&=D+\mathrm i E,\\
D&=\omega_0^2+\alpha^2-\gamma^2+2\lambda\alpha,\qquad
E=2\gamma(\alpha+\lambda).
\end{aligned}
$$

当 $D^2+E^2>0$ 时，取 $f_0>0$，将 $C=b\mathrm e^{\mathrm i\delta}$ 代回并取实部，得到
$$
\begin{aligned}
x_{\mathrm f}(t)&=b\mathrm e^{\alpha t}\cos(\gamma t+\delta),\\
b&=\frac{f_0}{m\sqrt{D^2+E^2}},\\
\cos\delta&=\frac{D}{\sqrt{D^2+E^2}},\qquad
\sin\delta=-\frac{E}{\sqrt{D^2+E^2}}.
\end{aligned}
$$
当 $D\ne0$ 时，$\tan\delta=-E/D$。相位的象限由上面的正弦和余弦共同确定。例如，当 $\alpha=0$、$\gamma=\omega_0$ 且 $\lambda>0$ 时，$\delta=-\pi/2$，位移比外力滞后四分之一周期。给定初始条件后，还可在 $x_{\mathrm f}$ 上叠加齐次方程的解。

若 $D=E=0$，则 $s$ 是齐次方程的特征根。若它是单根，代入 $z=Ct\mathrm e^{st}$ 得到特解
$$
x_{\mathrm f}(t)=\operatorname{Re}\!\left(\frac{f_0}{2m(s+\lambda)}t\mathrm e^{st}\right).
$$
若它是重根，即 $s=-\lambda$、$\omega_0^2=\lambda^2$，则改用 $t^2\mathrm e^{st}$，得到 $x_{\mathrm f}(t)=f_0t^2\mathrm e^{-\lambda t}/(2m)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We solve the complex equation of motion

$$
\ddot {x} + 2 \lambda \dot {x} + \omega_ {0} ^ {\circ} x = (f _ {0} / m) \exp (\alpha t + i \gamma t)
$$

and then take the real part. The result is a forced oscillation of the form

$$
x = b \exp (\alpha t) \cos (\gamma t + \delta),
$$

where

$$
\begin{array}{r} b = f _ {0} / m \sqrt {[ (\omega_ {0} ^ {2} + \alpha^ {2} - \gamma^ {2} + 2 \alpha \lambda) ^ {2} + 4 \gamma^ {2} (\alpha + \lambda) ^ {2} ]}, \\ \tan \delta = - 2 \gamma (\alpha + \lambda) / (\omega_ {0} ^ {2} - \gamma^ {2} + \alpha^ {2} + 2 \alpha \lambda). \end{array}
$$

[Source: Mechanics, §26, Problem 1, English PDF p. 107.]

---
