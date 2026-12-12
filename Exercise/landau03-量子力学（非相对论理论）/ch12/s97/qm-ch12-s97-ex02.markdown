## 题面

> [中文第 3 卷 · §97 · 第 2 题 · 原书 PDF 第 365 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch12-ex-s97-problems.tex) / [英文第 3 卷 · §97 · 第 2 题 · 原书 PDF 第 402 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch12-ex-s97-problems.tex)

当系统具有 $D_{3d}$ 对称性时，分别求电偶极矩 $\mathbf d$ 和磁偶极矩 $\boldsymbol\mu$ 各分量的矩阵元选择定则。取 $z$ 轴沿三重旋转轴。

## 解答

### 解题思路

先用反演奇偶性区分电偶极矩和磁偶极矩，再用三重轴及垂直于它的二重轴区分轴向、横向分量。求出不同能级间的直积规则后，对同一能级再施加时间反演条件。

### 各分量的表示与不同能级间的跃迁

$D_{3d}$ 可由正旋转子群 $D_3$ 和反演构成，$g$、$u$ 分别表示反演偶、反演奇。电偶极矩是极矢量，反演下变号。磁偶极矩是轴矢量，反演下不变。二者的横向分量各组成一个二维表示，轴向分量在绕垂直于 $z$ 轴的二重轴旋转时变号。因此各组分量按下列表示变换

$$
(d_x,d_y)\sim E_u,\qquad d_z\sim A_{2u},\qquad
(\mu_x,\mu_y)\sim E_g,\qquad \mu_z\sim A_{2g}.
$$

其中 $\sim$ 表示“按该表示变换”。特别是 $d_z$ 的下标为 $2u$，由二重旋转下的负号和反演下的负号共同确定。

对算符分量所属的表示 $\Gamma_T$，允许的末态表示必须出现在 $\Gamma_T\otimes\Gamma_i$ 中。在 $D_3$ 部分，用到

$$
\begin{aligned}
A_1\otimes\Gamma&=\Gamma,& A_2\otimes A_2&=A_1,\\
A_2\otimes E&=E,& E\otimes E&=A_1\oplus A_2\oplus E.
\end{aligned}
$$

最后一式中，二维表示的对称平方分为迹 $A_1$ 和无迹部分 $E$，反对称平方按行列式变换，给出 $A_2$。再将反演奇偶性相乘，其中 $u\otimes u=g$、$g\otimes u=u$、$g\otimes g=g$。例如 $E_u\otimes E_g=A_{1u}\oplus A_{2u}\oplus E_u$，而 $A_{2u}\otimes A_{2g}=A_{1u}$。由这些规则得到全部允许的不同能级跃迁

| 分量 | 允许的能级类型 |
|---|---|
| $d_x,d_y$ | $E_u\leftrightarrow A_{1g},A_{2g},E_g$；$E_g\leftrightarrow A_{1u},A_{2u}$ |
| $d_z$ | $A_{1g}\leftrightarrow A_{2u}$；$A_{2g}\leftrightarrow A_{1u}$；$E_g\leftrightarrow E_u$ |
| $\mu_x,\mu_y$ | $E_g\leftrightarrow A_{1g},A_{2g},E_g$；$E_u\leftrightarrow A_{1u},A_{2u},E_u$ |
| $\mu_z$ | $A_{1g}\leftrightarrow A_{2g}$；$A_{1u}\leftrightarrow A_{2u}$；$E_g\leftrightarrow E_g$；$E_u\leftrightarrow E_u$ |

### 同一能级内的矩阵元

对于单个不可约表示所描述的能级，在时间反演不变且可选取实基底的条件下，电偶极矩取对称平方，磁偶极矩取反对称平方。任一一维表示的对称平方均为 $A_{1g}$，反对称平方为零。对任意 $\pi=g,u$，有

$$
\operatorname{Sym}^2 E_\pi=A_{1g}\oplus E_g,\qquad
\wedge^2E_\pi=A_{2g}.
$$

因此同一能级内的电偶极矩所有分量均为零，这也直接来自电偶极矩的反演奇性。磁矩中只有 $\mu_z$ 所属的 $A_{2g}$ 出现在反对称平方里，所以只有 $E_g$ 或 $E_u$ 简并能级内部允许 $\mu_z$ 的能量对角矩阵元。$\mu_x$ 和 $\mu_y$ 的能量对角块均为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The vectors d and $\mu$ have different transformation laws in the group $D_{3d}$ :

$$
\begin{array}{l l} d _ {x}, d _ {y} \sim E _ {u}, & d _ {z} \sim A _ {2 u}, \\ \mu_ {x}, \mu_ {y} \sim E _ {g}, & \mu_ {z} \sim A _ {2 g}; \end{array}
$$

here and in the Problems below, the symbol $\sim$ stands for the words "is transformed by the representation". We have

(3)

Hence the non-diagonal matrix elements of $d_x$ , $d_y$ are non-zero for the transitions $E_n \leftrightarrow A_{1g}$ , $A_{2g}$ , $E_g$ ; $E_g \leftrightarrow A_{1u}$ , $A_{2u}$ , $E_u$ . In the same way we find the selection rules

$$
\begin{array}{l l} \text { for } d _ {z}: & A _ {1 g} \leftrightarrow A _ {2 u}; A _ {2 g} \leftrightarrow A _ {1 u}; E _ {g} \leftrightarrow E _ {u}; \\ \text { for } \mu_ {s}, \mu_ {y}: & E _ {g} \leftrightarrow A _ {1 g}, A _ {2 g}, E _ {g}; E _ {u} \leftrightarrow A _ {1 u}, A _ {2 u}, E _ {u}; \\ \text { for } \mu_ {z}: & A _ {1 g} \leftrightarrow A _ {2 g}; A _ {1 u} \leftrightarrow A _ {2 u}; E _ {g} \leftrightarrow E _ {g}; E _ {u} \leftrightarrow E _ {u}. \end{array}
$$

The symmetric and antisymmetric products of the irreducible representations of the group $D_{3d}$ are

$$
\begin{array}{l} \left[ A _ {1 g ^ {2}} \right] = \left[ A _ {1 u ^ {2}} \right] = \left[ A _ {2 g ^ {2}} \right] = \left[ A _ {2 u ^ {2}} \right] = A _ {1 g}, \\ \left[ E _ {g ^ {2}} \right] = \left[ E _ {u ^ {2}} \right] = E _ {g} + A _ {1 g}, \quad \left\{E _ {g ^ {2}} \right\} = \left\{E _ {u ^ {2}} \right\} = A _ {2 g}. \end{array}\tag{4}
$$

Hence we see that there are no diagonal (with respect to energy) matrix elements for any of the components d; for the vector $\mu$ , there are diagonal matrix elements of $\mu_{z}$ for transitions between states belonging to a degenerate level of the type $E_{y}$ or $E_{v}$ .

[Source: Quantum Mechanics, §97, Problem 2, English PDF p. 402.]

---
