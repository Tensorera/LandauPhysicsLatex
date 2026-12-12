## 题面

> [中文第 8 卷 · §95 · 第 2 题 · 原书 PDF 第 424 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s95-problems.tex) / [英文第 8 卷 · §95 · 第 2 题 · 原书 PDF 第 343 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s95-problems.tex)

平面波入射到开有圆孔的理想导电平面屏上。孔的半径 $a$ 远小于波长 $\lambda$。求穿过圆孔的衍射光强度（瑞利，1897）。

## 解答

### 解题思路

小孔的远场由垂直于屏的电偶极矩和平行于屏的磁偶极矩决定。先用互补圆盘确定这两个偶极矩，再用无孔屏表面的入射场与反射场之和求其激发强度。斜入射时，电、磁偶极的干涉会改变角分布，但在透射半球上的积分为零。

### 互补圆盘的静态极化率

取屏为 $xy$ 平面，透射侧为 $z>0$。记 $\boldsymbol E_0$、$\boldsymbol H_0$ 为无孔屏表面入射波与反射波的合场。理想导体边界条件使 $\boldsymbol E_0$ 只有法向分量，$\boldsymbol H_0$ 只有切向分量。在孔径尺度内，这两个场可视为均匀场。

小孔的互补圆盘条件是盘面上的总法向电场与总切向磁场为零。静电上，前一条件对应 $\varepsilon=0$ 的薄盘，由法向 $\boldsymbol D$ 连续得到。静磁上，后一条件对应 $\mu\to\infty$ 的薄盘，由切向 $\boldsymbol H$ 连续得到。

为计算极化率，用半轴为 $a,a,b$ 的扁椭球取 $b\to0$ 的极限。设 $L_j$ 为沿主轴 $j$ 的退极化因子。在高斯单位制下，若材料的相对介电常量为 $\varepsilon_{\rm d}$，则 $\mathcal P_j$ 与外场之比为

$$
\frac{\mathcal P_j}{E_{0j}}
=\frac{a^2b}{3}\frac{\varepsilon_{\rm d}-1}
{1+L_j(\varepsilon_{\rm d}-1)}.
$$

这是由均匀内场 $E_{{\rm in},j}=E_{0j}-4\pi L_jP_j$、极化强度 $P_j=(\varepsilon_{\rm d}-1)E_{{\rm in},j}/(4\pi)$ 和 $\mathcal P_j=(4\pi a^2b/3)P_j$ 联立得到的。磁极化率同样可由 $\mu_{\rm d}$ 代替 $\varepsilon_{\rm d}$ 求得。扁椭球有

$$
L_x=L_y=\frac{a^2b}{2}\int_0^\infty
\frac{\mathrm ds}{(s+a^2)^2\sqrt{s+b^2}}
\simeq\frac{b}{2a}\int_0^\infty\frac{\mathrm du}{(1+u)^2\sqrt u}
=\frac{\pi b}{4a},
\qquad
L_z=1-2L_x.
$$

因此，先对法向电响应取 $\varepsilon_{\rm d}=0$，对切向磁响应取 $\mu_{\rm d}\to\infty$，再令 $b\to0$，得到圆盘的偶极矩

$$
\boldsymbol{\mathcal P}_{\rm 盘}
=-\frac{2a^3}{3\pi}\boldsymbol E_0,
\qquad
\boldsymbol{\mathcal M}_{\rm 盘}
=\frac{4a^3}{3\pi}\boldsymbol H_0.
$$

圆盘的散射场在屏平面反射下，$E_z$ 和 $\boldsymbol H_t$ 为偶分量，$\boldsymbol E_t$ 和 $H_z$ 为奇分量。设透射场为圆盘上半空间散射场的 $C$ 倍。为了使孔内的切向电场连续、孔外的切向电场为零，入射侧对无孔屏场的修正取为圆盘下半空间散射场的 $-C$ 倍。盘面上圆盘散射场的偶分量恰好抵消均匀外场。于是孔内偶分量的连续条件给出 $-C=1+C$，即 $C=-1/2$。求强度时可略去共同的负号，因此用圆盘的两个偶极矩各乘 $1/2$ 即可。

### 透射半球的角分布和总功率

记 $k=\omega/c$，以 $\boldsymbol n$ 表示透射方向，$\mathrm d\Omega$ 表示立体角元。略去 $e^{-i\omega t}$，对线偏振入射波取实的均方根场振幅，因此真空中入射能流密度为 $cE^2/(4\pi)$。远区磁场的偶极辐射振幅正比于

$$
\boldsymbol n\times\boldsymbol{\mathcal P}
+\boldsymbol{\mathcal M}
-\boldsymbol n(\boldsymbol n\cdot\boldsymbol{\mathcal M}).
$$

