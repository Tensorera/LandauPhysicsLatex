## 题面

> [中文第 8 卷 · §102 · 第 1 题 · 原书 PDF 第 458 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s102-problems.tex) / [英文第 8 卷 · §102 · 第 1 题 · 原书 PDF 第 371 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s102-problems.tex)

波沿旋转介电体的转轴传播。试确定波的偏振面如何旋转。

## 解答

### 解题思路

线偏振可分解为两个反向旋转的圆偏振，偏振面转角等于它们累积相位差的一半。先用运动介质的本构关系求两支波的运动学劈裂，再计入共转系中介电响应及其频率色散。

### 由运动介质的本构关系得到波动方程

采用高斯单位制和时间因子 $e^{-\mathrm i\omega t}$。设介质以角速度 $\boldsymbol\Omega$ 刚体转动，速度为 $\mathbf v=\boldsymbol\Omega\times\mathbf r$。取 $\mu=1$，记静止介质的介电常数为 $\varepsilon=\varepsilon^{(0)}(\omega)$。以下保留转动的一阶项。

先单独计算运动学贡献。在介质的局部静止系用 $\mathbf D'=\varepsilon\mathbf E'$、$\mathbf B'=\mathbf H'$。将这些关系按 $v/c$ 一阶变换到实验室系，并解出 $\mathbf E$ 和 $\mathbf B$，得到
$$
\mathbf E=\frac{\mathbf D}{\varepsilon}
-\frac{\varepsilon-1}{\varepsilon c}\mathbf v\times\mathbf H,\qquad
\mathbf B=\mathbf H+\frac{\varepsilon-1}{\varepsilon c}\mathbf D\times\mathbf v.
$$
对 $\nabla\times\mathbf E=(\mathrm i\omega/c)\mathbf B$ 再取一次旋度，用 $\nabla\times\mathbf H=-(\mathrm i\omega/c)\mathbf D$ 消去 $\nabla\times\mathbf H$，并用 $\nabla\cdot\mathbf D=0$，得
$$
\nabla^2\mathbf D+\frac{\varepsilon\omega^2}{c^2}\mathbf D
+\frac{\varepsilon-1}{c}\nabla\times\nabla\times(\mathbf v\times\mathbf H)
+\frac{\mathrm i\omega(\varepsilon-1)}{c^2}\nabla\times(\mathbf D\times\mathbf v)=0.
$$
英文材料在 $\mathbf v\times\mathbf H$ 一项漏了一个旋度。这里的双旋度来自对法拉第方程再次取旋度，且使该项与 $\nabla^2\mathbf D$ 具有相同量纲。

### 沿轴传播时的运动学劈裂

在已经含有 $\mathbf v$ 的两项内，可使用零阶平面波场。由于 $\mathbf k\parallel\boldsymbol\Omega$ 且 $\mathbf v\cdot\mathbf k=0$，场的相位沿 $\mathbf v$ 的方向不变。利用 $\nabla\cdot\mathbf v=0$ 和 $(\mathbf A\cdot\nabla)\mathbf v=\boldsymbol\Omega\times\mathbf A$，得到
$$
\nabla\times(\mathbf v\times\mathbf H)=\boldsymbol\Omega\times\mathbf H,
\qquad
\nabla\times(\mathbf D\times\mathbf v)=\mathbf D\times\boldsymbol\Omega.
$$
对第一式再取旋度。用零阶关系 $\mathbf H=c\,\mathbf k\times\mathbf D/(\omega\varepsilon)$，以及与轴向传播相应的 $(\mathbf k\cdot\boldsymbol\Omega)\mathbf k=k^2\boldsymbol\Omega$，有
$$
\begin{aligned}
\nabla\times(\boldsymbol\Omega\times\mathbf H)
&=-\mathrm i(\mathbf k\cdot\boldsymbol\Omega)\mathbf H\\
&=\frac{\mathrm i c k^2}{\omega\varepsilon}\,\mathbf D\times\boldsymbol\Omega
=\frac{\mathrm i\omega}{c}\,\mathbf D\times\boldsymbol\Omega.
\end{aligned}
$$
最后一步用了零阶色散关系 $k^2=\varepsilon\omega^2/c^2$。两个运动项给出相等的贡献，因而
$$
\nabla^2\mathbf D+\frac{\varepsilon\omega^2}{c^2}\mathbf D
+\frac{2\mathrm i\omega(\varepsilon-1)}{c^2}\mathbf D\times\boldsymbol\Omega=0.
$$
代入平面波形式并令 $n=ck/\omega$，可写为
$$
(n^2-\varepsilon)\mathbf D
=\mathrm i\,\mathbf D\times
\frac{2(\varepsilon-1)}{\omega}\boldsymbol\Omega.
$$
对照旋性本构关系 $\mathbf D=\varepsilon\mathbf E+\mathrm i\mathbf E\times\mathbf g$ 给出的横向波方程 $(n^2-\varepsilon)\mathbf D=\mathrm i\mathbf D\times\mathbf g$，可读出运动学回转矢量
$$
\mathbf g_{\mathrm{运动}}=\frac{2(\varepsilon-1)}{\omega}\boldsymbol\Omega.
$$

### 介电响应的贡献与偏振面转角

