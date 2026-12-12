## 题面

> [中文第 3 卷 · §23 · 第 5 题 · 原书 PDF 第 80 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s23-problems.tex) / [英文第 3 卷 · §23 · 第 5 题 · 原书 PDF 第 87 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s23-problems.tex)

同第 4 题，求质量为 $m$ 的粒子在整个实轴上的能谱。势能改为

$$
U(x)=-\frac{U_0}{\cosh^2(\alpha x)},
\qquad U_0>0,\quad \alpha>0
$$

（图 4）。

## 解答

### 解题思路

负能量的波函数必须在势阱两端都衰减。用 $\xi=\tanh(\alpha x)$ 将两端映到 $\xi=\pm1$，提取两端共同的衰减因子，然后从一端选出正则解，检验它在另一端是否含有发散项。

### 化为超几何方程

定态薛定谔方程为

$$
\frac{\mathrm{d}^2\psi}{\mathrm{d}x^2}
+\frac{2m}{\hbar^2}
\left(E+\frac{U_0}{\cosh^2(\alpha x)}\right)\psi=0.
$$

对 $E<0$ 定义

$$
\varepsilon=\frac{\sqrt{-2mE}}{\alpha\hbar}>0,
\qquad
s(s+1)=\frac{2mU_0}{\alpha^2\hbar^2},
\qquad
s=\frac{\sqrt{1+8mU_0/(\alpha^2\hbar^2)}-1}{2}.
$$

令 $\xi=\tanh(\alpha x)$，则 $\mathrm{d}\xi/\mathrm{d}x=\alpha(1-\xi^2)$，且 $\cosh^{-2}(\alpha x)=1-\xi^2$。代入并约去公共因子，得到缔合勒让德方程

$$
\frac{\mathrm{d}}{\mathrm{d}\xi}
\left[(1-\xi^2)\frac{\mathrm{d}\psi}{\mathrm{d}\xi}\right]
+\left[s(s+1)-\frac{\varepsilon^2}{1-\xi^2}\right]\psi=0.
$$

远离势阱时，束缚态按 $e^{-\alpha\varepsilon|x|}$ 衰减。由于 $1-\xi^2=\cosh^{-2}(\alpha x)$，可令 $\psi=(1-\xi^2)^{\varepsilon/2}w$。代入得到

$$
(1-\xi^2)\frac{\mathrm{d}^2w}{\mathrm{d}\xi^2}
-2(\varepsilon+1)\xi\frac{\mathrm{d}w}{\mathrm{d}\xi}
+\bigl[s(s+1)-\varepsilon(\varepsilon+1)\bigr]w=0.
$$

再令 $u=(1-\xi)/2$，利用 $1-\xi^2=4u(1-u)$，得到

$$
u(1-u)\frac{\mathrm{d}^2w}{\mathrm{d}u^2}
+(\varepsilon+1)(1-2u)\frac{\mathrm{d}w}{\mathrm{d}u}
-(\varepsilon-s)(\varepsilon+s+1)w=0.
$$

### 匹配两端的衰减解

$x\to+\infty$ 对应 $u\to0$。令 $a=\varepsilon-s$、$b=\varepsilon+s+1$、$c=\varepsilon+1$，则在 $u=0$ 正则且取值为 $1$ 的解是 $w={}_2F_1(a,b;c;u)$。乘回衰减因子后，$\psi$ 满足右端的束缚态条件。

左端对应 $u\to1$。欧拉变换将可能发散的因子显式提出

$$
{}_2F_1(a,b;c;u)
=(1-u)^{-\varepsilon}{}_2F_1(c-a,c-b;c;u).
$$

右侧超几何函数在 $u=1$ 的值由高斯求和公式给出

$$
{}_2F_1(c-a,c-b;c;1)
=\frac{\Gamma(c)\Gamma(\varepsilon)}{\Gamma(a)\Gamma(b)},
$$

