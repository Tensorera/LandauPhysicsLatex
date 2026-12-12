## 题面

> [中文第 8 卷 · §90 · 第 3 题 · 原书 PDF 第 404 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s90-problems.tex) / [英文第 8 卷 · §90 · 第 3 题 · 原书 PDF 第 327 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s90-problems.tex)

在理想导体壁的真空共振器中放入一个小球，其电极化率和磁极化率分别为 $\alpha_e$ 和 $\alpha_m$。试求由此引起的共振器本征频率移动。小球的尺度远小于未扰动场在球心附近显著变化的尺度。

## 解答

### 解题思路

将有球与无球的场代入一条互易型积分恒等式。导体壁使表面积分为零，频移便由球内感应电流与原电场的重叠决定，再把这项重叠化为电偶极矩和磁偶极矩的贡献。

### 将频移写成感应电流积分

采用高斯单位制和 $e^{-i\omega t}$ 约定。记无球时的频率和复场为 $\omega,\mathbf E,\mathbf H$，有球时为 $\omega_1,\mathbf E_1,\mathbf H_1$，令 $\delta\omega=\omega_1-\omega$。用等效感应电流 $\mathbf j_1$ 表示小球的全部电、磁响应，则

$$
\nabla\times\mathbf E_1=\frac{i\omega_1}{c}\mathbf H_1,\qquad
\nabla\times\mathbf H_1=-\frac{i\omega_1}{c}\mathbf E_1+\frac{4\pi}{c}\mathbf j_1.
$$

无球方程把下标 $1$ 去掉并令电流为零。利用 $\nabla\cdot(\mathbf A\times\mathbf B)=\mathbf B\cdot\nabla\times\mathbf A-\mathbf A\cdot\nabla\times\mathbf B$，有

$$
\begin{aligned}
\nabla\cdot(\mathbf E_1\times\mathbf H^*+\mathbf E^*\times\mathbf H_1)
&=\mathbf H^*\cdot\nabla\times\mathbf E_1
-\mathbf E_1\cdot\nabla\times\mathbf H^*\\
&\quad+\mathbf H_1\cdot\nabla\times\mathbf E^*
-\mathbf E^*\cdot\nabla\times\mathbf H_1\\
&=\frac{i\delta\omega}{c}
  (\mathbf H_1\cdot\mathbf H^*+\mathbf E_1\cdot\mathbf E^*)
-\frac{4\pi}{c}\mathbf j_1\cdot\mathbf E^* .
\end{aligned}
$$

两组场的切向电场在器壁上均为零，所以左端的体积分等于零。右端的场重叠已乘有 $\delta\omega$，求一阶频移时可在重叠积分中取未扰动场。于是

$$
i\delta\omega\int_{\rm 腔} (|\mathbf E|^2+|\mathbf H|^2)\,dV
=4\pi\int_{\rm 球}\mathbf j_1\cdot\mathbf E^*\,dV.
$$

### 电、磁偶极矩的贡献

设球心为 $\mathbf r_0$，写 $\mathbf s=\mathbf r-\mathbf r_0$，$\mathbf E_0=\mathbf E(\mathbf r_0)$，$\mathbf H_0=\mathbf H(\mathbf r_0)$。在球内展开 $\mathbf E^*(\mathbf r)$。常量项用电荷连续性方程得到 $\int\mathbf j_1\,dV=-i\omega_1\mathbf p$，其中 $\mathbf p$ 为感应电偶极矩。线性项中，场梯度的反对称部分给出磁偶极贡献

$$
\frac12\int_{\rm 球}(\mathbf s\times\mathbf j_1)\cdot
(\nabla\times\mathbf E^*)_{\mathbf r_0}\,dV
=c\,\mathbf m\cdot(\nabla\times\mathbf E^*)_{\mathbf r_0}
=-i\omega\,\mathbf m\cdot\mathbf H_0^*.
$$

这里 $\mathbf m=(1/2c)\int_{\rm 球}\mathbf s\times\mathbf j_1\,dV$，最后一步用的是无球场的法拉第方程。线性项的对称部分涉及电四极矩，在只保留小球偶极响应的近似中略去。采用题给极化率的定义，若 $V_0$ 是球体积，则 $\mathbf p=V_0\alpha_e\mathbf E_0$，$\mathbf m=V_0\alpha_m\mathbf H_0$。在一阶项中取 $\omega_1=\omega$，得到

$$
\int_{\rm 球}\mathbf j_1\cdot\mathbf E^*\,dV
=-i\omega V_0(\alpha_e|\mathbf E_0|^2+\alpha_m|\mathbf H_0|^2).
$$

### 一阶频移和衰减

对未扰动场积分恒等式 $\nabla\cdot(\mathbf E\times\mathbf H^*)=(i\omega/c)(|\mathbf H|^2-|\mathbf E|^2)$，导体壁仍使表面积分为零，故两种场的平方积分相等。代入上式得

