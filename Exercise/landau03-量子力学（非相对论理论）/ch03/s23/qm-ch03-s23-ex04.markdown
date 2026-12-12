## 题面

> [中文第 3 卷 · §23 · 第 4 题 · 原书 PDF 第 79 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s23-problems.tex) / [英文第 3 卷 · §23 · 第 4 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s23-problems.tex)

质量为 $m$ 的粒子在一维势场

$$
U(x)=A\bigl(e^{-2\alpha x}-2e^{-\alpha x}\bigr)
$$

中运动，其中 $A>0$、$\alpha>0$，$-\infty<x<\infty$（图 3）。求粒子的能谱。（P. M. Morse）

![原书图 3](<../../../../ConvertedLatex(CN)/03Quantum Mechanics/images/p0079-1340.jpg>)

## 解答

### 解题思路

势能在左端升至无穷大，在右端趋于零。求负能量的束缚态时，可用 $e^{-\alpha x}$ 作变量，把势能中的两项化为二次项和一次项，再从波函数中提取两端的衰减因子。检验剩余函数能否同时满足两端的条件，就能确定哪些能量允许出现。

### 化简薛定谔方程

定态波函数满足

$$
\frac{\mathrm{d}^2\psi}{\mathrm{d}x^2}
+\frac{2m}{\hbar^2}
\bigl(E-Ae^{-2\alpha x}+2Ae^{-\alpha x}\bigr)\psi=0.
$$

对于 $E<0$，引入无量纲量

$$
\lambda=\frac{\sqrt{2mA}}{\alpha\hbar},
\qquad
s=\frac{\sqrt{-2mE}}{\alpha\hbar}>0,
\qquad
\xi=2\lambda e^{-\alpha x}.
$$

$x$ 从 $-\infty$ 增至 $+\infty$ 时，$\xi$ 从 $+\infty$ 减至 $0$。利用

$$
\frac{\mathrm{d}}{\mathrm{d}x}
=-\alpha\xi\frac{\mathrm{d}}{\mathrm{d}\xi},
\qquad
\frac{\mathrm{d}^2}{\mathrm{d}x^2}
=\alpha^2\left(\xi^2\frac{\mathrm{d}^2}{\mathrm{d}\xi^2}
+\xi\frac{\mathrm{d}}{\mathrm{d}\xi}\right),
$$

并代入 $e^{-\alpha x}=\xi/(2\lambda)$，得到

$$
\psi''+\frac{1}{\xi}\psi'
+\left(-\frac14+\frac{\lambda}{\xi}-\frac{s^2}{\xi^2}\right)\psi=0,
$$

其中撇号表示对 $\xi$ 求导。归一化积分的测度是 $\mathrm{d}\xi/(\alpha\xi)$。在 $\xi=0$ 附近，两支解的主导幂为 $\xi^{s}$ 和 $\xi^{-s}$，只有 $\xi^s$ 一支平方可积。在 $\xi\to\infty$ 时，两支解的主导指数因子由 $\psi''-\psi/4\simeq0$ 决定，为 $e^{\pm\xi/2}$，束缚态取衰减的一支。英文 OCR 将这里的指数读成了振荡因子，但方程中的 $-1/4$ 和左端的高势能都要求实指数。

令 $\psi=e^{-\xi/2}\xi^s w(\xi)$。所提取因子的对数导数为 $-1/2+s/\xi$，代入后得到

$$
\xi w''+(2s+1-\xi)w'
+\left(\lambda-s-\frac12\right)w=0.
$$

### 两端边界条件与能谱

记 $\nu=\lambda-s-\tfrac12$。在 $\xi=0$ 处正则的解为合流超几何函数

$$
w(\xi)={}_1F_1(-\nu;2s+1;\xi),
$$

其中 ${}_1F_1(a;b;\xi)$ 在原点的值为 $1$。当 $\xi\to+\infty$ 时，该解通常含有一项

$$
\frac{\Gamma(2s+1)}{\Gamma(-\nu)}
e^\xi \xi^{-\nu-2s-1},
$$

它使 $\psi$ 指数增长。这里 $\Gamma$ 是伽马函数。因为 $1/\Gamma(z)$ 的零点为 $0,-1,-2,\ldots$，消去增长项要求 $-\nu=-n$，其中 $n=0,1,2,\ldots$。此时超几何级数在第 $n$ 次项终止，所得多项式乘以 $e^{-\xi/2}\xi^s$ 后在两端均平方可积。

