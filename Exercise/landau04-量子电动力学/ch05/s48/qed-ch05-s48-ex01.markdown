## 题面

> [中文第 4 卷 · §48 · 第 1 题 · 原书 PDF 第 199 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s48-problems.tex) / [英文第 4 卷 · §48 · 第 1 题 · 原书 PDF 第 195 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s48-problems.tex)

求极化矩 $P_{1\mu}$、$P_{2\mu}$ 与角动量矢量 $\mathbf J$、四极矩张量 $Q_{ik}$ 的平均值之间的关系。

## 解答

### 解题思路

在固定 $J$ 的角动量多重态内，同一秩的不可约张量算符只差一个比例系数。用角动量矢量代表秩一算符，用角动量乘积的对称无迹部分代表秩二算符，再由极化矩的归一化确定比例。

### 极化矩的归一化

取 $\hbar=1$，横线表示对该多重态的密度矩阵取平均。记 $A_{k\mu}$ 为秩 $k$ 的算符 $A_k$ 的球分量，使用正交归一的球基。书中极化矩的归一化，对约化矩阵元非零的 $A_k$，可写成

$$
P_{k\mu}=
\frac{\sqrt{(2k+1)(2J+1)}}{\langle J\|A_k\|J\rangle}\,
\overline{A_{k\mu}}.
$$

这个系数来自维格纳–埃卡特定理。算符 $A_{k\mu}$ 的矩阵元等于 $\langle J\|A_k\|J\rangle/\sqrt{2J+1}$ 乘以相应的克莱布施–戈尔丹系数，而归一化的极化算符矩阵元等于同一系数乘以 $\sqrt{2k+1}$。对厄米张量，矩阵元的正交关系还给出

$$
\sum_{\mu}A_{k\mu}^{\dagger}A_{k\mu}
=\frac{|\langle J\|A_k\|J\rangle|^2}{2J+1}\,\mathbf 1.
$$

左边是旋转标量，在固定 $J$ 子空间中正比于单位算符。取迹可确定其比例系数。

### 秩一极化矩

记 $C=J(J+1)$。由 $\widehat{\mathbf J}^{\,2}=C\mathbf 1$ 和通常的角动量相位约定，

$$
\langle J\|J\|J\rangle=\sqrt{C(2J+1)}.
$$

所以 $J>0$ 时，

$$
\boxed{P_{1\mu}=\sqrt{\frac{3}{J(J+1)}}\,\overline{J_\mu}.}
$$

例如 $P_{10}=\sqrt{3/[J(J+1)]}\,\overline{J_z}$。

### 秩二极化矩

对 $J\ge1$，令 $Q=\langle J,J|\widehat Q_{zz}|J,J\rangle$，并定义对称无迹张量

$$
T_{ik}=\frac{\widehat J_i\widehat J_k+\widehat J_k\widehat J_i}{2}
-\frac C3\delta_{ik}.
$$

在 $M=J$ 态中，$\langle T_{zz}\rangle=J^2-C/3=J(2J-1)/3$。因此

$$
\widehat Q_{ik}=\frac{3Q}{J(2J-1)}\,T_{ik}.
$$

用角动量对易关系得 $\sum_i\widehat J_i\widehat J_k\widehat J_i=(C-1)\widehat J_k$。展开对称乘积的平方并减去迹部分，得到

$$
\sum_{ik}T_{ik}T_{ik}
=\frac12\bigl[C(C-1)+C^2\bigr]-\frac{C^2}{3}
=\frac{C(4C-3)}6.
$$

正交归一的球基保持平方缩并量。将 $4C-3=(2J-1)(2J+3)$ 代入，有

$$
\sum_{ik}\widehat Q_{ik}\widehat Q_{ik}
=Q^2\frac{3(J+1)(2J+3)}{2J(2J-1)}.
$$

因此，当 $Q\ne0$ 时，$P_{2\mu}$ 就是下列张量的球分量，

$$
\boxed{
\sqrt{\frac{10J(2J-1)}{3(J+1)(2J+3)}}\,
\frac{\overline{Q_{ik}}}{Q}.
}
$$

例如在此球基下，$Q_{20}=\sqrt{3/2}\,Q_{zz}$。若 $Q=0$，四极矩的平均值无法反推出极化矩，此时可直接用 $P_{2\mu}=\sqrt{30/[C(4C-3)]}\,\overline{T_{2\mu}}$。允许的秩满足 $k\le 2J$，所以 $J=0$ 无秩一极化矩，$J<1$ 无秩二极化矩。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The reduced elements of the vector J and the tensor $Q_{ik}$ are determined from

$$
\begin{array}{c} \overline {{{{\mathbf {J}}}}} ^ {2} = \langle J \| J \| J \rangle^ {2} / (2 J + 1), \\ \overline {{{{Q _ {i k} ^ {2}}}}} = \langle J \| Q \| J \rangle^ {2} / (2 J + 1); \end{array}
$$

cf. $QM$ , (107.10), (107.11). The operator $\hat{Q}_{ik}$ is expressed in terms of the angular momentum operators as in $QM$ (75.2):

$$
\hat {Q} _ {i k} = \frac {3 Q}{2 J (2 J - 1)} (\hat {J} _ {i} \hat {J} _ {k} + \hat {J} _ {k} \hat {J} _ {i} - \frac {2}{3} \hat {\mathbf {J}} ^ {2} \delta_ {i k}).
$$

Hence we find the mean value

$$
\overline {{{Q _ {i k} ^ {2}}}} = \frac {3 Q ^ {2}}{2 J ^ {2} (2 J - 1) ^ {2}} \mathbf {J} ^ {2} (4 \mathbf {J} ^ {2} - 3) = Q ^ {2} \left[ \frac {3 (J + 1) (2 J + 3)}{2 J (2 J - 1)} \right].
$$

The reduced matrix elements are

$$
\begin{array}{l} \langle J \| J \| J \rangle = \sqrt [ ]{[ J (J + 1) (2 J + 1) ]}, \\ \langle J \| Q \| J \rangle = Q \left[ \frac {3 (2 J + 1) (J + 1) (2 J + 3)}{2 J (2 J - 1)} \right] ^ {\frac {1}{2}}. \end{array}
$$

From (48.14) we now see that the polarization moments $\mathcal{P}_{1\mu}$ are equal to the spherical components of the vector

$$
\sqrt {\frac {3}{J (J + 1)}} \bar {\mathbf {J}},
$$

and the moments $\mathcal{P}_{2\mu}$ are equal to the spherical components of the tensor

$$
\left[ \frac {1 0 J (2 J - 1)}{3 (J + 1) (2 J + 3)} \right] ^ {\frac {1}{2}} \frac {\overline {{Q _ {i k}}}}{Q}.
$$

---
