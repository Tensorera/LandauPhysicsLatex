## 题面

> [中文第 8 卷 · §3 · 第 1 题 · 原书 PDF 第 34 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex) / [英文第 8 卷 · §3 · 第 1 题 · 原书 PDF 第 28 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex)

半径为 $R$ 的不带电导体球置于均匀外电场 $\mathbf E_0$ 中。求球周围的电场。

## 解答

### 解题思路

以球心为原点，均匀外场在球面上产生正比于 $\cos\theta$ 的电势变化。要使球面等势，只需找一个有相同角分布、在无穷远处衰减的调和项，再对总电势取负梯度。

### 求球外电势和电场

记 $E_0=|\mathbf E_0|$，$\theta$ 为 $\mathbf E_0$ 与位置矢量 $\mathbf r$ 的夹角。均匀外场的电势取为 $\varphi_0=-E_0r\cos\theta$。对角分布为 $\cos\theta$ 的电势 $F(r)\cos\theta$，球坐标下的拉普拉斯方程给出

$$
\frac{d}{dr}\left(r^2\frac{dF}{dr}\right)-2F=0.
$$

两个径向解为 $r$ 和 $r^{-2}$。前者已用于描述外场，后者可用于抵消球面上的角向变化。球的总电荷为零，因而衰减的附加电势无需单极项 $1/r$。设 $\varphi=-E_0r\cos\theta+A\cos\theta/r^2$，由 $r=R$ 上的等势条件得 $A=E_0R^3$。该解满足球面等势、球净电荷为零和远处给定外场三个条件，由静电唯一性确定。于是

$$
\varphi=-E_0\left(r-\frac{R^3}{r^2}\right)\cos\theta,
$$

$$
\boxed{
E_r=E_0\left(1+2\frac{R^3}{r^3}\right)\cos\theta,
\qquad
E_\theta=-E_0\left(1-\frac{R^3}{r^3}\right)\sin\theta,
\qquad E_\phi=0
}
\qquad(r>R).
$$

球内电场为零。球面处 $E_\theta=0$，远处则恢复为均匀外场。

### 面电荷与感应偶极矩

高斯单位制中，球面电荷密度由外侧的法向场给出，

$$
\sigma(\theta)=\frac{E_r(R,\theta)}{4\pi}
=\frac{3E_0}{4\pi}\cos\theta.
$$

$\cos\theta$ 在球面上的积分为零，故感应电荷的总和为零。球外附加电势为 $R^3\mathbf E_0\cdot\mathbf r/r^3$，与高斯单位制中的偶极势 $\mathbf p\cdot\mathbf r/r^3$ 比较可得 $\mathbf p=R^3\mathbf E_0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We write the potential in the form $\phi = \phi_0 + \phi_1$ , where $\phi_0 = -\mathfrak{C} \cdot \mathbf{r}$ is the potential of the external field and $\phi_1$ is the required change in potential due to the sphere. By symmetry, the function $\phi_1$ can depend only on the constant vector $\mathfrak{C}$ . The only such solution of Laplace's equation which vanishes at infinity is

$$
\phi_ {1} = - \text { constant } \times \mathfrak {C} \cdot \text { grad } (1 / r) = \text { constant } \times \mathfrak {C} \cdot \mathbf {r} / r ^ {3},
$$

the origin being taken at the centre of the sphere. On the surface of the sphere $\phi$ must be constant, and so the constant in $\phi_{1}$ is $R^{3}$ , whence

$$
\phi = - \mathfrak {E} r \cos \theta \left(1 - \frac {R ^ {3}}{r ^ {3}}\right),
$$

where $\theta$ is the angle between $\mathfrak{E}$ and $\mathbf{r}$ . The distribution of charge on the surface of the sphere is given by

$$
\sigma = - (1 / 4 \pi) [ \partial \phi / \partial r ] _ {r = R} = (3 \mathfrak {E} / 4 \pi) \cos \theta .
$$

The total charge $e = 0$ . The dipole moment of the sphere is most easily found by comparing $\phi_1$ with the potential $\mathcal{P} \cdot \tau / r^3$ of an electric dipole field, whence $\mathcal{P} = R^3\mathfrak{C}$ .

---
