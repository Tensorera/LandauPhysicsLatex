## 题面

> [中文第 3 卷 · §75 · 第 1 题 · 原书 PDF 第 274 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s75-problems.tex) / [英文第 3 卷 · §75 · 第 1 题 · 原书 PDF 第 297 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s75-problems.tex)

在同一原子谱项的不同精细结构组分中，轨道角动量 $L$ 和自旋 $S$ 固定，总角动量 $J$ 不同。求各组分的电四极矩算符之间的关系。

## 解答

### 解题思路

电四极矩只作用在轨道自由度上。先在固定 $L$ 的空间中把它写成由 $\hat{\boldsymbol L}$ 构成的二阶张量，再投影到固定 $J$ 的组分。投影后的张量形式由旋转对称性确定，用两个 $\hat{\boldsymbol J}$ 收缩就能求出比例系数。

### 固定角动量空间中的四极矩

角动量算符以 $\hbar$ 为单位，因而 $\hat{\boldsymbol K}^{2}$ 的本征值为 $K(K+1)$。对 $\hat{\boldsymbol K}=\hat{\boldsymbol L}$ 或 $\hat{\boldsymbol J}$，定义对称无迹张量

$$
\hat T_{ik}(\boldsymbol K)
=\hat K_i\hat K_k+\hat K_k\hat K_i
-\frac{2}{3}\delta_{ik}\hat{\boldsymbol K}^{2}.
$$

在固定 $K$ 的角动量多重态内，二阶不可约张量的矩阵元只有一个独立的比例系数。定义 $Q_K=\langle K,K|\hat Q_{zz}|K,K\rangle$，即量子化轴上最大投影态的四极矩。因为该态中

$$
\langle \hat T_{zz}(\boldsymbol K)\rangle
=2K^2-\frac{2}{3}K(K+1)
=\frac{2}{3}K(2K-1),
$$

所以对 $K\geq 1$，四极矩算符在该多重态内写成

$$
\hat Q_{ik}^{(K)}
=\frac{3Q_K}{2K(2K-1)}\hat T_{ik}(\boldsymbol K).
$$

这一步也确定了轨道表达式的分母应为 $2L(2L-1)$。英文材料中的 $2L(L-1)$ 无法给出上述归一化，并且会使 $L=1$ 时的表达式错误地发散。

设 $P_J$ 投影到给定 $L,S$ 谱项中固定 $J$ 的全部 $M_J$ 态。由于电四极矩与自旋无关，有

$$
\frac{3Q_J}{2J(2J-1)}\hat T_{ik}(\boldsymbol J)
=\frac{3Q_L}{2L(2L-1)}P_J\hat T_{ik}(\boldsymbol L)P_J.
$$

左边的算符在 $J$ 子空间内作用。这里保留了所有 $M_J$ 态之间的矩阵元。

### 收缩求取比例系数

对上式左乘 $\hat J_i$、右乘 $\hat J_k$，并对 $i,k$ 求和。$\hat J_i$ 保持 $J$ 不变，因此可先计算收缩，再限制到 $J$ 子空间。记

$$
\hat X=\hat{\boldsymbol J}\cdot\hat{\boldsymbol L},
\qquad
X=\frac{J(J+1)+L(L+1)-S(S+1)}{2}.
$$

第二式是 $\hat X$ 在该子空间的本征值，来自 $\hat{\boldsymbol S}=\hat{\boldsymbol J}-\hat{\boldsymbol L}$。按重复指标求和，有 $\hat J_i\hat L_i\hat L_k\hat J_k=\hat X^2$。为处理交换后的乘积，使用

$$
[\hat L_i,\hat L_k]=\mathrm{i}\epsilon_{ikm}\hat L_m,
\qquad
[\hat J_i,\hat L_m]=\mathrm{i}\epsilon_{imn}\hat L_n.
$$

由此得到

$$
\begin{aligned}
\hat J_i\hat L_k\hat L_i\hat J_k
&=\hat X^2-\mathrm{i}\epsilon_{ikm}\hat J_i\hat L_m\hat J_k,\\
\epsilon_{ikm}\hat J_i\hat L_m\hat J_k
&=\epsilon_{ikm}\hat J_i\hat J_k\hat L_m
+\mathrm{i}\epsilon_{ikm}\epsilon_{mkn}\hat J_i\hat L_n\\
&=\mathrm{i}\hat X-2\mathrm{i}\hat X
=-\mathrm{i}\hat X.
\end{aligned}
$$

因此交换后的乘积为 $\hat X^2-\hat X$。记 $u=J(J+1)$、$v=L(L+1)$，轨道张量的收缩值为 $2X^2-X-\frac23uv$。在同一收缩恒等式中取轨道算符为 $\hat{\boldsymbol J}$，即令 $X=u$、$v=u$，得到总角动量张量的收缩值

$$
2u^2-u-\frac{2}{3}u^2
=\frac{u}{3}(2J-1)(2J+3).
$$