因为 $a+b-c=\varepsilon>0$。若这个系数非零，乘回 $(1-\xi^2)^{\varepsilon/2}$ 后，$\psi$ 将按 $(1-u)^{-\varepsilon/2}$ 发散。由于 $b>0$，系数为零要求 $a=-n$，其中 $n$ 为非负整数。此时原来的超几何级数成为多项式，$\psi$ 确实在左端衰减。

所以 $\varepsilon=s-n$，束缚态能级为

$$
\boxed{
E_n=-\frac{\hbar^2\alpha^2}{2m}(s-n)^2
=-\frac{\hbar^2\alpha^2}{8m}
\left[\sqrt{1+\frac{8mU_0}{\hbar^2\alpha^2}}-(2n+1)\right]^2,
\qquad n=0,1,2,\ldots,\quad n<s .
}
$$

任意 $U_0>0$ 都给出 $s>0$，因而至少有 $n=0$ 这一束缚态。若 $s$ 恰为整数，$n=s$ 位于零能阈值。此时 $\varepsilon=0$，对应的多项式解在 $u=0$ 趋于 $1$，平方积分发散。正能量时势阱两端均允许传播波，形成连续谱。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The spectrum of positive eigenvalues of the energy is continuous, while that of negative values is discrete; we shall consider the latter. Schrödinger's equation is

$$
\frac {\mathrm{d} ^ {2} \psi}{\mathrm{d} x ^ {2}} + \frac {2 m}{\hbar^ {2}} \left(E + \frac {U _ {0} ^ {\prime}}{\cosh^ {2} x x}\right) \psi = 0
$$

We put $\xi = \tanh ax$ and use the notation

$$
\begin{array}{r l} \epsilon = & \sqrt {(- 2 m E) / \hbar x}, \qquad 2 m U _ {0} / a ^ {2} \hbar^ {2} = s (s + 1), \\ & s = \frac {1}{2} \bigg (- 1 + \sqrt {\left[ 1 + \frac {8 m U _ {0}}{a ^ {2} \hbar^ {2}} \right]} \bigg). \end{array}
$$

obtaining

$$
\frac {\mathrm{d}}{\mathrm{d} \xi} \left[ (1 - \xi^ {2}) \frac {\mathrm{d} \psi}{\mathrm{d} \xi} \right] + \left[ s (s + 1) - \frac {e ^ {2}}{1 - \xi^ {2}} \right] \psi = 0.
$$

This is the equation of the associated Legendre polynomials; it can be brought to hypergeometric form by making the substitution $\psi = (1 - \xi^2)^{6/2} w(\xi)$ and temporarily changing the variable to $u = \frac{1}{2}(1 - \xi)$ :

$$
u (1 - u) w ^ {*} + (\epsilon + 1) (1 - 2 u) w ^ {*} - (\epsilon - s) (\epsilon + s + 1) w = 0.
$$

The solution finite for $\xi = 1$ (i.e. for $x = \infty$ ) is

$$
\psi = (1 - \xi^ {2}) ^ {\epsilon / 2} F [ \epsilon - s, \epsilon + s + 1, \epsilon + 1, \frac {1}{2} (1 - \xi) ].
$$

If $\psi$ remains finite for $\xi = -1$ (i.e. for $x = -\infty$ ), we must have $\epsilon - s = -n$ , where $n = 0, 1, 2, \ldots$ ; then $F$ is a polynomial of degree $n$ , which is finite for $\xi = -1$ . Thus the energy levels are determined by $s - \epsilon = n$ , or

$$
E = - \frac {\hbar^ {2} \alpha^ {2}}{8 m} \left[ - (1 + 2 n) + \sqrt {\left(1 + \frac {8 m U _ {0}}{\alpha^ {2} \hbar^ {2}}\right)} \right] ^ {2}.
$$

There is a finite number of levels, determined by the condition $\epsilon > 0$ , i.e. n < s.

[Source: Quantum Mechanics, §23, Problem 5, English PDF pp. 87–88.]

---
