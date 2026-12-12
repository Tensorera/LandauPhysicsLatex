## 题面

> [中文第 2 卷 · §105 · 第 2 题 · 原书 PDF 第 386 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s105-problems.tex) / [英文第 2 卷 · §104 · 第 1 题 · 原书 PDF 第 333 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s104-problems.tex)

求粒子在转动中心物体的引力场中运动时，由中心物体的转动引起的轨道系统移动，即长期进动。（J. Lense 与 H. Thirring，1918）

## 解答

### 解题思路

开普勒椭圆的轨道面由角动量 $\mathbf M$ 确定，近日点方向由拉普拉斯–龙格–楞次矢量 $\mathbf A$ 确定。先用中心物体自转引起的哈密顿扰动求出这两个矢量的瞬时变化，再沿未扰动椭圆取一个周期的时间平均，得到长期进动率。

### 自转扰动与轨道矢量的变化

设中心物体的质量和自转角动量分别为 $m'$ 和 $\mathbf M'$，粒子质量为 $m$，$k$ 为引力常量，$c$ 为光速。记 $\mu=km'$，$\mathbf r$ 为粒子相对中心的位置，$r=|\mathbf r|$，$\mathbf p$ 为粒子的正则动量。保留远距离弱场中关于 $\mathbf M'$ 的一阶效应，取牛顿引力为零级场。中心对称的相对论修正可以单独计算，它与自转扰动的乘积超出这里的精度。

自转给拉格朗日函数增加一项

$$
\delta L=\frac{2km}{c^2r^3}\,
\mathbf M'\cdot(\mathbf v\times\mathbf r).
$$

在固定正则动量 $\mathbf p$ 的勒让德变换中，速度的一阶改变量在 $\mathbf p\cdot\mathbf v-L_0$ 中相互抵消。因此一阶哈密顿扰动为 $-\delta L$ 在 $\mathbf v=\mathbf p/m$ 处的值。令 $C=2k/c^2$，则

$$
\mathcal H=\frac{p^2}{2m}-\frac{m\mu}{r}
+\frac{C}{r^3}\mathbf M'\cdot\mathbf M,
\qquad
\mathbf M=\mathbf r\times\mathbf p.
$$

对 $\mathbf p$ 和 $\mathbf r$ 分别求导，得到

