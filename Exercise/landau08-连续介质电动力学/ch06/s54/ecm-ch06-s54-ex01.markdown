## 题面

> [中文第 8 卷 · §54 · 第 1 题 · 原书 PDF 第 249 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch06-ex-s54-problems.tex) / [英文第 8 卷 · §54 · 第 1 题 · 原书 PDF 第 199 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch06-ex-s54-problems.tex)

求半径为 $a$ 的超导圆盘在垂直于盘面的均匀外磁场 $\boldsymbol{\mathfrak H}$ 中的磁矩。采用高斯单位制。

这一结果将在 §95 习题 2 中用到。实际的超导薄盘只能置于很弱的外场中，因为这种几何形状下超导态容易被磁场破坏（见 §55）。

## 解答

### 解题思路

把圆盘看作扁旋转椭球的薄极限，先用迈斯纳态的条件 $\boldsymbol B=0$ 和椭球的退磁关系求磁矩。薄极限中椭球体积与 $1-N_z$ 同时趋于零，必须保留轴向退磁因子 $N_z$ 的首阶修正。

### 有限厚度椭球的磁矩

取椭球的半轴为 $a,a,c$，外场沿短轴 $z$。在理想迈斯纳态中，体内 $\boldsymbol B=0$，外部通过无电流区域的标势满足拉普拉斯方程，表面外侧的法向磁感应强度为零。这与相对介电常数为零的椭球静电边值问题有相同的形式。

用均匀的等效磁化 $M_z$ 表示椭球的磁响应，记 $N_z$ 为归一化到 $N_x+N_y+N_z=1$ 的退磁因子。椭球内的退磁场为 $-4\pi N_zM_z$，所以

$$
B_z=H_z+4\pi M_z
=\mathfrak H+4\pi(1-N_z)M_z=0.
$$

椭球的体积为 $V=4\pi a^2c/3$，其磁矩为

$$
\mathcal M_z=VM_z
=-\frac{a^2c}{3(1-N_z)}\,\mathfrak H.
$$

### 圆盘极限

由轴对称性，$1-N_z=2N_x$。椭球退磁因子的积分式给出

$$
N_x=\frac{a^2c}{2}\int_0^\infty
\frac{\mathrm ds}{(s+a^2)^2\sqrt{s+c^2}}
=\frac{c}{2a}\int_0^\infty
\frac{\mathrm dt}{(1+t)^2\sqrt{t+(c/a)^2}},
\qquad t=\frac{s}{a^2}.
$$

当 $c/a\to0$ 时，积分有有限极限。令 $t=\tan^2\theta$，得

$$
\int_0^\infty\frac{\mathrm dt}{(1+t)^2\sqrt t}
=2\int_0^{\pi/2}\cos^2\theta\,\mathrm d\theta
=\frac{\pi}{2}.
$$

于是 $1-N_z\simeq \pi c/(2a)$。代回磁矩并取薄极限，

$$
\boxed{\boldsymbol{\mathcal M}
=-\frac{2a^3}{3\pi}\,\boldsymbol{\mathfrak H}.}
$$

负号表示磁矩与外场反向。这个极限建立在理想迈斯纳屏蔽的边界条件上，实际应用时外场须足够弱，使盘缘附近也能维持超导态。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The problem of a superconductor in a static magnetic field is identical with the electrostatic problem of a dielectric with permittivity $\varepsilon = 0$ . Regarding the disc as the limit of a spheroid as $c \to 0$ (cf. §4, Problem 4), and using (8.10), we find with appropriate change of notation (the field $\mathfrak{H}$ being along the $z$ -axis) $\mathcal{M} = -2a^3\mathfrak{H}/3\pi$ .

<!-- Source footnote, PDF p. 199 -->
$\dagger$ We consider this problem principally with a view to using the result elsewhere (see §95, Problem 2). For a superconducting disc the magnetic fields must in reality be very weak, since its superconductivity is very easily destroyed (see §55).

---
