## 题面

> [中文第 3 卷 · §22 · 第 2 题 · 原书 PDF 第 72 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s22-problems.tex) / [英文第 3 卷 · §22 · 第 2 题 · 原书 PDF 第 79 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s22-problems.tex)

求图 2 所示一维势阱的能级。阱宽为 $a>0$，阱底取为零。$x<0$ 时势能为 $U_1$，$0<x<a$ 时为零，$x>a$ 时为 $U_2$，其中 $0<U_1\le U_2$。

## 解答

### 解题思路

离散能级要求波函数在两侧都随距离衰减。将两侧指数尾部与阱内正弦波相接，两个边界条件就会给出阱内相位必须满足的量子化方程。

### 束缚态的量子化条件

设粒子质量为 $m$。势能和动能都非负，且归一化束缚态的动能严格为正，因此 $E>0$。束缚态还须满足 $E<U_1$，才能在两侧都指数衰减。定义

$$
k=\frac{\sqrt{2mE}}{\hbar},\qquad
\kappa_j=\frac{\sqrt{2m(U_j-E)}}{\hbar},\qquad
K_j=\frac{\sqrt{2mU_j}}{\hbar}\quad(j=1,2).
$$

各区域内满足定态薛定谔方程的波函数可写为

$$
\psi(x)=
\begin{cases}
A e^{\kappa_1x}, & x<0,\\
C\sin(kx+\delta), & 0<x<a,\\
B e^{-\kappa_2(x-a)}, & x>a.
\end{cases}
$$

势能台阶有限，故 $\psi$ 与 $\psi'$ 在两端都连续。非平凡束缚态在边界处的波函数值非零，否则阱外的振幅为零，连续性还会迫使同一点的导数为零，从而使阱内解恒为零。于是可直接匹配对数导数。

$$
k\cot\delta=\kappa_1,\qquad
k\cot(ka+\delta)=-\kappa_2.
$$

令 $\alpha_j=\arcsin(k/K_j)$，取 $0<\alpha_j<\pi/2$。由于 $k^2+\kappa_j^2=K_j^2$，有 $\cot\alpha_j=\kappa_j/k$。第一条匹配条件允许取 $\delta=\alpha_1$，第二条则给出 $ka+\delta=n\pi-\alpha_2$。因此右端的正弦值为 $\sin(ka+\delta)=(-1)^{n+1}k/K_2$，其符号随 $n$ 改变。能级由下式确定。

$$
\boxed{
ka+\arcsin\frac{k}{K_1}+\arcsin\frac{k}{K_2}=n\pi,
\qquad
E=\frac{\hbar^2k^2}{2m},
\qquad n=1,2,\ldots
}
$$

### 能级存在的条件

记量子化方程左端为 $F(k)$。在 $0<k<K_1$ 上，三项都随 $k$ 严格递增，且 $F(0)=0$。因此，每个满足下式的正整数 $n$ 恰好对应一个束缚能级，能量随 $n$ 递增。

$$
n\pi<F(K_1)
=aK_1+\frac{\pi}{2}+\arcsin\frac{K_1}{K_2}.
$$

取 $n=1$，得到至少存在一个束缚能级的充要条件。

$$
\boxed{
a\frac{\sqrt{2mU_1}}{\hbar}>
\frac{\pi}{2}-\arcsin\sqrt{\frac{U_1}{U_2}}
}.
$$

所给中文材料在这里写作 $\geqslant$。等号对应 $E=U_1$，此时左侧的薛定谔方程给出 $A+Bx$。平方可积要求 $A=B=0$，由边界连续性又得到全空间的零解。因此，计数归一化束缚态时必须用严格不等号。对 $U_1<U_2$，右端为正，阱太窄时没有束缚态。对 $U_1=U_2$，右端为零，任意正阱宽都至少容纳一个束缚态。

### 对称势阱与浅阱极限

当 $U_1=U_2=U_0$ 时，定义

$$
\xi=\frac{ka}{2},\qquad
\gamma=\frac{\hbar}{a}\sqrt{\frac{2}{mU_0}}.
$$

量子化方程变为

$$
\arcsin(\gamma\xi)=\frac{n\pi}{2}-\xi,
\qquad 0<\xi<\frac1\gamma.
$$

当 $n$ 为奇数时，对上式取正弦可得 $\cos\xi=\pm\gamma\xi$。因为反正弦取值在 $(0,\pi/2)$，相位须满足 $(n-1)\pi/2<\xi<n\pi/2$，这些区间内 $\tan\xi>0$。当 $n$ 为偶数时，取正弦可得 $\sin\xi=\pm\gamma\xi$，同一相位条件在这些区间内给出 $\tan\xi<0$。两组根对应的能量都是

$$
E=\frac{2\hbar^2\xi^2}{ma^2}.
$$

当 $U_0$ 有限时，$\xi$ 的上限 $1/\gamma$ 有限，因此束缚能级数有限。若 $U_0\ll\hbar^2/(ma^2)$，则 $\gamma\gg1$，允许的 $\xi$ 全部落在 $(0,\pi/2)$，只有 $n=1$ 的方程 $\cos\xi=\gamma\xi$ 有根。展开 $\cos\xi=1-\xi^2/2+O(\xi^4)$，先取 $\xi\simeq1/\gamma$，再将其代入二次修正项，得到

