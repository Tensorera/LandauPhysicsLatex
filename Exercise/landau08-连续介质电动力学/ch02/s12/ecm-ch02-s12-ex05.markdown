## 题面

> [中文第 8 卷 · §12 · 第 5 题 · 原书 PDF 第 87 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s12-problems.tex) / [英文第 8 卷 · §12 · 第 5 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s12-problems.tex)

一个电容器由两块相距 $h$ 的导电板构成，$h$ 远小于板的横向线度。两板间充满介电常量为 $\varepsilon_1$ 的均匀介质。现放入一个半径为 $a\ll h$、介电常量为 $\varepsilon_2$ 的小球。求电容的改变量。采用高斯单位制。

## 解答

### 解题思路

保持两板的电势差 $\varphi$ 恒定，电容的变化就可以由极板电荷的变化求出。先把小球看成处于均匀背景场中的介质球，用球面边界条件求球内场，再用静电互易关系把球内场与极板电荷的变化联系起来。

### 求小球内部的电场

记未放入小球时的电场为 $\mathbf E_0$。在远离板边的区域，$E_0=\varphi/h$。以下求小球远离板边、且球心到两板的距离均远大于 $a$ 时的领先阶改变量。在这个近似下，求小球附近的场时，可以把外部介质当作无限大。

以小球球心为原点，取极轴沿 $\mathbf E_0$。均匀场的电势与 $\cos\theta$ 成正比，球面边界条件也保持这一角度形式。于是球内外电势可写为

$$
\Phi_{\mathrm{in}}=-E_{\mathrm{in}}r\cos\theta,\qquad
\Phi_{\mathrm{out}}=-E_0r\cos\theta+\frac{B\cos\theta}{r^2}.
$$

在 $r=a$ 处，电势连续，且球面无自由电荷，所以电感应强度的法向分量连续。这给出

$$
E_{\mathrm{in}}=E_0-\frac{B}{a^3},\qquad
\varepsilon_2 E_{\mathrm{in}}
=\varepsilon_1\left(E_0+\frac{2B}{a^3}\right).
$$

消去 $B$，得到

$$
\mathbf E_{\mathrm{in}}
=\frac{3\varepsilon_1}{\varepsilon_2+2\varepsilon_1}\mathbf E_0.
$$

### 由极板电荷求电容变化

设放球前后的电势分别为 $\Phi_0$ 和 $\Phi$，对应的电感应强度分别为 $\mathbf D_0$ 和 $\mathbf D$。两次都把极板电势取为 $\varphi$ 和 $0$。在极板之外没有自由体电荷，故

$$
\nabla\cdot(\Phi\mathbf D_0-\Phi_0\mathbf D)
=\mathbf E_0\cdot\mathbf D-\mathbf E\cdot\mathbf D_0.
$$

对空间积分。介质界面两侧的通量相消，因为电势和 $\mathbf D$ 的法向分量连续。极板处，积分区域的外法线指向导体，故 $\mathbf D\cdot\mathbf n=-4\pi\sigma_{\mathrm f}$，其中 $\sigma_{\mathrm f}$ 是极板自由面电荷密度。若电势为 $\varphi$ 的极板电荷改变了 $\Delta Q$，上式左边的积分就是 $4\pi\varphi\Delta Q$。右边只有介电常量发生变化的球内区域有贡献，于是

$$
4\pi\varphi\Delta Q
=(\varepsilon_2-\varepsilon_1)
\int_{\text{球内}}\mathbf E_0\cdot\mathbf E\,\mathrm dV.
$$

代入球内均匀场和球的体积，再用 $\Delta C=\Delta Q/\varphi$，得到

$$
\boxed{
\Delta C
=\frac{a^3}{h^2}
\frac{\varepsilon_1(\varepsilon_2-\varepsilon_1)}
{\varepsilon_2+2\varepsilon_1}
}.
$$

英文 OCR 中 $h^2$ 的分母位置含混。高斯单位制下电容具有长度量纲，结果中的几何因子是 $a^3/h^2$。当两种介质相同，$\Delta C=0$。若球与某块极板的距离和 $a$ 同量级，极板对球内场的影响可进入领先阶，此时改变量还取决于球的位置。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the sphere be placed in the capacitor in such a way that the potential difference $\phi$ between the plates remains unchanged. The free energy for constant potentials of the conductors is $\mathcal{F}$ . In the absence of the sphere, $\mathcal{F} = -\frac{1}{2} C_0\Phi^2$ , where $C_0$ is the original capacitance. Since the sphere is small, we may imagine it to be brought into a uniform field $\mathfrak{E} = \phi / h$ , and the change in $\mathcal{F}$ is small. The small change in $\mathcal{F}$ at constant potentials is equal to the small change in $\mathcal{F}$ at constant charges on the sources of the field. Using the formula derived in §11, Problem, and (8.2), we have

$$
\tilde {\mathcal {F}} = - \frac {1}{2} C _ {0} \phi^ {2} - \frac {1}{2} a ^ {3} \varepsilon_ {1} (\varepsilon_ {2} - \varepsilon_ {1}) \phi^ {2} (2 \varepsilon_ {1} + \varepsilon_ {2}) h ^ {2},
$$

<!-- Source PDF p. 68 -->

whence the required capacitance is

$$
C = C _ {0} + a ^ {3} \varepsilon_ {1} (\varepsilon_ {2} - \varepsilon_ {1}) / (2 \varepsilon_ {1} + \varepsilon_ {2}) h ^ {2}.
$$

---
