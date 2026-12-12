## 题面

> [中文第 3 卷 · §77 · 第 2 题 · 原书 PDF 第 287 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s77-problems.tex) / [英文第 3 卷 · §77 · 第 2 题 · 原书 PDF 第 310 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s77-problems.tex)

求短程力势阱中的一个束缚 $s$ 态电子被均匀电场拉出的速率，即单位时间内的逸出概率。设无场束缚态能量为 $E<0$，电子质量为 $m$，并假定电场足够弱，满足

$$
|e|\mathcal E\ll\frac{\hbar^2\kappa^3}{m},
\qquad
\kappa=\frac{\sqrt{2m|E|}}{\hbar}.
$$

对于半径 $a$ 满足 $a\kappa\ll1$ 的浅束缚势阱，可用阱外波函数的归一化确定其渐近振幅。

## 解答

### 解题思路

把势阱对远距离波函数的影响写进无场指数尾部的振幅 $A$，再用抛物坐标把远处的电场势垒化为一维问题。阱外没有库仑势，分离常数使 $\eta$ 方程中的 $1/\eta$ 项与氢原子题符号相反，这会改变逸出率前因子对场强的依赖。

### 用束缚态尾部确定分离方程

记 $q=|e|$。无场归一化束缚态在远处有渐近形式

$$
\psi_0(r)\simeq \frac{A\sqrt{\kappa}}{r}e^{-\kappa r},
$$

其中 $A$ 为无量纲常数，取波函数的整体相位使 $A>0$。用 $m$、$\kappa^{-1}$ 和 $m/(\hbar\kappa^2)$ 分别作为质量、长度和时间单位，定义无量纲场强

$$
F=\frac{mq\mathcal E}{\hbar^2\kappa^3}\ll1.
$$

下面的坐标和波函数都用这些单位表示。无量纲的无场能量为 $-1/2$，波函数尾部为 $Ae^{-r}/r$。取电场沿 $+z$ 方向，定义 $\xi=r+z$、$\eta=r-z$，则 $r=(\xi+\eta)/2$、$\rho^2=\xi\eta$。电子沿 $-z$ 方向逸出，在 $\eta\gg\xi$ 的匹配区域，

$$
\psi_0(\xi,\eta)\simeq \frac{2A}{\eta}e^{-(\xi+\eta)/2}.
$$

短程势在该区域可略去，只保留电场势能 $Fz$。用上一题的抛物坐标拉普拉斯算符，将 $\psi=X(\xi)Y(\eta)$ 代入远区薛定谔方程，得到

