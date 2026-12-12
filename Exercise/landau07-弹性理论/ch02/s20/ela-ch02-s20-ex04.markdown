## 题面

> [中文第 7 卷 · §20 · 第 4 题 · 原书 PDF 第 106 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex) / [英文第 7 卷 · §20 · 第 4 题 · 原书 PDF 第 104 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex)

长度为 $l$ 的等截面直杆两端由支座约束，在正中间施加一个集中力偶，力偶矩为 $m$。求小挠度下的杆形。分别讨论两端固支和两端铰支（如球铰）两种情形。

## 解答

### 解题思路

集中力偶使跨中弯矩跳变，剪力保持连续。对称的支承配上反射后变号的力偶，使挠度关于跨中反对称，因此可以用跨中零挠度和左侧弯矩求出左半跨的三次多项式。

### 反对称性与跨中条件

取 $z$ 从左端起算，记弯曲刚度为 $EI$、挠度为 $\zeta(z)$，弯矩与剪力的约定为 $M=EI\zeta''$、$V=-EI\zeta'''$。选定 $m$ 的正向，使跨中弯矩的右极限减左极限为 $m$。令 $a=l/2$。跨中之外没有分布载荷，故 $\zeta^{(4)}=0$，$\zeta'''$ 在每半跨上为常量。跨中无集中横向力，所以 $\zeta'''$ 在此处连续。位移和斜率也连续，弯矩则满足

$$
EI\bigl(\zeta''(a^+)-\zeta''(a^-)\bigr)=m.
$$

将杆关于跨中反射，支承布置不变，而施加的力偶变号。线性平衡解由此满足 $\zeta(l-z)=-\zeta(z)$，所以

$$
\zeta(a)=0,\qquad \zeta''(a^-)=-\frac{m}{2EI}.
$$

### 两端固支

左端要求 $\zeta(0)=\zeta'(0)=0$，故左半跨可写成 $\zeta(z)=Az^2+Bz^3$。由跨中零挠度得 $A=-Ba$，于是 $\zeta''(a^-)=2A+6Ba=4Ba$。代入跨中左侧曲率，得到 $B=-m/(4EIl)$、$A=m/(8EI)$。反射并变号后，整根杆的形状是

$$
\zeta(z)=
\begin{cases}
\dfrac{m}{8EIl}z^2(l-2z), & 0\leq z\leq l/2,\\[6pt]
-\dfrac{m}{8EIl}(l-z)^2\bigl(l-2(l-z)\bigr), & l/2\leq z\leq l .
\end{cases}
$$

### 两端铰支

左端要求 $\zeta(0)=\zeta''(0)=0$，故左半跨可写成 $\zeta(z)=Az+Bz^3$。跨中零挠度给出 $A=-Ba^2$，而 $6Ba=-m/(2EI)$，所以 $B=-m/(6EIl)$、$A=ml/(24EI)$。整根杆的形状是

$$
\zeta(z)=
\begin{cases}
\dfrac{m}{24EIl}z(l^2-4z^2), & 0\leq z\leq l/2,\\[6pt]
-\dfrac{m}{24EIl}(l-z)\bigl(l^2-4(l-z)^2\bigr), & l/2\leq z\leq l .
\end{cases}
$$

两种支承下，跨中两边的挠度异号，跨中紧邻两侧的曲率也异号。对于两端固支，曲率还分别在 $z=l/6$ 和 $z=5l/6$ 处变号。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. At all points of the rod $\zeta^{(1v)} = 0$ , and at $z = \frac{1}{2} l$ the moment $M = EI\zeta''$ has a discontinuity equal to the moment $m$ of the applied couple. The results are:

(a) Both ends clamped:

$$
\zeta = m z ^ {2} (l - 2 z) / 8 E I l \text {   for   } 0 \leqslant z \leqslant \frac {1}{2} l,
$$

$$
\zeta = - m (l - z) ^ {2} [ l - 2 (l - z) ] / 8 E I l \text {   for   } \frac {1}{2} l \leqslant z \leqslant l.
$$

(b) Both ends hinged:

$$
\zeta = m z (l ^ {2} - 4 z ^ {2}) / 2 4 E I l \text {   for   } 0 \leqslant z \leqslant \frac {1}{2} l,
$$

$$
\zeta = - m (l - z) [ l ^ {2} - 4 (l - z) ^ {2} ] / 2 4 E I l \text {   for   } \frac {1}{2} l \leqslant z \leqslant l.
$$

The rod is bent in opposite directions on the two sides of $z = \frac{1}{2}l$ .

---
