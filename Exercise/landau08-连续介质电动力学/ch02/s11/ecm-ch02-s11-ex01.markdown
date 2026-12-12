## 题面

> [中文第 8 卷 · §11 · 第 1 题 · 原书 PDF 第 84 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s11-problems.tex) / [英文第 8 卷 · §11 · 第 1 题 · 原书 PDF 第 65 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s11-problems.tex)

介电物体置于介电常量为 $\varepsilon^{(e)}$ 的均匀外部介质中。求此时替代真空情形下式（11.7）的物体总自由能公式。

## 解答

### 解题思路

先比较同一外加电势下两种配置的电场自由能，一种放入物体，另一种由外部介质填满。利用电势差在外边界上为零、介质区无自由电荷这两个条件，把全空间的能量差化成只在物体内部有贡献的积分。

### 扣除外部介质的背景贡献

取高斯单位制。记 $\boldsymbol{\mathcal E}$ 为物体所在区域也由外部介质填充时的电场，$\mathbf D^{(e)}=\varepsilon^{(e)}\boldsymbol{\mathcal E}$ 为相应的电位移。放入物体后的实际电场和电位移分别记为 $\mathbf E$ 和 $\mathbf D$。令 $\Omega$ 为施加给定边界电势的介质区域，其内部没有自由电荷，物体界面上也没有自由面电荷。

对线性介质，建立电场所需的能量密度为 $\mathbf E\cdot\mathbf D/(8\pi)$。在固定边界电势的热力学势中还须计入电源功，此时电场项为 $-\int_\Omega\mathbf E\cdot\mathbf D\,dV/(8\pi)$。扣除没有物体时外部介质的电场项，便得到物体自由能相对于无场自由能 $\mathcal F_0$ 的变化

$$
\mathcal F-\mathcal F_0
=-\frac{1}{8\pi}\int_\Omega
\bigl(\mathbf E\cdot\mathbf D
-\varepsilon^{(e)}|\boldsymbol{\mathcal E}|^2\bigr)\,dV.
$$

设两种配置的电势差为 $\delta\varphi$，则 $\mathbf E-\boldsymbol{\mathcal E}=-\nabla\delta\varphi$，且 $\delta\varphi=0$ 于外边界。利用 $\nabla\cdot\mathbf D=0$ 分部积分，得到

$$
\int_\Omega(\mathbf E-\boldsymbol{\mathcal E})\cdot\mathbf D\,dV
=-\oint_{\partial\Omega}\delta\varphi\,\mathbf D\cdot d\mathbf S
+\int_\Omega\delta\varphi\,\nabla\cdot\mathbf D\,dV=0.
$$

把这里的 $\mathbf D$ 换成同样无散度的 $\mathbf D^{(e)}$，得到第二个积分恒等式

$$
\int_\Omega\varepsilon^{(e)}\boldsymbol{\mathcal E}\cdot
(\mathbf E-\boldsymbol{\mathcal E})\,dV=0.
$$

第一个恒等式将能量积分中的 $\mathbf E\cdot\mathbf D$ 换成 $\boldsymbol{\mathcal E}\cdot\mathbf D$，第二个将 $\varepsilon^{(e)}|\boldsymbol{\mathcal E}|^2$ 换成 $\varepsilon^{(e)}\boldsymbol{\mathcal E}\cdot\mathbf E$。因此

$$
\boxed{
\mathcal F-\mathcal F_0
=-\frac{1}{8\pi}\int_{\text{物体}}
\boldsymbol{\mathcal E}\cdot
\bigl(\mathbf D-\varepsilon^{(e)}\mathbf E\bigr)\,dV.
}
$$

物体外部满足 $\mathbf D=\varepsilon^{(e)}\mathbf E$，故积分只需在物体内部进行。取 $\varepsilon^{(e)}=1$，便还原为真空情形。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Using the same transformations as before, we find

$$
\mathcal {F} - \mathcal {F} _ {0} = - \frac {1}{8 \pi} \int \mathfrak {E} \cdot (\mathbf {D} - \varepsilon^ {(e)} \mathbf {E}) \mathrm{d} V.
$$

---
