## 题面

> [中文第 8 卷 · §63 · 第 2 题 · 原书 PDF 第 292 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s63-problems.tex) / [英文第 8 卷 · §63 · 第 2 题 · 原书 PDF 第 235 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s63-problems.tex)

一个半径为 $a$ 的均匀磁化导体球，在无外加磁场时，绕与磁化方向同向的轴以恒定角速度转动。求球的一极与赤道之间的单极感应电动势。图 39 中，$O$ 为球心，$A$ 为极点，$B$ 为赤道上的接点。采用高斯单位制。

![原书图 39](<../../../../ConvertedLatex(CN)/08Electrodynamics of Continuous Media/images/p0291-2245.jpg>)

## 解答

### 解题思路

单极感应来自运动导体内的磁力 $\boldsymbol v\times\boldsymbol B/c$。先利用轴对称性说明这个力场在球内的线积分只取决于端点，再沿 $AOB$ 积分，这条路径上只有赤道半径 $OB$ 有贡献。

### 极点到赤道的电动势

取转轴为 $z$ 轴，记角速度为 $\boldsymbol\Omega=\Omega\hat{\boldsymbol z}$，球内均匀磁感应强度为 $\boldsymbol B=B_0\hat{\boldsymbol z}$。磁化分布绕轴转动时保持不变，磁场是静态的。设 $s$ 为到转轴的距离，则在球内

$$
\boldsymbol v=\Omega s\,\hat{\boldsymbol\varphi},
\qquad
\boldsymbol v\times\boldsymbol B
=\Omega B_0s\,\hat{\boldsymbol s}
=\nabla\left(\frac{\Omega B_0s^2}{2}\right).
$$

因此 $\nabla\times(\boldsymbol v\times\boldsymbol B)=0$。图 39 中沿球面从 $A$ 经 $C$ 到 $B$ 的积分可以取球内侧的极限，并用球内路径 $AOB$ 代替。轴上 $s=0$，所以 $AO$ 段的贡献为零。沿 $OB$，$s$ 从 $0$ 增至 $a$，于是

$$
\mathcal E_{A\to B}
=\frac{1}{c}\int_0^a\Omega B_0s\,\mathrm ds
=\frac{\Omega B_0a^2}{2c}.
$$

这里 $c$ 是光速。开路稳态时，静电场在球内平衡这一运动感应力，因此 $B$ 点的电势比 $A$ 点高 $\mathcal E_{A\to B}$。另一极也在转轴上，所得电势差相同。

### 用球的总磁矩表示

设磁化强度为 $\boldsymbol M=M\hat{\boldsymbol z}$。球内外都无自由电流，可以写 $\boldsymbol H=-\nabla\psi$。与均匀磁化的角分布相容、在球心有限且在无穷远衰减的内外势可写为

$$
\psi_{\rm in}=C r\cos\theta,
\qquad
\psi_{\rm out}=C\frac{a^3}{r^2}\cos\theta.
$$

两者在球面相接，保证 $\boldsymbol H$ 的切向分量连续。球面内外的法向 $H$ 分量分别为 $-C\cos\theta$ 和 $2C\cos\theta$。利用法向 $B$ 连续，以及球内 $\boldsymbol B=\boldsymbol H+4\pi\boldsymbol M$、球外 $\boldsymbol B=\boldsymbol H$，得到

$$
-C+4\pi M=2C,
\qquad
B_0=-C+4\pi M=\frac{8\pi M}{3}.
$$

球的总磁矩大小为 $\mathcal M=(4\pi a^3/3)M$，所以 $B_0=2\mathcal M/a^3$。代回电动势得

$$
\boxed{\mathcal E_{A\to B}=\frac{\Omega\mathcal M}{ac}}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When the sphere rotates about its direction of magnetization, it generates a static field, and, since no currents flow within the sphere, we find from (63.6) that $\operatorname{curl}(\mathbf{v} \times \mathbf{B}) = 0$ . Hence the integral of $\mathbf{v} \times \mathbf{B}$ along the closed contour $OACBO$ (Fig. 39) is zero, and so the integration along $ACB$ in formula (63.9) may be replaced by one along the path $AOB$ , which lies inside the sphere. The integral along the segment $AO$ of the axis of rotation is zero, since $\Omega$ and r are parallel; the integral along the radius $OB$ gives, since $\mathbf{B}$ and $\Omega$ are parallel within the sphere,

$$
\mathcal {E} = \frac {1}{c} \int_ {0} ^ {a} B _ {0} \Omega r d r = B _ {0} \Omega a ^ {2} / 2 c,
$$

where $a$ is the radius of the sphere and $B_0$ the magnetic induction in it. In a uniformly magnetized sphere (in the absence of an external field) the induction is related to the magnetization by $B_0 + 2H = 0$ (cf. (8.1)) and $B_0 - H = 4\pi M$ , whence $B_0 = 8\pi M / 3$ . In terms of the total magnetic moment $\mathcal{M}$ of the sphere we have finally $\sigma = \Omega \mathcal{M} / c\alpha$ .

---
