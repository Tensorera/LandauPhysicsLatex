## 题面

> [中文第 3 卷 · §57 · 第 1 题 · 原书 PDF 第 212 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch08-ex-s57-problems.tex) / [英文第 3 卷 · §57 · 第 1 题 · 原书 PDF 第 229 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch08-ex-s57-problems.tex)

改写式（57.4）给出的自旋 $\tfrac12$ 算符定义，用自旋矢量算符 $\hat{\mathbf s}$ 的旋量分量 $\hat s^{\lambda\mu}$ 表示它对二分量旋量 $\psi^\nu$ 的作用。自旋算符以 $\hbar$ 为单位。

## 解答

### 解题思路

先把 $\hat s_i=\hat\sigma_i/2$ 写成二阶矩阵，再把三个笛卡尔分量改组为对称旋量的三个分量。最后用反对称旋量度规把这些矩阵的作用合写成一个公式。

### 将泡利矩阵改写为旋量分量

取 $\psi=(\psi^1,\psi^2)^{\mathsf T}$，并取反对称度规 $g^{12}=1$、$g^{21}=-1$、$g^{11}=g^{22}=0$。在这套相位和度规约定下，矢量 $\mathbf V$ 的对称旋量分量写成

$$
V^{11}=\frac{i}{\sqrt2}(V_x-iV_y),\qquad
V^{22}=-\frac{i}{\sqrt2}(V_x+iV_y),\qquad
V^{12}=V^{21}=-\frac{i}{\sqrt2}V_z.
$$

将 $\mathbf V$ 换成 $\hat{\mathbf s}$。由 $\hat s_i=\hat\sigma_i/2$，

$$
\hat s_x-i\hat s_y=
\begin{pmatrix}0&0\\1&0\end{pmatrix},
\qquad
\hat s_x+i\hat s_y=
\begin{pmatrix}0&1\\0&0\end{pmatrix},
\qquad
\hat s_z=\frac12\begin{pmatrix}1&0\\0&-1\end{pmatrix}.
$$

代入矢量到旋量的变换，三种分量的作用分别为

$$
\hat s^{11}\psi=\frac{i}{\sqrt2}\begin{pmatrix}0\\\psi^1\end{pmatrix},
\qquad
\hat s^{22}\psi=-\frac{i}{\sqrt2}\begin{pmatrix}\psi^2\\0\end{pmatrix},
\qquad
\hat s^{12}\psi=\frac{i}{2\sqrt2}\begin{pmatrix}-\psi^1\\\psi^2\end{pmatrix}.
$$

例如，$\hat s^{12}$ 的第一输出分量来自 $g^{21}=-1$，第二输出分量来自 $g^{12}=1$。将三个结果用对 $\lambda,\mu$ 对称的方式写在一起，得

$$
\boxed{\displaystyle
\hat s^{\lambda\mu}\psi^\nu
=\frac{i}{2\sqrt2}
\left(\psi^\lambda g^{\mu\nu}+\psi^\mu g^{\lambda\nu}\right).
}
$$

式中的 $\nu$ 是输出旋量分量，这个等式对每组指标分别成立。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. By means of formulae (57.9), which give the relation between the vector $\hat{\mathbf{s}}$ and the spinor $\hat{\mathbf{s}}^{\lambda \mu}$ , the definition (57.4) can be written as

$$
\hat {s} ^ {\lambda \mu} \psi^ {\nu} = \frac {i}{2 \sqrt {2}} (\psi^ {\lambda} g ^ {\mu \nu} + \psi^ {\mu} g ^ {\lambda \nu}).
$$

[Source: Quantum Mechanics, §57, Problem 1, English PDF p. 229.]

---
