## 题面

> [中文第 8 卷 · §76 · 第 1 题 · 原书 PDF 第 344 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s76-problems.tex) / [英文第 8 卷 · §76 · 第 1 题 · 原书 PDF 第 277 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s76-problems.tex)

半径为 $a$ 的均匀介电球置于真空中的静态均匀磁场 $\boldsymbol{\mathfrak H}$ 内，以恒定角速度 $\boldsymbol{\Omega}$ 转动。球的介电常数为 $\varepsilon$，磁导率为 $\mu$。采用高斯单位制，求球周围因转动而产生的电场，保留转速的一阶效应。

## 解答

### 解题思路

转动在电位移 $\mathbf D$ 中引入一项正比于 $\mathbf v\times\mathbf H$ 的贡献。先求出这一项在球内的散度和在球面的法向分量，再利用球面边界条件确定哪些角向分量能够产生球外电场。

### 球内磁场与电势方程

记 $c$ 为光速，并假定 $|\boldsymbol{\Omega}|a/c\ll 1$。感应电场本身已是一阶小量，它通过运动介质的本构关系反馈到磁场时，还会带上一个 $v/c$ 因子。因此，计算一阶电场时可采用静止球的磁场。

静止球内的磁场 $\mathbf H^{(i)}$ 均匀。球外磁标势由外加均匀场和球所产生的偶极场组成。令 $\mathbf r=r\mathbf n$，其中 $\mathbf n$ 为径向单位矢量。由球面上磁场切向分量的连续性，可将球外磁标势写成

$$
\psi^{(e)}
=-\boldsymbol{\mathfrak H}\cdot\mathbf r
+\frac{a^3}{r^2}
 (\boldsymbol{\mathfrak H}-\mathbf H^{(i)})\cdot\mathbf n .
$$

在 $r=a$ 处，$-\partial_r\psi^{(e)}=(3\boldsymbol{\mathfrak H}-2\mathbf H^{(i)})\cdot\mathbf n$。再令磁感应强度的法向分量连续，得到

$$
\mathbf H^{(i)}=\frac{3}{2+\mu}\boldsymbol{\mathfrak H}.
$$

设 $\kappa=(\varepsilon\mu-1)/c$，球内物质的速度为 $\mathbf v=\boldsymbol{\Omega}\times\mathbf r$。一阶运动本构关系为

$$
\mathbf D^{(i)}
=\varepsilon\mathbf E^{(i)}
+\kappa\,\mathbf v\times\mathbf H^{(i)}.
$$

稳恒转动产生静态电场，故 $\mathbf E=-\nabla\varphi$。球内无自由体电荷，且 $\nabla\times\mathbf v=2\boldsymbol{\Omega}$，于是

$$
\nabla\cdot(\mathbf v\times\mathbf H^{(i)})
=\mathbf H^{(i)}\cdot(\nabla\times\mathbf v)
=2\boldsymbol{\Omega}\cdot\mathbf H^{(i)}.
$$

记 $S=\boldsymbol{\Omega}\cdot\mathbf H^{(i)}$，则内外电势分别满足

$$
\nabla^2\varphi^{(i)}=\frac{2\kappa S}{\varepsilon},
\qquad
\nabla^2\varphi^{(e)}=0.
$$

### 球面匹配与四极矩

球面上没有自由面电荷，因此 $D_n$ 连续。利用三重矢量积，可得

$$
-\varepsilon\left.\partial_r\varphi^{(i)}\right|_a
+\kappa a\bigl[
S-(\boldsymbol{\Omega}\cdot\mathbf n)
  (\mathbf H^{(i)}\cdot\mathbf n)
\bigr]
=-\left.\partial_r\varphi^{(e)}\right|_a .
$$

引入对称无迹张量

$$
T_{ik}=\Omega_i H^{(i)}_k+\Omega_k H^{(i)}_i
-\frac{2}{3}\delta_{ik}S.
$$

球面上方括号内的函数可写成 $\frac23 S-\frac12 T_{ik}n_i n_k$，因此它只含球对称分量和四极分量。球的总电荷为零，球外电势没有 $1/r$ 项。取无穷远电势为零，以 $D_{ik}$ 表示对称无迹的电四极矩张量，重复指标求和，则

