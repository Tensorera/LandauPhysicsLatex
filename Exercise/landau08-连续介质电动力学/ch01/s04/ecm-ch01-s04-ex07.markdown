## 题面

> [中文第 8 卷 · §4 · 第 7 题 · 原书 PDF 第 53 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex) / [英文第 8 卷 · §4 · 第 7 题 · 原书 PDF 第 41 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex)

接地导电平面位于 $z=0$，平面上有一个以原点为圆心、半径为 $a$ 的圆孔。在下半空间 $z<0$ 的远处，电场为沿 $+z$ 方向的均匀场 $\mathcal E\hat{\mathbf z}$，上半空间远处无外加电场。求开孔后的电场及导电平面两面的电荷分布。采用高斯单位制。

## 解答

### 解题思路

圆孔边界适合用半轴为 $a,a,0$ 的扁椭球坐标描述。先分别在上下半空间构造与远处电场相容的电势，再用孔中电势及其法向导数连续的条件把两半空间的解接起来。

### 坐标与两半空间的电势

令 $\rho=\sqrt{x^2+y^2}$。在 $z\ne0$ 时，设 $\xi\ge0$ 和 $\eta\le0$ 是方程
$$
\frac{\rho^2}{a^2+s}+\frac{z^2}{s}=1
$$
的两根，并记 $u=\sqrt{\xi}$、$q=\sqrt{-\eta}$。将方程化为二次多项式，由根的乘积以及在 $s=-a^2$ 处的值可得
$$
z^2=\frac{\xi(-\eta)}{a^2},\qquad
\rho^2=(a^2+\xi)\left(1+\frac{\eta}{a^2}\right).
$$
所以 $z=\operatorname{sgn}(z)u q/a$。导体部分 $\rho>a$ 取 $\eta=0$，圆孔内部 $\rho<a$ 取 $\xi=0$。第一式也确定了坐标变换的量纲，根号内的分母应为 $a^2$。

在每个半空间内取 $\varphi=zF(\xi)$。把椭球外部电势的微分方程用于半轴 $a,a,0$ 和 $z$ 方向，可知 $F'$ 正比于 $1/(\xi^{3/2}(\xi+a^2))$。定义
$$
G(u)=\frac a u-\arctan\frac a u,\qquad
\frac{\mathrm dG(\sqrt{\xi})}{\mathrm d\xi}
=-\frac{a^3}{2\xi^{3/2}(\xi+a^2)}.
$$
这个导数也核定了英文 OCR 中积分分母的指数应为 $3/2$。由于远处 $G(u)=O(u^{-3})$，上下两侧可分别写成
$$
\varphi_\pm=B_\pm z+D_\pm zG(u),\qquad
B_+=0,\qquad B_-=-\mathcal E,
$$
其中 $+$ 表示上半空间。对于孔内固定的 $\rho<a$，令 $q_0=\sqrt{a^2-\rho^2}$。当 $z\to0$ 时，$q=q_0+O(z^2)$，而 $u=a|z|/q$。因此
$$
zG(u)=\pm q_0-\frac{\pi}{2}z+O(z^2).
$$
电势连续要求 $D_+=-D_-$。孔内没有电荷层，$\partial_z\varphi$ 也连续，故 $B_+-\pi D_+/2=B_--\pi D_-/2$。解得 $D_+=\mathcal E/\pi$、$D_-=-\mathcal E/\pi$。

令 $t=\operatorname{sgn}(z)\sqrt{\xi}$，并用取主值的 $\arctan$ 定义 $A(t)=\pi/2-\arctan(t/a)$。完整电势可以写成
$$
\boxed{\varphi(\rho,z)=\frac{\mathcal E}{\pi}\bigl(q-zA(t)\bigr).}
$$
$t>0$ 时 $A(t)=\arctan(a/t)$，$t<0$ 时 $A(t)=\pi-\arctan(a/|t|)$。这说明把两侧写入同一个公式时，原式中反正切的取值范围应延续到 $(0,\pi)$，从而实现孔面上的匹配以及下半空间的均匀远场。导体上 $q=z=0$，电势满足接地条件。

