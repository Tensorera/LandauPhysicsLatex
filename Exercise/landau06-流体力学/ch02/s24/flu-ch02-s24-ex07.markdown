## 题面

> [中文第 6 卷 · §24 · 第 7 题 · 原书 PDF 第 115 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex) / [英文第 6 卷 · §24 · 第 7 题 · 原书 PDF 第 102 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex)

一个半径为 $R$ 的球在远处静止的黏性流体中作给定的任意平移运动，速度为 $\mathbf u(t)$。在第5题的线性流动近似下，求球所受的阻力。流动由给定的运动历史激发。

## 解答

### 解题思路

把任意运动分解为简谐分量，就能对每个分量使用第5题求出的阻力。稳态阻力和附加质量项可直接变回时域，剩下的频率平方根项可写成加速度与一个只支撑在过去时刻的核的卷积。

### 从简谐响应到因果积分

仍以 $\mathbf F=-\mathbf F_{\mathrm{流}}$ 表示阻力的反号量。各分量独立，以下用 $u$ 和 $F$ 表示任一对应分量。采用傅里叶约定

$$
u(t)=\frac{1}{2\pi}\int_{-\infty}^{\infty}u_\omega e^{-i\omega t}\,d\omega,
\qquad
u_\omega=\int_{-\infty}^{\infty}u(\tau)e^{i\omega\tau}\,d\tau .
$$

由第5题，当 $\omega>0$ 时，

$$
F_\omega
=6\pi\eta R u_\omega
+\frac{2\pi}{3}\rho R^3(\dot u)_\omega
+\frac{6\pi\eta R^2}{\sqrt{\nu}}\,
  \frac{(\dot u)_\omega}{\sqrt{-i\omega}},
\qquad
(\dot u)_\omega=-i\omega u_\omega .
$$

这里 $1/\sqrt{-i\omega}=(1+i)/\sqrt{2\omega}$。对负频率，实值响应要求采用正频率乘子的复共轭，即 $(1-i)/\sqrt{2|\omega|}$。正负两支可由同一个积分表示。对 $\epsilon>0$，有

$$
\frac{1}{\sqrt{\epsilon-i\omega}}
=\frac{1}{\sqrt{\pi}}\int_0^\infty
\frac{e^{-\epsilon s}e^{i\omega s}}{\sqrt s}\,ds .
$$

这一等式由 $\Gamma(1/2)=\sqrt{\pi}$ 得到，令 $\epsilon\to0^+$ 即给出所需的两支。把它代入历史项的傅里叶逆变换，$e^{i\omega s}$ 将 $\dot u(t)$ 移成 $\dot u(t-s)$。因此在历史积分收敛时，

$$
\lim_{\epsilon\to0^+}
\frac{1}{\sqrt{\pi}}\int_0^\infty
\frac{e^{-\epsilon s}\dot u(t-s)}{\sqrt{s}}\,ds
=\frac{1}{\sqrt{\pi}}\int_{-\infty}^t
\frac{\dot u(\tau)}{\sqrt{t-\tau}}\,d\tau.
$$

### 任意平移的阻力

恢复矢量，得到

$$
\boxed{
\mathbf F(t)=
6\pi\eta R\,\mathbf u(t)
+\frac{2\pi}{3}\rho R^3\dot{\mathbf u}(t)
+\frac{6\pi\eta R^2}{\sqrt{\pi\nu}}
\int_{-\infty}^{t}\frac{\dot{\mathbf u}(\tau)}{\sqrt{t-\tau}}\,d\tau
}.
$$

流体作用于球的实际力为 $-\mathbf F(t)$。三项分别是瞬时斯托克斯阻力、势流附加质量项和黏性历史项。若球和流体在某个起动时刻之前均静止，积分下限可取该时刻，并将起动时可能出现的速度跃变计入 $\dot{\mathbf u}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We represent $u(t)$ as a Fourier integral:

$$
u (t) = \frac {1}{2 \pi} \int_ {- \infty} ^ {\infty} u _ {\omega} e ^ {- i \omega t} d \omega , \quad u _ {\omega} = \int_ {- \infty} ^ {\infty} u (\tau) e ^ {i \omega \tau} d \tau .
$$

