## 题面

> [中文第 3 卷 · §23 · 第 3 题 · 原书 PDF 第 78 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s23-problems.tex) / [英文第 3 卷 · §23 · 第 3 题 · 原书 PDF 第 85 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s23-problems.tex)

求一维线性谐振子的状态波函数，使波包在演化过程中始终满足最小不确定度条件 $\delta p\,\delta x=\hbar/2$，其中 $\delta x$ 和 $\delta p$ 分别是位置和动量的标准差（E. 薛定谔，1926 年）。这些态称为相干态。

## 解答

### 解题思路

不确定度关系取等号时，作用在波函数上的位置偏差算符和动量偏差算符所产生的两个态必须成比例，这会把波函数的空间形状限定为高斯。先允许高斯宽度随时间变化，再代入振子的薛定谔方程，就能确定什么样的波包可以在整个演化过程中保持取等。

### 最小不确定度条件给出的高斯波包

记 $X(t)=\langle x\rangle$、$P(t)=\langle p\rangle$ 和 $\sigma(t)=\delta x$。由 $[\hat x,\hat p]=i\hbar$ 可知，内积 $\langle(\hat x-X)\Psi\mid(\hat p-P)\Psi\rangle$ 的虚部为 $\hbar/2$。要使 $\delta x\,\delta p=\hbar/2$，柯西–施瓦茨不等式必须取等号，且这个内积的实部必须为零。因此

$$
(\hat p-P)\Psi=i\lambda(\hat x-X)\Psi,\qquad
\lambda\sigma^2=\frac{\hbar}{2}.
$$

在坐标表象中代入 $\hat p=-i\hbar\partial_x$，得到

$$
\partial_x\Psi=
\left(\frac{iP}{\hbar}-\frac{x-X}{2\sigma^2}\right)\Psi.
$$

对 $x$ 积分并归一化，得到每一时刻满足取等条件的波函数形式。

$$
\Psi(x,t)=\frac{1}{(2\pi\sigma^2)^{1/4}}
\exp\left[-\frac{(x-X)^2}{4\sigma^2}
+\frac{iPx}{\hbar}-i\phi(t)\right].
$$

此式允许在某个给定时刻选取任意正宽度 $\sigma$，相应的动量标准差为 $\hbar/(2\sigma)$。

### 薛定谔演化确定宽度和相位

设振子的质量为 $m$，角频率为 $\omega$。由哈密顿量 $\hat H=\hat p^2/(2m)+m\omega^2\hat x^2/2$ 和埃伦费斯特定理，波包中心满足

$$
\dot X=\frac{P}{m},\qquad \dot P=-m\omega^2X,
\qquad \ddot X+\omega^2X=0.
$$

令 $y=x-X(t)$，把高斯波包代入 $i\hbar\partial_t\Psi=\hat H\Psi$，并除以 $\Psi$。方程两边分别为

$$
\begin{aligned}
i\hbar\frac{\partial_t\Psi}{\Psi}
&=-\dot P x+\hbar\dot\phi
+i\hbar\left(-\frac{\dot\sigma}{2\sigma}
+\frac{y\dot X}{2\sigma^2}
+\frac{y^2\dot\sigma}{2\sigma^3}\right),\\
\frac{\hat H\Psi}{\Psi}
&=\frac{P^2}{2m}+\frac{\hbar^2}{4m\sigma^2}
-\frac{\hbar^2y^2}{8m\sigma^4}
+\frac12m\omega^2x^2
+i\hbar\frac{Py}{2m\sigma^2}.
\end{aligned}
$$

比较虚部中 $y^2$ 的系数可得 $\dot\sigma=0$，比较虚部的一次项则恢复 $\dot X=P/m$。再将 $x=y+X$ 代入实部，令二次项的系数相等，得到

$$
\frac12m\omega^2-\frac{\hbar^2}{8m\sigma^4}=0,
\qquad
\sigma^2=\frac{\hbar}{2m\omega}.
$$

实部的一次项给出 $\dot P=-m\omega^2X$。取实部在 $y=0$ 处的等式，代入宽度和 $\dot P$，得到

$$
\dot\phi=\frac{\omega}{2}
+\frac{1}{\hbar}\left(\frac{P^2}{2m}-\frac12m\omega^2X^2\right)
=\frac{\omega}{2}+\frac{1}{2\hbar}\frac{\mathrm d(PX)}{\mathrm dt},
$$

