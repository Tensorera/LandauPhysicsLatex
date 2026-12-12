## 题面

> [中文第 3 卷 · §76 · 第 2 题 · 原书 PDF 第 278 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s76-problems.tex) / [英文第 3 卷 · §76 · 第 2 题 · 原书 PDF 第 301 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s76-problems.tex)

求双重能级（自旋 $S=\frac12$）在任意强度的均匀静电场中的分裂。电场造成的分裂可以与双重组分的间隔相比，或超过这一间隔。采用上一题的二阶斯塔克算符，视该双重谱项与其他谱项为隔离的。

## 解答

### 解题思路

当斯塔克作用与自旋轨道作用相当时，两个不同 $J$ 的态可以混合。电场轴上的总角动量投影 $M=M_L+M_S$ 仍守恒，而 $S=\frac12$ 保证每个 $M$ 至多对应两个乘积态，因此可以逐块对角化。

### 写出各 $M$ 子空间的矩阵

取 $z$ 轴沿电场，角动量以 $\hbar$ 为单位。令 $A$ 为自旋轨道系数，$B=b\mathcal E^2$，其中 $b$ 是上一题的轨道张量极化率系数。总有效微扰为

$$
\hat V=C+A\hat{\boldsymbol S}\cdot\hat{\boldsymbol L}-B\hat L_z^2,
\qquad
C=-\frac12a\mathcal E^2+\frac{B}{3}L(L+1).
$$

$C$ 对整个双重谱项都相同，可先省去。将标积写成

$$
\hat{\boldsymbol S}\cdot\hat{\boldsymbol L}
=\hat S_z\hat L_z+\frac12(\hat S_+\hat L_-+\hat S_-\hat L_+).
$$

两个升降项各自保持 $M$ 不变。对 $|M|\leq L-\frac12$，可取基底

$$
|1\rangle=\left|M_L=M-\frac12,\ M_S=\frac12\right\rangle,
\qquad
|2\rangle=\left|M_L=M+\frac12,\ M_S=-\frac12\right\rangle.
$$

设 $K=L+\frac12$。两对角元来自 $A M_S M_L-BM_L^2$，非对角元中的轨道升降因子为 $\sqrt{L(L+1)-(M+\frac12)(M-\frac12)}=\sqrt{K^2-M^2}$，自旋升降因子为 $1$。因此

$$
V_M-CI=
\begin{pmatrix}
\frac A2(M-\frac12)-B(M-\frac12)^2
&\frac A2\sqrt{K^2-M^2}\\[3pt]
\frac A2\sqrt{K^2-M^2}
&-\frac A2(M+\frac12)-B(M+\frac12)^2
\end{pmatrix}.
$$

### 求两支能级和端点能级

矩阵两对角元的半和为 $-A/4-B/4-BM^2$，半差为 $(A/2+B)M$。根号中的判别式化为

$$
\left(\frac A2+B\right)^2 M^2+\frac{A^2}{4}(K^2-M^2)
=\frac{A^2}{4}K^2+B(B+A)M^2.
$$

对整个谱项统一略去能量常数 $C-A/4-B/4$，得到

$$
\boxed{
\Delta E_{M,\pm}
=-BM^2\pm\sqrt{\frac{A^2}{4}K^2+B(B+A)M^2},
\qquad |M|\leq L-\frac12
}.
$$

当 $|M|=K=L+\frac12$ 时，唯一的乘积态有 $M_L=\pm L$、$M_S=\pm\frac12$，两投影同号。此时 $V$ 的本征值直接为 $C+AL/2-BL^2$。采用相同的能量零点，得到

$$
\boxed{\Delta E_{\mathrm{端}}=\left(\frac A2+B\right)K-BK^2}.
$$

英文材料把单态条件写成了 $|M|=L-\frac12$，但在那个投影处两个乘积态都存在。真正的端点 $|M|=K$ 只有一态。把 $|M|=K$ 代入两支公式时，根号为 $K|A/2+B|$，只能保留给出 $K(A/2+B)$ 的一支。

