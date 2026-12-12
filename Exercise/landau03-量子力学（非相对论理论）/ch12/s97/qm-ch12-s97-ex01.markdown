## 题面

> [中文第 3 卷 · §97 · 第 1 题 · 原书 PDF 第 365 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch12-ex-s97-problems.tex) / [英文第 3 卷 · §97 · 第 1 题 · 原书 PDF 第 401 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch12-ex-s97-problems.tex)

当系统具有正八面体旋转群 $O$ 的对称性时，求电偶极矩 $\mathbf d$ 和磁偶极矩 $\boldsymbol\mu$ 的矩阵元选择定则。

## 解答

### 解题思路

先确定两个偶极算符在 $O$ 群下的表示，再用直积判断它们能连接哪些不同能级。同一能级内，还要用时间反演判断矩阵元落在表示的对称平方还是反对称平方中。

### 不同能级间的选择定则

$O$ 群的元素均为正旋转，所以极矢量 $\mathbf d$ 和轴矢量 $\boldsymbol\mu$ 都按三维矢量表示 $F_1$ 变换。设初态、末态的表示分别为 $\Gamma_i$、$\Gamma_f$。矩阵元在群作用下取不变分量的条件是 $\Gamma_f^*\otimes F_1\otimes\Gamma_i$ 含全对称表示 $A_1$，等价于 $\Gamma_f$ 出现在 $F_1\otimes\Gamma_i$ 中。

为求这些直积，可按共轭类相乘特征标。取类的顺序为恒等元、体对角线的 $120^\circ$ 旋转、坐标轴的 $180^\circ$ 旋转、坐标轴的 $90^\circ$ 旋转、对边中点连线的 $180^\circ$ 旋转，则

| 表示 | $1$ | $8C_3$ | $3C_2$ | $6C_4$ | $6C_2'$ |
|---|---:|---:|---:|---:|---:|
| $A_1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $A_2$ | $1$ | $1$ | $1$ | $-1$ | $-1$ |
| $E$ | $2$ | $-1$ | $2$ | $0$ | $0$ |
| $F_1$ | $3$ | $0$ | $-1$ | $1$ | $-1$ |
| $F_2$ | $3$ | $0$ | $-1$ | $-1$ | $1$ |

例如 $F_1\otimes F_2$ 的特征标为 $(9,0,1,-1,-1)$，是 $A_2$、$E$、$F_1$、$F_2$ 的特征标之和。各直积为

$$
\begin{aligned}
F_1\otimes A_1&=F_1,&
F_1\otimes A_2&=F_2,\\
F_1\otimes E&=F_1\oplus F_2,\\
F_1\otimes F_1&=A_1\oplus E\oplus F_1\oplus F_2,\\
F_1\otimes F_2&=A_2\oplus E\oplus F_1\oplus F_2.
\end{aligned}
$$

因此，两种偶极矩在不同能级之间都有以下允许的类型

$$
\begin{aligned}
F_1&\leftrightarrow A_1,\ E,\ F_1,\ F_2,\\
F_2&\leftrightarrow A_2,\ E,\ F_2.
\end{aligned}
$$

这里 $F_1\leftrightarrow F_1$ 等写法指两个能级属于相同的表示类型。$F_1\leftrightarrow F_2$ 已列出一次。$O$ 群的三维不可约表示只有 $F_1$、$F_2$，英文材料中的 $F_3$ 是误读。

### 同一能级内的选择定则

采用本节的时间反演条件，考虑时间反演不变、可选取实基底的能级，且每个能级由单个不可约表示 $\Gamma$ 描述。在这种基底中，时间反演偶的厄米算符有实对称矩阵，时间反演奇的厄米算符有纯虚反对称矩阵。$\mathbf d$ 属于前者，$\boldsymbol\mu$ 属于后者。

用特征标公式

$$
\chi_{\operatorname{Sym}^2\Gamma}(g)
=\frac{\chi_\Gamma(g)^2+\chi_\Gamma(g^2)}{2},
\qquad
\chi_{\wedge^2\Gamma}(g)
=\frac{\chi_\Gamma(g)^2-\chi_\Gamma(g^2)}{2}
$$

作分解，得到

$$
\begin{array}{c|c|c}
\Gamma & \operatorname{Sym}^2\Gamma & \wedge^2\Gamma\\ \hline
A_1,\ A_2 & A_1 & 0\\
E & A_1\oplus E & A_2\\
F_1,\ F_2 & A_1\oplus E\oplus F_2 & F_1
\end{array}
$$

对称平方均不含 $F_1$，所以同一能级内的电偶极矩矩阵元全为零。只有 $F_1$ 和 $F_2$ 的反对称平方含 $F_1$，所以只有这两类简并能级允许磁偶极矩矩阵元。“能量对角”指同一个能量块，在实基底中，磁矩的这些矩阵元位于简并分量之间。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The group O includes no reflections; the polar vector d and the axial vector $\mu$ are therefore transformed by the same irreducible representation, $F_{1}$ . The decompositions of the direct products of $F_{1}$ with the other representations of the group O are

$$
\begin{array}{l} F _ {1} \times A _ {1} = F _ {1}, \quad F _ {1} \times A _ {2} = F _ {2}, \quad F _ {1} \times E = F _ {1} + F _ {2}, \\ F _ {1} \times F _ {1} = A _ {1} + E + F _ {1} + F _ {2}, \quad F _ {1} \times F _ {2} = A _ {2} + E + F _ {1} + F _ {2}. \end{array}\tag{1}
$$

Hence the non-zero non-diagonal (with respect to energy) matrix elements are those for the transitions

$$
F _ {1} \leftrightarrow A _ {1}, E, F _ {1}, F _ {2}; \quad F _ {2} \leftrightarrow A _ {2}, E, F _ {3}, F _ {2}
$$

The symmetric and antisymmetric products of the irreducible representations of the group O are

$$
\begin{array}{r} {[ A _ {1} ^ {2} ] = [ A _ {2} ^ {2} ] = A _ {1}, \quad [ E ^ {2} ] = A _ {1} + E, \quad [ F _ {1} ^ {2} ] = [ F _ {2} ^ {2} ] = A _ {1} + E + F _ {2},} \\ {\{E ^ {2} \} = A _ {2}, \quad | F _ {1} ^ {2} \} = \{F _ {2} ^ {2} \} = F _ {1}.} \end{array}\tag{2}
$$

The symmetric products do not contain $F_{1}$ ; hence there are no diagonal (with respect to energy) matrix elements of the vector d (which is invariant under time reversal). The magnetic moment, which changes sign under time reversal, has diagonal matrix elements for the states $F_{1}$ and $F_{2}$ .

Original footnotes

† The product $[D^{(a)g}]$ always contains the unit representation, so that the diagonal elements (and non-diagonal elements between states of the same type) are non-zero for a scalar quantity.

[Source: Quantum Mechanics, §97, Problem 1, English PDF pp. 401–402.]

---
