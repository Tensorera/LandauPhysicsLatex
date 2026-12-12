## 题面

> [中文第 3 卷 · §81 · 第 1 题 · 原书 PDF 第 303 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s81-problems.tex) / [英文第 3 卷 · §81 · 第 1 题 · 原书 PDF 第 328 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s81-problems.tex)

基态氢原子与质子 $\mathrm H^+$ 结合成氢分子离子 $\mathrm H_2^+$。求核间距 $R$ 远大于玻尔半径时的电子谱项。采用原子单位。

## 解答

### 解题思路

在大核距下，电子可局域在任一质子附近，两个近乎简并的局域态形成偶、奇两个分子态。能级差可由核间中垂面上的波函数及其法向导数求出，而两个能级的平均值主要由质子电场对氢原子的极化决定。

### 把能级差化为中垂面积分

令核 1 和核 2 分别位于 $x=R/2$ 和 $x=-R/2$，电子到它们的距离分别为 $r_1,r_2$。在原子单位下，把核间排斥计入谱项 $U(R)$，固定核的哈密顿量为

$$
\hat H=-\frac12\nabla^2-\frac1{r_1}-\frac1{r_2}+\frac1R.
$$

两个谱项在 $R\to\infty$ 时都趋于基态氢原子的能量 $E_0=-1/2$。由两个 $1s$ 局域态形成的分子态轴向投影为零，对含核轴平面的反射为偶，电子自旋为 $1/2$，所以谱项为 ${}^2\Sigma_g^+$ 和 ${}^2\Sigma_u^+$。将相应的归一化实波函数记为 $\psi_g,\psi_u$，并选取 $\psi_u$ 的相位，使右半空间中的两个波函数同号。定义

$$
\phi=\frac{\psi_g+\psi_u}{\sqrt2},\qquad
\phi_L=\frac{\psi_g-\psi_u}{\sqrt2}.
$$

在大核距下，$\phi$ 局域在核 1 附近，$\phi_L$ 局域在核 2 附近。由于这两个分子态均轴对称，中心反演的偶、奇性也就是对中垂面 $x=0$ 的偶、奇性。因此在该平面上 $\partial_x\psi_g=0$，$\psi_u=0$。

用 $\psi_g$ 乘 $\psi_u$ 的薛定谔方程，用 $\psi_u$ 乘 $\psi_g$ 的方程，相减后对右半空间积分。势能项消去，动能项给出边界积分。右半空间在中垂面上的外法向为 $-\hat{\mathbf x}$，故

$$
(U_u-U_g)\int_{x>0}\psi_g\psi_u\,\mathrm d^3r
=\frac12\iint_{x=0}\psi_g\,\partial_x\psi_u\,\mathrm dy\,\mathrm dz
=\iint_{x=0}\phi\,\partial_x\phi\,\mathrm dy\,\mathrm dz.
$$

在右半空间，两波函数都近似为 $\phi/\sqrt2$，而 $\phi$ 的范数几乎全在该半空间，故左侧的重叠积分趋于 $1/2$。于是能级差的首项由

$$
U_u-U_g\simeq 2\iint_{x=0}\phi\,\partial_x\phi\,\mathrm dy\,\mathrm dz
$$

给出。这个积分只确定分裂，两条曲线的共同能移还须另算。

### 求透入核间区域的局域波函数

在右侧写成 $\phi=a(\mathbf r)e^{-r_1}/\sqrt\pi$。其中 $e^{-r_1}/\sqrt\pi$ 是孤立氢原子的 $1s$ 波函数，缓变因子 $a$ 描述另一个质子对尾部的影响，在核 1 邻域与 $a\simeq1$ 匹配。求分裂首项时，可取共同谱项为 $E_0$，于是只含电子动能与两项电子吸引势的方程所用能量为 $E_0-1/R$。这里减去的是已经显式计入 $\hat H$ 的核间排斥，孤立氢的 $E_0$ 就是 $-1/2$。

利用 $1s$ 波函数满足的单中心方程，代入后得

$$
\frac12\nabla^2 a-\nabla r_1\cdot\nabla a
+\left(\frac1{r_2}-\frac1R\right)a\simeq0.
$$