$$
\begin{aligned}
\varphi^{(e)}
&=\frac16 D_{ik}\partial_i\partial_k\frac1r
=\frac{D_{ik}n_i n_k}{2r^3},\\
\varphi^{(i)}
&=\frac{r^2}{2a^5}D_{ik}n_i n_k
+\frac{\kappa S}{3\varepsilon}(r^2-a^2).
\end{aligned}
$$

球内第一项正比于无迹二次型 $D_{ik}x_i x_k$，是调和函数。第二项利用 $\nabla^2 r^2=6$ 给出所需的常数源项。两式在球面上的取值相等，从而保证切向电场 $E_t$ 连续。中文材料在引出 $r^{-3}$ 解时写作“球内”，这一解属于球外。英文材料将电势连续所对应的场分量写成 $E_r$，这里应为 $E_t$，径向分量由 $D_n$ 的边界条件确定。

将两式的径向导数代入边界条件，球内特解贡献的 $-2\kappa a S/3$ 恰好抵消运动项的球对称部分，余下

$$
-\frac{\varepsilon}{a^4}D_{ik}n_i n_k
-\frac{\kappa a}{2}T_{ik}n_i n_k
=\frac{3}{2a^4}D_{ik}n_i n_k .
$$

这一等式对任意 $\mathbf n$ 成立，故 $D_{ik}=-\kappa a^5 T_{ik}/(2\varepsilon+3)$。代入球内磁场，得到

$$
\boxed{
D_{ik}
=-\frac{a^5}{c}
\frac{3(\varepsilon\mu-1)}{(2\varepsilon+3)(2+\mu)}
\left(
\mathfrak H_i\Omega_k+\mathfrak H_k\Omega_i
-\frac23\delta_{ik}\boldsymbol{\mathfrak H}\cdot\boldsymbol{\Omega}
\right).
}
$$

### 球外电场

对 $\varphi^{(e)}=D_{ik}x_i x_k/(2r^5)$ 求梯度，得到

$$
\boxed{
E_i^{(e)}
=\frac{1}{r^4}
\left(\frac52 n_i D_{jk}n_j n_k-D_{ik}n_k\right),
\qquad r>a.
}
$$

场强按 $r^{-4}$ 衰减。若转轴与外磁场共线，取这一方向为 $z$ 轴，四极矩只有对角分量

$$
D_{zz}
=-\frac{a^5}{c}
\frac{4(\varepsilon\mu-1)}{(2\varepsilon+3)(2+\mu)}
\boldsymbol{\mathfrak H}\cdot\boldsymbol{\Omega},
\qquad
D_{xx}=D_{yy}=-\frac12D_{zz}.
$$

此时 $\varphi^{(e)}=D_{zz}(3\cos^2\theta-1)/(4r^3)$，其中 $\theta$ 是 $\mathbf r$ 与 $z$ 轴的夹角。

若改在均匀静电场 $\boldsymbol{\mathfrak E}$ 中转动，磁感应强度的一阶运动项为 $-\kappa\,\mathbf v\times\mathbf E^{(i)}$。用 $\nabla\cdot\mathbf B=0$ 和 $B_n$ 连续来匹配磁标势，得到相应的磁四极矩。它由上式的电四极矩整体变号，再作 $\varepsilon\leftrightarrow\mu$ 和 $\boldsymbol{\mathfrak H}\to\boldsymbol{\mathfrak E}$ 得到。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In calculating the resulting electric field, the magnetic field may be taken to be the same as for a sphere at rest, since an allowance for the reciprocal effect of the magnetic field variation would give corrections of a higher order of smallness. Within the sphere, the magnetic field has the uniform value $\mathbf{H}^{(0)} = 3\mathfrak{E}_{j}(2 + \mu)$ ; cf. (8.2). Since the rotation is steady, the resulting electric field is constant and, like any static electric field, has a potential: $\mathrm{E} = -\mathrm{grad}\phi$ . Outside the sphere, the potential satisfies the equation $\triangle \phi^{(0)} = 0$ ; inside the sphere, it satisfies

$$
\triangle \phi^ {(i)} = 2 (\varepsilon \mu - 1) \boldsymbol {\Omega} \cdot \mathbf {H} ^ {(i)} / c \varepsilon ,\tag{1}
$$