由 $s=\lambda-n-\tfrac12>0$ 得到离散能级

$$
\boxed{
E_n=-\frac{\alpha^2\hbar^2}{2m}
\left(\lambda-n-\frac12\right)^2
=-A\left[1-\frac{\alpha\hbar}{\sqrt{2mA}}
\left(n+\frac12\right)\right]^2,
\qquad n=0,1,2,\ldots,\quad n+\frac12<\lambda .
}
$$

量子数从 $0$ 开始，因此原解中的“正整数”应为“非负整数”。严格不等式限定了能级总数。当 $\lambda\leq\tfrac12$ 时没有束缚态。即使形式上取到 $s=0$，零能量下右端的解也渐近于常数与线性函数的组合，无法归一化。

当 $E>0$ 时，右端允许波数为 $\sqrt{2mE}/\hbar$ 的振荡波，故能量连续。每个这样的能量在左端都只允许一个衰减解，确定了右侧入射波与反射波的相对振幅，所以连续谱无简并。$E=0$ 是连续谱的阈值。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The spectrum of positive eigenvalues of the energy is continuous (and the levels are not degenerate), while the spectrum of negative eigenvalues is discrete.

Schrödinger's equation reads

$$
\mathrm{d} ^ {2} \psi / \mathrm{d} x ^ {2} + (2 m / \hbar^ {2}) (E - A e ^ {- 2 a x} + 2 A e ^ {- a x}) \psi = 0.
$$

We introduce a new variable

$$
\xi = \frac {2 \sqrt {(2 m A)}}{\alpha h} e ^ {- a x}
$$

(taking values from 0 to $\infty$ ) and the notation (we consider the discrete spectrum, so that $E < 0$ )

$$
s = \sqrt {(- 2 m E) / \alpha \hbar}, \quad n = \sqrt {(2 m A) / \alpha \hbar - (s + \frac {1}{2})}\tag{1}
$$

Schrödinger's equation then takes the form

$$
\psi^ {\prime \prime} + \frac {1}{\xi} \psi^ {\prime} + \left(- \frac {1}{4} + \frac {n + s + \frac {1}{2}}{\xi} - \frac {s ^ {2}}{\xi^ {2}}\right) \psi = 0.
$$

As $\xi \to \infty$ , the function $\psi$ behaves asymptotically as $e^{\pm i\xi}$ , while as $\xi \to 0$ it is proportional to $\xi^{\pm s}$ . From considerations of finiteness we must choose the solution which behaves as $e^{-i\xi}$ as $\xi \to \infty$ and as $\xi^{s}$ as $\xi \to 0$ . We make the substitution

$$
\psi = e ^ {- t / 2} \xi^ {s} w (\xi)
$$

and obtain for w the equation

$$
\xi w ^ {\prime \prime} + (2 s + 1 - \xi) w ^ {\prime} + n w = 0,\tag{2}
$$

which has to be solved with the conditions that $w$ is finite as $\xi \to 0$ , while as $\xi \to \infty$ , $w$ tends to infinity not more rapidly than every finite power of $\xi$ . Equation (2) is the equation for a confluent hypergeometric function (see §d of the Mathematical Appendices):

$$
w = F (- n, 2 s + 1, \xi).
$$

A solution satisfying the required conditions is obtained for non-negative integral n (when the function F reduces to a polynomial). According to the definitions (1), we thus obtain for the energy levels the values

$$
- E _ {n} = A \left[ 1 - \frac {\alpha \hbar}{\sqrt {(2 m A)}} (n + \frac {1}{2}) \right] ^ {2},
$$

where $n$ takes positive integral values from zero to the greatest value for which $\sqrt{(2mA) / \alpha\hbar} > n + \frac{1}{2}$ (so that the parameter $s$ is positive in accordance with its definition). Thus the discrete spectrum contains only a limited number of levels. If $\sqrt{(2mA) / \alpha\hbar} < \frac{1}{2}$ , there is no discrete spectrum at all.

[Source: Quantum Mechanics, §23, Problem 4, English PDF pp. 86–87.]

---
