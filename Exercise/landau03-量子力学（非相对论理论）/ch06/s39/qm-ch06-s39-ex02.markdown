## 题面

> [中文第 3 卷 · §39 · 第 2 题 · 原书 PDF 第 142 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s39-problems.tex) / [英文第 3 卷 · §39 · 第 2 题 · 原书 PDF 第 154 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s39-problems.tex)

对具有简并能级的系统，推导本征函数的一级修正和能量本征值的二级修正。零级波函数取为已在该简并子空间内将微扰矩阵对角化的正交归一态。

## 解答

### 解题思路

把薛定谔方程分别投影到原简并空间内外。空间外的一级混合由未扰动能量差决定，空间内的其他态与目标态在零级同能，因此要写到二级方程，才能由一级能移之差求出它们的一级混合系数。

### 写出投影方程并求简并空间外的系数

设目标态为 $\psi_n^{(0)}$，未扰动能量为 $E_0=E_n^{(0)}$。用 $S$ 表示属于 $E_0$ 的全部基态指标。由零级基底的选取，$V_{ab}=V_{aa}\delta_{ab}$ 对 $a,b\in S$ 成立，其中 $V_{ab}=\langle\psi_a^{(0)}|\hat V|\psi_b^{(0)}\rangle$，于是 $E_n^{(1)}=V_{nn}$。

写 $\hat H=\hat H_0+\lambda\hat V$，并将受扰态展开为 $\psi_n=\sum_k c_k\psi_k^{(0)}$，其中

$$
c_k=\delta_{kn}+\lambda c_k^{(1)}+\lambda^2 c_k^{(2)}+\cdots,\qquad
E_n=E_0+\lambda E_n^{(1)}+\lambda^2 E_n^{(2)}+\cdots.
$$

投影到 $\psi_k^{(0)}$ 的方程为

$$
(E_n-E_k^{(0)})c_k=\lambda\sum_j V_{kj}c_j.
$$

若 $k\notin S$，取 $\lambda$ 的一次项即可解得

$$
\boxed{
c_k^{(1)}=\frac{V_{kn}}{E_0-E_k^{(0)}},\qquad k\notin S.
}
$$

### 求简并空间内的一级系数

