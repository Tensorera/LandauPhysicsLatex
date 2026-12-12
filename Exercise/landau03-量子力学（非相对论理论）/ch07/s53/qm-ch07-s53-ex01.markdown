## 题面

> [中文第 3 卷 · §53 · 第 1 题 · 原书 PDF 第 195 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s53-problems.tex) / [英文第 3 卷 · §53 · 第 1 题 · 原书 PDF 第 212 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s53-problems.tex)

经典振子满足方程

$$
\frac{\mathrm d^2x}{\mathrm dt^2}+\omega^2(t)x=0.
$$

振子的频率 $\omega(t)$ 从 $t\to-\infty$ 时的 $\omega_1$ 缓慢变为 $t\to+\infty$ 时的 $\omega_2$。求其绝热不变量（浸渐不变量）的变化。（A. M. Dykhne，1960）

## 解答

### 解题思路

在频率恒定的两端，绝热不变量 $I=E/\omega$ 由振幅的模平方决定。先求变频过程如何混合 $e^{i\omega t}$ 和 $e^{-i\omega t}$ 两种振动，再用守恒的朗斯基行列式消去纯传播带来的振幅归一化变化。

### 用两端的振幅表示不变量变化

取 $\omega_1,\omega_2>0$。在 $t\to-\infty$ 和 $t\to+\infty$ 两端，实解分别写成

$$
x(t)\sim A_j e^{i\omega_j t}+A_j^*e^{-i\omega_j t},
\qquad j=1,2.
$$

这里采用两端的累积相位与 $\omega_jt$ 只差一个渐近常量的写法。若频率趋于极限较慢，也可直接用累积相位定义两端的模，以下振幅关系仍然成立。渐近条件对应的是 $t\to\mp\infty$，两个指数都带有虚数单位 $i$，因为恒定正频率对应振荡解。

方程的线性和实系数性质给出

$$
\begin{pmatrix}A_2\\ A_2^*\end{pmatrix}
=
\begin{pmatrix}\alpha&\beta\\ \beta^*&\alpha^*\end{pmatrix}
\begin{pmatrix}A_1\\ A_1^*\end{pmatrix}.
$$

对任一复解 $u$，$W=u^*\dot u-u\dot u^*$ 是常量，因为 $\dot W=u^*\ddot u-u\ddot u^*=0$。选取在初端为 $e^{i\omega_1t}$ 的解 $u$，它在末端为 $\alpha e^{i\omega_2t}+\beta^*e^{-i\omega_2t}$，因此

$$
2i\omega_1=2i\omega_2\bigl(|\alpha|^2-|\beta|^2\bigr).
$$

设振子的质量为 $m$。在任一恒频端，代入 $E_j=m(\dot x^2+\omega_j^2x^2)/2$，两项中以 $2\omega_j$ 振荡的部分相消，得到 $I_j=E_j/\omega_j=2m\omega_j|A_j|^2$。展开 $|A_2|^2$ 并代入上面的朗斯基关系，得

$$
\Delta I=I_2-I_1
=4m\omega_2\left[
|\beta|^2|A_1|^2+
\operatorname{Re}\bigl(\alpha\beta^*A_1^2\bigr)
\right].
$$

令 $a=\sqrt{\omega_2/\omega_1}\,\alpha$、$b=\sqrt{\omega_2/\omega_1}\,\beta$，并写 $A_1=|A_1|e^{i\phi}$。对于非零振幅，

$$
\frac{\Delta I}{I_1}
=2|b|^2+2\operatorname{Re}\bigl(ab^*e^{2i\phi}\bigr),
\qquad |a|^2-|b|^2=1.
$$

当 $|b|\ll1$ 时，一般初相位下的相对变化为 $|b|$ 量级，符号可正可负。若固定 $I_1$ 并对 $\phi$ 均匀平均，干涉项消失，留下 $\overline{\Delta I}=2I_1|b|^2$。把振子方程看作波数为 $\omega$ 的一维散射方程，按通量归一化后，末端无入射波的条件给出反射振幅 $r=-b^*/a^*$。故反射系数 $R=|b|^2/|a|^2$，从而

$$
\overline{\Delta I}=2I_1\frac{R}{1-R}
\simeq 2RI_1\qquad (R\ll1).
$$

### 缓慢变频时的指数估计

令 $\Theta(t)=\int_{t_1}^{t}\omega(\tau)\,\mathrm d\tau$，其中 $t_1$ 是实轴上的参考点。用瞬时振动模定义系数 $c_\pm(t)$，

$$
x=\frac{c_+e^{i\Theta}+c_-e^{-i\Theta}}{\sqrt{\omega}},
\qquad
\dot x=i\sqrt{\omega}\bigl(c_+e^{i\Theta}-c_-e^{-i\Theta}\bigr).
$$

分别对这两个关系求导，并使用 $\ddot x=-\omega^2x$，可得

$$
\dot c_+=\frac{\dot\omega}{2\omega}c_-e^{-2i\Theta},
\qquad
\dot c_-=\frac{\dot\omega}{2\omega}c_+e^{2i\Theta}.
$$

