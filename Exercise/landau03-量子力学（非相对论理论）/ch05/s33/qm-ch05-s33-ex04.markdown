## 题面

> [中文第 3 卷 · §33 · 第 4 题 · 原书 PDF 第 116 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch05-ex-s33-problems.tex) / [英文第 3 卷 · §33 · 第 4 题 · 原书 PDF 第 125 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch05-ex-s33-problems.tex)

质量为 $m$ 的粒子在三维各向同性谐振子势

$$
U(r)=\frac12m\omega^2r^2
$$

中运动。求它的能级、各能级的简并度，以及对应定态中轨道角动量的所有可能值。

## 解答

### 解题思路

在直角坐标中，哈密顿量分成三个同频率的一维振子，能量和简并度可由量子数的总和得到。要找出同一能级里有哪些 $l$，则在球坐标中分离变量，从径向波函数的可归一化条件求出同一总量子数与 $l$ 的关系。

### 能谱与简并度

由于 $r^2=x^2+y^2+z^2$，三个一维振子的能量相加。令 $n=n_x+n_y+n_z$，其中 $n_x,n_y,n_z$ 都是非负整数，则

$$
\boxed{
E_n=\hbar\omega\left(n+\frac32\right),\qquad n=0,1,2,\ldots.
}
$$

每个方向的零点能是 $\hbar\omega/2$，所以总零点能是 $3\hbar\omega/2$。英文 OCR 中的 $n+1$ 与三个一维振子的和不符。

每个有序三元组 $(n_x,n_y,n_z)$ 给出一个独立的空间态。固定 $n_x$ 后，$n_y$ 可以从 $0$ 取到 $n-n_x$，而 $n_z$ 随之确定。因此轨道简并度为

$$
\boxed{
g_n=\sum_{n_x=0}^n(n-n_x+1)=\frac{(n+1)(n+2)}2.
}
$$

### 径向量子化与允许的角动量

记 $\alpha=\sqrt{m\omega/\hbar}$，写 $\psi=R_l(r)Y_{lm_l}(\theta,\varphi)$，其中 $m_l=-l,-l+1,\ldots,l$。径向方程为

$$
R_l''+\frac2rR_l'+
\left(\frac{2mE}{\hbar^2}-\alpha^4r^2-\frac{l(l+1)}{r^2}\right)R_l=0.
$$

原点正则解含有因子 $r^l$，无穷远的衰减由高斯因子给出。令 $\zeta=\alpha^2r^2$，取 $R_l=r^l e^{-\zeta/2}f(\zeta)$。代入后得到

$$
\zeta f''+\left(l+\frac32-\zeta\right)f'
+\frac12\left(\frac{E}{\hbar\omega}-l-\frac32\right)f=0.
$$

在原点正则的解为 ${}_1F_1(a_{\rm K};b_{\rm K};\zeta)$，其中

$$
a_{\rm K}=\frac12\left(l+\frac32-\frac{E}{\hbar\omega}\right),
\qquad b_{\rm K}=l+\frac32.
$$

该解通常在 $\zeta\to\infty$ 时含有 $e^\zeta$ 增长项，乘上 $e^{-\zeta/2}$ 后仍不可归一化。要求级数在次数 $n_r$ 处终止，即 $a_{\rm K}=-n_r$，其中 $n_r=0,1,2,\ldots$。代入已求得的 $E_n$，便有

$$
a_{\rm K}=\frac{l-n}{2},\qquad
n=2n_r+l.
$$

因此，中文 OCR 中合流超几何函数的首参数应为 $(l-n)/2$。径向解的终止条件同时给出了 $l$ 的上界和奇偶性，

$$
\boxed{
l=
\begin{cases}
0,2,\ldots,n,&n\ \text{为偶数},\\
1,3,\ldots,n,&n\ \text{为奇数}.
\end{cases}
}
$$

相应的角动量大小为 $\hbar\sqrt{l(l+1)}$，每个允许的 $l$ 有 $2l+1$ 个磁子态。宇称为 $(-1)^l=(-1)^n$，与直角坐标下三个振子波函数的宇称乘积一致。

用前两题的记号，字母前的径向序号为 $n_r+1$。从 $n=0$ 开始，各能级依次为

$$
(1\mathrm{s}),\quad
(1\mathrm{p}),\quad
(1\mathrm{d},\,2\mathrm{s}),\quad
(1\mathrm{f},\,2\mathrm{p}),\quad
(1\mathrm{g},\,2\mathrm{d},\,3\mathrm{s}),\quad\ldots
$$

同一括号中的各组状态能量相同。例如 $n=4$ 时，$l=4,2,0$ 分别贡献 $9$、$5$、$1$ 个磁子态，总数 $15$ 与直角坐标下的计数一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Schrödinger's equation for a particle in a field $U = \frac{1}{2}\mu\omega^{2}(x^{2} + y^{2} + z^{2})$ allows separation of the variables, leading to three equations like that of a linear oscillator. The energy levels are therefore

$$
E _ {n} = \hbar \omega (n _ {1} + n _ {2} + n _ {3} + 1) \equiv \hbar \omega (n + 1).
$$

The degree of degeneracy of the $n$ th level is equal to the number of ways in which $n$ can be divided into the sum of three positive integral (or zero) numbers; || this is

$$
\frac {1}{2} (n + 1) (n + 2).
$$

The wave functions of the stationary states are

$$
\psi_ {n, n, n _ {*}} = \text { constant } \times e ^ {- a ^ {\prime} r ^ {\prime} / 2} H _ {n _ {*}} (\alpha x) H _ {n _ {*}} (\alpha y) H _ {n _ {*}} (\alpha z),\tag{1}
$$

where $\alpha = \sqrt{(m\omega / \hbar)}$ and $m$ is the mass of the particle. When the sign of the coordinate is changed, the polynomial $H_{n}$ is multiplied by $(-1)^{n}$ . The parity of the function (1) is therefore $(-1)^{n_1 + n_3 + n_3} = (-1)^{n}$ . Taking linear combinations of these functions with a given sum $n_1 + n_2 + n_3 = n$ , we can form the functions

$$
\psi_ {n l m} = \text { constant } \times e ^ {- a ^ {2 r ^ {2} / 2} r ^ {l}} (1 + c _ {2} r ^ {2} + \ldots + c _ {n - l} r ^ {n - l}) Y _ {l m} (\theta , \phi) F (- \frac {1}{2} n + \frac {1}{2} l, l + \frac {3}{2}, a ^ {2} r ^ {2}),\tag{2}
$$

where $|m| = 0,1,\dots,l$ and $l$ takes the values $0,2,\dots,n$ for even $n$ and $1,3,\dots,n$ for odd $n$ ; $F$ is the confluent hypergeometric function. This is evident from a comparison of the parities $(-1)^{n}$ of the functions (1) and $(-1)^{l}$ of the functions (2), which must be the same. This determines the possible values of the orbital angular momentum corresponding to the energy levels considered.

The order of levels of the three-dimensional oscillator is, therefore, with the same notation as in Problems 2 and 3,

$$
(1 s), (1 p), (1 d, 2 s), (1 f, 2 p), (1 g, 2 d, 3 s),
$$

where the parentheses enclose sets of degenerate states.†

Original footnotes

† Note that levels with different angular momenta $l$ are mutually degenerate; see the footnote at the end of §36.

[Source: Quantum Mechanics, §33, Problem 4, English PDF pp. 125–126.]

---
