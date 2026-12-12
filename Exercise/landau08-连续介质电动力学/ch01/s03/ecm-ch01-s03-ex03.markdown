## 题面

> [中文第 8 卷 · §3 · 第 3 题 · 原书 PDF 第 35 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex) / [英文第 8 卷 · §3 · 第 3 题 · 原书 PDF 第 28 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex)

求导体的劈形边缘附近的电场。图 3 所示的横截面垂直于劈顶边缘，导体两侧面在截面内围成的内角为 $\theta_0$。

## 解答

### 解题思路

从总电势中减去导体的恒定电势，劈的两侧就都成为零电势边界。用极坐标分离变量，第一项允许的角向模式会给出径向幂次，取梯度后即可判断边缘附近的电场是发散还是趋于零。

### 求边缘附近的电场幂律

以边缘为 $z$ 轴，在垂直于边缘的截面内取极坐标 $(r,\theta)$，从一个导体面起算 $\theta$。记外部张角为 $\beta=2\pi-\theta_0$，于是场区为 $0<\theta<\beta$。设导体电势为 $\varphi_s$，令 $u=\varphi-\varphi_s$。

若几何和外场沿边缘平移不变，拉普拉斯方程在此截面中是二维的。若场沿直边缘平滑变化，局部首项的系数可以依赖 $z$，而轴向二阶导数比横截面二阶导数少两个 $r^{-1}$ 因子，故可先求横截面上的领先幂律。令 $u=r^\nu f(\theta)$，代入横截面的拉普拉斯方程，得

$$
f''+\nu^2f=0,\qquad f(0)=f(\beta)=0.
$$

从 $f(0)=0$ 得 $f\propto\sin(\nu\theta)$，从 $f(\beta)=0$ 得 $\nu=k\pi/\beta$，其中 $k=1,2,\ldots$。取在边缘保持电势有限的径向分支。若第一模式的系数 $A$ 非零，首项为

$$
u\simeq A r^n\sin(n\theta),\qquad
n=\frac{\pi}{2\pi-\theta_0}.
$$

由 $\mathbf E=-\nabla\varphi$，

$$
E_r\simeq-Anr^{n-1}\sin(n\theta),\qquad
E_\theta\simeq-Anr^{n-1}\cos(n\theta),\qquad
|\mathbf E|\simeq |A|n r^{n-1}.
$$

凸劈的 $\theta_0<\pi$，所以 $n<1$，一般会出现边缘场发散。在零开角的薄片极限，$n=1/2$，故 $|\mathbf E|\propto r^{-1/2}$。有限小开角的指数仍由 $n=\pi/(2\pi-\theta_0)$ 决定。平面情形 $\theta_0=\pi$ 给出 $n=1$，凹角 $\theta_0>\pi$ 则给出 $n>1$，电场趋于零。若全局边界条件使第一模式的系数为零，应取首个系数非零的模式，发散与否也由该模式决定。

### 薄片极限下点电荷给出的系数

系数 $A$ 取决于整个场的边界条件。考虑理想的接地半平面，即 $\beta=2\pi$，点电荷 $e$ 位于 $(a,\gamma,0)$，其中 $a$ 是电荷到边缘的垂直距离，$\gamma$ 是从一个导体面量起的方位角。沿边缘的坐标 $z$ 从电荷投影所在处量起。按高斯单位制，将泊松方程投影到第一角向模式 $\sin(\theta/2)$，写该模式的电势为 $u_1(r,z)\sin(\theta/2)$，得到

$$
\left(\partial_r^2+\frac1r\partial_r-\frac{1}{4r^2}+\partial_z^2\right)u_1
=-\frac{4e}{a}\sin\frac{\gamma}{2}\,\delta(r-a)\delta(z).
$$

这里用了 $\int_0^{2\pi}\sin^2(\theta/2)\,d\theta=\pi$，以及柱坐标中点源的径向因子 $1/r$。令 $w=\sqrt r\,u_1$，左边的算符化为 $r^{-1/2}(\partial_r^2+\partial_z^2)w$。有限电势要求 $w(0,z)=0$。利用二维关系 $\nabla^2\ln d=2\pi\delta^{(2)}$，在 $(a,0)$ 和 $(-a,0)$ 放入符号相反的对数源，得到

$$
w(r,z)=\frac{2e}{\pi\sqrt a}\sin\frac{\gamma}{2}
\ln\frac{\sqrt{(r+a)^2+z^2}}{\sqrt{(r-a)^2+z^2}}.
$$

当 $r\ll a$ 时，对数的首项为 $2ar/(a^2+z^2)$。因此点电荷在这一几何中的首项电势为

$$
\boxed{
\varphi\simeq
\frac{4e\sqrt a}{\pi(a^2+z^2)}
\sin\frac{\gamma}{2}\,
\sqrt r\,\sin\frac{\theta}{2}
}.
$$

这一推导也确定了根号的范围，只有 $a$ 在系数的根号内。系数乘以 $\sqrt r$ 后具有高斯单位制下 $e/\text{长度}$ 的电势量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take polar coordinates $r$ , $\theta$ in a plane perpendicular to the apex of the wedge, the origin being at the vertex of the angle $\theta_0$ of the wedge (Fig. 3). The angle $\theta$ is measured from one face of the wedge, the region outside the conductor being $0 \leqslant \theta < 2\pi - \theta_0$ . Near the apex of the wedge the potential can be expanded in powers of $r$ , and we shall be interested in the first term of the expansion (after the constant term), which contains the lowest power of $r$ . The solutions of the two-dimensional Laplace's equation which are proportional to $r^n$ are $r^n \cos n\theta$ and $r^n \sin n\theta$ . The solution having the smallest $n$ which satisfies the condition $\phi = \text{constant}$ for $\theta = 0$ and $\theta = 2\pi - \theta_0$ ( $i.e.$ on the surface of the conductor) is

$$
\phi = \mathrm{constant} \times r ^ {n} \sin n \theta , \qquad n = \pi / (2 \pi - \theta_ {0}).
$$

The field varies as $r^{n-1}$ . For $\theta_{0}<\pi(n<1)$ , therefore, the field becomes infinite at the apex of the wedge. In particular, for a very sharp wedge ( $\theta_{0}\ll1,n\cong\frac{1}{2}$ ) E increases as $r^{-\frac{1}{2}}$ as $r\to0$ . Near a wedge-shaped concavity in a conductor ( $\theta_{0}>\pi,n>1$ ) the field tends to zero.

<!-- Source figure: PDF p. 28, v08_0001_0160, block 329, bbox [439, 758, 657, 863] -->
FIG. 3

<!-- Source PDF p. 29 -->

The value of the constant can be determined only by solving the problem for the whole field. For example, for a very sharp wedge in the field of a point charge $e$ , the passage to the limit of small $r$ in (3.21) confirms that

$$
\phi = \mathrm{constant} \times \sqrt {r} \sin \frac {1}{2} \theta ,
$$

the constant being $[4e\sqrt{a/\pi(a^{2}+z^{2})}]\sin\frac{1}{2}\gamma$ . In this case, “near the wedge” means that $r \ll a$ , under which condition the $\partial^{2}\phi/\partial z^{2}$ term in Laplace's equation may be neglected.

---
