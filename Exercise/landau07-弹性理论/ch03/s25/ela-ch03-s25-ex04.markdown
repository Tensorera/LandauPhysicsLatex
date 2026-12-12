## 题面

> [中文第 7 卷 · §25 · 第 4 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex) / [英文第 7 卷 · §25 · 第 4 题 · 原书 PDF 第 126 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex)

确定长度为 $l$、两端固支的均匀细杆的横向振动固有频率。

## 解答

### 解题思路

细杆的弯曲方程对空间是四阶的，每个固支端同时限制位移和转角。先用左端的两个条件消去两个积分常数，再由右端的两个条件决定哪些频率允许非零振幅。

### 固支条件与特征方程

取杆轴为 $z$ 轴，两端分别为 $z=0,l$，令 $X(z,t)$ 为沿 $x$ 的横向位移。记 $E$ 为杨氏模量，$\rho$ 为质量密度，$S$ 为截面积，$I_y$ 为截面对中性 $y$ 轴的面积二次矩。均匀细杆的小振幅弯曲方程为

$$
\rho S X_{tt}+EI_y X_{zzzz}=0 .
$$

代入 $X(z,t)=X_0(z)\cos(\omega t+\alpha)$ 得

$$
X_0^{(4)}=\kappa^4X_0,\qquad
\kappa^4=\frac{\rho S}{EI_y}\omega^2 .
$$

对 $\kappa>0$，通解由 $\cos(\kappa z)$、$\sin(\kappa z)$、$\cosh(\kappa z)$、$\sinh(\kappa z)$ 线性组合而成。左端的 $X_0(0)=X_0'(0)=0$ 给出

$$
X_0(z)=A F(\kappa z)+B G(\kappa z),\qquad
F(s)=\cos s-\cosh s,\quad G(s)=\sin s-\sinh s .
$$

令 $q=\kappa l$，并记 $P(s)=\sin s+\sinh s$。由 $F'=-P$、$G'=F$，右端的 $X_0(l)=X_0'(l)=0$ 等价于

$$
\begin{pmatrix}
F(q)&G(q)\\
-P(q)&F(q)
\end{pmatrix}
\begin{pmatrix}A\\ B\end{pmatrix}=0.
$$

非零解要求行列式为零。利用三角和双曲恒等式，

$$
F(q)^2+P(q)G(q)=2(1-\cos q\cosh q),
$$

所以特征方程为 $\cos q\cosh q=1$。在任一正根 $q_n$ 下，取 $\kappa_n=q_n/l$，相应的振型可写为

$$
X_{0n}(z)=C_n\bigl[G(q_n)F(\kappa_n z)-F(q_n)G(\kappa_n z)\bigr].
$$

### 固有频率与最低频率

$q=0$ 虽满足特征方程，但上述三角与双曲函数基底在 $\kappa=0$ 时退化。直接解 $X_0^{(4)}=0$，左端固支使 $X_0=a_2z^2+a_3z^3$，右端固支又使 $a_2+a_3l=2a_2+3a_3l=0$，因此没有零频振型。

设 $q_n$ 为特征方程依次排列的正根，则

$$
\boxed{\omega_n=\frac{q_n^2}{l^2}\sqrt{\frac{EI_y}{\rho S}}}.
$$

最小正根为 $q_1\approx4.730$，故 $\omega_{\min}\approx(22.4/l^2)\sqrt{EI_y/(\rho S)}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Equation (25.10), on substituting $X = X_{0}(z) \cos(\omega t + \alpha)$ , becomes

$$
\mathrm{d} ^ {4} X _ {0} / \mathrm{d} z ^ {4} = \kappa^ {4} X _ {0},
$$

where $\kappa^{4}=\omega^{2}\rho S/EI_{y}$ . The general integral of this equation is

$$
X _ {0} = A \cos \kappa z + B \sin \kappa z + C \cosh \kappa z + D \sinh \kappa z.
$$

The constants $A, B, C$ and $D$ are determined from the boundary conditions that $X = \mathrm{d}X / \mathrm{d}z = 0$ for $z = 0$ and $l$ . The result is

$$
\begin{array}{r l} X _ {0} = & A \{(\sin \kappa l - \sinh \kappa l) (\cos \kappa z - \cosh \kappa z) - \\ & - (\cos \kappa l - \cosh \kappa l) (\sin \kappa z - \sinh \kappa z) \}, \end{array}
$$

and the equation $\cos \kappa l\cosh \kappa l = 1$ , the roots of which give the characteristic frequencies The smallest characteristic frequency is

$$
\omega_ {\mathrm{min}} = \frac {2 2 \cdot 4}{l ^ {2}} \sqrt {\frac {E I _ {y}}{\rho S}}.
$$

---
