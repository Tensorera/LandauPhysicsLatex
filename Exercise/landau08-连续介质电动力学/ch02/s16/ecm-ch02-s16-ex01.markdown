## 题面

> [中文第 8 卷 · §16 · 第 1 题 · 原书 PDF 第 104 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s16-problems.tex) / [英文第 8 卷 · §16 · 第 1 题 · 原书 PDF 第 81 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s16-problems.tex)

半径为 $a$、介电常量为 $\varepsilon$ 的介电球置于真空中的均匀外电场 $\mathbf E_0$ 内。沿垂直于外场且通过球心的平面将球切成两个半球。求两半球之间的吸引力。可设想两半球之间隔着一道无穷窄的真空狭缝。采用高斯单位制。

## 解答

### 解题思路

用真空中的麦克斯韦应力对一个半球的闭合表面积分。闭合面由外侧半球面和狭缝中的圆盘组成，两部分的法线方向不同，轴向力必须把两部分相加才能确定。

### 求积分面上的电场

取 $z$ 轴沿外场，记 $E_0=|\mathbf E_0|$。完整介电球内的场为 $U\hat{\mathbf z}$，其中

$$
U=\frac{3E_0}{\varepsilon+2}.
$$

这一结果可由球内电势 $-Ur\cos\theta$、球外电势 $-E_0r\cos\theta+B\cos\theta/r^2$ 在球面上匹配得到，其中 $\theta$ 是径向与 $z$ 轴的夹角。

取狭缝宽度趋于零的极限，介质内部以完整球的场为准。狭缝内场垂直于切面，由法向 $D$ 连续得到 $E_z=\varepsilon U$。在外侧球面的真空一侧，法向 $D$ 和切向 $E$ 连续，故

$$
E_r=\varepsilon U\cos\theta,\qquad
E_\theta=-U\sin\theta.
$$

### 积分求半球所受的力

真空中，外法线为 $\mathbf n$ 的面元上单位面积的应力为

$$
\mathbf t=\frac{1}{4\pi}
\left[(\mathbf E\cdot\mathbf n)\mathbf E-\frac12 E^2\mathbf n\right].
$$

对上半球，外侧球面的法线为 $\hat{\mathbf r}$，且 $E_z=E_r\cos\theta-E_\theta\sin\theta$。代入应力公式得到

$$
t_z=\frac{U^2}{8\pi}\cos\theta
\left[\varepsilon^2\cos^2\theta+(2\varepsilon-1)\sin^2\theta\right].
$$

以 $\mathrm dA=2\pi a^2\sin\theta\,\mathrm d\theta$ 积分，两个角积分 $\int_0^{\pi/2}\cos^3\theta\sin\theta\,\mathrm d\theta$ 和 $\int_0^{\pi/2}\cos\theta\sin^3\theta\,\mathrm d\theta$ 都等于 $1/4$，因此

$$
F_{z,\mathrm{球面}}=\frac{a^2U^2}{16}(\varepsilon^2+2\varepsilon-1).
$$

圆盘处外法线为 $-\hat{\mathbf z}$，相应应力为 $t_z=-(\varepsilon U)^2/(8\pi)$。乘以圆盘面积 $\pi a^2$，再与曲面项相加，得到

$$
F_{z,\mathrm{上半球}}
=\frac{a^2U^2}{16}(\varepsilon^2+2\varepsilon-1)
-\frac{a^2\varepsilon^2U^2}{8}
=-\frac{a^2U^2}{16}(\varepsilon-1)^2.
$$

负号表示上半球被拉向下半球。吸引力大小为

$$
\boxed{F=\frac{9a^2E_0^2}{16}\frac{(\varepsilon-1)^2}{(\varepsilon+2)^2}}.
$$

当 $\varepsilon=1$ 时，两部分应力的轴向积分恰好相消。当 $\varepsilon\to\infty$ 时，狭缝中的场仍趋于 $3E_0$，吸引力趋于 $9a^2E_0^2/16$。若改用两块等势的导电半球，狭缝在零宽极限中无场，圆盘项消失，曲面应力把两半球向外推开。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We imagine the hemispheres separated by an infinitely narrow slit and determine the force from formula (16.8) with $\varepsilon = 1$ , integrating over the surface of a hemisphere; $\mathbf{E}$ is the field in the vacuum near the surface. According to (8.2) the field $\mathbf{E}^{(0)}$ inside the sphere is uniform and equal to $3\mathfrak{E}/(2 + \varepsilon)$ , where $\varepsilon$ is the permittivity of the sphere. The field in the slit is perpendicular to the surface and is $\mathbf{E} = \mathbf{D}^{(0)} = 3\varepsilon\mathfrak{E}/(2 + \varepsilon)$ . On the outer surface of the sphere we have

$$
E _ {r} = D ^ {(i)} _ {r} = \frac {3 \varepsilon}{2 + \varepsilon} \mathfrak {E} \cos \theta , \qquad E _ {\theta} = E ^ {(i)} _ {\theta} = - \frac {3}{2 + \varepsilon} \mathfrak {E} \sin \theta ,
$$

where $\theta$ is the angle between the position vector and the direction of $\mathfrak{E}$ . A calculation of the integral gives an attractive force?

$$
F = 9 (\varepsilon - 1) ^ {2} a ^ {2} \mathfrak {C} ^ {2} / 1 6 (\varepsilon + 2) ^ {2}.
$$

---
