## 题面

> [中文第 8 卷 · §13 · 第 6 题 · 原书 PDF 第 93 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex) / [英文第 8 卷 · §13 · 第 6 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex)

无限大、均匀且无热释电性的各向异性介质中有一个半径为 $a$ 的真空球形空腔。已知远离空腔处介质内的均匀电场 $\mathbf E^{(e)}$，求空腔内的电场 $\mathbf E^{(i)}$。可沿用第 2 题的主轴坐标变换 $x_i'=x_i/\sqrt{\varepsilon^{(i)}}$。采用高斯单位制。

## 解答

### 解题思路

对球腔内外同时做坐标缩放，使外部各向异性介质在变换后的方程中相当于真空。球腔则变成各向异性椭球，可用其三个退极化系数分别求出内场分量。

### 变换球腔内外的介电张量

把球腔内外的场统一写成 $\nabla\cdot(\boldsymbol\varepsilon_{\rm loc}\nabla\varphi)=0$，其中 $\boldsymbol\varepsilon_{\rm loc}$ 在球腔内取 $\mathbf I$，在介质中取 $\boldsymbol\varepsilon$。这条散度方程也包含界面处法向电感应强度的连续条件。记 $\mathbf S=\operatorname{diag}(\sqrt{\varepsilon^{(x)}},\sqrt{\varepsilon^{(y)}},\sqrt{\varepsilon^{(z)}})$，则 $\mathbf r=\mathbf S\mathbf r'$，变换后方程的介电张量为

$$
\boldsymbol\varepsilon'_{\rm loc}
=\mathbf S^{-1}\boldsymbol\varepsilon_{\rm loc}\mathbf S^{-1}.
$$

于是椭球外的张量为 $\mathbf I$，椭球内的主值为 $1/\varepsilon^{(i)}$。椭球的半轴为 $b_i=a/\sqrt{\varepsilon^{(i)}}$，且任一区域的场分量满足

$$
E_i'=-\frac{\partial\varphi}{\partial x_i'}
=\sqrt{\varepsilon^{(i)}}E_i.
$$

### 用椭球退极化系数求空腔内场

在变换后的真空背景中，沿主轴 $i$ 的均匀极化 $P_i'$ 在椭球内部产生均匀退极化场 $-4\pi n^{(i)}P_i'$。系数 $n^{(i)}$ 由半轴决定，

$$
n^{(i)}=\frac{b_xb_yb_z}{2}
\int_0^\infty
\frac{\mathrm d\xi}{(b_i^2+\xi)
\sqrt{(b_x^2+\xi)(b_y^2+\xi)(b_z^2+\xi)}}.
$$

椭球内有 $4\pi P_i'=(1/\varepsilon^{(i)}-1)E_i'{}^{(i)}$。因此匀强内场满足

$$
E_i'{}^{(i)}
=E_i'{}^{(e)}
-n^{(i)}\left(\frac{1}{\varepsilon^{(i)}}-1\right)E_i'{}^{(i)}.
$$

这个自洽的均匀内场与其退极化场共同满足椭球界面的条件。内场和远场分量变回原坐标时，都除以同一个 $\sqrt{\varepsilon^{(i)}}$，故

$$
\boxed{
E_i^{(i)}=
\frac{\varepsilon^{(i)}}
{\varepsilon^{(i)}-n^{(i)}(\varepsilon^{(i)}-1)}
E_i^{(e)},\qquad i=x,y,z
}.
$$

各向同性时，变换后仍为球，三个退极化系数均为 $1/3$，于是 $\mathbf E^{(i)}=3\varepsilon\mathbf E^{(e)}/(2\varepsilon+1)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The transformation (1) of Problem 2 reduces the equation for the field potential in the medium to Laplace's equation for the field in a vacuum. The equation for the field potential in the cavity is transformed into that for the potential in a medium with permittivities $1 / \varepsilon^{(s)}$ , $1 / \varepsilon^{(t)}$ , $1 / \varepsilon^{(z)}$ . Moreover, the sphere is transformed into

<!-- Source PDF p. 72 -->

an ellipsoid with semiaxes $a / \sqrt{\varepsilon^{(x)}}$ , $a / \sqrt{\varepsilon^{(y)}}$ , $a / \sqrt{\varepsilon^{(z)}}$ . Let $n^{(x)}, n^{(y)}, n^{(z)}$ be the depolarizing factors of such an ellipsoid (given by formulae (4.25)). Applying formula (8.7) to the field of this ellipsoid, we obtain the relation

$$
(1 - n ^ {(x)}) \frac {\partial \phi^ {(i)}}{\partial x ^ {\prime}} + \frac {n ^ {(x)}}{\varepsilon^ {(x)}} \frac {\partial \phi^ {(i)}}{\partial x ^ {\prime}} = \frac {\partial \phi^ {(e)}}{\partial x ^ {\prime}},
$$

and similarly for the $y'$ and $z'$ directions. Returning to the original coordinates, we have $\partial \phi / \partial x' = \sqrt{\varepsilon^{(x)}}\partial \phi / \partial x = -\sqrt{\varepsilon^{(x)}}E_x$ , so that the field in the cavity is

$$
E _ {x} ^ {(i)} = \frac {\varepsilon^ {(x)}}{\varepsilon^ {(x)} - n ^ {(x)} (\varepsilon^ {(x)} - 1)} E _ {x} ^ {(e)}.
$$

<!-- Source footnote, PDF p. 70 -->
‡ In Problems 2–6 the anisotropic dielectric is assumed to be non-pyroelectric.

---