其中用到了 $\mathrm d(PX)/\mathrm dt=P^2/m-m\omega^2X^2$。积分后取整体常相位为零，所求波函数为

$$
\boxed{
\Psi(x,t)=\left(\frac{m\omega}{\pi\hbar}\right)^{1/4}
\exp\left[
-\frac{m\omega(x-X(t))^2}{2\hbar}
+\frac{iP(t)}{\hbar}\left(x-\frac{X(t)}{2}\right)
-\frac{i\omega t}{2}
\right]
}.
$$

其中 $X(0)$ 和 $P(0)$ 可以任意选取，它们确定随后按经典振子方程运动的波包中心。宽度固定为 $\delta x=\sqrt{\hbar/(2m\omega)}$，且 $\delta p=\sqrt{m\hbar\omega/2}$。若只要求在某一时刻取等，其他宽度的高斯波包也满足条件。演化中始终取等则要求上面求出的固定宽度。取 $X=P=0$，结果化为带有时间因子 $e^{-i\omega t/2}$ 的基态。

### 平均能量与定态概率

将位置和动量的二阶矩拆成均值平方与方差，可得

$$
\langle H\rangle
=\frac{P^2}{2m}+\frac12m\omega^2X^2+\frac12\hbar\omega
=\hbar\omega\left(\bar n+\frac12\right),
\qquad
\bar n=\frac{P^2/(2m)+m\omega^2X^2/2}{\hbar\omega}.
$$

定义复振幅 $\alpha(t)=(m\omega X+iP)/\sqrt{2m\hbar\omega}$。中心的运动方程给出 $\dot\alpha=-i\omega\alpha$，所以 $\alpha(t)=\alpha_0 e^{-i\omega t}$，且 $|\alpha_0|^2=\bar n$。

为求各能级的概率，引入振子的湮灭算符 $\hat b=(m\omega\hat x+i\hat p)/\sqrt{2m\hbar\omega}$。由取等条件和已求出的宽度，有 $(\hat p-P)\Psi=i m\omega(\hat x-X)\Psi$，于是 $\hat b\Psi=\alpha(t)\Psi$。将波函数展开为

$$
\Psi(x,t)=\sum_{n=0}^{\infty}c_n\,\psi_n(x)e^{-i(n+1/2)\omega t},
$$

其中 $\psi_n$ 为归一化的定态空间波函数。使用 $\hat b\psi_{n+1}=\sqrt{n+1}\,\psi_n$，比较 $\psi_n$ 的系数，得到 $\sqrt{n+1}\,c_{n+1}=\alpha_0 c_n$。因此

$$
c_n=c_0\frac{\alpha_0^n}{\sqrt{n!}},
\qquad
1=\sum_{n=0}^{\infty}|c_n|^2
=|c_0|^2 e^{|\alpha_0|^2}.
$$

测得能量 $E_n=(n+\tfrac12)\hbar\omega$ 的概率为

$$
\boxed{w_n=|c_n|^2=e^{-\bar n}\frac{\bar n^n}{n!}}.
$$

这是均值为 $\bar n$ 的泊松分布。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required wave functions must have the form

$$
\Psi (x, t) = \frac {1}{(2 \pi) ^ {1 / 4} (\delta x) ^ {1 / 2}} \exp \left\{\frac {i \bar {p} x}{\hbar} - \frac {(x - \bar {x}) ^ {2}}{4 (\delta x) ^ {2}} - i \phi (t) \right\}.\tag{1}
$$

Their dependence on the coordinate at any instant is in accordance with (16.8), $\vec{x} = \vec{x}(t)$ and $\vec{p} = \vec{p}(t) = m\vec{x}(t)$ being the mean values of the coordinate and the momentum; according to (19.3), we have, for a linear oscillator ( $U = \frac{1}{2} m\omega^2 x^2$ ), $\vec{p} = -m\omega^2 x$ , and therefore for the mean values $\vec{p} = -m\omega^2 \vec{x}$ or

$$
\ddot {\overline {{{x}}}} + \omega^ {2} \overline {{{x}}} = 0,\tag{2}
$$

i.e. the function $\tilde{x}(t)$ satisfies the classical equation of motion. The constant factor in (1) is determined by the normalization condition