代回投影等式，得到各精细结构组分的关系

$$
\boxed{
Q_J=Q_L
\frac{3X(2X-1)-2J(J+1)L(L+1)}
{(J+1)(2J+3)L(2L-1)}
}.
$$

把这个 $Q_J$ 代入 $\hat Q_{ik}^{(J)}$ 即得该组分的四极矩算符。$L=0$ 时轨道子空间内没有二阶张量，所有组分的四极矩均为零。$J=0$ 或 $J=\frac12$ 时，二阶张量在该 $J$ 子空间内的矩阵元也全部为零，应直接取 $\hat Q_{ik}^{(J)}=0$。

### 自旋为二分之一的情形

当 $S=\frac12$、$L\geq1$ 时，两组分分别有 $X=L(J+1)$ 和 $X=J(L+1)$。代入得

$$
\boxed{
\begin{aligned}
J=L+\frac12\quad &\Longrightarrow\quad Q_J=Q_L,\\
J=L-\frac12\quad &\Longrightarrow\quad
Q_J=Q_L\frac{(L-1)(2L+3)}{L(2L+1)}.
\end{aligned}
}
$$

第一式也可直接从最大投影态看出。$J=L+S$、$M_J=J$ 的态恰为 $M_L=L$ 与 $M_S=S$ 的直积态，轨道四极矩的期望值仍是 $Q_L$。第二式在 $L=1$ 时给出 $Q_{1/2}=0$，符合角动量选择定则。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In states with given values of $L$ and $S$ , the operator of the quadrupole moment, a purely orbital quantity, depends only on the operator $\dot{L}$ , and so is given by the same formula (75.2) with $\dot{J}$ replaced by $\dot{L}$ and with a different constant $Q$ . The operator (75.2) is obtained by a further averaging over the state with a given value of $J$ :

$$
\begin{array}{r l} \hat {Q} _ {i k} & = \frac {3 Q _ {J}}{2 J (2 J - 1)} [ \hat {J} _ {i} \hat {J} _ {k} + \hat {J} _ {k} \hat {J} _ {i} - \frac {2}{3} J (J + 1) \delta_ {i k} ] \\ & = \frac {3 Q _ {L}}{2 L (L - 1)} [ \overline {{L _ {i} L _ {k}}} + \overline {{L _ {k} L _ {i}}} - \frac {2}{3} L (L + 1) \delta_ {i k} ]. \end{array}\tag{1}
$$

It is required to find the relation between the coefficients $Q_{J}$ and $Q_{L}$ . To do so, we multiply equation (1) on the left by $\hat{J}_{i}$ and on the right by $\hat{J}_{k}$ , sum over i and k, and take the eigenvalues of the diagonal operators. We have

where, by (31.4),

$$
\begin{array}{c} \hat {J} _ {t} \hat {L} _ {t} \hat {L} _ {k} \hat {J} _ {k} = (\mathbf {J}. \mathbf {L}) ^ {2}, \\ 2 \mathbf {J}. \mathbf {L} = J (J + 1) + L (L + 1) - S (S + 1). \end{array}
$$

The product $\hat{J}_i\hat{L}_k\hat{L}_i\hat{J}_k$ can be transformed by means of the formulae

$$
\{\tilde {L} _ {i} \tilde {L} _ {k} \} = i e _ {i k l} \tilde {L} _ {l}, \quad \{\tilde {J} _ {i} \tilde {L} _ {l} \} = i e _ {i l m} \tilde {L} _ {m},
$$

as in §29, Problem; the result is

Similarly

$$
\begin{array}{r l} & {\hat {J} _ {i} \hat {L} _ {k} \hat {L} _ {i} \hat {J} _ {k} = (\mathbf {J}. \mathbf {L}) ^ {2} - \mathbf {J}. \mathbf {L}.} \\ & {\hat {J} _ {i} \hat {J} _ {i} \hat {J} _ {k} \hat {J} _ {k} = (\mathbf {J} ^ {2}) ^ {2},} \\ & {\hat {J} _ {i} \hat {J} _ {k} \hat {J} _ {i} \hat {J} _ {k} = \mathbf {J} ^ {2} (\mathbf {J} ^ {2} - 1).} \end{array}
$$

Thus we obtain from (1) the relation

$$
Q _ {J} = Q _ {L} \frac {3 \mathrm{J.L} (2 \mathrm{J.L} - 1) - 2 J (J + 1) L (L + 1)}{(J + 1) (2 J + 3) L (2 L - 1)}.\tag{2}
$$

In particular, for $S = \frac{1}{2}$ this formula gives

$$
Q _ {J} = Q _ {L} \quad \text {   for   } J = L + \frac {1}{2},
$$

$$
Q _ {J} = Q _ {L} \frac {(L - 1) (2 L + 3)}{L (2 L + 1)} \quad \text { for } J = L - \frac {1}{2}.\tag{3}
$$

[Source: Quantum Mechanics, §75, Problem 1, English PDF p. 297.]

---
