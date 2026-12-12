## 题面

> [中文第 8 卷 · §13 · 第 3 题 · 原书 PDF 第 91 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex) / [英文第 8 卷 · §13 · 第 3 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex)

半径为 $a$ 的孤立导电球浸在均匀、无热释电性的各向异性介电介质中。求球相对于无穷远处的电容。可沿用第 2 题的坐标变换，在介电张量的主轴坐标中令 $x_i'=x_i/\sqrt{\varepsilon^{(i)}}$，其中 $\varepsilon^{(i)}$ 是相应的主值。采用高斯单位制。

## 解答

### 解题思路

坐标缩放把球外的各向异性静电方程化为拉普拉斯方程，同时把等势球面变成等势椭球面。求出变换后椭球的电势，再用电荷在坐标变换下的缩放因子恢复原球的电容。

### 把导电球变换为等势椭球

设球带自由电荷 $e$，球面电势为 $\varphi_s$。记 $J=\sqrt{\det\boldsymbol\varepsilon}$。把球面电荷看作集中于表面的体电荷分布。在变换后的泊松方程中，电荷分布写成原电荷密度在新坐标中的函数，而积分体积元为 $\mathrm d^3r'=\mathrm d^3r/J$，故有效总电荷为 $e'=e/J$。

球面在新坐标中满足

$$
\sum_{i=x,y,z}\varepsilon^{(i)}x_i'^2=a^2,\qquad
b_i=\frac{a}{\sqrt{\varepsilon^{(i)}}},
$$

其中 $b_i$ 为椭球的三个半轴。原球的表面电势 $\varphi_s$ 就是变换后椭球的表面电势。

### 计算椭球表面电势

对椭球外一点，引入共焦椭球参数 $\lambda\geq 0$，使

$$
\sum_i\frac{x_i'^2}{b_i^2+\lambda}=1.
$$

椭球表面对应 $\lambda=0$。设电势为 $f(\lambda)$。对定义式隐式求导可得 $\nabla'^2\lambda/|\nabla'\lambda|^2=\tfrac12\sum_i(b_i^2+\lambda)^{-1}$，于是拉普拉斯方程化为

$$
f''(\lambda)+\frac12\sum_i\frac{f'(\lambda)}{b_i^2+\lambda}=0.
$$

积分并令电势在无穷远处消失，得到 $f(\lambda)$ 正比于 $\int_\lambda^\infty\mathrm d\xi/\sqrt{\prod_i(b_i^2+\xi)}$。由于远处 $\lambda\sim r'^2$，该积分趋于 $2/r'$，而电势趋于 $e'/r'$，比例系数为 $e'/2$。取 $\lambda=0$ 并除以原球电荷 $e$，得到

$$
\boxed{
\frac{1}{C}=\frac{\varphi_s}{e}
=\frac{1}{2\sqrt{\det\boldsymbol\varepsilon}}
\int_0^\infty
\frac{\mathrm d\xi}
{\sqrt{\left(\xi+a^2/\varepsilon^{(x)}\right)
       \left(\xi+a^2/\varepsilon^{(y)}\right)
       \left(\xi+a^2/\varepsilon^{(z)}\right)}}
}.
$$

各向同性时，积分等于 $2\sqrt{\varepsilon}/a$，所以 $C=\varepsilon a$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. By the transformation shown in Problem 2, the determination of the field of a sphere with charge $e$ in an anisotropic medium reduces to the determination of the field in a vacuum due to a charge $e'$ distributed over the surface of the ellipsoid $\varepsilon_{ik} x_i' x_k' = \varepsilon^{(x)} x^2 + \varepsilon^{(y)} y^2 + \varepsilon^{(z)} z^2 = a^2$ . Using formula (4.14) for the potential due to an ellipsoid, we find the required capacitance to be given by

$$
\frac {1}{C} = \frac {1}{2 \sqrt {\left(\varepsilon^ {(x)} \varepsilon^ {(y)} \varepsilon^ {(z)}\right)}} \int_ {0} ^ {\infty} \left[ \left(\xi + \frac {a ^ {2}}{\varepsilon^ {(x)}}\right) \left(\xi + \frac {a ^ {2}}{\varepsilon^ {(y)}}\right) \left(\xi + \frac {a ^ {2}}{\varepsilon^ {(z)}}\right) \right] ^ {- \frac {1}{2}} d \xi .
$$

<!-- Source footnote, PDF p. 70 -->
‡ In Problems 2–6 the anisotropic dielectric is assumed to be non-pyroelectric.

---
