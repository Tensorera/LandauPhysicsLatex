## 题面

> [中文第 4 卷 · §50 · 第 1 题 · 原书 PDF 第 206 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s50-problems.tex) / [英文第 4 卷 · §50 · 第 1 题 · 原书 PDF 第 202 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s50-problems.tex)

求同一原子能级的超精细结构分量之间发生磁偶极（$M1$）跃迁的概率。

## 解答

### 解题思路

超精细分量的电子量子数 $n,J$ 相同，主要区别是电子角动量和核自旋合成的总角动量 $F$。先用朗德因子确定该电子能级内的磁矩算符，再把它变换到按 $F$ 耦合的基底，求出对初磁子能级平均的自发辐射率。

### 磁矩矩阵元与角动量重耦合

记 $I$ 为核自旋，$\mathbf F=\mathbf J+\mathbf I$，角动量算符以 $\hbar$ 为单位。采用高斯单位制，$\mu_0=|e|\hbar/(2m_ec)$ 为玻尔磁子，$g$ 为电子能级的朗德因子。在固定的 $n,J$ 子空间中，电子磁矩为

$$
\widehat{\boldsymbol{\mu}}_e=-g\mu_0\widehat{\mathbf J},
\qquad
\langle nJ\|\mu_e\|nJ\rangle
=-g\mu_0\sqrt{J(J+1)(2J+1)}.
$$

第一式可由磁矩的对角元 $\langle nJM|\mu_{e,z}|nJM\rangle=-g\mu_0M$ 确定，因为在固定 $J$ 内矢量算符只有一个独立的约化矩阵元。以下先保留电子磁矩，这也是给定材料的近似。

$M1$ 算符是秩一张量，所以不同超精细分量之间只允许 $\Delta F=\pm1$。考虑 $F\to F-1$，并假定 $F$ 分量能量较高，光子角频率为 $\omega>0$。略去不变的 $n,J,I$ 标签，重耦合公式给出

$$
|\langle F-1\|\mu_e\|F\rangle|^2
=g^2\mu_0^2(2F-1)(2F+1)J(J+1)(2J+1)
\begin{Bmatrix}
J&F-1&I\\
F&J&1
\end{Bmatrix}^{\!2}.
$$

对此相邻的 $F$ 值，$6j$ 符号的平方化为

$$
\begin{Bmatrix}
J&F-1&I\\
F&J&1
\end{Bmatrix}^{\!2}
=
\frac{(J+I+F+1)(J+I-F+1)(F+J-I)(F-J+I)}
{4F(2F-1)(2F+1)J(J+1)(2J+1)}.
$$

### 自发辐射率与反向线强

对末磁子能级和磁矩球分量求和，再除以初态简并度 $2F+1$，得到单位时间的跃迁概率

$$
\begin{aligned}
w(F\to F-1)
&=\frac{4\omega^3}{3\hbar c^3}\,
\frac{|\langle F-1\|\mu_e\|F\rangle|^2}{2F+1}\\
&=\boxed{
\frac{\omega^3\mu_0^2g^2}{3\hbar c^3(2F+1)F}
(J+I+F+1)(J+I-F+1)(F+J-I)(F-J+I).
}
\end{aligned}
$$

若较高的能级是 $F-1$ 分量，应对 $2F-1$ 个初磁子能级平均，乘积因子保持相同。具体而言，令 $S_{i\to f}$ 为对初磁子能级平均、对末磁子能级和球分量求和的平方矩阵元。磁矩的厄米性给出

$$
(2F+1)S_{F\to F-1}=(2F-1)S_{F-1\to F}.
$$

所以两个方向的平均线强之比为 $(2F-1)/(2F+1)$。中英文材料显示的比例取了倒数，其同一公式中的 $2F+1$ 分母也支持这里的平均方式。对一对能量已确定的分量，自发辐射只能从较高分量到较低分量。

若保留核磁矩，写成 $\widehat{\boldsymbol{\mu}}_I=\gamma_I\widehat{\mathbf I}$，其中 $\gamma_I$ 为带符号的磁矩系数。在不同 $F$ 的分量之间，$\widehat{\mathbf F}$ 的矩阵元为零，故 $\widehat{\mathbf I}$ 的矩阵元等于 $-\widehat{\mathbf J}$ 的矩阵元。总磁矩的结果只需将 $\mu_0^2g^2$ 换成 $(g\mu_0+\gamma_I)^2$。

### 氢原子的 21 厘米跃迁

氢原子基态 $1s_{1/2}$ 有 $I=J=\tfrac12$，上、下分量分别为 $F=1$ 和 $F'=0$。两态同宇称，$E1$ 禁戒。秩二的 $E2$ 算符也无法连接 $F=1$ 与 $F'=0$，因为 $F+F'<2$。取 $g=2$，忽略核磁矩，并代入 $\omega=2\pi\times1.42\times10^9\,\mathrm{s}^{-1}$，得到

$$
w=\frac{4\omega^3\mu_0^2}{3\hbar c^3}
\simeq 2.85\times10^{-15}\,\mathrm{s}^{-1}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The transition probability is given by formulae (49.18), (49.19), in which the diagonal reduced matrix element $(nJ\|\mu\|nJ)$ of the magnetic moment will now appear. Its value can be written down immediately by noting that the total (not reduced) matrix element $\langle nJM|\mu_{z}|nJM\rangle$ determines the splitting of the relevant level by the Zeeman effect (see QM, §113), and is $-\mu_{0}gM$ , where g is the Landé factor. The reduced matrix element is (see QM, (29.7))

$$
\begin{array}{r l} \langle n J \| \mu \| n J \rangle & = \frac {1}{M} \sqrt {[ J (J + 1) (2 J + 1) ]} \langle n J M \| \mu_ {z} | n J M \rangle \\ & = - \mu_ {0} g \sqrt {[ J (J + 1) (2 J + 1) ]}. \end{array}
$$

The required probability is thus found to be†

$$
\begin{array}{r l}w (n J I F \rightarrow n J I, F - 1)&= \frac {2 F + 1}{2 F - 1} w (n J I, F - 1 \rightarrow n J I F)\\&= \frac {\omega^ {3} \mu_ {0} ^ {2} g ^ {2}}{3 \hbar c ^ {3} (2 F + 1) F} (J + I + F + 1) (J + I - F + 1) (F + J - I) (F - J + I).\end{array}
$$

This expression differs from (50.8) only by an obvious change of notation and the extra factor $g^{2}$ .

$^{\dagger}$ An interesting example is the transition between the hyperfine structure components of the ground level $(1s_{2})$ of the hydrogen atom, where both E1 and E2 transitions are strictly forbidden, the latter by the rule which prohibits a quadrupole transition with $J + J' = 1$ . This transition has a frequency $\omega = 2\pi \times 1.42 \times 10^{9} \sec^{-1}$ (wavelength $\lambda = 21$ cm). Putting g = 2, $I = \frac{1}{2}$ , $J = \frac{1}{2}$ , F = 1, $F' = 0$ , we obtain

$$
w = 4 \omega^ {3} \mu_ {0} ^ {2} / 3 \hbar c ^ {3} = 2. 8 5 \times 1 0 ^ {- 1 5} \sec^ {- 1}.
$$

---