各能量均只依赖 $|M|$。令 $\mathcal E=0$ 并恢复共同常数，可得 $J=L+\frac12$ 组分的能量移位 $AL/2$，以及 $J=L-\frac12$ 组分的移位 $-A(L+1)/2$，两者相差 $|A|(L+\frac12)$。这里电场强度相对于精细结构间隔可以任意，但仍须处于孤立谱项的二阶斯塔克近似有效的范围内。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If the splitting is not small in comparison with the interval between the components of the doublet, the perturbation from the electric field and the spin-orbit interaction must be taken into account simultaneously, i.e. the perturbation operator is the sum

$$
\hat {V} = A \hat {\mathbf {S}}. \hat {\mathbf {L}} - \frac {1}{2} \mathcal {E} ^ {2} \{a + 2 b [ \hat {L} _ {z ^ {2}} - \frac {1}{3} L (L + 1) ] \}
$$

(cf. (72.4) and Problem 1). Omitting the constant terms which do not affect the splitting, we can write this operator in the form

$$
\hat {V} = \frac {1}{2} A [ \hat {S} _ {+} \hat {L} _ {-} + \hat {S} _ {-} \hat {L} _ {+} + 2 \hat {S} _ {z} \hat {L} _ {z} ] - b \ell^ {2} \hat {L} _ {z} ^ {2}
$$

(see (29.11)). For each given value of $M \equiv M_J$ the eigenvalues of this operator are determined by the roots of the secular equation formed from its matrix elements with respect to the states $|M_L M_S\rangle = |M \mp \frac{1}{2}, \pm \frac{1}{2}\rangle$ . From formulae (27.12) we find

$$
\begin{array}{r l} & {\langle M - \frac {1}{2}, \frac {1}{2} | V | M - \frac {1}{2}, \frac {1}{2} \rangle = \frac {1}{2} A (M - \frac {1}{2}) - b \mathcal {E} ^ {2} (M - \frac {1}{2}) ^ {2},} \\ & {\langle M + \frac {1}{2}, - \frac {1}{2} | V, M + \frac {1}{2}, - \frac {1}{2} \rangle = - \frac {1}{2} A (M + \frac {1}{2}) - b \mathcal {E} ^ {2} (M + \frac {1}{2}) ^ {2},} \\ & {\langle M - \frac {1}{2}, \frac {1}{2} | V | M + \frac {1}{2}, - \frac {1}{2} \rangle = \frac {1}{2} A \sqrt {[ (L + M + \frac {1}{2}) (L - M + \frac {1}{2}) ]}.} \end{array}
$$

Thus (see §39, Problem 1) the level displacement is

$$
\Delta E = - b \mathcal {E} ^ {2}. M ^ {2} \pm \sqrt {[ \frac {1}{4} A ^ {2} (L + \frac {1}{2}) ^ {2} + b \mathcal {E} ^ {2} (b \mathcal {E} ^ {2} + A) M ^ {2}} ],\tag{1}
$$

where all terms which are the same for all components of the split doublet are omitted. This formula (with both signs of the root) applies to all levels with $|M| \leqslant L - \frac{1}{2}$ . For $|M| = L - \frac{1}{2}$ there is only one state $|M_L M_S\rangle$ , and the displacement of the level is given simply by the corresponding diagonal matrix element, i.e., with the same choice of the additive constant as in (1),

$$
\Delta E = (\frac {1}{2}. 1 + b \mathcal {E} ^ {2}) (L + \frac {1}{2}) - b \mathcal {E} ^ {2} (L + \frac {1}{2}) ^ {2}\tag{2}
$$

This is the same as the result obtained from formula (1) with only one sign of the root.

[Source: Quantum Mechanics, §76, Problem 2, English PDF p. 301.]

---
