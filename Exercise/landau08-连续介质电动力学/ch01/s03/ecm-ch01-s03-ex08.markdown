## 题面

> [中文第 8 卷 · §3 · 第 8 题 · 原书 PDF 第 39 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex) / [英文第 8 卷 · §3 · 第 8 题 · 原书 PDF 第 30 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex)

导体的边界是带有一个半球形凸起的无限平面。求导体表面的电荷分布。用 $R$ 表示半球半径，用 $\sigma_0$ 表示平面上远离凸起处的面电荷密度，采用高斯静电单位制。

## 解答

### 解题思路

均匀电场中导体球的电势在球面和垂直于外场的赤道平面上同时为零。取这个解在赤道平面上方、球面以外的部分，就可以用同一个电势分别求平面和半球上的法向电场。

### 外部电势与两部分的面电荷密度

取半球球心为原点，平面为 $z=0$，凸起朝向 $z>0$。记柱坐标径向距离为 $\rho$，到球心的距离为 $r=\sqrt{\rho^2+z^2}$。均匀电场的电势项正比于 $z$，轴向偶极子的电势项正比于 $z/r^3$。令两项在 $r=R$ 处抵消，并用远处的法向场 $4\pi\sigma_0$ 定标，得到

$$
\phi=-4\pi\sigma_0 z\left(1-\frac{R^3}{r^3}\right).
$$

这个电势在导体外满足拉普拉斯方程，在半球面 $r=R$ 和平面部分 $z=0$、$\rho\ge R$ 上均为零，并趋于指定的远处均匀场。由静电边值问题的唯一性，它给出了所求外部电势。

以由导体指向外部的方向为法向，有 $\sigma=-(1/4\pi)\partial_n\phi$。在平面上法向是 $+\hat{\mathbf z}$。对 $z$ 求导时，含有对 $r^{-3}$ 求导的项在 $z=0$ 处消失，因此

$$
\sigma_{\mathrm{平面}}(\rho)
=\sigma_0\left(1-\frac{R^3}{\rho^3}\right),\qquad \rho\ge R.
$$

在半球面上，令 $\theta$ 为半径与正 $z$ 轴的夹角。沿外法向求导就是固定 $\theta$ 对 $r$ 求导。由

$$
\phi=-4\pi\sigma_0\cos\theta\left(r-\frac{R^3}{r^2}\right)
$$

可得

$$
\sigma_{\mathrm{半球}}=3\sigma_0\cos\theta
=3\sigma_0\frac{z}{R},\qquad 0\le\theta\le\frac{\pi}{2}.
$$

两部分的密度在接合圆周处都趋于零，半球顶点的密度为 $3\sigma_0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the field determined in Problem 1, whose potential is

$$
\phi = \text { constant } \times z \left(1 - \frac {R ^ {3}}{r ^ {3}}\right),
$$

<!-- Source PDF p. 31 -->

the plane $z = 0$ with a projection $r = R$ is an equipotential surface, on which $\phi = 0$ . Hence it can be the surface of a conductor, and the above formula gives the field outside the conductor. The charge distribution on the plane part of the surface is given by

$$
\sigma = - \frac {1}{4 \pi} \left[ \frac {\partial \phi}{\partial z} \right] _ {z = 0} = \sigma_ {0} \left(1 - \frac {R ^ {3}}{r ^ {3}}\right);
$$

we have taken the constant in $\phi$ as $-4\pi \sigma_0$ , so that $\sigma_0$ is the charge density far from the projection. On the surface of the projection we have

$$
\sigma = - \frac {1}{4 \pi} \left[ \frac {\partial \phi}{\partial r} \right] _ {r = R} = 3 \sigma_ {0} \frac {z}{R}.
$$

---
