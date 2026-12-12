## 题面

> [中文第 8 卷 · §90 · 第 4 题 · 原书 PDF 第 405 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s90-problems.tex) / [英文第 8 卷 · §90 · 第 4 题 · 原书 PDF 第 327 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s90-problems.tex)

理想导体壁的共振器中充满介电常量为 $\varepsilon_0$ 的无色散透明介电体，磁导率为 $1$。试确定介电常量发生小的空间变化 $\delta\varepsilon(\mathbf r)$ 时，本征频率的一阶改变。

## 解答

### 解题思路

将扰动前后的麦克斯韦方程交叉相乘，利用器壁的切向电场条件消去表面项。介电常量只进入电位移项，因此局部扰动对频移的贡献以未扰动电场的平方为权重。

### 积分恒等式与一阶频移

用 $\mathbf E_0,\mathbf H_0$ 表示频率为 $\omega_0$ 的未扰动复场，用 $\mathbf E,\mathbf H$ 表示频率为 $\omega=\omega_0+\delta\omega$ 的扰动复场。采用高斯单位制和 $e^{-i\omega t}$ 约定，扰动场满足

$$
\nabla\times\mathbf E=\frac{i\omega}{c}\mathbf H,\qquad
\nabla\times\mathbf H=-\frac{i\omega}{c}
  (\varepsilon_0+\delta\varepsilon)\mathbf E.
$$

未扰动场满足相同形式的方程，其中 $\omega=\omega_0$、$\delta\varepsilon=0$。展开两个叉积的散度，代入两组旋度方程，得

$$
\begin{aligned}
\nabla\cdot(\mathbf E\times\mathbf H_0^*
+\mathbf E_0^*\times\mathbf H)
&=\frac{i}{c}(\omega-\omega_0)\mathbf H\cdot\mathbf H_0^*\\
&\quad +\frac{i}{c}
\bigl[\omega(\varepsilon_0+\delta\varepsilon)-\omega_0\varepsilon_0\bigr]
\,\mathbf E\cdot\mathbf E_0^*.
\end{aligned}
$$

器壁上 $\mathbf E_t=\mathbf E_{0t}=0$，故对空腔积分后左端为零。略去 $\delta\omega\,\delta\varepsilon$，并在已经乘有一阶小量的各项中取 $\mathbf E=\mathbf E_0$、$\mathbf H=\mathbf H_0$，有

$$
0=\delta\omega\int_{\rm 腔}(|\mathbf H_0|^2+\varepsilon_0|\mathbf E_0|^2)\,dV
+\omega_0\int_{\rm 腔}\delta\varepsilon(\mathbf r)|\mathbf E_0|^2\,dV.
$$

再对未扰动场的 $\nabla\cdot(\mathbf E_0\times\mathbf H_0^*)$ 积分。其表面通量为零，散度等于 $(i\omega_0/c)(|\mathbf H_0|^2-\varepsilon_0|\mathbf E_0|^2)$，所以 $\int_{\rm 腔}|\mathbf H_0|^2\,dV=\varepsilon_0\int_{\rm 腔}|\mathbf E_0|^2\,dV$。因此

$$
\boxed{\displaystyle
\frac{\delta\omega}{\omega_0}
=-\frac{\int_{\rm 腔}\delta\varepsilon(\mathbf r)|\mathbf E_0|^2\,dV}
{2\varepsilon_0\int_{\rm 腔}|\mathbf E_0|^2\,dV}}.
$$

若 $\delta\varepsilon$ 为常量，公式化为 $-\delta\varepsilon/(2\varepsilon_0)$，与均匀填充时 $\omega\propto\varepsilon^{-1/2}$ 的一阶展开一致。

若频率简并，应在该简并空间求出扰动选定的模式。把未扰动电场基底按 $\int_{\rm 腔}\varepsilon_0\mathbf E_i^*\cdot\mathbf E_j\,dV=\delta_{ij}$ 归一化，对各基底场应用上述积分恒等式，所得 $\delta\omega/\omega_0$ 为矩阵 $-\tfrac12\int_{\rm 腔}\delta\varepsilon\,\mathbf E_i^*\cdot\mathbf E_j\,dV$ 的本征值。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The unperturbed field $\mathbf{E}_0, \mathbf{H}_0$ in the resonator satisfies the equations $\operatorname{curl} \mathbf{E}_0 = i\omega_0\mathbf{H}_0 / c$ , $\operatorname{curl} \mathbf{H}_0 = -i\omega_0\varepsilon_0\mathbf{E}_0 / c$ , and the perturbed field $\mathbf{E}$ , $\mathbf{H}$ satisfies $\operatorname{curl} \mathbf{E} = i(\omega_0 + \delta \omega)\mathbf{H} / c$ , $\operatorname{curl} \mathbf{H} = -i(\omega_0\varepsilon_0 + \omega_0\delta \varepsilon + \varepsilon_0\delta \omega)\mathbf{E} / c$ , the term in $\delta \omega \delta \varepsilon$ being neglected. Using these four equations as in Problem 3, we find

$$
\begin{array}{r} \mathrm{div} [ (\mathbf {E} \times \mathbf {H} _ {0} ^ {*}) + (\mathbf {E} _ {0} ^ {*} \times \mathbf {H}) ] = i (\omega_ {0} \delta \varepsilon + \varepsilon_ {0} \delta \omega) \mathbf {E} \cdot \mathbf {E} _ {0} ^ {*} / c + i \delta \omega \mathbf {H} \cdot \mathbf {H} _ {0} ^ {*} / c \\ \cong i (\omega_ {0} \delta \varepsilon + \varepsilon_ {0} \delta \omega) \mathbf {E} _ {0} \cdot \mathbf {E} _ {0} ^ {*} / c + i \delta \omega \mathbf {H} _ {0} \cdot \mathbf {H} _ {0} ^ {*} / c \end{array}
$$

whence

$$
\delta \omega / \omega_ {0} = - \int | \mathbf {E} _ {0} | ^ {2} \delta \varepsilon d V / 2 \varepsilon_ {0} \int | \mathbf {E} _ {0} | ^ {2} d V.
$$

In deriving the last expression, we have used the fact that for a dielectric-filled resonator the relation (90.5) becomes

$$
\int | \mathbf {H} _ {0} | ^ {2} \mathrm{d} V = \varepsilon_ {0} \int | \mathbf {E} _ {0} | ^ {2} \mathrm{d} V,
$$

as is clear from (90.9).

---
