## 题面

> [中文第 3 卷 · §90 · 第 4 题 · 原书 PDF 第 338 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s90-problems.tex) / [英文第 3 卷 · §90 · 第 4 题 · 原书 PDF 第 368 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s90-problems.tex)

求一个氢原子与一个氢离子（质子）在远距离、低速碰撞中的电荷交换概率。两者的相对速度 $v\ll 1$。本题采用原子单位制。（奥·鲍·菲尔索夫，1951）

## 解答

### 解题思路

电子局域在某个质子附近的状态，是分子离子偶、奇两个电子态的叠加。慢碰撞中，这两个态积累不同的动力学相位，末态在第二个质子附近的概率由这个相位差决定。

### 从电子态的相位差求交换概率

将 $\mathrm H+\mathrm H^+$ 看成一个核间距 $R(t)$ 缓慢变化的氢分子离子。记 $\psi_1$、$\psi_2$ 为分别局域在质子 1 和质子 2 附近的氢原子基态。远距离下两态的重叠很小，相应的偶态和奇态为

$$
\psi_g\simeq \frac{\psi_1+\psi_2}{\sqrt2},\qquad
\psi_u\simeq \frac{\psi_1-\psi_2}{\sqrt2}.
$$

设它们在固定核间距 $R$ 下的能量为 $U_g(R)$、$U_u(R)$。在慢核运动近似下，电子留在这两个分支的振幅大小不变，各自积累动力学相位。入射时电子在质子 1 附近，故两个分支的系数都为 $1/\sqrt2$。以两分支共用的无穷远能量 $U_\infty$ 为相位参考，写

$$
\phi_i=\int_{-\infty}^{\infty}\bigl(U_i(R(t))-U_\infty\bigr)\,\mathrm dt,
\qquad i=g,u.
$$

原子单位制中 $\hbar=1$。碰撞后投影到 $\psi_2$ 上的振幅为

$$
c_2=\frac{e^{-\mathrm i\phi_g}-e^{-\mathrm i\phi_u}}{2}
=\mathrm i e^{-\mathrm i(\phi_g+\phi_u)/2}
\sin\left(\frac{\phi_u-\phi_g}{2}\right).
$$

由此，电荷交换概率为

$$
w=|c_2|^2=\sin^2\eta,\qquad
\eta=\frac12\int_{-\infty}^{\infty}
\bigl(U_u(R(t))-U_g(R(t))\bigr)\,\mathrm dt.
$$

### 大碰撞参量下的相位积分

设碰撞参量 $\rho\gg1$，并取核轨道偏转可以忽略的远碰撞。令 $t=0$ 对应最近距离，则 $R(t)=\sqrt{\rho^2+v^2t^2}$。§81 所给氢分子离子大核间距下的领先能级劈裂为

$$
U_u(R)-U_g(R)\simeq 4R e^{-R-1}.
$$

被积函数关于 $t$ 为偶函数，而 $t>0$ 时 $\mathrm dt=R\,\mathrm dR/(v\sqrt{R^2-\rho^2})$，故

$$
\eta\simeq \frac4v\int_\rho^\infty
\frac{R^2 e^{-R-1}}{\sqrt{R^2-\rho^2}}\,\mathrm dR.
$$

指数因子将主要贡献限制在 $R-\rho$ 为一个原子长度量级的区域。令 $R=\rho(1+x)$，则

$$
\eta\simeq\frac{4\rho^2e^{-\rho}}{\mathrm e v}
\int_0^\infty\frac{(1+x)^2e^{-\rho x}}{\sqrt{2x+x^2}}\,\mathrm dx.
$$

由于主要贡献来自 $x\sim 1/\rho\ll1$，取 $(1+x)^2\simeq 1$、$\sqrt{2x+x^2}\simeq\sqrt{2x}$。用 $\int_0^\infty e^{-\rho x}x^{-1/2}\mathrm dx=\sqrt{\pi/\rho}$，得到领先相位及相应的概率

$$
\eta\simeq \frac{2\sqrt{2\pi}}{\mathrm e v}\rho^{3/2}e^{-\rho},
\qquad
\boxed{w(\rho,v)\simeq
\sin^2\left(\frac{2\sqrt{2\pi}}{\mathrm e v}\rho^{3/2}e^{-\rho}\right)}.
$$

固定 $v$ 并增大 $\rho$ 时，$\eta$ 指数衰减，此时还可取 $w\simeq\eta^2$。若 $v$ 很小，使相位积累达到一个弧度或更多，就应保留正弦平方。相位很大时，逐个确定振荡峰谷还要求相位的绝对误差远小于一个弧度。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We shall regard the system $\mathrm{H} + \mathrm{H}^{+}$ as a molecular hydrogen ion (see §81, Problem). Charge exchange consists in the transfer of the electron from a state $\psi_{1}$ localized

at the first nucleus to a state $\psi_{2}$ near the second nucleus. These are not stationary states, even when the nuclei are at rest. The stationary states are

$$
\psi_ {g, u} = \frac {1}{\sqrt {2}} (\psi_ {1} \pm \psi_ {2}).
$$

Their energies are $U_{y,u}(R)$ as functions of the distance R between the nuclei. When the nuclei are in a given slow motion (which we regard as classical), these energies are slowly varying functions of the time, and the time dependence of the wave functions is given by the factors “quasi-classical with respect to time”

$$
\exp (- i \int U _ {y, u} (t) d t);
$$

cf. §53. The superposition of the two states that is equal to $\psi_{1}$ when $t = -\infty$ is

$$
\Psi = \frac {1}{\sqrt {2}} \left[ \psi_ {g} \exp \left(- i \int_ {- \infty} ^ {t} U _ {g} d t\right) + \psi_ {u} \exp \left(- i \int_ {- \infty} ^ {t} U _ {u} d t\right) \right].
$$

When $t \to \infty$ , this function is a linear combination, of the form $c_{1}\psi_{1} + c_{2}\psi_{2}$ , and the probability of charge exchange is $w = |c_{2}|^{2}$ . A simple calculation gives

$$
w = \sin^ {2} \eta , \quad \eta = \frac {1}{2} \int_ {- \infty} ^ {\infty} (U _ {u} - U _ {g}) d t.
$$

In a collision with large impact parameters $\rho$ (which are important at a sufficiently low velocity $\nu$ ), the motion of the nuclei may be assumed to take place in a straight line, with $R = \sqrt{(\rho^2 + \nu^2 t^2)}$ . The difference $U_u - U_g$ for $R \gg 1$ is given by formula (4) in §81, Problem. Then

$$
\eta = \frac {4}{v} \int_ {\rho} ^ {\infty} \frac {R ^ {2} e ^ {- R - 1}}{\sqrt {(R ^ {2} - \rho^ {2})}} d R.
$$

For $\rho \gg 1$ , the important range of values of $R$ in the integral is that near the lower limit; putting $R = \rho(1 + x)$ , we obtain

$$
\begin{array}{r l} \eta & \approx \frac {2 \sqrt {2}}{e v} \rho^ {2} e ^ {- \rho} \int_ {0} ^ {\infty} \frac {e ^ {- \rho x}}{\sqrt {x}} d x \\ & = \frac {2 \sqrt {(2 \pi)}}{e v} \rho^ {3 / 2} e ^ {- \rho}. \end{array}
$$

Original footnotes

† In this problem, atomic units are used.

[Source: Quantum Mechanics, §90, Problem 4, English PDF pp. 368–369.]

---