取 $+z$ 沿传播方向，$\Omega_\parallel=\boldsymbol\Omega\cdot\hat{\mathbf k}$。在共转坐标系中，实验室系的圆偏振 $\hat{\mathbf x}\mp\mathrm i\hat{\mathbf y}$ 分别具有频率 $\omega\pm\Omega_\parallel$。因此，两种偏振所感受到的介电常数各有一阶改变量 $\pm\Omega_\parallel\,\mathrm d\varepsilon/\mathrm d\omega$。再按 (102.3) 记共转系中介电张量对转动的显式线性响应系数为 $\lambda_2^{(\mathrm C)}$，其回转矢量贡献为 $\lambda_2^{(\mathrm C)}\boldsymbol\Omega$。总回转矢量为
$$
\mathbf g=
\left[
\frac{2(\varepsilon-1)}{\omega}
+\frac{\mathrm d\varepsilon}{\mathrm d\omega}
+\lambda_2^{(\mathrm C)}
\right]\boldsymbol\Omega.
$$

令 $n_0=\sqrt{\varepsilon}$，$g_\parallel=\mathbf g\cdot\hat{\mathbf k}$，则两圆偏振的折射率为 $n_\pm\simeq n_0\pm g_\parallel/(2n_0)$。若初始偏振沿 $x$，传播距离 $L$ 后两分量分别积累相位 $k_\pm L$。叠加后，除去公共相位，电场方向为 $\hat{\mathbf x}\cos\psi+\hat{\mathbf y}\sin\psi$，其中 $\psi=(k_+-k_-)L/2$。因此，以绕传播方向按右手定则转动为正，
$$
\psi=
\frac{\omega L\,\Omega_\parallel}{2cn_0}
\left[
\frac{2(\varepsilon-1)}{\omega}
+\frac{\mathrm d\varepsilon}{\mathrm d\omega}
+\lambda_2^{(\mathrm C)}
\right].
$$
在自由电子高频极限，$\varepsilon=1-\omega_{\mathrm p}^2/\omega^2$，其中 $\omega_{\mathrm p}^2=4\pi Ne^2/m$。此时 $2(\varepsilon-1)/\omega=-2\omega_{\mathrm p}^2/\omega^3$，而 $\mathrm d\varepsilon/\mathrm d\omega=2\omega_{\mathrm p}^2/\omega^3$。这两项在主导阶相消，剩余转角取决于显式材料响应 $\lambda_2^{(\mathrm C)}$ 及超出该高频近似的项。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The problem amounts to determining the gyration vector, which is the sum of two parts: the contribution (102.3) from the change in the permittivity and its dispersion, and the "kinematic" part due to the presence of the velocity in the relations (76.10), (76.11); the latter part is to be calculated.

In Maxwell's equations

$$
\operatorname{curl} \mathbf {E} = i \omega \mathbf {B} / c, \quad \operatorname{curl} \mathbf {H} = - i \omega \mathbf {D} / c, \quad \operatorname{div} \mathbf {B} = 0, \quad \operatorname{div} \mathbf {D} = 0,\tag{1}
$$

we express E and B in terms of D and H according to (76.10) and (76.11) with $\mu = 1$ , take the curl of the first equation, and use the remaining equations. The result is

$$
\triangle \mathbf {D} + \frac {\varepsilon \omega^ {2}}{c ^ {2}} \mathbf {D} + \frac {\varepsilon - 1}{c} \operatorname{curl} (\mathbf {v} \times \mathbf {H}) + \frac {i \omega (\varepsilon - 1)}{c ^ {2}} \operatorname{curl} (\mathbf {D} \times \mathbf {v}) = 0;\tag{2}
$$

here we write $\varepsilon$ in place of $\varepsilon^{(0)}$ as used in the text of §102. Since all formulae are valid only as far as the first order in $v$ , the higher-order terms are omitted.

The last two terms in (2) give the required effect. We expand them and substitute $v = \Omega \times r$ , obtaining

$$
\operatorname{curl} (\mathbf {v} \times \mathbf {H}) = - \mathbf {H} \times \boldsymbol {\Omega}, \quad \operatorname{curl} (\mathbf {D} \times \mathbf {v}) = \mathbf {D} \times \boldsymbol {\Omega}.
$$

When these differentiations have been carried out, the coordinate dependence of all remaining quantities reduces to factors $e^{ik \cdot r}$ , with $k \| \Omega$ according to the condition stated. Lastly, since in the zero-order approximation with respect to $v$ we have $H = ck \times E / \omega$ , $k^2 = \varepsilon \omega^2 / c^2$ , equation (2) becomes

$$
\triangle \mathbf {D} + \frac {\varepsilon \omega^ {2}}{c ^ {2}} \mathbf {D} + 2 i \omega \frac {\varepsilon - 1}{c ^ {2}} \mathbf {D} \times \boldsymbol {\Omega} = 0
$$

Or

$$
\left(\frac {1}{n _ {0} ^ {2}} - \frac {1}{n ^ {2}}\right) \mathbf {D} - \frac {2 i (\varepsilon - 1)}{\omega \varepsilon^ {2}} \mathbf {D} \times \boldsymbol {\Omega} = 0,\tag{3}
$$

where $n_{0}^{2} = \varepsilon$ and n is the refractive index in the rotating body. Comparison of (3) with (101.11) and (101.17) shows that the “kinematic” contribution to the gyration vector is $2(\varepsilon - 1)\Omega/\omega$ (E. Fermi, 1923). The rotation of the plane of polarization of the wave is given by the total vector

$$
\mathbf {g} = \left\{\frac {2 (\varepsilon - 1)}{\omega} + \frac {\mathrm{d} \varepsilon}{\mathrm{d} \omega} + \lambda_ {2} ^ {(C)} \right\} \boldsymbol {\Omega}.
$$

In the high-frequency limit, when the atomic electrons in the substance may be regarded as free, $\varepsilon$ is given by (78.1), the first two terms in the brackets cancelling.

---