Since the equations are linear, the total drag may be written as the integral of the drag forces for velocities which are the separate Fourier components $u_{\omega}e^{-i\omega t}$ ; these forces are given by (3) of Problem 5, and are

$$
\pi \rho R ^ {3} u _ {\omega} e ^ {- i \omega t} \left\{\frac {6 v}{R ^ {2}} - \frac {2 i \omega}{3} + \frac {3 \sqrt {(2 v)}}{R} (1 - i) \sqrt {\omega} \right\}.
$$

Noticing that $(\mathrm{du} / \mathrm{dt})_{\omega} = -i\omega u_{\omega}$ , we can rewrite this as

$$
\pi \rho R ^ {3} e ^ {- i \omega t} \left\{\frac {6 v}{R ^ {2}} u _ {\omega} + \frac {2}{3} (\dot {u}) _ {\omega} + \frac {3 \sqrt {(2 v)}}{R} (\dot {u}) _ {\omega} \frac {1 + i}{\sqrt {\omega}} \right\}.
$$

On integration over $\omega / 2\pi$ , the first and second terms give respectively $u(t)$ and $\dot{u}(t)$ . To integrate the third term, we notice first of all that for negative $\omega$ this term must be written in the complex conjugate form, $(1 + i)\sqrt{\omega}$ being replaced by $(1 - i)/\sqrt{|\omega|}$ ; this is because formula (3) of Problem 5 was derived for a velocity $u = u_0 e^{-i\omega t}$ with $\omega > 0$ , and for a velocity $u_0 e^{\omega t}$ we should obtain the complex conjugate. Instead of an integral over $\omega$ from $-\infty$ to $+\infty$ , we can therefore take twice the real part of the integral from 0 to $\infty$ . We write

$$
\begin{array}{l} \frac {1}{\pi} \mathrm{re} \left\{(1 + i) \int_ {0} ^ {\infty} \frac {(\dot {u}) _ {\omega} e ^ {- i \omega t}}{\sqrt {\omega}} \mathrm{d} \omega \right\} = \frac {1}{\pi} \mathrm{re} \left\{(1 + i) \int_ {- \infty} ^ {\infty} \int_ {0} ^ {\infty} \frac {\dot {u} (\tau) e ^ {i \omega (t - t)}}{\sqrt {\omega}} \mathrm{d} \omega \mathrm{d} \tau \right\} \\ = \frac {1}{\pi} \mathrm{re} \left\{(1 + i) \int_ {- \infty} ^ {t} \int_ {0} ^ {\infty} \frac {\dot {u} (\tau) e ^ {- i \omega (t - t)}}{\sqrt {\omega}} \mathrm{d} \omega \mathrm{d} \tau + (1 + i) \int_ {t} ^ {\infty} \int_ {0} ^ {\infty} \frac {\dot {u} (\tau) e ^ {i \omega (t - t)}}{\sqrt {\omega}} \mathrm{d} \omega \mathrm{d} \tau \right\} \\ = \sqrt {\frac {2}{\pi}} \mathrm{re} \left\{\int_ {- \infty} ^ {t} \frac {\dot {u} (\tau)}{\sqrt {(t - \tau)}} \mathrm{d} \tau + i \int_ {t} ^ {\infty} \frac {\dot {u} (\tau)}{\sqrt {(\tau - t)}} \mathrm{d} \tau \right\} \\ = \sqrt {\frac {2}{\pi}} \int_ {- \infty} ^ {t} \frac {\dot {u} (\tau)}{\sqrt {(t - \tau)}} \mathrm{d} \tau . \end{array}
$$

<!-- Source PDF p. 103 -->

Thus we have finally for the drag

$$
F = 2 \pi \rho R ^ {3} \left\{\frac {1}{3} \frac {\mathrm{d} u}{\mathrm{d} t} + \frac {3 v u}{R ^ {2}} + \frac {3}{R} \sqrt {\frac {v}{\pi}} \int_ {- \infty} ^ {t} \frac {\mathrm{d} u}{\mathrm{d} \tau} \frac {\mathrm{d} \tau}{\sqrt {(t - \tau)}} \right\}.\tag{4}
$$

<!-- Source footnote, PDF p. 100 -->
† In all the Problems to this section k and δ are defined as in (24.4).

---
