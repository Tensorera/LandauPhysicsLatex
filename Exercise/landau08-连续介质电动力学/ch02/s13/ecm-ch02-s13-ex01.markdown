## 题面

> [中文第 8 卷 · §13 · 第 1 题 · 原书 PDF 第 90 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex) / [英文第 8 卷 · §13 · 第 1 题 · 原书 PDF 第 70 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex)

求真空中的球形热释电体在无外加电场时所产生的电场。采用高斯单位制。

## 解答

### 解题思路

热释电体的本构关系含有零场时仍存在的项 $\mathbf D_0$。先用球面上的电势和法向电感应强度连续条件，把均匀内场与外部偶极场联系起来，再按介电张量的主轴分量求内场。

### 球内场和极化

设球半径为 $a$，介电张量为 $\boldsymbol\varepsilon$，在给定温度下晶体均匀，本构关系为

$$
D_i=D_{0i}+\sum_k\varepsilon_{ik}E_k.
$$

球内取均匀电场 $\mathbf E_{\mathrm{in}}$，其电势为 $-\mathbf E_{\mathrm{in}}\cdot\mathbf r$。球外取在无穷远处衰减的偶极电势 $\mathbf p\cdot\mathbf r/r^3$。电势在球面任意一点连续，要求

$$
\mathbf p=-a^3\mathbf E_{\mathrm{in}}.
$$

在球面 $r=a$ 处，偶极电场的法向分量为 $2\mathbf p\cdot\mathbf n/a^3$，其中 $\mathbf n$ 是向外的单位法线。球面无自由电荷，所以 $\mathbf D_{\mathrm{in}}\cdot\mathbf n=2\mathbf p\cdot\mathbf n/a^3$。由于球面法线遍及各方向，得到 $\mathbf D_{\mathrm{in}}=-2\mathbf E_{\mathrm{in}}$。这组场满足全部边界条件，由静电解的唯一性可知它就是所求解。

沿介电张量的主轴取坐标，记主值为 $\varepsilon^{(i)}$。逐分量求解得

$$
\boxed{
E_{\mathrm{in},i}=-\frac{D_{0i}}{2+\varepsilon^{(i)}}
},\qquad
P_i=\frac{D_{\mathrm{in},i}-E_{\mathrm{in},i}}{4\pi}
=\frac{3D_{0i}}{4\pi(2+\varepsilon^{(i)})},
\qquad i=x,y,z.
$$

给出的中文原解中，$E_{\mathrm{in},i}$ 漏了负号。由 $(2+\varepsilon^{(i)})E_{\mathrm{in},i}=-D_{0i}$ 可直接确定符号，也可用 $\mathbf E_{\mathrm{in}}=-4\pi\mathbf P/3$ 检验。

### 球外电场

球内极化均匀，因此总偶极矩为 $\mathbf p=V\mathbf P$，其中 $V=4\pi a^3/3$。对偶极电势取负梯度，得到

$$
\boxed{
\mathbf E_{\mathrm{out}}(\mathbf r)
=\frac{3\hat{\mathbf r}(\mathbf p\cdot\hat{\mathbf r})-\mathbf p}{r^3},
\qquad r>a
}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The field inside the sphere is uniform, and the field and induction are related by $2E = -D$ (as follows from (8.1) when $\mathfrak{E} = 0$ , i.e. when there is no applied external field). Substituting in (13.1), we obtain the equation $2E_{t} + \varepsilon_{\mathrm{a}}E_{k} = -D_{0t}$ . We take the coordinate axes to be the principal axes of the tensor $\varepsilon_{\mathrm{a}}$ . Then this equation gives $E_{i} = -D_{0i}/(2 + e^{i\theta})$ . The polarization of the sphere is $P_{i} = (D_{i} - E_{i})/4\pi = 3D_{0i}/4\pi(2 + e^{i\theta})$ . The field outside the sphere is that of an electric dipole with moment $\mathcal{P} = \mathbf{PV}$ .

---
