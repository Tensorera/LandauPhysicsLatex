## 题面

> [中文第 8 卷 · §115 · 第 1 题 · 原书 PDF 第 517 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch14-ex-s115-problems.tex) / [英文第 8 卷 · §115 · 第 1 题 · 原书 PDF 第 421 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch14-ex-s115-problems.tex)

带电粒子在单轴非磁性晶体内匀速运动。分别求下列两种情形的切连科夫辐射波矢锥。

(a) 粒子沿光轴运动。

(b) 粒子垂直于光轴运动。取速度方向为 $x$ 轴、光轴为 $z$ 轴。按图 62 的约定，波矢与 $x$ 轴的夹角为 $\theta$，绕 $x$ 轴的方位角 $\varphi$ 从 $xy$ 平面起算。

（维·列·金兹堡，1940）

## 解答

### 解题思路

匀速电荷只能与满足 $\omega=\mathbf k\cdot\mathbf v$ 的傅里叶分量同步。将这个条件分别与寻常波、非寻常波的色散关系联立，求出允许的波矢方向，再用 $\mathbf v\cdot\mathbf E$ 判断电荷能否激发这些波。

### 同步条件与两种波的色散关系

取光轴为 $z$ 轴，记垂直和平行于光轴的主介电常数为 $\varepsilon_\perp$、$\varepsilon_\parallel$。在所考察的透明频段，两者均为正，且 $\mu=1$。若有频率色散，以下各式中的介电常数均取在所考察的频率 $\omega$。记 $k_\perp^2=k_x^2+k_y^2$。两种波的色散关系为

$$
\begin{aligned}
\text{寻常波}\qquad
&\frac{k_\perp^2+k_z^2}{\varepsilon_\perp}
=\frac{\omega^2}{c^2},\\
\text{非寻常波}\qquad
&\frac{k_\perp^2}{\varepsilon_\parallel}
+\frac{k_z^2}{\varepsilon_\perp}
=\frac{\omega^2}{c^2}.
\end{aligned}
$$

寻常波的 $\mathbf E$ 垂直于由 $\mathbf k$ 和光轴构成的主截面，且 $\mathbf D=\varepsilon_\perp\mathbf E$，所以第一式直接来自平面波方程。对非寻常波，可令 $\mathbf k=(k_\perp,0,k_z)$，因 $\mathbf D$ 在主截面内且与 $\mathbf k$ 垂直，可取 $\mathbf D\propto(k_z,0,-k_\perp)$。代入

$$
k^2\mathbf E-\mathbf k(\mathbf k\cdot\mathbf E)
=\frac{\omega^2}{c^2}\mathbf D
$$

并使用 $E_x=D_x/\varepsilon_\perp,\ E_z=D_z/\varepsilon_\parallel$，即可得到第二式。

沿粒子轨道 $\mathbf r=\mathbf vt$，波的相位随时间的变化率为 $\mathbf k\cdot\mathbf v-\omega$。辐射要求该变化率为零。电流与该波的耦合则正比于 $e\mathbf v\cdot\mathbf E$，所以同步条件允许的波仍可能因偏振而无法激发。

### (a) 粒子沿光轴运动

令 $\mathbf v=v\hat{\mathbf z}$。寻常波的电场始终垂直于 $\hat{\mathbf z}$，所以 $\mathbf v\cdot\mathbf E=0$，即使满足同步条件也不会激发寻常波。

对非寻常波，同步条件给出 $k_z=\omega/v$。设 $\theta$ 为 $\mathbf k$ 与光轴的夹角，代入色散关系得

$$
\frac{k_\perp^2}{\varepsilon_\parallel}
=k_z^2\left(\frac{v^2}{c^2}-\frac{1}{\varepsilon_\perp}\right),
$$

从而波矢锥的半顶角满足

$$
\boxed{
\tan^2\theta
=\frac{\varepsilon_\parallel}{\varepsilon_\perp}
\left(\frac{v^2}{c^2}\varepsilon_\perp-1\right),
\qquad
v>\frac{c}{\sqrt{\varepsilon_\perp}} .
}
$$

等号处锥退化到光轴，此时电场也垂直于速度。超过阈值后，轴对称性保证波矢锥为圆锥，辐射强度沿方位角均匀分布。

若以 $\vartheta$ 表示能流方向与光轴的夹角，非寻常波的能流在主截面内，方向平行于定频波矢面的法线，其横向与轴向分量分别正比于 $k_\perp/\varepsilon_\parallel$ 和 $k_z/\varepsilon_\perp$。因此光线锥的半顶角满足

$$
\tan\vartheta=\frac{\varepsilon_\perp}{\varepsilon_\parallel}\tan\theta.
$$

### (b) 粒子垂直于光轴运动

按图 62 的角度约定，

$$
k_x=k\cos\theta,\qquad
k_y=k\sin\theta\cos\varphi,\qquad
k_z=k\sin\theta\sin\varphi.
$$

同步条件为 $k_x=\omega/v$，所以正频率的波矢位于前向半空间。对寻常波，将 $k=(\omega/c)\sqrt{\varepsilon_\perp}$ 代入便得到圆锥

$$
\boxed{
\cos\theta=\frac{c}{v\sqrt{\varepsilon_\perp}},
\qquad
v>\frac{c}{\sqrt{\varepsilon_\perp}} .
}
$$

