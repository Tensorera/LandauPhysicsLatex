## 题面

> [中文第 3 卷 · §55 · 第 1 题 · 原书 PDF 第 203 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch08-ex-s55-problems.tex) / [英文第 3 卷 · §55 · 第 1 题 · 原书 PDF 第 219 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch08-ex-s55-problems.tex)

把标量算符 $a\mathbb 1+\mathbf b\cdot\hat{\boldsymbol\sigma}$ 的任意函数写成关于泡利矩阵的线性形式。其中 $a$ 为标量，$\mathbf b$ 为实矢量，$\mathbb 1$ 为二阶单位矩阵。

## 解答

### 解题思路

沿 $\mathbf b$ 方向选取量子化轴后，$\mathbf b\cdot\hat{\boldsymbol\sigma}$ 只有两个本征值。在这两个本征态上分别匹配函数值，就能确定线性表达式的两个系数。

### 在两个本征子空间上确定系数

记 $b=|\mathbf b|$。当 $b>0$ 时，取 $z$ 轴沿 $\mathbf b$，原算符即 $a\mathbb 1+b\hat\sigma_z$。由于 $\hat\sigma_z$ 的本征值为 $\pm1$，原算符的函数具有相同的本征态，其本征值分别为 $f(a+b)$ 和 $f(a-b)$。将函数写成 $A\mathbb 1+C\hat\sigma_z$，便有

$$
A+C=f(a+b),\qquad A-C=f(a-b).
$$

相加、相减，再用 $\hat\sigma_z=\mathbf b\cdot\hat{\boldsymbol\sigma}/b$ 恢复任意坐标轴，得到

$$
\begin{aligned}
f(a\mathbb 1+\mathbf b\cdot\hat{\boldsymbol\sigma})
&=A\mathbb 1+\mathbf B\cdot\hat{\boldsymbol\sigma},\\
A&=\frac{f(a+b)+f(a-b)}{2},\\
\mathbf B&=\frac{\mathbf b}{2b}\bigl[f(a+b)-f(a-b)\bigr].
\end{aligned}
$$

这个推导只要求 $f$ 在两个本征值上有定义。当 $\mathbf b=0$ 时，原算符为 $a\mathbb 1$，结果直接是 $f(a)\mathbb 1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. To determine the coefficients in the required formula $f(a + \mathbf{b}\cdot\hat{\boldsymbol{\sigma}}) = A + \mathbf{B}\cdot\hat{\boldsymbol{\sigma}}$ , we note that, when the $z$ -axis is taken in the direction of $b$ , the eigenvalues of the operator

$a + \mathbf{b} \cdot \hat{\boldsymbol{\sigma}}$ are $a \pm b$ , and the corresponding eigenvalues of the operator $f(a + \mathbf{b} \cdot \hat{\boldsymbol{\sigma}})$ are $f(a \pm b)$ . Hence we find $A = \frac{1}{2}[f(a + b) + f(a - b)], \mathbf{B} = (\mathbf{b}/2b)[f(a + b) - f(a - b)].$

[Source: Quantum Mechanics, §55, Problem 1, English PDF pp. 219–220.]

---
