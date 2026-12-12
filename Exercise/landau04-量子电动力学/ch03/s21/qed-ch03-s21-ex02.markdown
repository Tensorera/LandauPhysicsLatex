## 题面

> [中文第 4 卷 · §21 · 第 2 题 · 原书 PDF 第 100 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s21-problems.tex) / [英文第 4 卷 · §21 · 第 2 题 · 原书 PDF 第 94 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s21-problems.tex)

写出自由狄拉克方程的一种表象，使方程的所有系数均为实数（E. Majorana，1937）。采用自然单位 $c=\hbar=1$。

## 解答

### 解题思路

把时间导数的系数化为单位矩阵后，查看标准表象中哪两个系数含虚数。空间导数前需要实矩阵，质量项已有一个因子 $\mathrm i$，因此可设法交换 $\alpha_y$ 和 $\beta$。

### 构造表象变换

在标准表象中，

$$
\alpha_i=\begin{pmatrix}0&\sigma_i\\\sigma_i&0\end{pmatrix},
\qquad
\beta=\begin{pmatrix}I_2&0\\0&-I_2\end{pmatrix}.
$$

$\sigma_i$ 是泡利矩阵，其中只有 $\sigma_y$ 是纯虚矩阵。自由方程可以写成

$$
\left(I\partial_t+\alpha_x\partial_x+\alpha_y\partial_y
+\alpha_z\partial_z+\mathrm i m\beta\right)\psi=0.
$$

因此需处理的两个系数是纯虚的 $\alpha_y$ 和 $\mathrm i m\beta$。由于 $\alpha_y^2=\beta^2=I$ 且 $\{\alpha_y,\beta\}=0$，取

$$
U=\frac{\alpha_y+\beta}{\sqrt2}
$$

便有 $U^\dagger=U$、$U^2=I$。又因 $U\alpha_y=\beta U$、$U\beta=\alpha_y U$，相似变换恰好将 $\alpha_y$ 与 $\beta$ 互换。$\alpha_x,\alpha_z$ 则各自与 $U$ 反对易，相似变换后变号。

### 实系数的狄拉克方程

令 $\psi'=U\psi$。由于 $U$ 与时空坐标无关，可直接把它移过各偏导数，得到

$$
\boxed{
\left(I\partial_t-\alpha_x\partial_x+\beta\partial_y
-\alpha_z\partial_z+\mathrm i m\alpha_y\right)\psi'=0.
}
$$

式中的无撇矩阵均取标准表象的数值。$\alpha_x,\beta,\alpha_z$ 都是实矩阵，而 $\mathrm i\alpha_y$ 也是实矩阵，所以方程的每个系数都满足要求。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the standard representation, the only imaginary quantities in the equation

$$
\left(\frac {\partial}{\partial t} + \alpha_ {x} \frac {\partial}{\partial x} + \alpha_ {y} \frac {\partial}{\partial y} + \alpha_ {z} \frac {\partial}{\partial z} + i m \beta\right) \psi = 0
$$

are the matrices $\alpha_{y}$ and $i\beta$ . These may be eliminated by a transformation $\psi' = U\psi$ such that the imaginary matrix $\alpha_{y}$ and the real matrix $\beta$ are interchanged. This is achieved by putting

$$
U = \frac {1}{\sqrt {2}} (\alpha_ {\mathrm{y}} + \beta) = U ^ {- 1};
$$

then $\alpha_{x}^{\prime} = U\alpha_{x}U = -\alpha_{x},\alpha_{y}^{\prime} = \beta ,\alpha_{z}^{\prime} = -\alpha_{z},\beta^{\prime} = \alpha_{y}$ , and Dirac's equation becomes

$$
\left(\frac {\partial}{\partial t} - \alpha_ {x} \frac {\partial}{\partial x} + \beta \frac {\partial}{\partial y} - \alpha_ {z} \frac {\partial}{\partial z} + i m \alpha_ {y}\right) \psi^ {\prime} = 0,
$$

in which all the coefficients are real.

---
