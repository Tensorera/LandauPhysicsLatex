## 题面

> [中文第 3 卷 · §77 · 第 1 题 · 原书 PDF 第 285 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s77-problems.tex) / [英文第 3 卷 · §77 · 第 1 题 · 原书 PDF 第 309 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s77-problems.tex)

求基态氢原子在均匀弱电场中的电离率，即单位时间内的电离概率。电场强度在原子单位中满足 $\mathcal E\ll 1$，在通常单位制中满足 $\mathcal E\ll m^2|e|^5/\hbar^4$。本题采用原子单位求解，电子沿电场势能下降方向穿过的势垒见图 26。

## 解答

### 解题思路

沿电子逸出方向增大的抛物坐标 $\eta$ 把隧穿问题化为一维方程。先用无场基态固定势垒内的波函数，再接到外侧的出射波；计算穿透因子时要保留库仑项产生的对数，因为它决定电离率前因子中的场强幂次。

### 分离变量并确定势垒内的波函数

以下先在原子单位中记场强为 $F=\mathcal E$。取电场沿 $+z$ 方向，电子的势能为 $-1/r+Fz$，逸出方向为 $z\to-\infty$。定义抛物坐标

$$
\xi=r+z,\qquad \eta=r-z,\qquad
z=\frac{\xi-\eta}{2},\qquad \rho^2=\xi\eta,
$$

其中 $\rho$ 是到 $z$ 轴的距离。基态关于 $z$ 轴对称，且均匀电场保持这种对称性。在无方位角依赖的情形，拉普拉斯算符为

$$
\nabla^2=\frac{4}{\xi+\eta}
\left[
\partial_\xi(\xi\partial_\xi)+\partial_\eta(\eta\partial_\eta)
\right].
$$

将 $\psi=X(\xi)Y(\eta)$ 代入薛定谔方程，并乘以 $(\xi+\eta)/2$，可将它分成

