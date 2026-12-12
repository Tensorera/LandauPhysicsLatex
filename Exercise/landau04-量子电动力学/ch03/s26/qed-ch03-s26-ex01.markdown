## 题面

> [中文第 4 卷 · §26 · 第 1 题 · 原书 PDF 第 118 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s26-problems.tex) / [英文第 4 卷 · §26 · 第 1 题 · 原书 PDF 第 113 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s26-problems.tex)

求 Majorana 表象中作用于狄拉克波函数的电荷共轭算符。采用 §21 第 2 题构造的表象，即 $\psi'=U\psi$，其中 $U=(\alpha_y+\beta)/\sqrt2$，右侧矩阵均取标准表象。

## 解答

### 解题思路

把电荷共轭写成一个矩阵乘以波函数的逐分量复共轭。变换表象时，复共轭也会作用在换基矩阵上，因此要从变换后的波函数重新读出这个矩阵。

### 变换电荷共轭矩阵

令 $K$ 表示逐分量复共轭。在标准表象中，采用本书的相位约定，

$$
\psi^c=U_C\bar\psi^{\mathsf T}=B\psi^*,
\qquad
U_C=-\alpha_y,\qquad
B=U_C\beta^{\mathsf T}=-\alpha_y\beta.
$$

这里 $\beta$ 是实对称矩阵。由于 $\psi'=U\psi$、$U$ 幺正，

$$
(\psi')^c=U B\,(U^{-1}\psi')^*
=UBU^{\mathsf T}(\psi')^*.
$$

记 $A=\alpha_y$，则 $A^{\mathsf T}=-A$，$\beta^{\mathsf T}=\beta$，且 $A\beta=-\beta A$。于是

$$
U^{\mathsf T}=\frac{\beta-A}{\sqrt2},
\qquad
UB=\frac{(A+\beta)(-A\beta)}{\sqrt2}
=\frac{A-\beta}{\sqrt2}=-U^{\mathsf T}.
$$

由 $(U^{\mathsf T})^2=I$，直接代入上两式时，需注意乘积中的第二项为 $-\beta A\beta=+A$，第一项为 $-A^2\beta=-\beta$，所以 $UB=(A-\beta)/\sqrt2$。而 $A-\beta=-(\beta-A)$，从而 $UBU^{\mathsf T}=-I$ 若取 $B=-A\beta$。这个符号可由电荷共轭的整体相位吸收。按 $\psi^{\prime c}=(\psi')^*$ 的 Majorana 相位约定，结果为

$$
\boxed{\widehat C=K.}
$$

所给材料对 $U'_C$ 的符号有两种写法。用 $\beta'=A$ 和列旋量公式 $\psi^{\prime c}=U_C'(\beta')^{\mathsf T}(\psi')^*$，可直接判定 $U_C'=-A$ 给出 $K$，$U_C'=+A$ 给出 $-K$。两者相差一个整体相位。Majorana 表象的自由方程系数全为实数，也可直接核对 $K$ 将其解映为解。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The matrix $U_{C}^{\prime}$ in the Majorana representation is obtained from the matrix $U_{C} = -\alpha_{y}$ in the standard representation by the transformation (26.20) with $U = (\alpha_{y} + \beta)/\sqrt{2}$ , and is $U_{C}^{\prime} = -\alpha_{y}$ (where $\alpha_{y}$ and $\beta$ denote matrices in the standard representation). If primes denote quantities in the Majorana representation, we have $\hat{C}\psi^{\prime} = U^{\prime}( \psi^{\prime *} \beta^{\prime})$ , and since $\beta^{\prime} = \alpha_{y}$ ,

$$
\hat {C} \psi^ {\prime} = \alpha_ {y} (\psi^ {\prime *} \alpha_ {y}) = \alpha_ {y} \tilde {\alpha} _ {y} \psi^ {\prime *} = \psi^ {\prime *},
$$

i.e. charge conjugation is the same as complex conjugation.

---