代入小孔的等效偶极矩，并用 $cR^2|\boldsymbol H'|^2/(4\pi)$ 计算单位立体角内的功率，得到

$$
\begin{aligned}
\frac{\mathrm d I}{\mathrm d\Omega}
&=\frac{c}{4\pi}\frac{k^4a^6}{9\pi^2}
\left|\boldsymbol n\times\boldsymbol E_0
-2\boldsymbol n\times(\boldsymbol H_0\times\boldsymbol n)\right|^2\\
&=\frac{c}{4\pi}\frac{k^4a^6}{9\pi^2}
\left[
|\boldsymbol n\times\boldsymbol E_0|^2
+4|\boldsymbol n\times\boldsymbol H_0|^2
+4\boldsymbol n\cdot(\boldsymbol H_0\times\boldsymbol E_0)
\right].
\end{aligned}
$$

在透射半球 $\Omega_+$ 上，$\int_{\Omega_+}n_i n_j\,\mathrm d\Omega=(2\pi/3)\delta_{ij}$，所以任一固定矢量 $\boldsymbol V$ 都有 $\int_{\Omega_+}|\boldsymbol n\times\boldsymbol V|^2\,\mathrm d\Omega=(4\pi/3)|\boldsymbol V|^2$。又因为 $\boldsymbol H_0\times\boldsymbol E_0$ 平行于屏，而 $\int_{\Omega_+}\boldsymbol n\,\mathrm d\Omega=\pi\hat{\boldsymbol z}$，交叉项积分为零。故总透射功率为

$$
\boxed{I=\frac{\omega^4a^6}{27\pi^2c^3}
\bigl(|\boldsymbol E_0|^2+4|\boldsymbol H_0|^2\bigr).}
$$

### 两种入射偏振及自然光

设入射面为 $xz$ 平面，入射传播方向为 $(\sin\alpha,0,\cos\alpha)$，$\alpha$ 为入射角。透射方向为

$$
\boldsymbol n=(\sin\vartheta\cos\varphi,\ \sin\vartheta\sin\varphi,\ \cos\vartheta),
\qquad 0\le\vartheta\le\frac{\pi}{2}.
$$

这里 $\vartheta$ 从透射侧法线量起，$\varphi$ 从入射面的正 $x$ 方向量起。定义衍射截面 $\mathrm d\sigma=\mathrm dI/[cE^2/(4\pi)]$，其中 $E$ 是入射电场振幅。

**（a）入射电场垂直于入射面。** 取入射电场为 $-E\hat{\boldsymbol y}$。反射场使切向电场相消、切向磁场相加，故 $\boldsymbol E_0=0$，$\boldsymbol H_0=2E\cos\alpha\,\hat{\boldsymbol x}$。代入角分布式和总功率式得

$$
\frac{\mathrm d\sigma_a}{\mathrm d\Omega}
=\frac{16k^4a^6}{9\pi^2}\cos^2\alpha
(1-\sin^2\vartheta\cos^2\varphi),
\qquad
\sigma_a=\frac{64k^4a^6}{27\pi}\cos^2\alpha.
$$

**（b）入射电场平行于入射面。** 取入射电场为 $E(\cos\alpha,0,-\sin\alpha)$，则入射磁场沿 $+\hat{\boldsymbol y}$。反射使法向电场与切向磁场加倍，故 $\boldsymbol E_0=-2E\sin\alpha\,\hat{\boldsymbol z}$，$\boldsymbol H_0=2E\hat{\boldsymbol y}$。角分布中的电偶极项、磁偶极项和干涉项分别正比于 $\sin^2\alpha(1-n_z^2)/4$、$1-n_y^2$ 和 $-\sin\alpha\,n_x$。于是

$$
\frac{\mathrm d\sigma_b}{\mathrm d\Omega}
=\frac{16k^4a^6}{9\pi^2}
\left[
\cos^2\vartheta
+\sin^2\vartheta\left(\cos^2\varphi+\frac14\sin^2\alpha\right)
-\sin\vartheta\sin\alpha\cos\varphi
\right],
$$

$$
\sigma_b=\frac{64k^4a^6}{27\pi}
\left(1+\frac14\sin^2\alpha\right).
$$

**自然光。** 两种入射偏振等强且互不相干，微分截面取两式的算术平均，总截面为

$$
\boxed{\sigma_{\rm 自然光}
=\frac{\sigma_a+\sigma_b}{2}
=\frac{64k^4a^6}{27\pi}
\left(1-\frac38\sin^2\alpha\right).}
$$

