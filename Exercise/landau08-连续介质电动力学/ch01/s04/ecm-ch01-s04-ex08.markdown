## 题面

> [中文第 8 卷 · §4 · 第 8 题 · 原书 PDF 第 54 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex) / [英文第 8 卷 · §4 · 第 8 题 · 原书 PDF 第 42 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex)

接地导电平面位于 $z=0$。将上一题的圆孔换成一条沿 $x$ 轴延伸、宽为 $2b$ 的无限长直狭缝，即 $z=0$ 上的 $|y|<b$ 区域。在下半空间远处，电场为沿 $+z$ 方向的均匀场 $\mathcal E\hat{\mathbf z}$，上半空间远处无外加电场。求电场及导电平面两面的电荷分布。采用高斯单位制。

## 解答

### 解题思路

狭缝沿 $x$ 方向平移不变，问题可化为 $yz$ 截面的二维静电问题。选取以缝边 $y=\pm b$ 为焦点的椭圆坐标，使两段金属表面各对应一个固定角度，再用上下半空间的远场条件确定电势。

### 求二维电势

采用带符号的椭圆坐标
$$
y=b\cosh u\cos v,\qquad
z=b\sinh u\sin v,\qquad
-\infty<u<\infty,\quad 0<v<\pi.
$$
上、下半空间分别对应 $u>0$ 和 $u<0$，狭缝对应 $u=0$，导体部分对应 $v=0$ 或 $v=\pi$。若记 $\xi=b^2\sinh^2u$、$\eta=-b^2\sin^2v$，则两族坐标线满足
$$
\frac{y^2}{b^2+\xi}+\frac{z^2}{\xi}=1,\qquad
\frac{y^2}{b^2-|\eta|}-\frac{z^2}{|\eta|}=1.
$$
由坐标定义直接得到 $z^2=\xi|\eta|/b^2$，其中分母 $b^2$ 也由长度量纲确定。

两坐标的尺度因子均为 $b\sqrt{\sinh^2u+\sin^2v}$，所以拉普拉斯方程化为 $\partial_u^2\varphi+\partial_v^2\varphi=0$。在下半空间远处，均匀场电势为 $-\mathcal E b\sinh u\sin v$，其增长部分正比于 $e^{-u}\sin v$。据此取 $\varphi=f(u)\sin v$，它在两段金属上自动为零，且 $f''=f$。上方远处的衰减条件选定 $f\propto e^{-u}$，下方远处的增长系数给出
$$
\boxed{\varphi=\frac{\mathcal E b}{2}e^{-u}\sin v
=\frac{\mathcal E}{2b}\sqrt{|\eta|}
\left(\sqrt{\xi+b^2}\mp\sqrt{\xi}\right).}
$$
第二式中的上、下符号分别用于 $z>0$ 和 $z<0$，两个根号取非负值。第一式在 $u=0$ 处光滑，因此在孔内电势和场都连续。

### 平面上的电场及表面电荷

孔内 $u=0$，所以
$$
\varphi(y,0)=\frac{\mathcal E}{2}\sqrt{b^2-y^2},
\qquad |y|<b.
$$
在 $u=0$ 处，$\partial_u y=0$、$\partial_u z=b\sin v$，故由 $\partial_u\varphi=-\mathcal E b\sin v/2$ 得 $\partial_z\varphi=-\mathcal E/2$。平面孔内的场为
$$
E_x=0,\qquad E_y=\frac{\mathcal E y}{2\sqrt{b^2-y^2}},
\qquad E_z=\frac{\mathcal E}{2}.
$$

在导体部分 $|y|>b$，沿表面的场为零。令 $L=\sqrt{y^2-b^2}$，则从任一侧靠近导体时 $\xi\to L^2$，且 $\sqrt{|\eta|}=b|z|/\sqrt{\xi}$。代入电势后取法向导数，得到
$$
E_z(0^+)=-\frac{\mathcal E}{2}\left(\frac{|y|}{L}-1\right),
\qquad
E_z(0^-)=\frac{\mathcal E}{2}\left(\frac{|y|}{L}+1\right).
$$
用各自的外法线和 $E_n=4\pi\sigma$，得
$$
\boxed{\sigma_\pm(y)=-\frac{\mathcal E}{8\pi}
\left(\frac{|y|}{\sqrt{y^2-b^2}}\mp1\right),\qquad |y|>b.}
$$
于是上表面每单位缝长的总电荷为
$$
\boxed{Q_+'=-\frac{\mathcal E}{4\pi}
\int_b^\infty\left(\frac{y}{\sqrt{y^2-b^2}}-1\right)\mathrm dy
=-\frac{\mathcal E b}{4\pi}.}
$$
这里积分的原函数为 $\sqrt{y^2-b^2}-y$，在下限为 $-b$、在无穷远趋于零。

### 远场与缝边行为