### 孔内电场与导体两面的电荷

空间中的电场由 $\mathbf E=-\nabla\varphi$ 给出。在孔内 $z=0$、$\rho<a$，电势及法向导数为
$$
\varphi(\rho,0)=\frac{\mathcal E}{\pi}\sqrt{a^2-\rho^2},
\qquad
\partial_z\varphi(\rho,0)=-\frac{\mathcal E}{2}.
$$
所以孔内平面上的电场为
$$
E_\rho=\frac{\mathcal E\rho}{\pi\sqrt{a^2-\rho^2}},
\qquad E_z=\frac{\mathcal E}{2}.
$$

在导体部分 $\rho>a$，切向场为零。定义
$$
L=\sqrt{\rho^2-a^2},\qquad
\alpha=\arctan\frac aL=\arcsin\frac a\rho.
$$
从上、下侧趋近导体时，$t\to L,-L$，而 $q=a|z|/\sqrt{\xi}$。故两侧的法向场分量为
$$
E_z(0^+)=\frac{\mathcal E}{\pi}\left(\alpha-\frac aL\right),
\qquad
E_z(0^-)=\frac{\mathcal E}{\pi}\left(\pi-\alpha+\frac aL\right).
$$
上、下表面的外法线分别沿 $+\hat{\mathbf z}$ 和 $-\hat{\mathbf z}$，由 $E_n=4\pi\sigma$ 得
$$
\boxed{\sigma_+(\rho)=-\frac{\mathcal E}{4\pi^2}
\left(\frac aL-\alpha\right),\qquad
\sigma_-(\rho)=-\frac{\mathcal E}{4\pi^2}
\left(\pi-\alpha+\frac aL\right),\qquad \rho>a.}
$$
孔缘的 $1/L$ 奇性可积。远离孔时，$\sigma_+$ 趋于零，$\sigma_-$ 趋于 $-\mathcal E/(4\pi)$。

### 上半空间远场与上表面总电荷

令 $r=\sqrt{\rho^2+z^2}$。在上半空间的远处，$\xi\sim r^2$，而 $G(u)=a^3/(3u^3)+O(a^5/u^5)$，因此
$$
\varphi\sim\frac{\mathcal E a^3}{3\pi}\frac{z}{r^3}.
$$
这是沿 $+z$ 方向的偶极型远场，等效偶极矩为 $p_z=\mathcal E a^3/(3\pi)$。场强按 $r^{-3}$ 衰减，无穷远半球的净电通量为零。由孔进入上半空间的净通量全部由上表面吸收。