在正入射时，截面数量级为 $a^2(ka)^4$，小孔的透射功率因而比照射到孔面积上的入射功率小一个 $(ka)^4$ 的量级。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION: As stated above, this problem is equivalent to that of diffraction by a circular disc with $\mu = \alpha$ , and, since $a < 2$ , we have the case of scattering by a small particle. According to 892, in order to solve the latter problem it is necessary to determine the static electric and magnetic polarizabilities of the disc. The field $\mathbf{E}_0$ is perpendicular to the plane of the disc, and the boundary condition $E_{r} = 0$ is formally identical with the condition in electrostatics at the boundary of a body with $\varepsilon = 0$ . The field $\mathbf{H}_0$ is parallel to the disc, and the boundary condition $H_{r} = 0$ corresponds to a magnetostatic problem with $\mu = \alpha$ . Hence, the electric and magnetic properties are (see §4. Problem 4 and §5. Problem 4) $\phi = -2\sigma\mathbf{E}_{r} / 3\pi$ , $\phi = 4\sigma\mathbf{H}_0 / 3\pi$ . In going to the problem of diffractive material in the scattering formula (95.4), divide these expressions by 2 and then substitute them in the scattering formula (92.1).

Thus the intensity of radiation diffracted into a solid angle do is†

$$
\begin{array}{r l} \mathrm{d} I & = \frac {c}{4 \pi} \frac {\omega^ {4} a ^ {6}}{9 \pi^ {2} c ^ {4}} \left\{\mathbf {n} \times \mathbf {E} _ {0} - 2 \mathbf {n} \times (\mathbf {H} _ {0} \times \mathbf {n}) \right\} ^ {2} \mathrm{d} o \\ & = \frac {c}{4 \pi} \frac {\omega^ {4} a ^ {6}}{9 \pi^ {2} c ^ {4}} \left\{(\mathbf {n} \times \mathbf {E} _ {0}) ^ {2} + 4 (\mathbf {n} \times \mathbf {H} _ {0}) ^ {2} + 4 \mathbf {n} \cdot \mathbf {H} _ {0} \cdot \mathbf {E} _ {0} \right\} \mathrm{d} o. \end{array}
$$

The total diffracted intensity is obtained by integration over a hemisphere, and is

$$
I = \frac {\omega^ {4} a ^ {6}}{2 7 \pi^ {2} c ^ {3}} (E _ {0} ^ {2} + 4 H _ {0} ^ {2}).
$$

The diffraction cross-section may be defined as the ratio of the intensity of diffracted radiation to the energy flux density in the incident wave $cE^{2} / 4\pi$ (letters without suffixes refer to the incident wave). Two modes of polarization of the incident wave may be distinguished:

<!-- Source PDF p. 344 -->

(a) the vector E in the incident wave is perpendicular to the plane of incidence (the xz-plane), i.e. it is parallel to the plane of the screen (the xy-plane). The sum of t the fields in the incident and reflected waves at the surface of the screen is

$$
E _ {0} = 0, \quad H _ {\mathrm{O} x} = 2 H \cos \alpha = 2 E \cos \alpha
$$

( $\alpha$ being the angle of incidence). Hence

$$
\mathrm{d} \sigma = \frac {1 6 a ^ {6} \omega^ {4}}{9 \pi^ {2} c ^ {4}} \cos^ {2} \alpha (1 - \sin^ {2} 9 \cos^ {2} \phi) \mathrm{d} o,
$$

where $\vartheta$ is the angle between the direction of diffraction $\mathbf{n}$ and the normal to the screen (the $z$ -axis), and $\phi$ is the azimuth of the vector $\mathbf{n}$ with respect to the plane of incidence. The total cross-section is

$$
\sigma = (6 4 \omega^ {4} a ^ {6} / 2 7 \pi c ^ {4}) \cos^ {2} \alpha .
$$

(b) the vector $\mathbf{E}$ lies in the plane of incidence. Then $E_0 = E_{0z} = -2E\sin \alpha$ , $H_0 = H_{0y} = 2H = 2E$ . The differential cross-section is

$$
\mathrm{d} \sigma = \frac {1 6 a ^ {6} \omega^ {4}}{9 \pi^ {2} c ^ {4}} \left\{\cos^ {2} \vartheta + \sin^ {2} \vartheta (\cos^ {2} \phi + \frac {1}{4} \sin^ {2} \alpha) - \sin \vartheta \sin \alpha \cos \phi \right\} \mathrm{d} o,
$$

and the total cross-section is $\sigma = (64a^{6}\omega^{4} / 27\pi c^{4})(1 + \frac{1}{4}\sin^{2}\alpha)$ .

For natural incident light $\sigma = (64a^{6}\omega^{4} / 27\pi c^{4})$ $(1 - \frac{3}{8}\sin^{2}\alpha)$ .

<!-- Source footnote, PDF p. 343 -->
† The factor $e^{-i\omega t}$ is omitted; E and H are real.

---
