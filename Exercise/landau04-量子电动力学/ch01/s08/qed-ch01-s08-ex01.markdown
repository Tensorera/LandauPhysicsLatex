## 题面

> [中文第 4 卷 · §8 · 第 1 题 · 原书 PDF 第 49 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch01-ex-s08-problems.tex) / [英文第 4 卷 · §8 · 第 1 题 · 原书 PDF 第 43 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch01-ex-s08-problems.tex)

取式 (8.2) 的两个圆极化单位矢量作为光子横向极化空间的基矢，写出光子在这组基下的密度矩阵。

## 解答

### 解题思路

先写出用斯托克斯参数表示的线极化密度矩阵，再把它投影到两条圆极化基矢上。圆极化基矢含有复数，因此投影时要对左侧基矢取复共轭。

### 从线极化基变换到圆极化基

取实的横向正交单位矢量 $\mathbf e_x,\mathbf e_y$。在线极化基 $(\mathbf e_x,\mathbf e_y)$ 中，式 (8.9) 的密度矩阵为

$$
\rho=\frac12
\begin{pmatrix}
1+\xi_3 & \xi_1-\mathrm i\xi_2\\
\xi_1+\mathrm i\xi_2 & 1-\xi_3
\end{pmatrix},
$$

其中 $\xi_1,\xi_2,\xi_3$ 是斯托克斯参数。按式 (8.2) 的相位约定，圆极化基为

$$
\mathbf e^{(+1)}=-\frac{\mathbf e_x+\mathrm i\mathbf e_y}{\sqrt2},
\qquad
\mathbf e^{(-1)}=\frac{\mathbf e_x-\mathrm i\mathbf e_y}{\sqrt2}.
$$

以这两个矢量的分量为列组成矩阵 $U$，则 $\rho'=U^\dagger\rho U$。例如，第一个对角元和第一个非对角元分别是

$$
\begin{aligned}
\rho'_{+1,+1}
&=\frac12(1,-\mathrm i)\rho
\begin{pmatrix}1\\ \mathrm i\end{pmatrix}
=\frac{1+\xi_2}{2},\\
\rho'_{+1,-1}
&=-\frac12(1,-\mathrm i)\rho
\begin{pmatrix}1\\-\mathrm i\end{pmatrix}
=\frac{-\xi_3+\mathrm i\xi_1}{2}.
\end{aligned}
$$

密度矩阵的厄米性和单位迹给出另两个矩阵元。按 $(+1,-1)$ 的顺序，结果为

$$
\boxed{
\rho'=\frac12
\begin{pmatrix}
1+\xi_2 & -\xi_3+\mathrm i\xi_1\\
-\xi_3-\mathrm i\xi_1 & 1-\xi_2
\end{pmatrix}.
}
$$

当 $\xi_2=1$、$\xi_1=\xi_3=0$ 时，矩阵投影到 $\mathbf e^{(+1)}$，与所用的圆极化标号一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The components $\rho'_{\alpha\beta}$ of the tensor relative to the new axes ( $\alpha$ , $\beta = \pm1$ ) are obtained by projecting the tensor (8.9) on the unit vectors (8.2):

$$
\begin{array}{c} \rho_ {1 1} ^ {\prime} = \rho_ {\alpha \beta} e _ {\alpha} ^ {(+ 1) *} e _ {\beta} ^ {(+ 1)}, \qquad \rho_ {1, - 1} ^ {\prime} = \rho_ {\alpha \beta} e _ {\alpha} ^ {(+ 1) *} e _ {\beta} ^ {(- 1)}, \dots ; \\ \rho^ {\prime} = \frac {1}{2} \left( \begin{array}{c c} 1 + \xi_ {2} & - \xi_ {3} + i \xi_ {1} \\ - \xi_ {3} - i \xi_ {1} & 1 - \xi_ {2} \end{array} \right). \end{array}
$$

---