寻常波的偏振方向平行于 $\hat{\mathbf z}\times\mathbf k=(-k_y,k_x,0)$，所以该波与电荷的耦合随方位角变化。在 $xz$ 平面内，$k_y=0$，电场沿 $y$，因此这个平面内无寻常波辐射。

对非寻常波，将 $k_z=k\sin\theta\sin\varphi$ 和 $\omega=vk\cos\theta$ 代入色散关系，约去 $k^2$，得到

$$
\frac{1-\sin^2\theta\sin^2\varphi}{\varepsilon_\parallel}
+\frac{\sin^2\theta\sin^2\varphi}{\varepsilon_\perp}
=\frac{v^2}{c^2}\cos^2\theta .
$$

用 $\sin^2\theta=1-\cos^2\theta$ 整理，

$$
\boxed{
\cos^2\theta=
\frac{\varepsilon_\perp+
(\varepsilon_\parallel-\varepsilon_\perp)\sin^2\varphi}
{\varepsilon_\perp\varepsilon_\parallel v^2/c^2+
(\varepsilon_\parallel-\varepsilon_\perp)\sin^2\varphi},
\qquad
v>\frac{c}{\sqrt{\varepsilon_\parallel}} .
}
$$

取 $\cos\theta>0$。分子的表达式在两个正主介电常数之间取值，分母减去分子等于 $\varepsilon_\perp(\varepsilon_\parallel v^2/c^2-1)$，由此可见阈值由 $\varepsilon_\parallel$ 决定。英文材料阈值中的 $\varepsilon_1$ 应为 $\varepsilon_\parallel$。当两个主介电常数不等时，$\theta$ 随 $\varphi$ 改变，所以非寻常波的波矢锥不是圆锥。

若 $\mathbf k$ 位于 $xy$ 平面，主截面内与 $\mathbf k$ 垂直的方向就是 $z$ 方向。此时 $\mathbf D$ 和 $\mathbf E$ 都沿光轴，与 $\mathbf v$ 垂直，因此非寻常波在 $xy$ 平面内的辐射强度为零。两个锥各有自己的阈值，只有同时超过两项阈值时才同时出现。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. (a) When a charge moves in an uniaxial crystal, the Chenkov radiation is in general on two cones corresponding to the ordinary and extraordinary waves. In motion along the optical axis, however, the ordinary wave is not emitted, even though a condition such as (115.1) may be satisfied: this wave always has linear polarization with the vector E perpendicular to the principal cross-section (that is, the plane through the optical axis—which we take as the z-axis—and the direction of any given k), and the emission of such a wave in the case is concerned is evidently impossible, since the work $e\ddot{e}^{*}=0$ and the particle does not lose energy that it is found by substituting in (98.5) the value of n from (115.2), which is valid even if the medium is not isotropic; in the present case, the angle $\theta$ between k and v is the same as the angle between k and the optical axis. The result is

$$
\tan^ {2} \theta = (\varepsilon_ {\parallel} / \varepsilon_ {\perp}) (v ^ {2} \varepsilon_ {\perp} / c ^ {2} - 1),
$$

and we must have $v > c / \sqrt{\varepsilon_{\perp}}$ . This is a circular cone on which the intensity distribution is uniform over the generators (as is in any case obvious from symmetry). The vertical angle 2θ of the ray vector cone is related to θ by tan θ = ( $\varepsilon_{\perp} / \varepsilon_{\parallel}$ ) tan θ.

<!-- Source PDF p. 422 -->

(b) In this case, there are two Cherenkov cones. We take the direction of v as the x-axis, and the optical axis as the z-axis; $\theta$ is the angle between k and the x-axis, and $\phi$ the azimuth of k measured from the xy-plane (Fig. 62). The cone angle for the ordinary waves is given by

$$
\cos \theta = c / v \sqrt {\varepsilon_ {\perp}},
$$

<!-- Source figure: PDF p. 422, v08_0321_0474, block 1953, bbox [382, 139, 695, 329] -->
FIG. 62

and we must have $v > c / \sqrt{\varepsilon_{\perp}}$ . This is a circular cone, but the radiation intensity depends on the azimuth†; in particular, there is no radiation in the xz-plane ( $\phi = \frac{1}{2}\pi$ ), since $\mathbf{v} \cdot \mathbf{E} = 0$ . The extraordinary wave cone is not circular; its vertical angle depends on $\phi$ :

$$
\cos^ {2} \theta = \frac {(\varepsilon_ {\parallel} - \varepsilon_ {\perp}) \sin^ {2} \phi + \varepsilon_ {\perp}}{(\varepsilon_ {\parallel} - \varepsilon_ {\perp}) \sin^ {2} \phi + \varepsilon_ {\perp} \varepsilon_ {\parallel} v ^ {2} / c ^ {2}},
$$

and we must have $v > c / \sqrt{\varepsilon_1}$ . The extraordinary radiation is polarized with the vector $\mathbf{D}$ in the principal cross-section, perpendicular to $\mathbf{k}$ . If $\mathbf{k}$ lies in the xy-plane ( $\phi = 0$ ), then $\mathbf{D}$ and also $\mathbf{E}$ are in the z-direction; here $\mathbf{v} \cdot \mathbf{E} = 0$ , so that the intensity of the extraordinary radiation is zero in the xy-plane.

---
