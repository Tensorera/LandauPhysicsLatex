## 题面

> [中文第 8 卷 · §2 · 第 1 题 · 原书 PDF 第 25 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s02-problems.tex) / [英文第 8 卷 · §2 · 第 1 题 · 原书 PDF 第 21 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s02-problems.tex)

两个导体所带的电荷分别为 $-e$ 和 $+e$。用电容系数 $C_{ab}$ 表示这两个导体的互电容 $C$。

## 解答

### 解题思路

互电容由电荷量 $e$ 与两导体的电势差决定。电容系数给出由电势到电荷的关系，因此先求逆矩阵，再从两行电势中取差。

### 由电容矩阵求电势差

以无穷远处为电势零点，令导体 $1$ 带电 $-e$，导体 $2$ 带电 $+e$。电容矩阵 $\mathbf C=(C_{ab})$ 满足 $e_a=\sum_b C_{ab}\varphi_b$，且 $C_{12}=C_{21}$。因此

$$
\begin{pmatrix}\varphi_1\\ \varphi_2\end{pmatrix}
=
\mathbf C^{-1}\begin{pmatrix}-e\\e\end{pmatrix},
\qquad
\mathbf C^{-1}
=
\frac{1}{C_{11}C_{22}-C_{12}^2}
\begin{pmatrix}
C_{22}&-C_{12}\\
-C_{12}&C_{11}
\end{pmatrix}.
$$

由互电容的定义 $e=C(\varphi_2-\varphi_1)$，得到

$$
\frac{1}{C}
=
(\mathbf C^{-1})_{11}-2(\mathbf C^{-1})_{12}
+(\mathbf C^{-1})_{22}
=
\frac{C_{11}+2C_{12}+C_{22}}{C_{11}C_{22}-C_{12}^2}.
$$

这里 $(\mathbf C^{-1})_{ab}$ 表示逆矩阵的元素。相应的静电能为 $\mathcal U=\tfrac12\sum_a e_a\varphi_a=\tfrac12 e(\varphi_2-\varphi_1)=e^2/(2C)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The mutual capacitance of two conductors is defined as the coefficient $C$ in the relation $e = C(\phi_2 - \phi_1)$ , and the energy of the system is given in terms of $C$ by $\mathcal{U} = \frac{1}{2} e^2 / C$ . Comparing with (2.9), we obtain

$$
\begin{array}{r l} 1 / C & = C _ {1 1} ^ {- 1} - 2 C _ {1 2} ^ {- 1} + C _ {2 2} ^ {- 1} \\ & = (C _ {1 1} + 2 C _ {1 2} + C _ {2 2}) / (C _ {1 1} C _ {2 2} - C _ {1 2} ^ {2}). \end{array}
$$

---
