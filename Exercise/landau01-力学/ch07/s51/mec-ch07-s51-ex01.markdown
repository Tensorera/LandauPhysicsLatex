## 题面

> [中文第 1 卷 · §51 · 第 1 题 · 原书 PDF 第 180 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s51-problems.tex) / [英文第 1 卷 · §51 · 第 1 题 · 原书 PDF 第 189 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s51-problems.tex)

设简谐振子的频率按规律

$$
\omega^2(t)=\omega_0^2\frac{1+a\mathrm e^{\alpha t}}{1+\mathrm e^{\alpha t}}
$$

缓慢变化。这里 $a>0$，$0<\alpha\ll\omega_0$，频率从 $t=-\infty$ 时的 $\omega_-=\omega_0$ 变至 $t=+\infty$ 时的 $\omega_+=\sqrt a\,\omega_0$。估算整个变化过程中作用变量增量 $\Delta I=I(+\infty)-I(-\infty)$ 的量级。

## 解答

### 解题思路

作用变量的变化率含有 $\cos 2w$，长时间积分时相邻振荡大幅抵消。将相位积分延拓到复时间，找到限制积分路径移向复平面的奇点，从其相位虚部读出指数衰减率。

### 写出振荡积分与复时间奇点

瞬时作用变量满足 $\dot I=-I(\dot\omega/\omega)\cos 2w$。在缓变估算中，实轴上相位的主要部分为 $W(t)=\int_{t_*}^t\omega(s)\,\mathrm ds$，其中 $t_*$ 取实数。因而 $\Delta I/I(-\infty)$ 的指数尺度可由下列积分及其共轭估算，初始相位决定两者如何组合。

$$
\int_{-\infty}^{+\infty}\frac{\dot\omega}{\omega}\,
\mathrm e^{2\mathrm iW(t)}\,\mathrm dt.
$$

对给定的频率求对数导数，有

$$
\frac{\dot\omega}{\omega}
=\frac{\alpha}{2}\left(
\frac{a}{\mathrm e^{-\alpha t}+a}
-\frac{1}{\mathrm e^{-\alpha t}+1}
\right).
$$

当 $a\ne1$ 时，最靠近实轴的上半平面奇点为

$$
\alpha t_0=-\ln a+\mathrm i\pi,\qquad \alpha t_1=\mathrm i\pi.
$$

前者是 $\omega^2$ 的零点，后者是 $\omega^2$ 的极点。向上移动积分路径时，$\mathrm e^{2\mathrm iW}$ 的模为 $\mathrm e^{-2\operatorname{Im}W}$。

### 计算奇点处的相位虚部

令 $\alpha t=x+\mathrm i y$，取在实轴上为正的 $\omega$ 分支，并从 $y<\pi$ 逼近上边界。此时边界上的频率平方为

$$
\omega^2=\omega_0^2\frac{1-a\mathrm e^x}{1-\mathrm e^x}.
$$

若 $a>1$，零点 $x=-\ln a$ 位于极点 $x=0$ 左侧。从 $x\to-\infty$ 沿竖直方向升至 $y=\pi$，频率趋于 $\omega_-$，故相位虚部趋于 $\pi\omega_-/\alpha$。从那里沿上边界移至零点，频率为实数，虚部保持这一数值。零点与极点之间 $\operatorname{Im}\omega>0$，所以相位虚部向右增大。

若 $0<a<1$，零点位于极点右侧。从 $x\to+\infty$ 升至 $y=\pi$，相位虚部趋于 $\pi\omega_+/\alpha$。沿上边界向左移至零点，频率为实数，虚部同样保持不变。零点与极点之间 $\operatorname{Im}\omega<0$，所以向左移向极点时相位虚部增大。由此得到控制指数的相位虚部

$$
\operatorname{Im}W(t_0)
=\frac{\pi}{\alpha}
\begin{cases}
\omega_0,&a>1,\\
\sqrt a\,\omega_0,&0<a<1.
\end{cases}
$$

因此，对固定的 $a\ne1$，在 $\alpha/\min(\omega_-,\omega_+)\ll1$ 的缓变极限下，一般初相的相对变化量在指数精度上为

$$
\frac{|\Delta I|}{I(-\infty)}
\sim\exp\left[-\frac{2\pi\omega_0}{\alpha}\min(1,\sqrt a)\right].
$$

因角变量的谐波是 $\mathrm e^{\pm 2\mathrm iw}$，指数中有因子 $2$。上式估计指数尺度，初相可以使相应的首项抵消。若 $a=1$，频率恒定，$\Delta I=0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Taking as the parameter $\lambda$ the frequency $\omega$ itself, we have

$$
\frac{\dot{\lambda}}{\omega}=\frac12\alpha\left(\frac{a}{e^{-\alpha t}+a}-\frac{1}{e^{-\alpha t}+1}\right).
$$

This function has poles for $e^{-\alpha t} = -1$ and $e^{-\alpha t} = -a$ . Calculating the integral $\int\omega dt$ , we find that the smallest value of im $w_{0}$ comes from one of the poles $\alpha t_{0} = -\log(-a)$ , and is

$$
\begin{array}{r} \mathrm{im} w _ {0} = \omega_ {0} \pi_ {i} \alpha \mathrm{for} a > 1, \\ = \omega_ {0} \pi \vee a \alpha \mathrm{for} a <   1. \end{array}
$$

For a harmonic oscillator, $\Lambda \sim \sin 2w$ (see §50, Problem), so that the series (51.3) reduces to two terms (with $l = \pm 2$ ). Thus, for a harmonic oscillator,

$$
\Delta I \sim \exp (- 2 \mathrm{im} w _ {0}).
$$

[Source: Mechanics, §51, Problem 1, English PDF p. 189.]

---
