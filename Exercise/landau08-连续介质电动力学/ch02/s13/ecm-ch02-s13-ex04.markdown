## 题面

> [中文第 8 卷 · §13 · 第 4 题 · 原书 PDF 第 92 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex) / [英文第 8 卷 · §13 · 第 4 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex)

求处于均匀外电场 $\mathbf E_0$ 中的各向异性平行平面板内的电场。板外为真空，介质无热释电性。采用高斯单位制。

## 解答

### 解题思路

在忽略板边缘效应的平面模型中，板内外电场的切向分量相等，因此内场只需确定一个法向修正量。用 $\mathbf D=\boldsymbol\varepsilon\mathbf E$ 写出法向电感应强度的连续条件，即可求出该修正量。

### 求任意外场方向下的内场

设 $\mathbf n$ 为板面的单位法线。静电场的切向分量连续，因此板内的均匀场可写成 $\mathbf E=\mathbf E_0+A\mathbf n$。板面无自由电荷，且真空中的电感应强度等于电场，所以

$$
\mathbf n\cdot\boldsymbol\varepsilon(\mathbf E_0+A\mathbf n)
=\mathbf n\cdot\mathbf E_0.
$$

解得

$$
\boxed{
\mathbf E
=\mathbf E_0
-\mathbf n\,
\frac{\mathbf n\cdot(\boldsymbol\varepsilon-\mathbf I)\mathbf E_0}
{\mathbf n\cdot\boldsymbol\varepsilon\mathbf n}
},
$$

其中 $\mathbf I$ 是单位张量。介电张量正定，故分母为正。

### 外场垂直或平行于板面

取 $z$ 轴沿板面法线，$x$ 轴在板面内。若 $\mathbf E_0=E_0\hat{\mathbf z}$，则 $A=E_0(1-\varepsilon_{zz})/\varepsilon_{zz}$，所以

$$
\mathbf E=\frac{E_0}{\varepsilon_{zz}}\hat{\mathbf z}.
$$

若 $\mathbf E_0=E_0\hat{\mathbf x}$，则 $A=-E_0\varepsilon_{zx}/\varepsilon_{zz}$，所以

$$
\mathbf E=E_0\hat{\mathbf x}
-\frac{\varepsilon_{zx}}{\varepsilon_{zz}}E_0\hat{\mathbf z}.
$$

第二种情形中，切向场可通过非对角元 $\varepsilon_{zx}$ 对 $D_z$ 作出贡献。内场因此产生一个法向分量，使界面所要求的 $D_z=0$ 得以满足。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From the condition of continuity of the tangential component of the field it follows that $\mathbf{E} = \mathbf{C} + A\mathbf{n}$ , where $\mathbf{E}$ is the uniform field inside the plate, a unit vector normal to its surface, and $A$ a constant. The constant is determined from the condition of continuity of the normal component of the induction, $\mathbf{n} \cdot \mathbf{D} = \mathbf{n} \cdot \mathbf{C}$ , or $n_i e_{ik} E_k = n_i e_{ik} \mathbf{E}_k + A e_{ik} n_i n_k = \mathbf{C}_i n_i$ . Hence $A = -(e_{ik} - \delta_{ik}) n_i \mathbf{E}_k / e_{im} n_i n_m$ . In fact,

In particular, if the external field is along the normal to the plate (the z-direction), we have

$$
A = \mathfrak {C} (1 - \varepsilon_ {z z}) / \varepsilon_ {z z}.
$$

If it is parallel to the plate and in the $x$ -direction, then

$$
A = - \mathfrak {E} \varepsilon_ {z x} / \varepsilon_ {z z}.
$$

<!-- Source footnote, PDF p. 70 -->
‡ In Problems 2–6 the anisotropic dielectric is assumed to be non-pyroelectric.

---
