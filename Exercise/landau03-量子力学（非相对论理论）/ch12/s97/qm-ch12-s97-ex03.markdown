## 题面

> [中文第 3 卷 · §97 · 第 3 题 · 原书 PDF 第 366 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch12-ex-s97-problems.tex) / [英文第 3 卷 · §97 · 第 3 题 · 原书 PDF 第 402 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch12-ex-s97-problems.tex)

当系统具有正八面体旋转群 $O$ 的对称性时，求电四极矩张量 $Q_{ik}$ 的矩阵元选择定则。

## 解答

### 解题思路

先分清张量分量的指标与矩阵元的能级指标。对称无迹张量的非对角分量和对角分量在八面体旋转下各自封闭，先确定这两组分量的表示，再用直积和时间反演条件判断能级之间及能级内部的矩阵元。

### 四极矩分量的表示

电四极矩是对称无迹张量，满足 $Q_{ik}=Q_{ki}$ 和 $Q_{xx}+Q_{yy}+Q_{zz}=0$。取坐标轴沿立方体的三个四重轴，旋转只会带符号地置换坐标轴。因此 $(Q_{xy},Q_{xz},Q_{yz})$ 构成封闭的三维空间。绕 $z$ 轴旋转 $90^\circ$ 时，$Q_{xy}$ 变号，$Q_{xz}$ 和 $Q_{yz}$ 带符号地互换，这一空间的特征标为 $-1$。在 $O$ 群的两个三维表示中，$F_2$ 在此类旋转的特征标为 $-1$，故

$$
(Q_{xy},Q_{xz},Q_{yz})\sim F_2.
$$

三个对角分量在旋转下相互置换。扣除迹后，剩下一个二维空间。绕体对角线旋转 $120^\circ$ 时，$Q_{xx},Q_{yy},Q_{zz}$ 循环置换。令 $\epsilon=e^{2\pi\mathrm i/3}$，可取这个空间的基为

$$
Q_{xx}+\epsilon Q_{yy}+\epsilon^2Q_{zz},
\qquad
Q_{xx}+\epsilon^2Q_{yy}+\epsilon Q_{zz}.
$$

两基矢在循环置换下分别获得互为共轭的非平凡相位，构成二维表示 $E$。

### 不同能级间的选择定则

对算符分量所属的表示 $\Gamma_Q$，末态表示 $\Gamma_f$ 必须出现在 $\Gamma_Q\otimes\Gamma_i$ 中。利用 $F_2=A_2\otimes F_1$，且乘以 $A_2$ 会交换 $A_1$ 与 $A_2$、交换 $F_1$ 与 $F_2$ 并保持 $E$，由第 1 题的矢量直积可得

$$
\begin{aligned}
F_2\otimes A_1&=F_2,& F_2\otimes A_2&=F_1,\\
F_2\otimes E&=F_1\oplus F_2,\\
F_2\otimes F_1&=A_2\oplus E\oplus F_1\oplus F_2,\\
F_2\otimes F_2&=A_1\oplus E\oplus F_1\oplus F_2.
\end{aligned}
$$

对 $E$ 型分量，$E\otimes E$ 的特征标为 $(4,1,4,0,0)$，即 $A_1$、$A_2$、$E$ 的特征标之和。其余直积由 $A_2\otimes E=E$ 及 $E\otimes F_1=F_1\oplus F_2$ 得到

$$
\begin{aligned}
E\otimes A_1&=E,& E\otimes A_2&=E,\\
E\otimes E&=A_1\oplus A_2\oplus E,\\
E\otimes F_1&=F_1\oplus F_2,& E\otimes F_2&=F_1\oplus F_2.
\end{aligned}
$$

由此可列出所有不同能级之间对称性允许的矩阵元

| 张量分量 | 允许的能级类型 |
|---|---|
| $Q_{xy},Q_{xz},Q_{yz}$ | $F_1\leftrightarrow A_2,E,F_1,F_2$；$F_2\leftrightarrow A_1,E,F_2$ |
| $Q_{xx},Q_{yy},Q_{zz}$ | $E\leftrightarrow A_1,A_2,E$；$F_1\leftrightarrow F_1,F_2$；$F_2\leftrightarrow F_2$ |

### 同一能级内的选择定则

电四极矩在时间反演下不变。因此，在可取实基底且由单个不可约表示描述的能级内，要在 $\operatorname{Sym}^2\Gamma$ 中寻找算符表示。由第 1 题的对称平方分解，

$$
\begin{aligned}
\operatorname{Sym}^2 A_1&=\operatorname{Sym}^2 A_2=A_1,\\
\operatorname{Sym}^2 E&=A_1\oplus E,\\
\operatorname{Sym}^2 F_1&=\operatorname{Sym}^2 F_2=A_1\oplus E\oplus F_2.
\end{aligned}
$$

所以，$Q_{xy},Q_{xz},Q_{yz}$ 的能量对角矩阵元只在 $F_1$、$F_2$ 型能级中允许。$Q_{xx},Q_{yy},Q_{zz}$ 的能量对角矩阵元在 $E$、$F_1$、$F_2$ 型能级中允许，并且三个对角分量的矩阵元之和为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The components of the tensor $Q_{it}$ (a symmetrical tensor with the sum $Q_{it}$ equal to zero) with respect to group $O$ are transformed by the laws

$$
\begin{array}{r l} {Q _ {x y}, Q _ {x z}, Q _ {y z} {\sim} F _ {2},} & {Q _ {x z} + \epsilon Q _ {y y} + \epsilon^ {2} Q _ {z z}, Q _ {x x} + \epsilon^ {2} Q _ {y y} + \epsilon Q _ {z z} {\sim} E} \\ & {(\epsilon = e ^ {2 \pi i / 3}).} \end{array}
$$

Decomposing the direct products of $F_{2}$ and E with all the representations of the group, we find the selection rules for the non-diagonal matrix elements:

$$
\begin{array}{l l} \text { for } Q _ {x y}, Q _ {x z}, Q _ {y z}: & F _ {1} \leftrightarrow A _ {2}, E, F _ {1}, F _ {2}; F _ {2} \leftrightarrow A _ {1}, E, F _ {1}, F _ {2}; \\ \text { for } Q _ {x x}, Q _ {y y}, Q _ {z z}: & E \leftrightarrow A _ {1}, A _ {2}, E; F _ {1} \leftrightarrow F _ {1}, F _ {2}; F _ {2} \leftrightarrow F _ {2}. \end{array}
$$

The diagonal matrix elements exist (as we see from (2)) in the following states:

$$
\begin{array}{l l} \text { for } Q _ {x y}, Q _ {x z}, Q _ {y z}: & F _ {1}, F _ {2}, \\ \text { for } Q _ {x x}, Q _ {y y}, Q _ {z z}: & E, F _ {1}, F _ {2}. \end{array}
$$

[Source: Quantum Mechanics, §97, Problem 3, English PDF p. 402.]

---