$$
\begin{aligned}
(\xi X')'+\left(\frac{E\xi}{2}-\frac{F\xi^2}{4}+\beta_1\right)X&=0,\\
(\eta Y')'+\left(\frac{E\eta}{2}+\frac{F\eta^2}{4}+\beta_2\right)Y&=0,
\qquad \beta_1+\beta_2=1.
\end{aligned}
$$

无场基态为 $\psi_0=\pi^{-1/2}e^{-(\xi+\eta)/2}$。取 $E=-1/2$ 并将 $X=e^{-\xi/2}$ 代入无场的第一式，得到 $\beta_1=1/2$，从而 $\beta_2=1/2$。求弱场电离率的主项时可以用这些无场值。基态的线性斯塔克能移为零，$O(F^2)$ 的能量修正乘上尺度为 $O(F^{-1})$ 的隧穿区间，只产生趋于零的作用量修正。分离常数的 $O(F)$ 修正也只产生 $O(F\ln(1/F))$ 的修正。

令 $\chi=\sqrt{\eta}\,\psi$。去掉 $\eta$ 方程的一阶导数后，得到

$$
\partial_\eta^2\chi+p^2(\eta)\chi=0,\qquad
p^2(\eta)=-\frac14+\frac{1}{2\eta}+\frac{1}{4\eta^2}+\frac{F\eta}{4}.
$$

取匹配点 $\eta_0$，使 $1\ll\eta_0$ 且 $F\eta_0^2\ll1$，例如 $\eta_0=F^{-1/3}$。这样既能在 $\eta_0$ 使用准经典近似，又能用无场基态固定振幅。外转折点 $\eta_1$ 满足 $p^2(\eta_1)=0$，位置为 $\eta_1=F^{-1}+O(1)$。

### 连接出射波并计算穿透因子

在势垒内记 $k(\eta)=\sqrt{-p^2(\eta)}$，在外侧取 $p(\eta)>0$。单一出射波的准经典振幅写成 $C/\sqrt p$。在简单转折点处，出射方向对应的艾里函数组合为 $\operatorname{Bi}+i\operatorname{Ai}$。该组合在禁阻区的主导项为 $Ck^{-1/2}\exp(\int_\eta^{\eta_1}k\,d\eta)$，与外侧行波使用同一个系数 $C$。因此从 $\eta_0$ 处的基态振幅接到远离转折点的出射波，有

$$
|\chi|^2\simeq
\frac{\eta_0 k(\eta_0)}{\pi p(\eta)}
\exp\!\left(-\xi-\eta_0-2\int_{\eta_0}^{\eta_1}k(s)\,ds\right).
$$

禁阻区内展开 $2k$，需保留库仑项的一阶修正

$$
2k(s)=\sqrt{1-Fs-\frac{2}{s}-\frac{1}{s^2}}
\simeq
\sqrt{1-Fs}-\frac{1}{s\sqrt{1-Fs}}.
$$

这一展开在转折点附近失效。该区域的宽度为 $O(1)$，对作用量的贡献为 $O(\sqrt F)$，因此求常数精度时可把展开后两项的积分上限取为 $1/F$。两个积分分别为

$$
\begin{aligned}
I_0&=\int_{\eta_0}^{1/F}\sqrt{1-Fs}\,ds
=\frac{2}{3F}(1-F\eta_0)^{3/2}
=\frac{2}{3F}-\eta_0+o(1),\\
I_1&=\int_{\eta_0}^{1/F}\frac{ds}{s\sqrt{1-Fs}}
=\ln\frac{1+\sqrt{1-F\eta_0}}{1-\sqrt{1-F\eta_0}}
=\ln\frac{4}{F\eta_0}+o(1).
\end{aligned}
$$

第二个等式可由代换 $t=\sqrt{1-Fs}$ 得到。于是 $2\int k\,ds=I_0-I_1+o(1)$。代入匹配式，$\eta_0$ 同时从指数和前因子中消去。在出射区取 $k(\eta_0)\simeq 1/2$、$p(\eta)\simeq \sqrt{F\eta-1}/2$，得到

$$
|\chi|^2\simeq
\frac{4}{\pi F\sqrt{F\eta-1}}
\exp\!\left(-\xi-\frac{2}{3F}\right).
$$

### 积分出射概率流

在势垒外取一个固定 $z<0$、垂直于电场方向的平面，使 $-2Fz>1$ 且远离转折点。出射波的相位沿 $\eta$ 的导数为 $p(\eta)$。在固定 $\rho$ 时，$\partial_z\eta=-2\eta/(\xi+\eta)$，故沿 $-z$ 方向的概率流密度为

$$
-j_z\simeq |\psi|^2\,\frac{2\eta p}{\xi+\eta}.
$$

在该平面上，$\eta=\xi-2z$，所以环形面积元为 $2\pi\rho\,d\rho=\pi(\xi+\eta)\,d\xi$。代入并用 $|\chi|^2=\eta|\psi|^2$，得到

$$
w\simeq 2\pi\int_0^\infty p|\chi|^2\,d\xi
=\frac{4}{F}\exp\!\left(-\frac{2}{3F}\right)
\int_0^\infty e^{-\xi}\,d\xi
=\boxed{\frac{4}{F}\exp\!\left(-\frac{2}{3F}\right)}.
$$

横向积分由 $\xi$ 为 $O(1)$ 的区域贡献，此处 $\eta$ 至少为 $O(F^{-1})$，与求解时采用的 $\xi\ll\eta$ 相符。

恢复题中的通常单位，电场单位为 $m^2|e|^5/\hbar^4$，时间单位为 $\hbar^3/(m|e|^4)$。因此实际电离率为

$$
\boxed{
w\simeq
\frac{4m^3|e|^9}{\mathcal E\hbar^7}
\exp\!\left(-\frac{2m^2|e|^5}{3\mathcal E\hbar^4}\right)
}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In parabolic coordinates there is a potential barrier "along the $\eta$ coordinate" (Fig. 26); the "extraction" of the electron from the atom in the direction $z \to -\infty$ corresponds to its passage into the region of large $\eta$ . To determine the ionization probability, it is necessary to investigate the form of the wave function for large $\eta$ (and small $\xi$ ; we shall see below that small values of $\xi$ are the important ones in the integral which determines the total probability current for the emerging electron). The wave function of the electron in the normal state (in the absence of the field) is

$$
\psi = e ^ {- i \xi + \eta / 2} / \sqrt {\pi}.\tag{1}
$$

When the field is present, the dependence of $\psi$ on $\xi$ in the region in which we are interested can be regarded as being the same as in (1), while to determine its dependence on $\eta$ we have the equation

$$
\frac {\partial^ {4} \chi}{\partial \eta^ {2}} + \left[ - \frac {1}{4} + \frac {1}{2 \eta} + \frac {1}{4 \eta^ {2}} + \frac {1}{4} \mathcal {E} \eta \right] \chi = 0,\tag{2}
$$

where $\chi = \sqrt{\eta}\psi$ (the second equation (77.11) with $E = -\frac{1}{2}, m = 0, \beta_{2} = \frac{1}{2}$ ). Let $\eta_0$ be some value of $\eta$ (within the barrier) such that $1 \leqslant \eta_0 \leqslant 1/\mathcal{E}$ . For $\eta \geq \eta_0$ , the wave function is quasi-classical. Since, on the other hand, equation (2) has the form of the one-dimensional Schrödinger's equation, we can use formulae (50.2). Using as the boundary condition that $\psi$ must become the wave function (1) at $\eta = \eta_0$ , we obtain in the region outside the barrier the expression

$$
x = \left(\frac {\eta_ {0} | p _ {0} |}{\pi p}\right) ^ {1 / 2} \exp \left(\frac {\xi + \eta_ {0}}{2} + i \int_ {v _ {*}} ^ {v _ {*}} p d \eta + \frac {1}{4} i \pi\right),
$$

where

$$
p (\eta) = \sqrt {\left[ - \frac {1}{4} + \frac {1}{2 \eta} + \frac {1}{4 \eta^ {2}} + \frac {1}{4} \mathcal {E} \eta \right]}.
$$

We shall be interested only in the square $|\chi|^2$ . Hence the imaginary part of the exponent is unimportant. Denoting by $\eta_1$ the root of the equation $p(\eta) = 0$ , we have

$$
| x | ^ {2} = \frac {\eta_ {0}}{\pi} \frac {| p _ {0} |}{p} e ^ {- \xi} \exp [ - 2 \int_ {n _ {*}} ^ {n _ {1}} | p | d \eta - \eta_ {0} ].\tag{3}
$$

In the coefficient of the exponential we put for $\eta \gg 1$

$$
| p _ {0} | \approx \frac {1}{2}, p \approx \frac {1}{2} \sqrt {\delta \eta - 1};
$$

in the exponent we must keep also the next term of the expansion of $p(\eta)$ :

$$
| x | ^ {2} = \frac {\eta_ {0}}{\pi \sqrt {(\mathcal {E} \eta - 1)}} e ^ {- t} \exp \left[ - \int_ {n _ {0}} ^ {n _ {1}} \sqrt {(1 - \mathcal {E} \eta)} d \eta + \int_ {n _ {0}} ^ {n _ {1}} \frac {d \eta}{\eta \sqrt {(1 - \mathcal {E} \eta)}} - \eta_ {0} \right],
$$

where $\eta_{1} \approx 1 / \mathcal{E}$ . Effecting the integration and neglecting $\eta_{0}\mathcal{E}$ compared with 1 wherever possible, we obtain

$$
| x | ^ {2} = \frac {4}{\pi \mathcal {E}} e ^ {- 2 / 3 \mathcal {E}} \frac {e ^ {- t}}{\sqrt {(\mathcal {E} \eta - 1)}}.\tag{4}
$$

The total probability current through a plane perpendicular to the z-axis (i.e. the required ionization probability w) is

$$
w = \int_ {0} ^ {\infty} | \psi | ^ {2} v _ {z} 2 \pi \rho d \rho ,
$$

where $\rho$ is the cylindrical radius in this plane. For large $\eta$ (and small $\xi$ ) we can put

$$
\mathrm{d} \rho = \mathrm{d} \sqrt {(\xi \eta)} \approx \frac {1}{2} \sqrt {(\eta / \xi)} \mathrm{d} \xi .
$$

Substituting also for the velocity of the electron

$$
v _ {z} \approx \sqrt {[ 2 (- \frac {1}{2} + \frac {1}{2} \mathcal {E} \eta) ]} = \sqrt {(\mathcal {E} \eta - 1)},
$$

we have

$$
w = \int_ {0} ^ {\infty} | \chi | ^ {2} \pi \sqrt {(\mathcal {E} \eta - 1)} d \xi ,
$$

that is, finally,

$$
w = (4 / \mathcal {E}) e ^ {- t / 2 \mathcal {S}},\tag{5}
$$

or, in ordinary units,

$$
w = (4 m ^ {3} | e | ^ {9} / \mathcal {E} \hbar^ {7}) \exp (- 2 m ^ {2} | e | ^ {5} / 3 \mathcal {E} \hbar^ {4}).
$$

Original footnotes

‡ In this problem we use atomic units.

[Source: Quantum Mechanics, §77, Problem 1, English PDF pp. 309–310.]

---