对 $n'\in S$ 且 $n'\ne n$，投影方程的一次项只给出 $V_{n'n}=0$。取二次项，利用 $S$ 内微扰矩阵已对角化，得到

$$
E_n^{(1)}c_{n'}^{(1)}
=V_{n'n'}c_{n'}^{(1)}+\sum_{k\notin S}V_{n'k}c_k^{(1)}.
$$

若目标支的一级能移与 $n'$ 支不同，代入上一步的结果便有

$$
\boxed{
c_{n'}^{(1)}=
\frac{1}{V_{nn}-V_{n'n'}}
\sum_{k\notin S}\frac{V_{n'k}V_{kn}}{E_0-E_k^{(0)}}.
}
$$

这里左端是 $c_{n'}^{(1)}$，英文材料漏掉了撇号。归一化条件在一级给出 $\operatorname{Re}c_n^{(1)}=0$，再约定 $\langle\psi_n^{(0)}|\psi_n\rangle$ 为实数且为正，即可取 $c_n^{(1)}=0$。当目标支的一级能移在 $S$ 内唯一时，完整的一级波函数修正为

$$
\boxed{
\psi_n^{(1)}
=\sum_{k\notin S}\frac{V_{kn}}{E_0-E_k^{(0)}}\,\psi_k^{(0)}
+\sum_{\substack{n'\in S\\n'\ne n}}c_{n'}^{(1)}\psi_{n'}^{(0)}.
}
$$

### 求二级能移并处理一级仍简并的情形

取 $k=n$ 的投影方程中的二次项，有

$$
E_n^{(2)}+E_n^{(1)}c_n^{(1)}
=V_{nn}c_n^{(1)}+\sum_{k\notin S}V_{nk}c_k^{(1)}.
$$

由 $E_n^{(1)}=V_{nn}$，含 $c_n^{(1)}$ 的两项相消，因而

$$
\boxed{
E_n^{(2)}
=\sum_{k\notin S}\frac{V_{nk}V_{kn}}{E_0-E_k^{(0)}}
=\sum_{k\notin S}\frac{|V_{kn}|^2}{E_0-E_k^{(0)}}.
}
$$

求和略去整个零级简并空间。两次微扰矩阵元相乘再除以能量差，量纲为能量。一级波函数修正的适用性还要求实际的混合系数 $\lambda c_k^{(1)}$ 足够小。特别是，简并空间内若有两支的一级能移十分接近，二级诱导的耦合也必须比它们实际的一级间隔小，才能把这种混合当作小修正。

若 $S$ 内仍有一组态具有同一个一级能移 $v$，记其指标集合为 $T$。这时应允许零级波函数在 $T$ 内有任意系数 $a_b$，即 $\psi^{(0)}=\sum_{b\in T}a_b\psi_b^{(0)}$。对 $k\notin S$ 的一级方程给出 $c_k^{(1)}=\sum_{b\in T}V_{kb}a_b/(E_0-E_k^{(0)})$。将它代入投影到 $a\in T$ 的二级方程，因一级能移都为 $v$，所有含 $v c_a^{(1)}$ 的项相消，得到

$$
\sum_{b\in T}W_{ab}a_b=E^{(2)}a_a,\qquad
W_{ab}=\sum_{k\notin S}\frac{V_{ak}V_{kb}}{E_0-E_k^{(0)}}.
$$

因此应先在 $T$ 内对角化 $W$，用其本征矢确定零级组合，用其本征值确定二级能移。同一 $T$ 内的一级波函数混合系数在二级方程中已经消去，需要由更高阶方程确定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We shall suppose that the correct functions in the zeroth approximation are chosen as the functions $\psi_{n}^{(0)}$ . The matrix $V_{mn}$ defined with respect to these is clearly diagonal

with respect to the suffixes $n, n'$ (belonging to the same group of functions of a degenerate level), and the diagonal elements $V_{nn}, V_{nn'}$ are equal to the corresponding corrections $E_n^{(1)}, E_n^{(1)}, \ldots$ in the first approximation.

Let us consider a perturbation of the eigenfunction $\psi_n^{(0)}$ , so that in the zeroth approximation $E = E_n^{(0)}, c_n^{(0)} = 1, c_m^{(0)} = 0$ for $m \neq n$ . In the first approximation $E = E_n^{(0)} + V_{nn}$ , $c_n = 1 + c_n^{(1)}, c_m = c_m^{(1)}$ . We write out from the system (38.4) the equation with $k \neq n, n', \ldots$ , retaining in it terms of the first order:

$$
(E _ {n} ^ {0} - E _ {k} ^ {(0)}) c _ {k} ^ {(1)} = V _ {k n} c _ {n} ^ {(0)} = V _ {k n},
$$

whence

$$
c _ {k} ^ {(1)} = V _ {k n} / (E _ {n} ^ {(0)} - E _ {k} ^ {(0)}) \text { for } k \neq n, n ^ {\prime},..\tag{1}
$$

Next we write out the equation with $k = n'$ , retaining in it terms of the second order:

$$
E _ {n} ^ {(1)} c _ {n}. ^ {(1)} = V _ {n ^ {\prime} n ^ {\prime}} c _ {n}. ^ {(1)} + \sum_ {m} ^ {\prime} V _ {n ^ {\prime} m} c _ {m} ^ {(1)}
$$

(the terms with $m = n, n', \ldots$ are omitted in the sum over $m$ ). Substituting $E_n^{(1)} = V_{nn}$ and the expression (1) for $c_m^{(1)}$ , we obtain for $n' \neq n$

$$
c _ {n} ^ {(1)} = \frac {1}{V _ {n n} - V _ {n ^ {\prime} n ^ {\prime}}} \sum_ {m} ^ {\prime} \frac {V _ {n ^ {\prime} m} V _ {m n}}{E _ {n} ^ {(0)} - E _ {m} ^ {(0)}}\tag{2}
$$

(In this approximation the coefficient $c_n^{(1)}$ is zero.) Formulae (1) and (2) determine the correction $\psi_m^{(1)} = \sum c_m^{(1)}\psi_m^{(0)}$ to the eigenfunctions in the first approximation.†

Finally, writing out the second-order terms in equation (38.4) with k = n, we obtain for the second-order corrections to the energy the formula

$$
E _ {n} ^ {(2)} = \sum_ {m} ^ {\prime} \frac {V _ {n m} V _ {m n}}{E _ {n} ^ {(0)} - E _ {m} ^ {(0)}},\tag{3}
$$

which is formally identical with (38.10).

[Source: Quantum Mechanics, §39, Problem 2, English PDF pp. 154–155.]

---