where $\Omega$ is the angular velocity. The latter equation is obtained from $\mathrm{div}\mathbf{D} = 0$ by substituting for $\mathbf{D}$ the expression (76.10) with $\mathbf{v} = \boldsymbol{\Omega}\times \mathbf{r}$ . The condition that the normal component of $\mathbf{D}$ be continuous at the surface of the sphere gives

$$
- \varepsilon \left[ \frac {\partial \phi^ {(i)}}{\partial r} \right] _ {r = a} + \frac {\varepsilon \mu - 1}{c} a [ \boldsymbol {\Omega} \cdot \mathbf {H} ^ {(i)} - (\boldsymbol {\Omega} \cdot \mathbf {n}) (\mathbf {H} ^ {(i)} \cdot \mathbf {n}) ] = - \left[ \frac {\partial \phi^ {(e)}}{\partial r} \right] _ {r = a}.\tag{2}
$$

Here $a$ is the radius of the sphere and $\mathbf{n}$ a unit radial vector.

From the symmetry of the sphere, the required electric field is determined by only two constant vectors, $\Omega$ and $\mathfrak{H}$ . From the components of these vectors we can form a bilinear scalar $\mathfrak{H} \cdot \Omega$ and a bilinear tensor $\mathfrak{H}_k\Omega_k + \mathfrak{H}_k\Omega$ , $-\frac{1}{2}\delta_{ik}\mathfrak{H} \cdot \Omega$ , whose trace is zero. Accordingly, we seek the field potential outside the sphere in the form

$$
\phi^ {(e)} = \frac {1}{6} D _ {i k} \frac {\partial^ {2}}{\partial x _ {i} \partial x _ {k}} \left(\frac {1}{r}\right) = \frac {1}{2} D _ {i k} \frac {n _ {i} n _ {k}}{r ^ {3}}.\tag{3}
$$

where $D_{u}$ is a constant tensor (with $D_u = 0$ ), the electric quadrupole moment tensor of the sphere (see Fields, et al. 11). No term of the form constant $r$ can appear in $\phi^{(r)}$ , since such a term would give a non-zero total electric flux through a surface surrounding the sphere, whereas the sphere is uncharged. The field potential inside the sphere is sought in the form

$$
\phi^ {(i)} = \frac {r ^ {2}}{2 a ^ {5}} D _ {i k} n _ {i} n _ {k} + \frac {\varepsilon \mu - 1}{3 c \varepsilon} \boldsymbol {\Omega} \cdot \mathbf {H} ^ {(i)} (r ^ {2} - a ^ {2}).\tag{4}
$$

<!-- Source PDF p. 278 -->

The first term is the solution of the homogeneous equation $\triangle \phi = 0$ , and the coefficient is chosen so as to give continuity of the potential, and therefore of $E_{r}$ , at the surface of the sphere. Substituting (3) and (4) in (2), we obtain

$$
D _ {i k} = - \frac {a ^ {5}}{c} \frac {3 (\varepsilon \mu - 1)}{(3 + 2 \varepsilon) (2 + \mu)} [ \mathfrak {H} _ {i} \Omega_ {k} + \mathfrak {H} _ {k} \Omega_ {i} - \frac {2}{3} \delta_ {i k} \mathfrak {H} \cdot \Omega ].\tag{5}
$$

Thus a quadrupole electric field is formed near the rotating sphere, and the quadrupole moment of the sphere is given by formula (5). In particular, if the axis of rotation (the z-axis) is parallel to the external field, $D_{ik}$ has only the diagonal components

$$
D _ {z z} = - \frac {a ^ {5}}{c} \frac {4 (\varepsilon \mu - 1)}{(3 + 2 \varepsilon) (2 + \mu)} \mathfrak {H} \cdot \Omega , D _ {x x} = D _ {y y} = - \frac {1}{2} D _ {z z}.
$$

Similarly, a quadrupole magnetic field occurs near a sphere rotating in a uniform electric field. The magnetic quadrupole moment is given by (5) if the sign is changed and $\varepsilon$ , $\mu$ , $\mathfrak{H}$ are replaced by $\mu$ , $\varepsilon$ , $\mathfrak{C}$ respectively.

---