$$
\int_ {\infty} ^ {\infty} | 4 \rceil^ {2} \mathrm{d} x = 1;
$$

in addition to this factor, $\Psi$ may contain a phase factor with a time-dependent phase $\phi(t)$ . The unknown constant $\delta x$ and the unknown function $\phi(t)$ are found by substituting (1) in the wave equation

$$
- \frac {\hbar^ {2}}{2 m} \frac {\hat {c} ^ {2 4} \Psi}{\hat {c} x ^ {2}} + \frac {1}{2} m \omega^ {2} x ^ {2 4} \Psi = i \hbar \frac {\hat {c} ^ {4}}{\hat {c} t}.
$$

With (2), the substitution gives

$$
\left(\frac {1}{2} x ^ {2} - x \bar {\varepsilon}\right) \left(\frac {m ^ {2} \omega^ {2}}{\hbar^ {2}} - \frac {1}{4 (\delta x) ^ {4}}\right) + \left[ \frac {m ^ {2} \dot {\bar {x}} ^ {2}}{2 \hbar^ {2}} - \frac {\bar {x} ^ {2}}{8 (\delta x) ^ {4}} + \frac {1}{4 (\delta x) ^ {2}} - \frac {m}{\hbar} \dot {\phi} (t) \right] = 0.
$$

Hence $(\delta x)^{2} = \hbar / 2m\omega$ and

$$
\phi = \frac {m}{2 \hbar} (\dot {\bar {x}} ^ {2} - \omega^ {2} \bar {x} ^ {2}) + \frac {1}{2} \omega ,
$$

$$
\phi = \frac {1}{2 \hbar} \dot {p} \ddot {\overline {{x}}} + \frac {1}{2} \omega t.
$$

Thus we have finally

$$
\Psi (x, t) = \left(\frac {m \omega}{\pi \hbar}\right) ^ {1 / 4} \exp \left\{\frac {i \bar {p} x}{\hbar} - \frac {m \omega (x - \bar {x}) ^ {2}}{2 \hbar} \right\} \exp \left\{- \frac {1}{2} i \omega t - \frac {i \bar {p} \bar {x}}{2 \hbar} \right\}.\tag{3}
$$

When $\vec{x} = 0$ and $\vec{p} = 0$ , this becomes $\psi_{u}(x)e^{-i\omega t / 2}$ , the wave function of the oscillator ground state.

The mean energy of the oscillator in a coherent state is

$$
\begin{array}{r l} & {\overline {{E}} = \frac {\overline {{p ^ {2}}}}{2 m} + \frac {1}{2} m \omega^ {2} \overline {{x ^ {2}}}} \\ & {\qquad = \frac {\overline {{P}} ^ {2}}{2 m} + \frac {1}{2} m \omega^ {2} \overline {{x ^ {2}}} + \frac {1}{2} h \omega = h \omega (\overline {{n}} + \frac {1}{2}),} \end{array}\tag{4}
$$

the quantity $\bar{n}$ is the mean "number" of quanta $\hbar\omega$ in the state. We see that the coherent state is completely specified by the function $\bar{x}(t)$ satisfying the classical equation (2). The general form of this function may be given as

$$
\frac {m \omega \bar {x} + i \bar {p}}{\sqrt {(2 m h \omega)}} = a e ^ {- i m t}, | a | ^ {2} = \bar {n}\tag{5}
$$

The function (3) can be expanded in wave functions of the stationary states of the oscillator:

$$
\Psi^ {*} = \sum_ {n = 0} ^ {\infty} a _ {n} \Psi_ {n} ^ {*},
$$

$$
\Psi_ {n} (x, t) = \psi_ {n} (x) \exp \{- i (n + \frac {1}{2}) \omega t \}.
$$

The coefficients in this expansion are (cf. §41, Problem 1)

$$
a _ {n} = \int_ {- \infty} ^ {\infty} \Psi_ {n} * \Psi d x.\tag{6}
$$

The probability for the oscillator to be in the nth state is therefore

$$
w _ {n} = | a _ {n} | ^ {2} = e ^ {- \bar {n}} \bar {n} ^ {n} / n!,\tag{7}
$$

the Poisson distribution.

Original footnotes

† These are called coherent states.

[Source: Quantum Mechanics, §23, Problem 3, English PDF pp. 85–86.]

---