$$
\xi=\frac1\gamma\left(1-\frac{1}{2\gamma^2}+O(\gamma^{-4})\right).
$$

因此浅阱的唯一能级为

$$
\boxed{
E_0\simeq U_0-\frac{ma^2}{2\hbar^2}U_0^2
}.
$$

能量以阱底为零点，所以该能级位于阱口 $U_0$ 的下方，距阱口的能量差在浅阱极限下与 $U_0^2$ 成正比。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The spectrum of energy values $E < U_{1}$ , which we shall consider, is discrete. In the region $x < 0$ the wave function is

$$
\psi = c _ {1} e ^ {\alpha_ {1} z}, \text {   where   } \kappa_ {1} = \sqrt {[ (2 m / \hbar^ {2}) (U _ {1} - E) ]},
$$

[Illustration, English PDF p. 80]

while in the region $x > a$

$$
\psi = c _ {2} e ^ {- \kappa_ {1} x}, \text {   where   } \kappa_ {2} = \sqrt {[ (2 m _ {i} h ^ {2}) (U _ {2} - E) ]}.
$$

Inside the well $(0 < x < a)$ we look for $\psi$ in the form

$$
\psi = c \sin (k x + \delta), \quad \text { where } k = \sqrt [ 3 ]{(2 m E _ {i} \hbar^ {2})}.
$$

The condition of the continuity of $\psi'/\psi$ at the edges of the well gives the equations

$$
k \cot \delta = \kappa_ {1} = \sqrt [ 4 ]{[ (2 m h ^ {2}) U _ {1} - k ^ {2} ]}, k \cot (k a + \delta) = - \kappa_ {2} = - \sqrt [ 4 ]{[ (2 m h ^ {2}) U _ {2} - k ^ {2} ]},
$$

or

$$
\sin \delta = k \hbar \sqrt {(2 m U _ {1})}, \sin (k a + \delta) = - k \hbar \sqrt {(2 m U _ {2})}.
$$

Eliminating $\delta$ , we obtain the transcendental equation

$$
k a = n \pi - \sin^ {- 1} [ k h _ {i} ^ {\prime} \sqrt {(2 m U _ {3})} ] - \sin^ {- 1} [ k h _ {i} \sqrt {(2 m U _ {2})} ]\tag{1}
$$

(where $n = 1, 2, 3, \ldots$ , and the values of the inverse sine are taken between 0 and $\frac{1}{2}n$ ), whose roots determine the energy levels $E = k^2\hbar^2 / 2m$ . For each $n$ there is in general one root; the values of $n$ number the levels in order of increasing energy.

Since the argument of the inverse sine cannot exceed unity, it is clear that the values of $k$ can lie only in the range from 0 to $\sqrt{(2mU_1 / k^2)}$ . The left-hand side of equation (1) increases monotonically with $k$ , and the right-hand side decreases monotonically. Hence it is necessary, for a root of equation (1) to exist, that for $k = \sqrt{(2mU_1 / k^2)}$ the right-hand side should be less than the left-hand side. In particular, the inequality

$$
a _ {\backslash} ^ {\prime} (2 m U _ {1}) \cdot h > \frac {1}{2} n - \sin^ {- 1} \backslash^ {\prime} (U _ {1}, U _ {2}),\tag{2}
$$

which is obtained for $n = 1$ , is the condition that at least one energy level exists in the well. We see that for given and unequal $U_{1}, U_{2}$ there are always widths $a$ of the well which are so small that there is no discrete energy level. For $U_{1} = U_{2}$ , the condition (2) is evidently always satisfied.

For $U_{1} = U_{2} = U_{0}$ (a symmetrical well), equation (1) reduces to

$$
\sin^ {- 1} [ \hbar k \sqrt {(2 m U _ {0})} ] = \frac {1}{2} (n \pi - k a).\tag{3}
$$

Introducing the variable $\xi = \frac{1}{2} ka$ , we obtain for odd $n$ the equation

$$
\cos \xi = \pm \gamma \xi , \text {   where   } v = (h a) \sqrt {(2 m U _ {0})},\tag{4}
$$

and those roots of this equation must be taken for which $\tan \xi > 0$ . For even $n$ we obtain the equation

$$
\sin \xi = \pm \gamma \xi ,\tag{5}
$$

and we must take those roots for which $\tan \xi < 0$ . The roots of these two equations determine the energy levels $E = 2\xi^2\hbar^2 ma^2$ . The number of levels is finite when $\gamma \neq 0$ .

In particular, for a shallow well in which $U_0 \ll \hbar^2 / ma^2$ , we have $\gamma \gg 1$ and equation (5) has no root. Equation (4) has one root (with the upper sign on the right-hand side), $\xi \cong 1' \gamma - 1/2\gamma^3$ . Thus the well contains only one energy level,

$$
E _ {0} \cong U _ {0} - (m a ^ {2} / 2 h ^ {2}) U _ {0} ^ {2},
$$

which is near the top of the well.

[Source: Quantum Mechanics, §22, Problem 2, English PDF pp. 79–80.]

---
