## 题面

> [中文第 8 卷 · §8 · 第 3 题 · 原书 PDF 第 73 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s08-problems.tex) / [英文第 8 卷 · §8 · 第 3 题 · 原书 PDF 第 56 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s08-problems.tex)

内半径为 $b$、外半径为 $a$、介电常量为 $\varepsilon$ 的无限长空心圆柱置于真空中，柱腔也为真空。均匀外电场 $\mathbf E_0$ 垂直于圆柱轴，求柱腔内的电场。原注指出，外场沿轴向时，腔内电场等于外场。

## 解答

### 解题思路

横向外场对应截面内的 $\cos\theta$ 电势分量。利用圆柱对称性，先找出这个分量在各区的径向解，再用内、外圆柱面上的电势和法向电位移连续条件求腔内场。

### 横向电场

在垂直于圆柱轴的截面内取极坐标 $(r,\theta)$，令 $\theta=0$ 沿外场。场沿轴向平移不变。写 $\varphi=f(r)\cos\theta$，由二维拉普拉斯方程得 $(rf')'-f/r=0$，两个径向解为 $r$ 和 $r^{-1}$。满足远处外场和轴线处有限性条件的电势可写为

$$
\begin{aligned}
\varphi_1&=-E_0\left(r-\frac{A}{r}\right)\cos\theta,
&&r>a,\\
\varphi_2&=-E_0\left(Cr+\frac{H}{r}\right)\cos\theta,
&&b<r<a,\\
\varphi_3&=-E_0Br\cos\theta,
&&r<b.
\end{aligned}
$$

柱腔内的场为均匀场 $\mathbf E_3=B\mathbf E_0$。在 $r=b$ 处，$\varphi$ 和 $\varepsilon\,\partial\varphi/\partial r$ 连续，故

$$
C+\frac{H}{b^2}=B,\qquad
\varepsilon\left(C-\frac{H}{b^2}\right)=B.
$$

因此

$$
C=\frac{\varepsilon+1}{2\varepsilon}B,\qquad
\frac{H}{b^2}=\frac{\varepsilon-1}{2\varepsilon}B.
$$

在 $r=a$ 处，同样的连续条件给出

$$
1-\frac{A}{a^2}=C+\frac{H}{a^2},\qquad
1+\frac{A}{a^2}=\varepsilon\left(C-\frac{H}{a^2}\right).
$$

两式相加并代入 $C,H$，得到

$$
2=(\varepsilon+1)C-(\varepsilon-1)\frac{H}{a^2}
=\frac{B}{2\varepsilon}
\left[(\varepsilon+1)^2-(\varepsilon-1)^2(b/a)^2\right].
$$

于是

$$
\boxed{
\mathbf E_3=\frac{4\varepsilon}
{(\varepsilon+1)^2-(\varepsilon-1)^2(b/a)^2}\,\mathbf E_0.
}
$$

### 轴向电场

取 $z$ 轴沿圆柱轴。当外场沿轴向时，在三个区域中统一取 $\varphi=-E_0z$。该电势连续，场处处与圆柱面相切，两个界面两侧的法向电位移均为零。这一解满足远处外场条件，所以此时 $\mathbf E_3=\mathbf E_0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As in Problem 2, with the result

$$
\mathbf {E} _ {3} = 4 \varepsilon \mathbf {\tilde {C}} / [ (\varepsilon + 1) ^ {2} - (\varepsilon - 1) ^ {2} (b / a) ^ {2} ].
$$

---