因此，从正频率模出发，负频率模由带有相位因子 $e^{2i\Theta}$ 的耦合产生。若 $\omega^2$ 在实轴上无零点和奇点，并具有适合准经典延拓的复解析性质，可将该耦合沿复时间向上半平面延拓。若一个可达的复转折点或奇点 $t_0$ 给出主导贡献，则模混合的指数因子来自 $|e^{2i\Theta(t_0)}|$，

$$
|b|\ \text{的指数因子为}\quad
\exp\!\left[-2\operatorname{Im}\int_{t_1}^{t_0}
\omega(t)\,\mathrm dt\right].
$$

$\omega(t)$ 的分支由实轴上的正频率延拓确定。改变实参考点 $t_1$ 只改变实相位。若 $t_0$ 是单个主导的简单零点，局部有 $\omega^2(t)\simeq q(t-t_0)$，其中 $q=(\omega^2)'(t_0)$。取 $\zeta=(-q)^{1/3}(t-t_0)$，局部方程化为 $\mathrm d^2x/\mathrm d\zeta^2-\zeta x=0$。在两侧匹配通量归一化的准经典模，艾里连接给出的混合乘子模为 $1$，故 $|b|$ 的领先近似就是上式的指数。若有多个同阶贡献，则须先叠加复振幅，再求其模。

题面只指定了慢变和两端频率。仅凭这些信息可以给出上述精确的振幅关系，但指数估计还需要复解析延拓及主导点的条件。在单个主导点的情形下，一般初相位的 $\Delta I/I_1$ 带有一次混合振幅的指数，初相位平均后的 $\overline{\Delta I}/I_1$ 则带有其平方的指数。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Equation (1) is derived from Schrödinger's equation by a change of notation:

$$
\psi \rightarrow x, \quad x \rightarrow t, \quad p (x) \hbar = k (x) \rightarrow \omega (t);
$$

the problem is then formally equivalent to that of reflection from a potential barrier (§25). This allows the calculation of the change in the adiabatic invariant to be reduced to that of the reflection amplitude.

We write the solution of (1) for $t \to \mp \infty$ as

$$
x = A _ {1} e ^ {i \omega_ {1} t} + A _ {1} ^ {*} e ^ {- i \omega_ {1} t}, x \rightarrow - \infty ,
$$

$$
x = A _ {2} e ^ {\omega_ {2} t} + A _ {2} ^ {*} e ^ {- \omega_ {2} t}, \quad x \rightarrow \infty .
$$

From (25.6),

$$
A _ {2} = \alpha A _ {1} + \beta A _ {1} ^ {*}.\tag{2}
$$

The adiabatic invariant of the oscillator is $E/\omega$ , so that

$$
I _ {1} = m \omega_ {1} \overline {{{x ^ {2}}}} = 2 m \omega_ {1} | A _ {1} | ^ {2}, \qquad I _ {2} = 2 m \omega_ {2} | A _ {2} | ^ {2}.
$$

or, substituting (2),

$$
I _ {2} = 2 m \omega_ {2} \left[ \right.\left( \right.| \alpha | ^ {2} + | \beta | ^ {2} | A _ {1} | ^ {2} + 2 \operatorname{re} (\alpha \beta^ {*} A _ {1} ^ {2}) \left. \right].
$$

With the relation (25.7), which in the present notation is $|\alpha|^2 = |\beta|^2 + \omega_1 / \omega_2$ , we have

$$
I _ {2} - I _ {1} = 4 m \omega_ {2} [ | \beta | ^ {2} | A _ {1} | ^ {2} + \mathrm{re} (\alpha \beta^ {*} A _ {1} ^ {2}) ].\tag{3}
$$

The case where $\omega(t)$ varies slowly corresponds, in the barrier reflection problem, to the quasi-classical case in §52. Then $\beta$ is exponentially small, and $|\alpha|^{2} \approx \omega_{1}/\omega_{2}$ . (It is assumed that $\omega^{2}(t)$ has no singularities or zeros on the real $t$ -axis.) The procedure described in §52 for calculating the reflection amplitude gives the estimate

$$
\Delta I = I _ {2} - I _ {1} \sim | \beta | \sim \exp \left(- 2 \mathrm{im} \int_ {t _ {1}} ^ {t _ {0}} \omega (t) \mathrm{d} t\right),
$$

where $t_0$ is the singular point in the upper half-plane of $t$ that gives the greatest contribution to $\Delta I$ . This formula coincides with the results in Mechanics, §51, for the harmonic oscillator case considered. When $\omega^2(t)$ has a simple zero in the upper half-plane, the formulae in §52 allow the coefficient of the exponential to be found also; see the footnote on p. 193.

The second (and principal) term in (3) depends on the initial phase of the oscillations. It becomes zero when averaged over that phase, so that

$$
\overline {{\Delta I}} \approx 2 R I _ {1},
$$

where $R \approx (\omega_{2}/\omega_{1})|\beta|^{2}$ is the “reflection coefficient”.

[Source: Quantum Mechanics, §53, Problem 1, English PDF p. 212.]

---