在核 1 与中垂面之间、靠近核轴的区域，$\nabla r_1\simeq-\hat{\mathbf x}$，而 $r_2\simeq R/2+x$。在控制尾部的这段区域内，$a$ 在核距尺度上变化，二阶导数低一阶。保留主项，得到

$$
\frac{\mathrm da}{\mathrm dx}
+\left(\frac1{R/2+x}-\frac1R\right)a=0.
$$

从核 1 一侧的归一化条件 $a(R/2)\simeq1$ 积分，得到

$$
a(x)\simeq\frac{2R}{R+2x}\exp\left(\frac{x}{R}-\frac12\right),
\qquad
a(0)\simeq 2\exp(-1/2).
$$

中垂面上令 $\rho^2=y^2+z^2$，则 $r_1=\sqrt{R^2/4+\rho^2}$。因 $2r_1=R+2\rho^2/R+\cdots$，表面积分的主要贡献来自 $\rho=O(\sqrt R)$，远小于 $R$，这也说明了近轴近似适用于该积分。$\partial_x a$ 对法向导数的贡献比指数因子的导数低一阶。保留 $\partial_x e^{-r_1}=(R/2r_1)e^{-r_1}$ 在中垂面上的值，并用 $\rho\,\mathrm d\rho=r_1\,\mathrm dr_1$，于是

$$
\begin{aligned}
\iint_{x=0}\phi\,\partial_x\phi\,\mathrm dy\,\mathrm dz
&\simeq \frac{4\exp(-1)}{\pi}
\int_{R/2}^{\infty}\exp(-2r_1)\,
\frac{R}{2r_1}\,2\pi r_1\,\mathrm dr_1\\
&=2R\exp(-R-1).
\end{aligned}
$$

因此偶态较低，分裂的首项为

$$
U_u-U_g=4R\exp(-R-1)[1+o(1)].
$$

### 加入共同的极化能移

在局域于核 1 的氢原子附近，另一质子的电子吸引势的常数项 $-1/R$ 与核间排斥 $+1/R$ 相消。基态氢原子的电荷分布为球对称，永久偶极矩及更高阶永久多极矩均为零。领先的幂次能移来自偶极相互作用的二阶效应。原子单位下，质子在氢原子处的场强为 $R^{-2}$，基态氢的静态极化率为 $\alpha=9/2$，所以共同的极化能移为

$$
\Delta U_{\mathrm{pol}}=-\frac12\alpha R^{-4}
=-\frac{9}{4R^4}.
$$

将平均值和分裂分别写出，可以保留各自的渐近精度。令 $\overline U=(U_g+U_u)/2$，则

$$
\begin{aligned}
\overline U-E_0&=-\frac{9}{4R^4}+o(R^{-4}),\\
U_g&=\overline U-2R\exp(-R-1)[1+o(1)],\\
U_u&=\overline U+2R\exp(-R-1)[1+o(1)].
\end{aligned}
$$

只保留首个共同极化项和首个交换分裂项时，$U_{g,u}-E_0\simeq-9/(4R^4)\mp2R\exp(-R-1)$，上号对应偶态。两个修正的绝对值在 $R\simeq10.8$ 时接近。对这一截断表达式的奇态曲线求导，极值满足

$$
\frac{9}{R^5}=2(R-1)\exp(-R-1).
$$