$$
\begin{aligned}
(\xi X')'+\left(-\frac{\xi}{4}-\frac{F\xi^2}{4}+\beta_1\right)X&=0,\\
(\eta Y')'+\left(-\frac{\eta}{4}+\frac{F\eta^2}{4}+\beta_2\right)Y&=0,
\qquad \beta_1+\beta_2=0 .
\end{aligned}
$$

这里分离常数之和为零，因为阱外势能中没有 $1/r$ 项。出射概率流主要来自 $\xi=O(1)$，弱场主项可取 $X=e^{-\xi/2}$。代入第一式的无场部分，得到 $\beta_1=1/2$、$\beta_2=-1/2$。令 $\chi=\sqrt{\eta}\,\psi$，则

$$
\partial_\eta^2\chi+p^2(\eta)\chi=0,\qquad
p^2(\eta)=-\frac14-\frac{1}{2\eta}+\frac{1}{4\eta^2}+\frac{F\eta}{4}.
$$

### 匹配出射波并求速率

在阱外取匹配点 $1\ll\eta_0\ll F^{-1/2}$，外转折点为 $\eta_1=F^{-1}+O(1)$。记禁阻区的 $k=\sqrt{-p^2}$，允许区取 $p>0$。匹配点处有 $|\chi(\xi,\eta_0)|^2\simeq(4A^2/\eta_0)e^{-\xi-\eta_0}$。用简单转折点的出射波连接公式，将这一个振幅乘以准经典振幅平方之比和穿透因子，得到

$$
|\chi|^2\simeq
\frac{4A^2 k(\eta_0)}{\eta_0 p(\eta)}
\exp\!\left(-\xi-\eta_0-2\int_{\eta_0}^{\eta_1}k(s)\,ds\right).
$$

这里指数中的横向因子是 $e^{-\xi}$，它直接来自无场尾部在匹配点的模平方。

禁阻区动量的展开式为

$$
2k(s)=\sqrt{1-Fs+\frac{2}{s}-\frac{1}{s^2}}
\simeq \sqrt{1-Fs}+\frac{1}{s\sqrt{1-Fs}}.
$$

这次对数项增加了作用量。把上限近似为 $1/F$，转折点附近的误差随 $F\to0$ 消失。积分得

$$
\begin{aligned}
2\int_{\eta_0}^{\eta_1}k(s)\,ds
&=\frac{2}{3F}(1-F\eta_0)^{3/2}
+\ln\frac{1+\sqrt{1-F\eta_0}}{1-\sqrt{1-F\eta_0}}+o(1)\\
&=\frac{2}{3F}-\eta_0+\ln\frac{4}{F\eta_0}+o(1).
\end{aligned}
$$

因此指数中的对数给出因子 $F\eta_0/4$，恰好消去匹配振幅中的 $4/\eta_0$。再用 $k(\eta_0)\simeq 1/2$ 和 $p(\eta)\simeq \sqrt{F\eta-1}/2$，得到

$$
|\chi|^2\simeq
\frac{A^2 F}{\sqrt{F\eta-1}}\exp\!\left(-\xi-\frac{2}{3F}\right).
$$

穿过固定 $z<0$ 平面的向外概率流密度为 $2\eta p|\psi|^2/(\xi+\eta)$，面积元为 $\pi(\xi+\eta)d\xi$。由此得到无量纲逸出率

$$
w_{\mathrm{无量纲}}\simeq 2\pi\int_0^\infty p|\chi|^2\,d\xi
=\pi A^2F\exp\!\left(-\frac{2}{3F}\right).
$$

乘以频率单位 $\hbar\kappa^2/m$ 并代回 $F$，得到

$$
\boxed{
w\simeq
\frac{\pi A^2 |e|\mathcal E}{\hbar\kappa}
\exp\!\left(-\frac{2\hbar^2\kappa^3}{3m|e|\mathcal E}\right)
}.
$$

对于阱外尾部主导归一化的浅束缚态，$4\pi A^2\kappa\int_0^\infty e^{-2\kappa r}\,dr=2\pi A^2\simeq1$，故 $A\simeq1/\sqrt{2\pi}$。此时逸出率的前因子化为 $|e|\mathcal E/(2\hbar\kappa)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As in Problem 1, for a weak electric field, large distances from the centre ( $\kappa r \gg 1$ ) are important. At these distances the wave function of the bound state of the electron in the well (without the field E) has the asymptotic form

$$
\psi = \frac {A \sqrt {\kappa}}{r} e ^ {- \pi r},
$$

where $A$ is a dimensionless constant depending on the specific form of the well. In parabolic coordinates we have $r = \frac{1}{2} (\xi + \eta)$ , and in the region $\eta \gg \xi$ the wave function has the form

$$
\psi \approx \frac {2 A \sqrt {\kappa}}{\eta} \exp [ - \frac {1}{2} \kappa (\xi + \eta) ].\tag{6}
$$

In the rest of this solution the units of mass, length and time will be $m$ , $1 / \kappa$ and $m / \hbar \kappa^2$ respectively.

The function (6) is a product of functions of $\xi$ and $\eta$ . In the presence of an electric field, the dependence of $\psi$ on $\xi$ may be taken to be the same as in (6) (cf. Problem 1). To determine its dependence on $\eta$ , we use Schrödinger's equation in parabolic coordinates. Unlike the case of the Coulomb field, the rapid decrease of the field of the well has the result that this field may be neglected at the large distances important in the problem. The separation of variables in Schrödinger's equation then gives again the equations (77.11), in which we must put $E = -\frac{1}{2}$ , $m = 0$ , and the separation parameters now satisfy the condition

$$
\beta_ {1} + \beta_ {2} = 0.
$$

The parameter $\beta_{1}$ must be taken as $\frac{1}{2}$ (so that the dependence $\psi \sim e^{-\xi / 2}$ satisfies the first equation (77.11)—approximately for small $\xi \mathcal{E}$ ); then $\beta_{2} = -\frac{1}{2}$ , and the equation for $\psi$ as a function of $\eta$ is

$$
\frac {\partial^ {2} \chi}{\partial \eta^ {2}} + \bigg (- \frac {1}{4} - \frac {1}{2 \eta} + \frac {1}{4 \eta^ {2}} + \frac {1}{4} \delta \eta \bigg) \chi = 0, \quad \chi = \psi \sqrt {\eta}.
$$

Solving this in the same way as (2), we have in place of (3)

$$
| x | ^ {2} = \frac {4 A ^ {2} | p _ {0} |}{\eta_ {0} p} e ^ {- \xi} \exp (- 2 \int_ {\eta_ {0}} ^ {\eta_ {0}} | p | d \eta - \eta_ {0}),
$$

with

$$
p (\eta) = \sqrt {\left[ - \frac {1}{4} - \frac {1}{2 \eta} + \frac {1}{4 \eta^ {2}} + \frac {1}{4} \mathcal {E} \eta \right]}.
$$

Next, instead of (4) we find

$$
| \chi | ^ {2} = \frac {A ^ {2} \delta}{\sqrt {(\delta \eta - 1)}} \exp \left(- \xi - \frac {2}{3 \delta}\right),
$$

and finally, instead of (5),

$$
w = \pi A ^ {2} \mathcal {E} \exp (- 2; 3 \mathcal {E}),
$$

or in ordinary units,

$$
w = \frac {\pi | e | \delta A ^ {2}}{\hbar \kappa} \exp \left(- \frac {2 \hbar^ {2} \kappa^ {3}}{3 m | e | \delta}\right).
$$

Original footnotes

† For example, if the radius $a$ of the well is so small that $a\kappa \leqslant 1$ , then $A = 1/\sqrt{(2\pi)}$ ; see §133.

[Source: Quantum Mechanics, §77, Problem 2, English PDF pp. 310–311.]

---