$$
\begin{aligned}
\dot{\mathbf r}
&=\frac{\mathbf p}{m}+\frac{C}{r^3}\mathbf M'\times\mathbf r,\\
\dot{\mathbf p}
&=-\frac{m\mu}{r^3}\mathbf r
+\frac{C}{r^3}\mathbf M'\times\mathbf p
+\frac{3C}{r^5}(\mathbf M'\cdot\mathbf M)\mathbf r.
\end{aligned}
$$

力中的径向项对 $\mathbf M$ 的导数没有贡献。剩下的两项用叉积的恒等式合并，给出

$$
\dot{\mathbf M}=\frac{C}{r^3}\mathbf M'\times\mathbf M.
$$

近日点方向由

$$
\mathbf A=\frac{\mathbf p}{m}\times\mathbf M
-m\mu\frac{\mathbf r}{r}
$$

给出。在未扰动椭圆上，$|\mathbf A|=m\mu e$，其中 $e$ 是偏心率。对 $\mathbf A$ 求导时，牛顿项彼此抵消。哈密顿方程中与 $\mathbf M'$ 作叉积的各项使 $\mathbf r$、$\mathbf p$ 和 $\mathbf M$ 同时转动，因此在 $\dot{\mathbf A}$ 中合成 $(C/r^3)\mathbf M'\times\mathbf A$。额外的径向力通过 $\dot{\mathbf p}\times\mathbf M/m$ 贡献第二项，故

$$
\dot{\mathbf A}
=\frac{C}{r^3}\mathbf M'\times\mathbf A
+\frac{3C}{mr^5}(\mathbf M'\cdot\mathbf M)
  (\mathbf r\times\mathbf M).
$$

### 沿开普勒椭圆取时间平均

记 $a$、$T$ 分别为未扰动椭圆的半长轴和周期，$\ell=a(1-e^2)$ 为半通径，$M=|\mathbf M|$。以近日点为真近点角 $f$ 的零点，令 $\hat{\mathbf a}$ 沿近日点方向，$\hat{\mathbf b}$ 沿 $f$ 增大的方向与 $\hat{\mathbf a}$ 垂直。由开普勒轨道方程和面积定律，

$$
r=\frac{\ell}{1+e\cos f},
\qquad
\frac{\mathbf r}{r}
=\cos f\,\hat{\mathbf a}+\sin f\,\hat{\mathbf b},
\qquad
\mathrm dt=\frac{mr^2}{M}\,\mathrm df.
$$

瞬时变化式已经是一阶小量，故平均时可在一个周期内把 $\mathbf M$ 和 $\mathbf A$ 固定在其零级值。用 $M/m=\sqrt{\mu\ell}$ 和 $T=2\pi a^{3/2}/\sqrt{\mu}$，得到

$$
\begin{aligned}
\overline{r^{-3}}
&=\frac{m}{MT\ell}\int_0^{2\pi}(1+e\cos f)\,\mathrm df\\
&=\frac{2\pi m}{MT\ell}
=\frac{1}{a^3(1-e^2)^{3/2}}.
\end{aligned}
$$

矢量平均所需的积分为

$$
\begin{aligned}
\overline{\frac{\mathbf r}{r^5}}
&=\frac{m}{MT\ell^2}\int_0^{2\pi}
(\cos f\,\hat{\mathbf a}+\sin f\,\hat{\mathbf b})
(1+e\cos f)^2\,\mathrm df\\
&=\frac{2\pi me}{MT\ell^2}\hat{\mathbf a}
=\overline{r^{-3}}\,\frac{m\mathbf A}{M^2}.
\end{aligned}
$$

积分中只有 $2e\cos^2f\,\hat{\mathbf a}$ 给出非零结果。最后一步用了 $\mathbf A=m\mu e\,\hat{\mathbf a}$ 和 $M^2=m^2\mu\ell$，所得表达式也适用于 $\mathbf A=\mathbf 0$ 的圆轨道。

### 轨道面与近日点的长期进动

令 $\mathbf n=\mathbf M/M$。将两个平均值代回，并利用 $\mathbf A\times\mathbf M=-M\mathbf n\times\mathbf A$，得到

$$
\begin{aligned}
\overline{\dot{\mathbf M}}
&=\frac{2k}{c^2a^3(1-e^2)^{3/2}}\,
  \mathbf M'\times\mathbf M,\\
\overline{\dot{\mathbf A}}
&=\boldsymbol\Omega\times\mathbf A,
\qquad
\boldsymbol\Omega
=\frac{2k}{c^2a^3(1-e^2)^{3/2}}
 \bigl[\mathbf M'-3(\mathbf M'\cdot\mathbf n)\mathbf n\bigr].
\end{aligned}
$$

由于 $\mathbf n\times\mathbf M=\mathbf 0$，同一个 $\boldsymbol\Omega$ 也满足 $\overline{\dot{\mathbf M}}=\boldsymbol\Omega\times\mathbf M$。因此它给出椭圆整体的瞬时长期进动角速度。两个矢量的长度在这个近似下均无长期变化，故偏心率保持不变。轨道面与中心物体赤道面的夹角 $i$ 也保持不变，其中 $\cos i=\mathbf n\cdot\mathbf M'/|\mathbf M'|$。

当升交点有定义时，升交点绕中心物体自转轴的进动率为

$$
\nu=\frac{2k|\mathbf M'|}{c^2a^3(1-e^2)^{3/2}}.
$$

在随升交点以角速度 $\nu$ 转动的参考系中，近日点相对升交点沿轨道面进动，角速度为 $-3\nu\cos i$，正方向按 $\mathbf n$ 的右手定则确定。对于赤道轨道，轨道面固定，直接用 $\boldsymbol\Omega=-2\nu\,\mathbf M'/|\mathbf M'|$ 求近日点的空间进动。圆轨道只有轨道面的进动有几何意义，因为圆上没有唯一的近日点。

中心对称场的相对论修正另给出沿 $\mathbf n$ 的角速度 $6\pi km'/[c^2a(1-e^2)T]$。在所保留的精度下，它与上述自转贡献线性相加。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Because all the relativistic effects are small, they superpose linearly with one another, so in calculating the effects resulting from the rotation of the central body we can neglect the influence of the non-Newtonian centrally symmetric force field which we considered in § 98; in other words, we can make the computations assuming that of all the $h_{ik}$ only the $h_{0\alpha}$ are different from zero.

The orientation of the classical orbit of the particle is determined by two conserved quantities: the angular momentum of the particle, $\mathbf{M} = \mathbf{r} \times \mathbf{p}$ , and the vector

$$
\mathbf {A} = \frac {\mathbf {p}}{m} \times \mathbf {M} - \frac {k m m ^ {\prime} \mathbf {r}}{r},
$$

whose conservation is peculiar to the Newtonian field $\varphi = -km'/r$ (where $m'$ is the mass of the central body). The vector M is perpendicular to the plane of the orbit, while the vector A is directed along the major axis of the ellipse toward the perihelion (and is equal in magnitude to $kmm'e$ , where $e$ is the eccentricity of the orbit). The required secular shift of the orbit can be described in terms of the change in direction of these vectors.

The Lagrangian for a particle moving in the field (104.10) is

$$
L = - m c \frac {d s}{d t} = L _ {0} + \delta L, \delta L = m c g \cdot \mathbf {v} = \frac {2 k m}{c ^ {2} r ^ {3}} \mathbf {M} ^ {\prime} \cdot \mathbf {v} \times \mathbf {r}\tag{1}
$$

(where we denote the angular momentum of the central body by M' to distinguish it from the angular momentum M of the particle). Then the Hamiltonian is:†

$$
\mathcal {H} = \mathcal {H} _ {0} + \delta \mathcal {H}, \quad \delta \mathcal {H} = \frac {2 k}{c ^ {2} r ^ {3}} \mathbf {M} ^ {\prime} \cdot \mathbf {r} \times \mathbf {p}
$$

Computing the derivative $\dot{\mathbf{M}} = \dot{\mathbf{r}} \times \mathbf{p} + \mathbf{r} \times \dot{\mathbf{p}}$ using the Hamilton equations $\dot{\mathbf{r}} = \partial \mathcal{H} / \partial \mathbf{p}$ , $\dot{\mathbf{p}} = -(\partial \mathcal{H} / \partial \mathbf{r})$ , we get:

$$
\dot {\mathbf {M}} = \frac {2 k}{c ^ {2} r ^ {3}} \mathbf {M} ^ {\prime} \times \mathbf {M}.\tag{2}
$$

Since we are interested in the secular variation of M, we should average this expression over the period of rotation of the particle. The averaging is conveniently done using the parametric representation of the dependence of r on the time for motion in an elliptical orbit, in the form

$$
r = a (1 - e \cos \xi), \quad t = \frac {T}{2 \pi} (\xi - e \sin \xi)
$$

(a and e are the semimajor axis and eccentricity of the ellipse):‡

$$
\overline {{{{r ^ {- 3}}}}} = \frac {1}{T} \int_ {0} ^ {T} \frac {d t}{r ^ {3}} = \frac {1}{2 \pi a ^ {3}} \int_ {0} ^ {2 \pi} \frac {d \xi}{(1 - e \cos \xi) ^ {2}} = \frac {1}{a ^ {3} (1 - e ^ {2}) ^ {3 / 2}}.
$$

Thus the secular change of $\mathbf{M}$ is given by the formula

$$
\frac {d \mathbf {M}}{d t} = \frac {2 k \mathbf {M} ^ {\prime} \times \mathbf {M}}{c ^ {2} a ^ {3} (1 - e ^ {2}) ^ {3 / 2}},\tag{3}
$$

i.e. the vector M rotates around the axis of rotation of the central cody, remaining fixed in magnitude.

An analogous calculation for the vector A gives:

$$
\dot {\mathbf {A}} = \frac {2 k}{c ^ {2} r ^ {3}} \mathbf {M} ^ {\prime} \times \mathbf {A} + \frac {6 k}{c ^ {2} m r ^ {5}} (\mathbf {M} \cdot \mathbf {M} ^ {\prime}) (\mathbf {r} \times \mathbf {M}).
$$

The averaging of this expression is carried out in the same way as before; from symmetry considerations it is clear beforehand that the averaged vector $\overline{r/r^{5}}$ will be along the major axis of the ellipse, i.e. along the direction of the vector A. The computation leads to the following expression for the secular change of the vector A:

$$
\frac {d \mathbf {A}}{d t} = \boldsymbol {\Omega} \times \mathbf {A}, \quad \boldsymbol {\Omega} = \frac {2 k M ^ {\prime}}{c ^ {2} a ^ {3} (1 - e ^ {2}) ^ {3 / 2}} \left\{\mathbf {n} ^ {\prime} - 3 \mathbf {n} (\mathbf {n} \cdot \mathbf {n} ^ {\prime}) \right\}\tag{4}
$$

(n and n' are unit vectors along the directions of M and M'), i.e. the vector A rotates with angular velocity $\Omega$ , remaining fixed in magnitude; this last point shows that the eccentricity of the orbit does not undergo any secular change.

Formula (3) can be written in the form

$$
\frac {d \mathbf {M}}{d t} = \boldsymbol {\Omega} \times \mathbf {M},
$$

with the same $\Omega$ as in (4); in other words, $\Omega$ is the angular velocity of rotation of the ellipse "as a whole". This rotation includes both the additional (compared to that considered in § 98) shift of the perihelion of the orbit, and the secular rotation of its plane about the direction of the axis of the body (where the latter effect is absent if the plane of the orbit coincides with the equatorial plane of the body).

For comparison we note that to the effect considered in § 98 there corresponds

$$
\Omega = \frac {6 \pi k m ^ {\prime}}{c ^ {2} a (1 - e ^ {2}) T} \mathbf {n}.
$$

† See Mechanics, § 40.

‡ See Mechanics, § 15.

[Source: The Classical Theory of Fields, §104, Problem 1, English PDF pp. 333–334.]

---
