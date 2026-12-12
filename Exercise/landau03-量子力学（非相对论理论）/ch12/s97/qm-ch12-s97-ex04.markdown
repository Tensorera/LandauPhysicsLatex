## 题面

> [中文第 3 卷 · §97 · 第 4 题 · 原书 PDF 第 366 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch12-ex-s97-problems.tex) / [英文第 3 卷 · §97 · 第 4 题 · 原书 PDF 第 402 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch12-ex-s97-problems.tex)

系统具有 $D_{3d}$ 对称性。取 $z$ 轴沿三重轴，求电四极矩张量 $Q_{ik}$ 各分量的矩阵元选择定则，包括不同能级之间的矩阵元和同一能级内的矩阵元。

## 解答

### 解题思路

先把对称无迹张量的五个独立分量按 $D_{3d}$ 的不可约表示分组。再将算符分量的表示与初态表示作直积，看其中是否含有末态表示。对同一简并能级内的矩阵元，还可用电四极矩的时间反演性质确定应考察哪一部分张量积。

### 四极矩分量的对称性

电四极矩是对称无迹的二阶极张量，反演时两个坐标因子同时变号，因此各分量均为偶宇称。$Q_{zz}$ 在群的各操作下不变，属于 $A_{1g}$。其余四个独立分量组成两对。绕 $z$ 轴转过 $\phi$ 时，$(Q_{xz},Q_{yz})$ 按角 $\phi$ 混合，$(Q_{xx}-Q_{yy},2Q_{xy})$ 按角 $2\phi$ 混合。对 $\phi=2\pi/3$，这两对的旋转特征标均为 $-1$，所以都属于二维表示 $E_g$。于是
$$
\begin{aligned}
Q_{zz}&\sim A_{1g},\\
(Q_{xx}-Q_{yy},2Q_{xy})&\sim E_g,\\
(Q_{xz},Q_{yz})&\sim E_g.
\end{aligned}
$$
由无迹条件还可得到
$$
Q_{xx}=-\frac12Q_{zz}+\frac12(Q_{xx}-Q_{yy}),\qquad
Q_{yy}=-\frac12Q_{zz}-\frac12(Q_{xx}-Q_{yy}).
$$
因此单独考察 $Q_{xx}$ 或 $Q_{yy}$ 时，要合并标量部分和 $E_g$ 部分的选择定则。

### 不同能级之间的矩阵元

设初态和末态的表示分别为 $\Gamma_i$ 和 $\Gamma_f$，算符分量的表示为 $\Gamma_Q$。矩阵元要由对称性允许，$\Gamma_f^*\otimes\Gamma_Q\otimes\Gamma_i$ 必须含有全对称表示 $A_{1g}$。等价地，$\Gamma_Q\otimes\Gamma_i$ 必须含有 $\Gamma_f$。

对于 $Q_{zz}$，$A_{1g}\otimes\Gamma_i=\Gamma_i$，所以只允许连接同一不可约表示的态。这些态可以属于不同能级。对于 $E_g$ 分量，用 $p=g,u$ 表示初态的宇称，有
$$
E_g\otimes A_{1p}=E_p,\qquad
E_g\otimes A_{2p}=E_p,\qquad
E_g\otimes E_p=A_{1p}\oplus A_{2p}\oplus E_p.
$$
前两个乘积仍是二维不可约表示。最后一个乘积的四个维度分别来自全对称双线性组合、反对称双线性组合和二维的对称无迹组合。允许的连接为
$$
E_g\longleftrightarrow A_{1g},\,A_{2g},\,E_g,\qquad
E_u\longleftrightarrow A_{1u},\,A_{2u},\,E_u.
$$
偶宇称的四极矩不能连接宇称相反的态。

### 同一能级内的矩阵元

在题中采用的单值表示下，对可取实基的能级，时间反演偶的厄米算符在该基中用实对称矩阵表示。对于由一个不可约表示构成的能级，应考察该表示的对称平方。任一一维表示 $A_{1p}$ 或 $A_{2p}$ 的对称平方都是 $A_{1g}$，而
$$
\operatorname{Sym}^2(E_g)=\operatorname{Sym}^2(E_u)
=A_{1g}\oplus E_g.
$$
所以 **$E_g$ 型四极矩分量只在 $E_g$ 或 $E_u$ 型能级内允许有矩阵元**。具体哪一个矩阵元非零，还取决于所选基和动力学。$Q_{zz}$ 的能级内矩阵元在所有这些不可约表示中都允许，且在每个不可约能级内正比于单位矩阵。原解末句中误录的两个态标记应为 $E_g$ 和 $E_u$，该句的限制适用于前文所说的 $E_g$ 型分量。$Q_{xx}$ 和 $Q_{yy}$ 所含的标量部分也允许在一维能级中有对角元。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The transformation laws of the components $Q_{ik}$ with respect to the group $D_{3d}$ are

$Q_{zz}$ behaves as a scalar. Decomposing the direct products of $E_g$ with all the representations of the group, we find the selection rules for the non-diagonal matrix elements of the remaining components $Q_{ik}$ :

$$
E _ {y} \mapsto A _ {1 g},   A _ {2 g},   E _ {g}; \quad E _ {u} \mapsto A _ {1 u},   A _ {2 u},   E _ {u}.
$$

The diagonal elements are non-zero (as we see from (+)) only for the states $E_{q}$ and $E_{u}$ .

[Source: Quantum Mechanics, §97, Problem 4, English PDF pp. 402–403.]

---
