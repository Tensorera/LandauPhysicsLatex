## 题面

> [中文第 2 卷 · §92 · 第 1 题 · 原书 PDF 第 311 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s92-problems.tex) / [英文第 2 卷 · §92 · 第 1 题 · 原书 PDF 第 275 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s92-problems.tex)

用三维空间的二阶里奇张量 $P_{\alpha\beta}$ 和度规 $\gamma_{\alpha\beta}$ 表示曲率张量 $P_{\alpha\beta\gamma\delta}$。

## 解答

### 解题思路

曲率张量对每一对指标反对称，并且交换两对指标时对称。三维中只有三个独立的反对称指标对，因此可以先用一个对称二阶张量和度规构造具有这些对称性的表达式，再通过里奇缩并解出其中的未知张量。

### 构造并缩并

令 $A_{\alpha\beta}=A_{\beta\alpha}$，考虑下列具有曲率张量代数对称性的组合：

$$
Q_{\alpha\beta\gamma\delta}
=A_{\alpha\gamma}\gamma_{\beta\delta}
 -A_{\alpha\delta}\gamma_{\beta\gamma}
 +A_{\beta\delta}\gamma_{\alpha\gamma}
 -A_{\beta\gamma}\gamma_{\alpha\delta}.
$$

定义 $P_{\beta\delta}=\gamma^{\alpha\gamma}P_{\alpha\beta\gamma\delta}$ 和标量曲率 $P=\gamma^{\beta\delta}P_{\beta\delta}$，并记 $A=\gamma^{\alpha\gamma}A_{\alpha\gamma}$。对 $Q$ 作相同缩并，四项分别给出

$$
\gamma^{\alpha\gamma}Q_{\alpha\beta\gamma\delta}
=A\gamma_{\beta\delta}-A_{\beta\delta}
 +3A_{\beta\delta}-A_{\beta\delta}
=A\gamma_{\beta\delta}+A_{\beta\delta}.
$$

令该式等于 $P_{\beta\delta}$，取迹便有 $P=4A$，从而

$$
A_{\alpha\beta}=P_{\alpha\beta}-\frac{P}{4}\gamma_{\alpha\beta}.
$$

三维中可以将任一具有上述对称性的四指标张量写成以反对称对 $(12),(23),(31)$ 为行列指标的对称 $3\times 3$ 矩阵，至多有六个独立分量。上述构造对任意六分量的对称 $P_{\alpha\beta}$ 都能给出相应的 $Q$，所以里奇缩并在这个空间内是可逆的，$Q$ 即为所求曲率张量。

### 曲率张量的表达式

代入 $A_{\alpha\beta}$ 后，得到

$$
\boxed{
\begin{aligned}
P_{\alpha\beta\gamma\delta}
={}&P_{\alpha\gamma}\gamma_{\beta\delta}
   -P_{\alpha\delta}\gamma_{\beta\gamma}
   +P_{\beta\delta}\gamma_{\alpha\gamma}
   -P_{\beta\gamma}\gamma_{\alpha\delta}\\
&+\frac{P}{2}
  \bigl(\gamma_{\alpha\delta}\gamma_{\beta\gamma}
       -\gamma_{\alpha\gamma}\gamma_{\beta\delta}\bigr).
\end{aligned}}
$$

例如，若 $P_{\alpha\beta}=2K\gamma_{\alpha\beta}$，则 $P=6K$，上式化为 $K(\gamma_{\alpha\gamma}\gamma_{\beta\delta}-\gamma_{\alpha\delta}\gamma_{\beta\gamma})$，正是这一符号约定下截面曲率为 $K$ 的表达式。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We look for $P_{\alpha \beta \gamma \delta}$ in the form

$$
P _ {\alpha \beta \gamma \delta} = A _ {\alpha \gamma} \gamma_ {\beta \delta} - A _ {\alpha \delta} \gamma_ {\beta \gamma} + A _ {\beta \delta} \gamma_ {\alpha \gamma} - A _ {\beta \gamma} \gamma_ {\alpha \delta},
$$

which satisfies the symmetry conditions; here $A_{\alpha \beta}$ is some symmetric tensor whose relation to $P_{\alpha \beta}$ is determined by contracting the expression we have written on the indices $a$ and $\gamma$ . We thus find:

$$
P _ {\alpha \beta} = A \gamma_ {\alpha \beta} + A _ {\alpha \beta}, \quad A _ {\alpha \beta} = P _ {\alpha \beta} - \frac {1}{4} P \gamma_ {\alpha \beta},
$$

and finally,

$$
P _ {\alpha \beta \gamma \delta} = P _ {\alpha \gamma} \gamma_ {\beta \delta} - P _ {\alpha \delta} \gamma_ {\beta \gamma} + P _ {\beta \delta} \gamma_ {\alpha \gamma} - P _ {\beta \gamma} \gamma_ {\alpha \delta} + \frac {P}{2} (\gamma_ {\alpha \delta} \gamma_ {\beta \gamma} - \gamma_ {\alpha \gamma} \gamma_ {\beta \delta}).
$$

[Source: The Classical Theory of Fields, §92, Problem 1, English PDF pp. 275–276.]

---