在上半空间，离缝很远时 $\xi\sim r^2$，其中 $r=\sqrt{y^2+z^2}$。展开 $\sqrt{\xi+b^2}-\sqrt{\xi}\sim b^2/(2\sqrt{\xi})$，并代入 $\sqrt{|\eta|}=bz/\sqrt{\xi}$，得到
$$
\varphi\sim\frac{\mathcal E b^2}{4}\frac{z}{r^2}.
$$
高斯单位制中，沿 $x$ 方向均匀排列、偶极矩沿 $z$ 方向的偶极线，其电势为 $2p_z'z/r^2$，其中 $p_z'$ 为单位长度偶极矩。这个系数可由沿直线积分点偶极电势得到，因为 $\int_{-\infty}^{\infty}(r^2+x^2)^{-3/2}\,\mathrm dx=2/r^2$。因此本题的等效偶极矩为 $p_z'=\mathcal E b^2/8$。

在右侧缝边附近取 $y=b+\rho\cos\theta$、$z=\rho\sin\theta$，其中 $0\le\theta\le2\pi$，从导体的上表面量到下表面。展开坐标关系，
$$
y-b=\frac b2(u^2-v^2)+O\bigl(b(u^2+v^2)^2\bigr),
\qquad
z=buv+O\bigl(b(u^2+v^2)^2\bigr).
$$
所以首阶有 $u+iv\simeq\sqrt{2\rho/b}\,e^{i\theta/2}$，从而 $\eta\simeq-2b\rho\sin^2(\theta/2)$。将 $v$ 的首项代入电势，得
$$
\boxed{\varphi\simeq\mathcal E\sqrt{\frac{b\rho}{2}}\sin\frac{\theta}{2}.}
$$
该式在导体两面都取零，且对应的场在缝边按 $\rho^{-1/2}$ 发散，与薄导体边缘的局部解一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The xy-plane with a slit along the $x$ -axis may be regarded as the limit of the hyperbolic cylinders

$$
\frac {y ^ {2}}{b ^ {2} - | \eta |} - \frac {z ^ {2}}{| \eta |} = 1
$$

as $|\eta| \to 0$ . These hyperbolic cylinders are one of the families of coordinate surfaces in a system of ellipsoidal coordinates with $a \to \infty$ , $c \to 0$ . The Cartesian coordinate $z = \sqrt{(\xi|\eta|) / b}$ .

coordinates with $a \to \infty$ , $c \to 0$ . The Cartesian coordinate $z = \sqrt{(z_{1} + z_{2})}$ . As in Problem 7, we seek a solution in the form $\phi = -\mathfrak{E}zF(\xi)$ , obtaining for the function $F$

$$
F = \text { constant } \times \int \frac {\mathrm{d} \xi}{\xi^ {\frac {3}{2}} \sqrt {(\xi + b ^ {2})}}.
$$

Here the coefficient and the constant of integration are determined by the conditions that $F = 0$ and 1 for $z \to +\infty$ and $-\infty$ respectively (i.e. for $\sqrt{\xi} \to +\infty$ and $-\infty$ ), and the final result is

$$
\phi = \frac {\mathfrak {E}}{2 b} [ \sqrt {(\xi + b ^ {2})} \mp \sqrt {\xi} ] \sqrt {| \eta |},
$$

where we now take $\sqrt{\xi}$ positive and the two signs $\mp$ correspond to the regions $z > 0$ and $z < 0$ . At large distances from the slit we have in the upper half-space $\xi \cong y^2 + z^2 = r^2$ , and the potential is $\phi \cong \frac{1}{4} b\mathfrak{E}\sqrt{(|\eta| / \xi)} = \frac{1}{4}\mathfrak{E}b^2 z / r^2$ i.e. the field of a two-dimensional dipole of moment $\frac{1}{8}\mathfrak{E}b^2$ per unit length of the slit (see the formula in §3, Problem 2).

<!-- Source PDF p. 43 -->

The distribution of charge on the conducting plane is given by

$$
\sigma = - \frac {\mathfrak {C}}{8 \pi} \bigg (\frac {| y |}{\sqrt {(y ^ {2} - b ^ {2})}} \mp 1 \bigg).
$$

The total induced charge on the upper side of the plane, per unit length of the slit, is

$$
e ^ {\prime} = 2 \int_ {b} ^ {\infty} \sigma d y = - \mathfrak {E} b / 4 \pi .
$$

Near the edge of the slit we can take $\xi\to0$ in the expression for $\phi(\xi,\eta)$ , obtaining

$$
\eta \cong - 2 b \rho \sin^ {2} \frac {1}{2} \theta ,
$$

where $\rho$ and $\theta$ are polar coordinates in the $yz$ -plane, measured from the slit edge ( $y = b + \rho \cos \theta$ , $z = \rho \sin \theta$ ). Then

$$
\phi \cong \mathfrak {E} \sqrt {(\frac {1}{2} b \rho)} \sin \frac {1}{2} \theta ,
$$

in agreement with the result in §3, Problem 3, for the case $\theta_0 \ll 1$ .

---