孔的面积为 $\pi a^2$，孔面上 $E_z=\mathcal E/2$。在上半空间应用高斯定律，取平面部分的外法线朝下，有
$$
-\frac{\mathcal E}{2}\pi a^2-4\pi Q_+=0.
$$
故上表面的总感应电荷为
$$
\boxed{Q_+=-\frac{\mathcal E a^2}{8}.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The xy-plane with a circular aperture of radius $a$ and centre at the origin may be regarded as the limit of the hyperboloids of revolution of one sheet

$$
\frac {\rho^ {2}}{a ^ {2} - | \eta |} - \frac {z ^ {2}}{| \eta |} = 1, \qquad \rho^ {2} = x ^ {2} + y ^ {2},
$$

as $|\eta| \to 0$ . These hyperboloids are one of the families of coordinate surfaces in a system of oblate spheroidal coordinates with $c = 0$ . The Cartesian coordinate $z$ , according to (4.9), is given in terms of $\xi$ and $\eta$ by $z = \sqrt{\xi(|\eta|)/a}$ , and $\sqrt{\xi}$ must be taken with the positive and negative sign in the upper and lower half-space respectively.

Let us seek a solution in the form $\phi = -\mathfrak{E}_zF(\xi)$ . For the function $F(\xi)$ we obtain

$$
F (\xi) = \text { constant } \times \int \frac {\mathrm{d} \xi}{\xi^ {2} (\xi + a ^ {2})} = \text { constant } \times \left[ \frac {a}{\sqrt {\xi}} - \tan^ {- 1} \frac {a}{\sqrt {\xi}} \right];
$$

the constant of integration is put equal to zero in accordance with the condition $\phi = 0$ for $z \to +\infty$ , i.e. $\sqrt{\xi} \to +\infty$ . The inverse tangent of a negative quantity must be taken as $\tan^{-1}(a / -\sqrt{\xi}) = \pi - \tan^{-1}(a / \sqrt{\xi})$ , and not as $-\tan^{-1}(a / \sqrt{\xi})$ since the potential would then be discontinuous at the aperture ( $\bar{\xi} = 0$ ). The constant coefficient is chosen so that, for $z \to -\infty$ (i.e. for $\sqrt{\xi} \to -\infty$ and $\tan^{-1}(a / \sqrt{\xi}) \to \pi$ ), $\phi \to -\bar{\xi} z$ , and so we finally

<!-- Source PDF p. 42 -->

have

$$
\phi = - \frac {\mathfrak {E} z}{\pi} \left[ \tan^ {- 1} \frac {a}{\sqrt {\xi}} - \frac {a}{\sqrt {\xi}} \right] = - \frac {\mathfrak {E}}{\pi} \sqrt {| \eta |} \left[ \frac {\sqrt {\xi}}{a} \tan^ {- 1} \frac {a}{\sqrt {\xi}} - 1 \right].
$$

On the conducting plane $\eta = 0$ and the potential is zero, as it should be. At large distances $r = \sqrt{(z^2 + \rho^2)}$ from the aperture we have $\xi \cong r^2$ , and the potential (in the upper half-space) is

$$
\phi \cong \frac {\mathfrak {E} a ^ {2}}{3 \pi} \frac {\sqrt {- \eta}}{\xi} = \mathfrak {E} a ^ {3} z / 3 \pi r ^ {3},
$$

i.e. we have a dipole field, the moment of the dipole being $\mathcal{P} = \mathfrak{G}\alpha^{3}/3\pi$ .

i.e. we have a dipole field, the moment of the dipole being $0 \sim r^{3}$ . The field decreases as $1/r^{3}$ , and therefore the flux of the field through an infinitely remote surface (in the half-space z > 0) is zero. This means that all the lines of force passing through the aperture reach the upper side of the conducting plane.

The distribution of charge on the conducting plane is given by

$$
\sigma = \mp \frac {1}{4 \pi} \left[ \frac {\partial \phi}{\partial z} \right] _ {z = 0} = \mp \frac {a}{4 \pi \sqrt {\xi}} \frac {\partial \phi}{\partial \sqrt {- \eta}} = \pm \frac {\mathfrak {E}}{4 \pi^ {2}} \left[ \tan^ {- 1} \frac {a}{\sqrt {\xi}} - \frac {a}{\sqrt {\xi}} \right],
$$

where the upper and lower signs refer to the upper and lower sides of the plane respectively. According to the formula

$$
\frac {\rho^ {2}}{a ^ {2} + \xi} + \frac {z ^ {2}}{\xi} = 1,
$$

which relates $\xi$ to $\rho, z$ , we have $\sqrt{\xi} = \pm \sqrt{(\rho^2 - a^2)}$ on the plane $z = 0$ . Thus the charge distribution on the lower side of the conducting plane is given by the formula

$$
\sigma = - \frac {\mathfrak {E}}{4 \pi^ {2}} \left(\pi - \sin^ {- 1} \frac {a}{\rho} + \frac {a}{\sqrt {\left(\rho^ {2} - a ^ {2}\right)}}\right).
$$

As $\rho \to \infty$ , we have $\sigma = -\mathfrak{E}/4\pi$ , as we should expect. On the upper side

$$
\sigma = - \frac {\mathfrak {E}}{4 \pi^ {2}} \left(\frac {a}{\sqrt {(\rho^ {2} - a ^ {2})}} - \sin^ {- 1} \frac {a}{\rho}\right).
$$

The total induced charge on the upper side of the plane is finite:

$$
e ^ {\prime} = \int_ {a} ^ {\infty} \sigma \cdot 2 \pi \rho \cdot d \rho = - \frac {1}{8} a ^ {2} \mathfrak {E}.
$$

---
