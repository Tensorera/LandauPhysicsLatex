## 题面

> [中文第 8 卷 · §4 · 第 4 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex) / [英文第 8 卷 · §4 · 第 4 题 · 原书 PDF 第 40 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex)

半径为 $a$ 的未带电薄导体圆盘平行于均匀外电场放置。求圆盘上的感应电荷分布及其电偶极矩。采用高斯单位制。

原题附注指出，若圆盘垂直于外场放置，在零厚度极限下，圆盘外的电场仍保持均匀，两面分别感生面电荷密度 $\pm\mathcal E/(4\pi)$，其中 $\mathcal E$ 是外场强度。

## 解答

### 解题思路

把圆盘看成短半轴 $c$ 趋于零的扁旋转椭球。外场沿盘面时，感应面电荷密度取决于外法线沿场方向的分量与该方向退极化因子的比值，这两项都随 $c$ 趋于零，须先求出它们的首项再取极限。

### 取扁椭球极限

令圆盘位于 $xy$ 平面，外场为 $\mathcal E\hat{\mathbf x}$，其中 $\hat{\mathbf x}$ 为 $x$ 方向的单位矢量。取半轴为 $a,a,c$ 的中性导体椭球，其表面满足
$$
\frac{x^2+y^2}{a^2}+\frac{z^2}{c^2}=1.
$$
中性导体椭球在均匀外场中的面电荷密度为 $\sigma_c=\mathcal E\nu_x/(4\pi n_x)$，其中 $\boldsymbol\nu$ 是外法线单位矢量，$n_x$ 是沿 $x$ 方向的退极化因子。这里
$$
n_x=n_y=\frac{a^2c}{2}\int_0^\infty
\frac{\mathrm ds}{(s+a^2)^2\sqrt{s+c^2}}.
$$
在 $n_x/c$ 的积分中取 $c\to0$，再令 $s=a^2t^2$，得到
$$
\lim_{c\to0}\frac{n_x}{c}
=\frac{1}{a}\int_0^\infty\frac{\mathrm dt}{(1+t^2)^2}
=\frac{\pi}{4a}.
$$
因此 $n_x=n_y=\pi c/(4a)+o(c/a)$，而由 $n_x+n_y+n_z=1$ 得 $n_z=1-\pi c/(2a)+o(c/a)$。

以 $\rho=\sqrt{x^2+y^2}$、$x=\rho\cos\phi$ 表示盘面极坐标。对固定的 $\rho<a$，椭球上下两面有 $z=\pm c\sqrt{1-\rho^2/a^2}$，且
$$
\nu_x
=\frac{x}{a^2}
\left(\frac{\rho^2}{a^4}+\frac{z^2}{c^4}\right)^{-1/2}
=\frac{xc}{a^2\sqrt{1-\rho^2/a^2}}\bigl(1+o(1)\bigr).
$$
这里主导项来自分母中的 $|z|/c^2$。上下两面的 $\nu_x$ 同号，故**每一面**的面电荷密度均为
$$
\boxed{\sigma_+(\rho,\phi)=\sigma_-(\rho,\phi)
=\frac{\mathcal E\,\rho\cos\phi}{\pi^2\sqrt{a^2-\rho^2}},
\qquad 0\le \rho<a.}
$$
若把两面的电荷合并为一张平面电荷层，其面密度为 $2\sigma_+$。沿 $x$ 反射时密度变号，所以圆盘总电荷为零。

边缘处的发散可积。事实上，椭球每一面向盘面投影时，$\mathrm dS=\mathrm dx\,\mathrm dy/|\nu_z|$，而 $\nu_x/|\nu_z|=xc/(a^2\sqrt{1-\rho^2/a^2})$。所以对有限 $c$，投影电荷密度也已经具有同一个可积的径向因子，取极限时边缘无需另加线电荷。

### 计算电偶极矩

由反射对称性，偶极矩只有 $x$ 分量。计入两面，
$$
\begin{aligned}
p_x
&=2\int_{\rho<a}x\,\sigma_+\,\mathrm dS\\
&=\frac{2\mathcal E}{\pi^2}
\int_0^{2\pi}\cos^2\phi\,\mathrm d\phi
\int_0^a\frac{\rho^3\,\mathrm d\rho}{\sqrt{a^2-\rho^2}}.
\end{aligned}
$$
角积分为 $\pi$。径向积分令 $\rho=a\sin t$，得 $a^3\int_0^{\pi/2}\sin^3t\,\mathrm dt=2a^3/3$，因此
$$
\boxed{\mathbf p=\frac{4a^3}{3\pi}\,\mathcal E\hat{\mathbf x}.}
$$
偶极矩沿外场方向，且在 $c\to0$ 时保有有限的 $a^3$ 量级。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let us regard the disc as the limit of a spheroid when the semiaxis $c$ tends to zero. The depolarizing factor along this axis (the $z$ -axis) tends to 1, and those along the $x$ and $y$ axes tend to zero: $n^{(r)} = 1 - \pi c / 2a$ , $n^{(x)} = n^{(r)} = \pi c / 4a$ , by (4.34). The component $v_{x}$ of the unit vector along the normal to the surface of the spheroid tends to zero:

$$
v _ {x} = \frac {x}{a ^ {2}} \left(\frac {x ^ {2} + y ^ {2}}{a ^ {4}} + \frac {z ^ {2}}{c ^ {4}}\right) ^ {- \frac {1}{2}} \rightarrow \frac {x}{a ^ {2}} \frac {c ^ {2}}{z} = \frac {x c}{a ^ {2}} \left(1 - \frac {x ^ {2} + y ^ {2}}{a ^ {2}}\right) ^ {- \frac {1}{2}}.
$$

Hence the charge density is

$$
\sigma = \frac {\mathfrak {E}}{4 \pi} \frac {v _ {x}}{n ^ {(x)}} = \frac {\mathfrak {E} \rho \cos \phi}{\pi^ {2} \sqrt {(a ^ {2} - \rho^ {2})}},
$$

where $\rho$ and $\phi$ are polar coordinates in the plane of the disc.

<!-- Source PDF p. 41 -->

The dipole moment of the disc is obtained from formula (4.26), and is $P = 4a^{3}C/3\pi$ . Thus it is proportional to $a^{3}$ , and not to the “volume” $a^{2}c$ of the disc.

<!-- Source footnote, PDF p. 40 -->
† The problem for a disc lying perpendicular to the field is trivial: the field remains uniform in all space, and charges $\sigma = \pm \mathcal{E} / 4\pi$ are induced on the two sides of the disc.

---
