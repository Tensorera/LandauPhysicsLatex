## 题面

> [中文第 8 卷 · §4 · 第 3 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex) / [英文第 8 卷 · §4 · 第 3 题 · 原书 PDF 第 40 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex)

一个原先不带电的导电椭球置于均匀外电场 $\mathbf E_0$ 中。设椭球半轴 $a,b,c$ 分别沿 $x,y,z$ 轴，求外电场方向任意时椭球表面上的感生电荷分布。采用高斯静电单位制。

## 解答

### 解题思路

先沿一条主轴施加外场，把外部电势写成该方向坐标与一个共焦参数函数的乘积。导体等势条件使这个函数在椭球面上为零，其法向导数便直接给出面电荷密度，最后叠加三个主轴方向的解。

### 任一主轴方向的外部电势

记 $a_i$ 为方向 $i$ 的半轴，$t$ 由共焦方程 $\sum_j x_j^2/(a_j^2+t)=1$ 定义，导体表面为 $t=0$。仍记

$$
Q(t)=\sum_j\frac{x_j^2}{(a_j^2+t)^2},
\qquad
\Delta(t)=\sqrt{(a^2+t)(b^2+t)(c^2+t)}.
$$

只施加沿主轴 $i$ 的外场分量 $E_{0i}$，取电势为 $\phi_i=-E_{0i}x_i F_i(t)$，此处 $i$ 固定。要求 $F_i(0)=0$、$F_i(\infty)=1$，分别对应导体等势和远处均匀外场。利用 $\partial_i t=2x_i/((a_i^2+t)Q)$ 以及上一题给出的 $\nabla^2 F_i$，得到

$$
\nabla^2(x_i F_i)=\frac{4x_i}{Q}
\left[
 F_i''+\left(\frac{\Delta'}{\Delta}+\frac1{a_i^2+t}\right)F_i'
\right]=0.
$$

由此可见 $F_i'$ 正比于 $1/((a_i^2+t)\Delta(t))$。记

$$
I_i(t)=\int_t^\infty\frac{\mathrm ds}{(a_i^2+s)\Delta(s)},\qquad
n_i=\frac{abc}{2}I_i(0),
$$

其中 $n_i$ 为沿主轴 $i$ 的退极化因子。满足两端边界条件的函数为

$$
F_i(t)=1-\frac{I_i(t)}{I_i(0)},\qquad
F_i'(0)=\frac1{2a_i^2n_i}.
$$

### 法向电场与任意方向的电荷密度

椭球面上，外法向单位矢量的分量及共焦参数的法向导数为

$$
\nu_i=\frac{x_i}{a_i^2\sqrt{Q(0)}},
\qquad
\partial_n t=\frac{2}{\sqrt{Q(0)}}.
$$

由于 $F_i(0)=0$，对 $x_iF_i(t)$ 求法向导数时，只有对 $F_i$ 求导的项在表面上保留。因此沿单一主轴施加外场时，

$$
\sigma_i=-\frac1{4\pi}\left.\partial_n\phi_i\right|_{t=0}
=\frac{E_{0i}x_i}{4\pi}\,
\frac1{2a_i^2n_i}\frac{2}{\sqrt{Q(0)}}
=\frac{E_{0i}\nu_i}{4\pi n_i}.
$$

将三个方向的解叠加，得到

$$
\boxed{\displaystyle
\sigma(\mathbf x)=\frac1{4\pi}
\left(\frac{E_{0x}\nu_x}{n_x}
+\frac{E_{0y}\nu_y}{n_y}
+\frac{E_{0z}\nu_z}{n_z}\right).
}
$$

各项分别关于相应的中心坐标平面反对称，因此总感生电荷为零。球形极限下，三个积分均给出 $n_i=1/3$，面电荷密度化为 $3\,\mathbf E_0\cdot\boldsymbol\nu/(4\pi)$，与均匀外场中的未带电导体球一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to formula (1.9) we have

$$
\sigma = - \frac {1}{4 \pi} \left[ \frac {\partial \phi}{\partial n} \right] _ {\xi = 0} = - \left[ \frac {1}{4 \pi h _ {1}} \frac {\partial \phi}{\partial \xi} \right] _ {\xi = 0};
$$

by (4.5) the element of length along the normal to the surface of the ellipsoid is $h_1 \mathrm{d}\xi$ . Substituting (4.24) and using the fact that

$$
v _ {x} = \left[ \frac {1}{h _ {1}} \frac {\partial x}{\partial \xi} \right] _ {\xi = 0} = \left[ \frac {x}{2 a ^ {2} h _ {1}} \right] _ {\xi = 0},
$$

we have $\sigma = \mathbb{E}_{V_x / 4\pi n^{(x)}}$ when the external field is in the $x$ -direction. When the direction of the external field is arbitrary this becomes

$$
\sigma = \frac {1}{4 \pi} v _ {i} n ^ {- 1} _ {i k} \mathfrak {E} _ {k} = \frac {1}{4 \pi} \left[ \frac {v _ {x}}{n ^ {(x)}} \mathfrak {E} _ {x} + \frac {v _ {y}}{n ^ {(y)}} \mathfrak {E} _ {y} + \frac {v _ {z}}{n ^ {(z)}} \mathfrak {E} _ {z} \right].
$$

---
