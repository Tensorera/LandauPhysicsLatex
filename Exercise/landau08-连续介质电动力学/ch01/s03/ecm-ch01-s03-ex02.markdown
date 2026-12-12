## 题面

> [中文第 8 卷 · §3 · 第 2 题 · 原书 PDF 第 35 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex) / [英文第 8 卷 · §3 · 第 2 题 · 原书 PDF 第 28 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex)

一根半径为 $R$、单位长度净电荷为零的无限长导体圆柱置于均匀外电场 $\mathbf E_0$ 中，外场垂直于圆柱轴。求圆柱周围的电场。

## 解答

### 解题思路

沿圆柱轴的平移对称性使问题化为横截面上的二维静电问题。外场电势含有 $\cos\theta$ 的角分布，找出二维拉普拉斯方程中与它对应的衰减解，便可满足圆柱面的等势条件。

### 求外部电势和电场

在横截面上取极坐标 $(r,\theta)$，以外场方向为 $\theta=0$，记 $E_0=|\mathbf E_0|$。把 $F(r)\cos\theta$ 代入二维拉普拉斯方程，得到

$$
F''+\frac1rF'-\frac{1}{r^2}F=0.
$$

两个径向解为 $r$ 和 $1/r$。角度无关的 $\ln r$ 项对应非零的单位长度净电荷，由题设排除。叠加外场和衰减项，并令 $\varphi(R,\theta)$ 与 $\theta$ 无关，得到

$$
\varphi=-E_0\left(r-\frac{R^2}{r}\right)\cos\theta.
$$

从而柱外的电场为

$$
\boxed{
E_r=E_0\left(1+\frac{R^2}{r^2}\right)\cos\theta,\qquad
E_\theta=-E_0\left(1-\frac{R^2}{r^2}\right)\sin\theta,\qquad
E_z=0
}
\qquad(r>R).
$$

柱内电场为零。由高斯单位制中的法向场跳变条件，面电荷密度为

$$
\sigma(\theta)=\frac{E_r(R,\theta)}{4\pi}
=\frac{E_0}{2\pi}\cos\theta.
$$

### 求单位长度的感应偶极矩

令 $\hat{\mathbf x}$ 沿外场方向，$\hat{\mathbf y}$ 为截面内与之垂直的单位矢量。沿圆周积分，每段单位轴向长度上的电荷为 $\sigma R\,d\theta$，其横向位置为 $R(\cos\theta\,\hat{\mathbf x}+\sin\theta\,\hat{\mathbf y})$。于是单位长度的偶极矩为

$$
\mathbf p_\ell
=\frac{E_0R^2}{2\pi}
\int_0^{2\pi}\cos\theta\,
(\cos\theta\,\hat{\mathbf x}+\sin\theta\,\hat{\mathbf y})\,d\theta
=\frac{R^2}{2}\mathbf E_0.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We use polar coordinates in a plane perpendicular to the axis of the cylinder. The solution of the two-dimensional Laplace's equation which depends only on a constant vector is

$$
\phi_ {1} = \text { constant } \times \mathfrak {C} \cdot \text { grad } (\log r) = \text { constant } \times \mathfrak {C} \cdot \mathbf {r} / r ^ {2}.
$$

Adding $\phi_0 = -\mathfrak{E} \cdot \mathbf{r}$ and putting the constant equal to $R^2$ , we have

$$
\phi = - \mathfrak {E} r \cos \theta \left(1 - \frac {R ^ {2}}{r ^ {2}}\right).
$$

The surface charge density is $\sigma = (\mathfrak{E} / 2\pi)\cos \theta$ . The dipole moment per unit length of the cylinder can be found by comparing $\phi$ with the potential of a two-dimensional dipole field, namely $2\mathcal{P}\cdot \mathrm{grad}(\log r) = 2\mathcal{P}\cdot \mathbf{r} / r^2$ , so that $\mathcal{P} = \frac{1}{2} R^2\mathfrak{E}$ .

---