大核距一侧的解为 $R\simeq12.6$，相应极小值为 $U_u-E_0\simeq-5.8\times10^{-5}$ 原子单位，即约 $-1.6\times10^{-3}\,\mathrm{eV}$。这里的数值以 $\mathrm H+\mathrm H^+$ 解离阈值为零点，并受略去的高阶极化项和交换修正影响。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. This problem is analogous in form to §50, Problem 3: instead of two one-dimensional potential wells we have here two three-dimensional wells (round the two nuclei) with axial symmetry about the line joining the nuclei. The level $\updownarrow E_{\theta} = -\frac{1}{2}$ (the ground level of the hydrogen atom) is split into two levels $U_{\theta}(R)$ and $U_{\nu}(R)$ (the terms $^{2}\Sigma_{\theta}^{+}$ and

$^{2}\Sigma_{u^{+}}$ , corresponding to the electron wave functions

$$
\psi_ {0, u} (x, y, z) = \frac {1}{\sqrt {2}} [ \psi_ {0} (x, y, z) \pm \psi_ {0} (- x, y, z) ],
$$

which are symmetrical and antisymmetrical about the plane $x = 0$ which bisects the line joining the nuclei (which are at $(\pm \frac{1}{2} R, 0, 0)$ ). Here $\psi_0(x, y, z)$ is the wave function of the electron in one of the potential wells. Exactly as in §50, Problem 3, we find

$$
U _ {g, u} (R) - E _ {0} = \mp \int \int \psi_ {0} \frac {\partial \psi_ {0}}{\partial x} \mathrm{d} y \mathrm{d} z,\tag{1}
$$

where the integration is over the plane $x = 0$ .

The function $\psi_0$ (corresponding to motion around nucleus 1, say, at $x = \frac{1}{2} R$ ) is sought in the form

$$
\psi_ {0} = \frac {a}{\sqrt {\pi}} e ^ {- r _ {1}},\tag{2}
$$

where $a$ is a slowly varying function (for a hydrogen atom, $a = 1$ ). The function $\psi_0$ must satisfy Schrödinger's equation

$$
\frac {1}{2} \triangle \psi + \left(- \frac {1}{2} - \frac {1}{R} + \frac {1}{r _ {1}} + \frac {1}{r _ {2}}\right) \psi = 0,\tag{3}
$$

where $r_{1}, r_{2}$ are the distances of the electron from nuclei 1 and 2. In this equation the total energy of the electron is $E_{0}-1/R$ , since $E_{0}$ itself includes the energy 1/R of the Coulomb repulsion of the nuclei.

Since the function $\psi_0$ decreases rapidly away from the $x$ -axis, only the region where $y$ and $z$ are small compared with $R$ is important in the integral (1). For $y, z \ll R$ , substitution of (2) in (3) gives

$$
\frac {\partial a}{\partial x} + \frac {a}{\frac {1}{2} R + x} - \frac {a}{R} = 0;
$$

here we have neglected the second derivatives of the slowly varying function $a$ and put $r_{1} \approx \frac{1}{2} R + x$ . The solution of this equation which becomes unity as $x \to \frac{1}{2} R$ (i.e. in the neighbourhood of nucleus 1) is

$$
a = \frac {2 R}{R + 2 x} \exp \left(\frac {x}{R} - \frac {1}{2}\right).
$$

Formula (1) now gives

$$
\begin{array}{r l} U _ {g, u} - E _ {0} = & \mp \frac {4}{\pi e} \int_ {R / 2} ^ {\infty} e ^ {- 2 r _ {1}}. 2 \pi r _ {1} \mathrm{d} r _ {1} \\ = & \mp 2 R e ^ {- R - 1}. \end{array}
$$

The amount of the splitting is‡

$$
U _ {g} - U = - 4 R e ^ {- R - 1}.\tag{4}
$$

At sufficiently large distances thus expression decreases exponentially and becomes less than the effect in the second approximation with respect to the dipole interaction of the H atom and the $\mathbf{H}^+$ ion. Since the polarizability of the hydrogen atom in the normal state is 9/2 (see (77.9)), and the field of the $\mathbf{H}^+$ ion is $\varepsilon = 1 / R^2$ , the corresponding interaction energy

is $-9/4R^{4}$ , and when this is taken into account we have

$$
U _ {g, \mathbf {u}} (R) - E _ {0} = \mp \frac {2}{e} R e ^ {- R} - \frac {9}{4 R ^ {4}}.\tag{5}
$$

The second term becomes comparable with the first when $R = 10 \cdot 8$ . It may also be noted that the term $U_{u}$ has a minimum of $-5 \cdot 8 \times 10^{-5}$ atomic unit $(-1 \cdot 6 \times 10^{-3} \mathrm{eV})$ when $R = 12 \cdot 6$ .

Original footnotes

$\dagger$ Here we are using atomic units.

$\dagger$ The corresponding result for the $H_{2}$ molecule, according to the papers quoted above, is

$U_{g} - U_{u} = -1\cdot 64R^{5 / 2}e^{-2R}$

† Note that the effect sought is therefore determined by the range of distances at which the electron interacts in the same way with both nuclei

[Source: Quantum Mechanics, §81, Problem 1, English PDF pp. 328–330.]

---
