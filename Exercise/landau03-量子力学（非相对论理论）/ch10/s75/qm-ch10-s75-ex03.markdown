## 题面

> [中文第 3 卷 · §75 · 第 3 题 · 原书 PDF 第 275 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s75-problems.tex) / [英文第 3 卷 · §75 · 第 3 题 · 原书 PDF 第 298 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s75-problems.tex)

某原子在满壳层之外有 $\nu$ 个电子，它们都占据轨道角动量为 $l$ 的等效态，即属于同一亚壳层。求该原子基态的电四极矩。等效电子具有共同的径向平均值 $\overline{r^2}$。

## 解答

### 解题思路

满壳层的四极矩为零，只需对未满亚壳层求和。先按洪德规则确定基态谱项，在轨道最大投影态中逐个累加被占据的 $m$ 态的四极矩，再把 $Q_L$ 换算为基态精细结构组分的 $Q_J$。超过半满时，可从满壳层扣除空位的贡献。

### 半满及以下的轨道四极矩

角动量仍以 $\hbar$ 为单位。满壳层的总角动量为零，电荷分布球对称。对未满亚壳层，由前两题的单电子结果，投影到给定 $l$ 后有

$$
\hat Q_{zz}
=\frac{6|e|\,\overline{r^2}}{(2l-1)(2l+3)}
\sum_{\lambda=1}^{\nu}
\left(\hat l_{\lambda z}^{\,2}-\frac{l(l+1)}{3}\right),
$$

其中 $\lambda$ 标记外层电子。$l=0$ 时各项都为零。这个表达式的迹减除来自 $\sum_i\hat l_i^2=l(l+1)$，对应于对称张量中的 $-\frac23 l(l+1)\delta_{ik}$ 项。

设 $1\leq\nu\leq 2l+1$。洪德第一规则给出最大自旋 $S=\nu/2$。在 $M_S=S$ 的态中，自旋全平行，泡利原理要求各电子占据不同的轨道投影 $m$。在这个最大自旋扇区，洪德第二规则选取最大的 $L$，由占据 $m=l,l-1,\ldots,l-\nu+1$ 达到。因此

$$
L=(M_L)_{\max}
=\sum_{t=0}^{\nu-1}(l-t)
=\frac{\nu}{2}(2l-\nu+1).
$$

这组占据给出 $M_L=L$ 的态。在该态中，$\hat Q_{zz}$ 的期望值由各占据轨道的对角元相加。所需的和为

$$
\begin{aligned}
\sum_{t=0}^{\nu-1}\left[(l-t)^2-\frac{l(l+1)}{3}\right]
&=\nu\left(l^2-\frac{l(l+1)}{3}\right)
-l\nu(\nu-1)+\frac{\nu(\nu-1)(2\nu-1)}{6}\\
&=\frac{\nu(2l-\nu+1)(2l-2\nu+1)}{6}.
\end{aligned}
$$

从而

$$
\boxed{
Q_L=|e|\,\overline{r^2}\,
\frac{\nu(2l-\nu+1)(2l-2\nu+1)}{(2l-1)(2l+3)}
}.
$$

给出的中英材料末式把求和产生的 $\nu(2l-\nu+1)=2L$ 写成了 $2l$。逐项求和可确定这一因子。$\nu=1$ 时上式给出单电子结果，$\nu=2l+1$ 时给出 $L=0$、$Q_L=0$。

### 超过半满的轨道四极矩

亚壳层可容纳 $2(2l+1)$ 个电子。超过半满时，令空穴数为 $h=2(2l+1)-\nu$，则 $S=h/2$、$L=h(2l-h+1)/2$。电子总四极矩等于满壳层的零值减去缺失电子的贡献。用空穴描述时，空穴的角动量投影与所移去电子的投影相反，而单电子 $Q_{zz}$ 只含 $m^2$，所以反转投影不改变被扣除的值。结果为

$$
\boxed{
Q_L=-|e|\,\overline{r^2}\,
\frac{h(2l-h+1)(2l-2h+1)}{(2l-1)(2l+3)}
}.
$$

### 基态精细结构组分的四极矩

在 $LS$ 耦合及洪德规则适用时，不到半满的基态取 $J=|L-S|$，超过半满的基态取 $J=L+S$。恰好半满时 $L=0$。因此

$$
\boxed{
Q_J=
\begin{cases}
0, & L=0\ \text{或}\ J<1,\\[4pt]
Q_L\dfrac{J(2J-1)(L+1)(2L+3)}
{(J+1)(2J+3)L(2L-1)}, & \nu<2l+1,\ J\geq1,\\[8pt]
Q_L, & \nu>2l+1,\ L\geq1,\ J\geq1 .
\end{cases}
}
$$

第二支中，$J\geq1$ 的不到半满情形有 $J=L-S$，代入第一题的投影公式时取 $X=J(L+1)$。第三支的 $M_J=J$ 态同时具有 $M_L=L$ 和 $M_S=S$，故它的四极矩直接等于轨道值。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since the total quadrupole moment of completed shells is zero, the quadrupole moment operator of the atom is given by the sum

$$
\hat {Q} _ {l k} = \frac {3 | e | r ^ {2}}{(2 l - 1) (2 l + 3)} \sum \left[ l _ {l} l _ {k} + l _ {k} l _ {l} - \frac {3}{2} l (l + 1) \delta_ {l k} \right],
$$

taken.over the v outer electrons (here we have used formula (4)).

Let us first suppose that $\nu \leqslant 2l + 1$ , i.e. at most half the places in the shell are occupied. Then, by Hund's rule (§67), the spins of all the $\nu$ electrons are parallel (so that $S = \frac{1}{2} r$ ). This means that the spin wave function of the atom is symmetrical, and the coordinate wave function therefore antisymmetrical, with respect to these electrons. Thus the electrons must all have different values of $m$ , so that the greatest possible value of $M_L$ (and the value of $L$ , which is the same) is

$$
L = (M _ {L}) _ {\mathrm{max}} = \sum_ {m = l - \nu + 1} ^ {l} m = \frac {1}{2} \nu (2 l - \nu + 1).
$$

The required $Q_{L}$ is the eigenvalue $Q_{\pi}$ for $M_{L} = L$ . We therefore have

$$
Q _ {L} = \frac {6 | e | \overline {{r ^ {2}}}}{(2 l - 1) (2 l + 3)} \sum_ {m = l - \nu + 1} ^ {l} [ m ^ {2} - \frac {1}{3} l (l + 1) ],
$$

whence, on calculating the sum,

$$
Q _ {L} = \frac {2 l (2 l - 2 \nu + 1)}{(2 l - 1) (2 l + 3)} | e | \overline {{r ^ {\frac {2}{2}}}}\tag{6}
$$

The final change from $Q_{L}$ to $Q_{J}$ is effected by means of formula (2).

The case of an atom whose outer shell is more than half filled is reduced to the previous one by considering holes instead of electrons: the result is therefore given by the same formula (6) with the opposite sign (the "hole" charge being $+|\varepsilon|), \nu$ being now taken not as the number of electrons but as the number of unoccupied places in the shell.

[Source: Quantum Mechanics, §75, Problem 3, English PDF p. 298.]

---
