## 题面

> [中文第 3 卷 · §45 · 第 1 题 · 原书 PDF 第 163 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s45-problems.tex) / [英文第 3 卷 · §45 · 第 1 题 · 原书 PDF 第 176 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s45-problems.tex)

求一维浅势阱 $U(x)$ 中的束缚能级。假定势阱满足式 (45.4) 的弱势条件，并且积分 $\int_{-\infty}^{\infty}U(x)\,\mathrm{d}x$ 收敛。若以 $a$ 表示势阱的特征宽度、以 $U_*$ 表示典型阱深，则弱势条件可写成 $mU_*a^2/\hbar^2\ll 1$，其中 $m$ 为粒子质量。

## 解答

### 解题思路

把无穷远处的势能取为零，并把束缚能写成 $E=-\hbar^2\kappa^2/(2m)$。浅阱使波函数在阱内变化很小，而阱外可归一化的波函数在左右两侧有符号相反的斜率。跨过势阱积分薛定谔方程，就能用势能积分求出这个斜率差，从而确定 $\kappa$。

### 匹配阱内与阱外的斜率

令 $E<0$，并选取波函数的整体倍数，使它在阱内近似为 $1$。定态薛定谔方程为

$$
\psi''(x)=\frac{2m}{\hbar^2}\bigl(U(x)-E\bigr)\psi(x).
$$

阱内的相对变化量级为 $mU_*a^2/\hbar^2$。先假定 $|E|\ll U_*$，并在势阱外选取匹配点 $\pm x_1$，使 $a\ll x_1\ll \kappa^{-1}$。在这段区间内，积分中的能量项量级为 $\kappa^2 x_1\ll\kappa$。将势能积分延伸到全轴，得到首阶斜率差

$$
\psi'(x_1)-\psi'(-x_1)
\simeq \frac{2m}{\hbar^2}
\int_{-\infty}^{\infty}U(x)\,\mathrm{d}x .
$$

在右侧，自由衰减解与 $e^{-\kappa x}$ 成正比，在左侧与 $e^{\kappa x}$ 成正比。两处的波函数值均近似为 $1$，所以 $\psi'(x_1)\simeq-\kappa$，$\psi'(-x_1)\simeq+\kappa$。于是

$$
\kappa\simeq -\frac{m}{\hbar^2}
\int_{-\infty}^{\infty}U(x)\,\mathrm{d}x,
\qquad
E\simeq -\frac{m}{2\hbar^2}
\left(\int_{-\infty}^{\infty}U(x)\,\mathrm{d}x\right)^2 .
$$

由于衰减常数 $\kappa$ 必须为正，这个匹配要求 $\int U\,\mathrm{d}x<0$，普通的吸引势阱自然满足。若 $|\int U\,\mathrm{d}x|$ 的量级为 $U_*a$，则 $\kappa a\sim mU_*a^2/\hbar^2\ll1$，同时 $|E|/U_*\sim mU_*a^2/\hbar^2\ll1$。因此匹配区间存在，束缚能对阱深是二阶小量。

### 势阱有尾部时的首阶结果

有限程势阱在外部严格满足自由方程。若吸引势有延伸到远处的尾部，可用负能量下的自由格林函数直接得到同一首项。设 $U(x)=-\lambda V(x)$，其中 $V\geq0$ 可积且形状固定，$\lambda\to0^+$。束缚态方程可写成

$$
\psi(x)=\frac{m\lambda}{\hbar^2\kappa}
\int_{-\infty}^{\infty}e^{-\kappa|x-y|}V(y)\psi(y)\,\mathrm{d}y .
$$

乘以 $\sqrt{V(x)}$ 后，积分核为 $\sqrt{V(x)}e^{-\kappa|x-y|}\sqrt{V(y)}$。当 $\kappa\to0$ 时，由 $V$ 可积，这个核在平方积分意义下趋于 $\sqrt{V(x)}\sqrt{V(y)}$，其唯一非零本征值为 $\int V\,\mathrm{d}x$。取积分算符的最大本征值便得到上述能量首项，对应基态。对于有限程浅阱，充分弱时只有这一个束缚态。仅凭积分收敛，长程尾部仍可能在零能附近产生额外能级。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We make the hypothesis, which will be confirmed by the result, that the energy level $|E| \leqslant |U|$ . Then, on the right-hand side of Schrödinger's equation

$$
\mathrm{d} ^ {2} \psi / \mathrm{d} x ^ {2} = (2 m / \hbar^ {2}) [ U (x) - E ] \psi ,
$$

we can neglect E in the region of the well, and regard $\psi$ as a constant, which without loss of generality can be taken as unity:

$$
\mathrm{d} ^ {2} \psi / \mathrm{d} x ^ {2} = 2 m U / \hbar^ {2}
$$

We integrate this equation with respect to $x$ between two points $\pm x_1$ such that $a \leqslant x_1 \leqslant 1 / \kappa$ , where $a$ is the width of the well and $\kappa = \sqrt{(2m|E| / \hbar^2)}$ . Since the integral of $U(x)$ converges, the integration on the right can be extended to the whole range from $-\infty$ to $+\infty$ :

$$
\left[ \frac {\mathrm{d} \psi}{\mathrm{d} x} \right] _ {- x _ {1}} ^ {x _ {2}} = \frac {2 m}{\hbar^ {2}} \int_ {- \infty} ^ {\infty} U \mathrm{d} x.\tag{1}
$$

At large distances from the well, the wave function is of the form $\psi = e^{\pm x}$ . Substituting this in (1), we find

$$
- 2 \kappa = (2 m ^ {\prime} \hbar^ {3}) \int_ {- \infty} ^ {\infty} U d x
$$

or

$$
| E | = (m / 2 \hbar^ {2}) \left[ \int_ {- \infty} ^ {\infty} U d x \right] ^ {2}.
$$

We see that, in accordance with the hypothesis, the energy of the level is a small quantity of a higher order (the second) than the depth of the well.

[Source: Quantum Mechanics, §45, Problem 1, English PDF pp. 176–177.]

---
