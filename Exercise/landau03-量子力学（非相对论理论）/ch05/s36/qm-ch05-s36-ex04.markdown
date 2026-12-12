## 题面

> [中文第 3 卷 · §36 · 第 4 题 · 原书 PDF 第 131 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch05-ex-s36-problems.tex) / [英文第 3 卷 · §36 · 第 4 题 · 原书 PDF 第 142 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch05-ex-s36-problems.tex)

质量为 $m$ 的粒子在有心力场中运动，势能改为

$$
U(r)=\frac{A}{r^2}+Br^2.
$$

试求其能级（图 12）。

## 解答

### 解题思路

仍将 $A/r^2$ 并入离心势，从而确定波函数在原点附近的幂次。束缚势 $Br^2$ 使径向波函数按高斯因子衰减，因此以 $r^2$ 为新变量，将原点和无穷远的行为同时提出，再求允许的能量。

### 径向方程与无量纲变量

原解的离散谱对应 $B>0$，此时势能在无穷远趋于 $+\infty$。取 $A\ge0$ 时的通常正则边界条件。更一般地，下面的公式采用原点处的较大径向指数分支，在两指数重合时取无对数分支。

写 $\psi=R(r)Y_{l m_l}$，并令 $g=l(l+1)+2mA/\hbar^2$，则

$$
\frac{d^2R}{dr^2}+\frac2r\frac{dR}{dr}
+\left(\frac{2mE}{\hbar^2}-\frac{g}{r^2}-\frac{2mB}{\hbar^2}r^2\right)R=0.
$$

定义 $a=\sqrt{2mB}/\hbar$ 和 $\xi=ar^2$。径向微分算符变为

$$
\frac{d^2}{dr^2}+\frac2r\frac{d}{dr}
=4a\left(\xi\frac{d^2}{d\xi^2}+\frac32\frac{d}{d\xi}\right).
$$

因此，以撇号表示对 $\xi$ 求导，并记 $\varepsilon=\dfrac{E}{4\hbar}\sqrt{\dfrac{2m}{B}}$，有

$$
\xi R''+\frac32R'
+\left(\varepsilon-\frac{\xi}{4}-\frac{g}{4\xi}\right)R=0.
$$

### 满足两端边界条件的能级

令 $R\propto\xi^s$ 考察原点附近的最低次幂，得 $s(s+\tfrac12)=g/4$，即

$$
s=\frac14\left[-1+\sqrt{(2l+1)^2+\frac{8mA}{\hbar^2}}\right].
$$

原解所称的“正值”指这个较大的根，在 $A=0$、$l=0$ 时等于零。若 $g<-1/4$，根变成复数，通常正则边界下的能谱公式不适用。

当 $\xi$ 很大时，方程的主导项给出指数因子 $e^{\pm\xi/2}$，其中 $e^{-\xi/2}$ 才能提供束缚态所需的衰减。英文材料中的振荡指数与这一径向方程不相容。令 $R=e^{-\xi/2}\xi^s w(\xi)$，代入并消去 $1/\xi$ 项和正比于 $\xi$ 的项，得到

$$
\xi w''+\left(2s+\frac32-\xi\right)w'
+\left(\varepsilon-s-\frac34\right)w=0.
$$

符合所选原点行为的解是 ${}_1F_1(s+\tfrac34-\varepsilon;2s+\tfrac32;\xi)$。这个级数通常含有 $e^\xi$ 增长项，故要使 $R$ 平方可积，必须令第一个参数为 $-n$，使级数截断。于是

$$
\varepsilon=n+s+\frac34,
\qquad n=0,1,2,\ldots,
$$

从而

$$
E_{nl}=\hbar\sqrt{\frac{B}{2m}}
\left[4n+2+\sqrt{(2l+1)^2+\frac{8mA}{\hbar^2}}\right].
$$

固定 $l$ 时，相邻径向能级的间隔为 $4\hbar\sqrt{B/(2m)}$。取 $A=0$ 并写 $B=m\omega^2/2$，即还原为三维各向同性谐振子的能谱 $E_{nl}=\hbar\omega(2n+l+\tfrac32)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. There is only a discrete spectrum. Schrödinger's equation is

$$
\frac {\mathrm{d} ^ {2} R}{\mathrm{d} r ^ {2}} + \frac {2}{r} \frac {\mathrm{d} R}{\mathrm{d} r} + \frac {2 m}{\hbar^ {2}} \left[ E - \frac {\hbar^ {2} l (l + 1)}{2 m r ^ {2}} - \frac {A}{r ^ {2}} - B r ^ {2} \right] R = 0.
$$

Introducing the variable

[Illustration, English PDF p. 142]

and the notation

$$
\begin{array}{r l} {l (l + 1) + 2 m A / \hbar^ {2}} & {= 2 s (2 s + 1),} \\ {\sqrt {(2 m / B)} E / \hbar} & {= 4 (n + s) + 3,} \end{array}
$$

we obtain the equation

$$
\xi R ^ {\prime \prime} + \frac {3}{2} R ^ {\prime} + [ n + s + \frac {3}{4} - \frac {1}{4} \xi - s (s + \frac {1}{2}) / \xi ] R = 0.
$$

The solution required behaves asymptotically as $e^{-\frac{i}{2}t}$ when $\xi \to \infty$ , while for small $\xi$ it is proportional to $\xi^s$ , where $s$ must be taken as the positive quantity

$$
s = \frac {1}{4} [ - 1 + \sqrt {\{(2 l + 1) ^ {2} + 8 m A / h ^ {2} \}} ].
$$

Hence we seek a solution in the form

$$
R = e ^ {- t / 2} \xi^ {s} w,
$$

obtaining for w the equation

$$
\xi w ^ {\prime \prime} + \left(2 s + \frac {3}{2} - \xi\right) w ^ {\prime} + n w = 0,
$$

whence

$$
w = F \left(- n, 2 s + \frac {3}{2}, \xi\right),
$$

where $n$ must be a non-negative integer. We consequently find as the energy levels the infinite set of equidistant values

$$
E _ {n} = \hbar \sqrt {(B / 2 m)} [ 4 n + 2 + \sqrt {\{(2 l + 1) ^ {2} + 8 m A / \hbar^ {2} \}} ], n = 0, 1, 2, \dots
$$

[Source: Quantum Mechanics, §36, Problem 4, English PDF pp. 142–143.]

---
