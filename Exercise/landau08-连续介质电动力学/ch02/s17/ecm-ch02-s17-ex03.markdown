## 题面

> [中文第 8 卷 · §17 · 第 3 题 · 原书 PDF 第 112 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s17-problems.tex) / [英文第 8 卷 · §17 · 第 3 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s17-problems.tex)

求非热释电压电体平行平面薄板在下列三种情况下的杨氏模量，即拉伸应力与相对伸长之比。

1. 薄板由短路电容器的两块极板沿板面法向拉伸。
2. 薄板由未带电电容器的两块极板沿板面法向拉伸。
3. 无外加电场时，沿平行于板面的方向拉伸薄板。

取 $z$ 轴垂直于板面，不要求它与任何特定晶向重合。电学量采用高斯单位制。

## 解答

### 解题思路

先确定每种拉伸下唯一施加的正应力，再用电学边界条件求薄板内的电场。短路固定板间电势差，未带电的极板固定法向电位移。求得电场后，把它代入拉伸方向的应变式即可。

### 本构关系与薄板近似

用 $Y$ 表示杨氏模量，用 $E_i$ 表示电场分量。在线性响应范围内，取拉应力为正，非热释电压电体的本构关系为

$$
D_i=\varepsilon_{ij}E_j+4\pi\gamma_{i,kl}\sigma_{kl},
\qquad
u_{kl}=\mu_{klmn}\sigma_{mn}+\gamma_{i,kl}E_i.
$$

这里 $\varepsilon_{ij}$ 是固定应力时的介电张量，$\mu_{klmn}$ 是固定电场时的弹性柔量张量，$u_{kl}$ 是小应变。采用忽略边缘场的平板近似，取板内应力与电场均匀。沿方向 $a$ 的单轴拉伸只施加 $\sigma_{aa}$，相对伸长是 $u_{aa}$，所以 $1/Y=u_{aa}/\sigma_{aa}$。

### （1）短路极板沿法向拉伸

极板是等势面，故 $E_x=E_y=0$。短路使两极板电势相同，均匀的法向电场也为零。应力只有 $\sigma_{zz}$，于是

$$
u_{zz}=\mu_{zzzz}\sigma_{zz},
\qquad
\boxed{\frac{1}{Y_1}=\mu_{zzzz}}.
$$

### （2）未带电极板沿法向拉伸

极板仍是等势面，所以 $E_x=E_y=0$。未带电的孤立极板在平板近似下没有面向薄板的自由面电荷，因此 $D_z=0$。但拉伸产生的压电极化可以在板内建立非零的 $E_z$。由本构关系得

$$
0=\varepsilon_{zz}E_z+4\pi\gamma_{z,zz}\sigma_{zz},
\qquad
E_z=-\frac{4\pi\gamma_{z,zz}}{\varepsilon_{zz}}\sigma_{zz}.
$$

代入 $u_{zz}=\mu_{zzzz}\sigma_{zz}+\gamma_{z,zz}E_z$，得到

$$
\boxed{\frac{1}{Y_2}
=\mu_{zzzz}-\frac{4\pi\gamma_{z,zz}^{\,2}}{\varepsilon_{zz}}}.
$$

对稳定介质，$\varepsilon_{zz}>0$，所以这一电学边界条件使法向柔量减小。若 $\gamma_{z,zz}=0$，两种法向拉伸的模量相同。

### （3）无外加电场时沿板面拉伸

取 $x$ 轴沿拉伸方向，应力只有 $\sigma_{xx}$。在无外加电场的大平板近似下，板外场为零。由静电场切向连续及无自由面电荷时法向电位移连续，板内有 $E_x=E_y=0$、$D_z=0$。于是

$$
E_z=-\frac{4\pi\gamma_{z,xx}}{\varepsilon_{zz}}\sigma_{xx},
\qquad
u_{xx}=\mu_{xxxx}\sigma_{xx}+\gamma_{z,xx}E_z.
$$

因此

$$
\boxed{\frac{1}{Y_3}
=\mu_{xxxx}-\frac{4\pi\gamma_{z,xx}^{\,2}}{\varepsilon_{zz}}}.
$$

这里的电学修正取决于面内拉应力产生的**法向**压电极化，故分子为 $\gamma_{z,xx}^{\,2}$，介电分量仍是 $\varepsilon_{zz}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. (a) In this case the field E inside the slab is zero. The only non-zero component of the tensor $\sigma_{ik}$ is the extending stress $\sigma_{zz}$ (the $z$ -axis being perpendicular to the slab).† From (17.8) we have $u_{zz} = \mu_{zzzz}\sigma_{zz}$ , whence Young's modulus is $E = 1/\mu_{zzzz}$ .

Young's modulus is $E = 1_{I} \mu_{xxzx}$ .

(b) In this case we have in the slab $E_x = E_y = 0, D_z = 0$ . From (17.6) and (17.8) we have $D_x = \varepsilon_{zz} E_z + 4\pi \gamma_{x,zz} \sigma_{xz} = 0, u_{zz} = \mu_{xxzx} \sigma_{zz} + \gamma_{z,zz} E_z$ . Eliminating $E_z$ , we obtain $I_I E = \mu_{xxzx} - 4\pi \gamma_{x,zz}^2 / \varepsilon_{zz}$ .

$= 0, u_{zz} = \mu_{xzzz} \sigma_{zz} + \gamma_{z,zz} E_x$ . Eliminating $E_z$ , we obtain $1/E = \mu_{xxxx} - 4\pi \gamma_{z,xx}^2 / e_{zz}$ .

(c) In this case also, $E_x = E_y = 0, D_z = 0$ , but the extension is along the x-axis, say. Here we have $D_z = \varepsilon_{zz} E_x + 4\pi \gamma_{z,xx} \sigma_{xx} = 0, u_{xx} = \mu_{xxxx} \sigma_{xx} + \gamma_{z,xx} E_v$ . Eliminating $E_z$ , we obtain $1/E = \mu_{xxxx} - 4\pi \gamma_{z,xx}^2 / e_{zz}$ .

<!-- Source footnote, PDF p. 86 -->
† It is not assumed to coincide with any particular crystallographic direction.

---