$$
\boxed{\displaystyle
\frac{\delta\omega}{\omega}
=-\frac{V_0(\alpha_e|\mathbf E_0|^2+\alpha_m|\mathbf H_0|^2)}
{(1/2\pi)\int_{\rm 腔}|\mathbf H|^2\,dV}}.
$$

若极化率为复数，$\operatorname{Re}\delta\omega$ 是实频移。按所用时间约定，场振幅的衰减率为 $\gamma=-\operatorname{Im}\delta\omega$，能量按 $e^{-2\gamma t}$ 衰减。

公式可直接用于非简并模。若未扰动频率简并，应在该简并空间选择使扰动对角化的模式。例如把基底按 $\int_{\rm 腔}(\mathbf E_i^*\cdot\mathbf E_j+\mathbf H_i^*\cdot\mathbf H_j)\,dV=\delta_{ij}$ 归一化，则 $\delta\omega/\omega$ 是矩阵 $-4\pi V_0(\alpha_e\mathbf E_i^*(\mathbf r_0)\cdot\mathbf E_j(\mathbf r_0)+\alpha_m\mathbf H_i^*(\mathbf r_0)\cdot\mathbf H_j(\mathbf r_0))$ 的本征值。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $\mathbf{E}$ and $\mathbf{H}$ be the fields in the resonator without the sphere. $\mathbf{E}_1$ and $\mathbf{H}_1$ those when the sphere is present. The fields $\mathbf{E}$ and $\mathbf{H}$ satisfy the equations (90.1); $\mathbf{E}_1$ and $\mathbf{H}_1$ satisfy

$$
\operatorname{curl} \mathbf {E} _ {1} = i \omega_ {1} \mathbf {H} _ {1} / c, \quad \operatorname{curl} \mathbf {H} _ {1} = 4 \pi \mathbf {j} _ {1} / c - i \omega_ {1} \mathbf {E} _ {1} / c,\tag{1}
$$

where $j_{1}$ is the current density in the sphere. We multiply the first of these equations by $H^{*}$ , the second by $-E^{*}$ , take the complex conjugates of equations (90.1), and multiply them by $H_{1}$ and $-E_{1}$ respectively. Addition of all four equations then gives

$$
\operatorname{div} \left[ \mathbf {E} _ {1} \times \mathbf {H} ^ {*} + \mathbf {E} ^ {*} \times \mathbf {H} _ {1} \right] = i \delta \omega (\mathbf {H} _ {1} \cdot \mathbf {H} ^ {*} + \mathbf {E} _ {1} \cdot \mathbf {E} ^ {*}) / c - 4 \pi \mathrm{j} _ {1} \cdot \mathbf {E} ^ {*} / c,
$$

where $\delta\omega=\omega_{1}-\omega$ is the required frequency shift. This equation is next integrated over the volume of the resonator. The left-hand side is zero, by Gauss's theorem, since at the wall $\mathbf{E}_{4}=\mathbf{E}_{14}=0$ . Since the sphere is small, the main contribution to the integral of the first term on the right arises at large distances from the sphere; at such distances, however, the field perturbation due to the sphere is small, and so we can put $\mathbf{E}_{1}\cong\mathbf{E},\mathbf{H}_{1}\cong\mathbf{H}$ . The integral of the second term is transformed as in §89 (and Problem 1 there), giving

$$
\begin{array}{r} \int \mathbf {j} _ {1} \cdot \mathbf {E} ^ {*} \mathrm{d} V = - i \omega (\mathcal {P} \cdot \mathbf {E} _ {0} ^ {*} + \mathcal {M} \cdot \mathbf {H} _ {0} ^ {*}) \\ = - i \omega V _ {0} (\alpha_ {e} | \mathbf {E} _ {0} | ^ {2} + \alpha_ {m} | \mathbf {H} _ {0} | ^ {2}), \end{array}
$$

where $\mathbf{E}_0\equiv \mathbf{E}(\mathbf{r}_0),H_0\equiv H(\mathbf{r}_0),\mathbf{r}_0$ is the position of the sphere, and $V_{0}$ is its volume; the sphere is supposed to be so small that the fields $\mathbf{E}$ and $\pmb{H}$ do not vary appreciably across it.

Thus, with (90.5), we find the frequency shift

$$
\frac {\delta \omega}{\omega} = - \frac {\alpha_ {e} | \mathbf {E} _ {0} | ^ {2} + \alpha_ {m} | \mathbf {H} _ {0} | ^ {2}}{\int | \mathbf {H} | ^ {2} \mathrm{d} V / 2 \pi} V _ {0}.
$$

If the polarizabilities are complex, this formula gives both the frequency shift and the damping of the characteristic oscillations.

---
