## 题面

> [中文第 6 卷 · §10 · 第 2 题 · 原书 PDF 第 38 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex) / [英文第 6 卷 · §10 · 第 2 题 · 原书 PDF 第 33 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex)

半径为 $R$ 的球体以速度 $\mathbf u$ 在不可压缩理想流体中运动，远处流体静止。求球体外部的势流。

## 解答

### 解题思路

球面上给定的是法向速度 $\mathbf u\cdot\mathbf n$。寻找一个随距离衰减、具有同样角分布的调和势，再用球面上的法向导数确定其系数。

### 球外的速度势

记惯性系中的位置为 $\mathbf x$，球心为 $\mathbf X(t)$，令 $\mathbf r=\mathbf x-\mathbf X(t)$、$r=|\mathbf r|$、$\mathbf n=\mathbf r/r$。势流满足 $\mathbf v=\nabla\varphi$，不可压缩性要求 $\nabla^2\varphi=0$。流体不能穿过球面，因此边界条件为

$$
\left.\frac{\partial\varphi}{\partial r}\right|_{r=R}
=\mathbf u\cdot\mathbf n,
\qquad
\nabla\varphi\longrightarrow 0\quad(r\to\infty).
$$

在 $r>R$ 的区域，$1/r$ 是调和函数，其空间导数也是调和函数。沿 $\mathbf u$ 的方向求导恰好给出所需的角分布，故可取

$$
\varphi=C\,\mathbf u\cdot\nabla\frac{1}{r}
=-\frac{C}{r^2}\,\mathbf u\cdot\mathbf n.
$$

固定方向 $\mathbf n$ 求径向导数，得到 $\partial_r\varphi=2C(\mathbf u\cdot\mathbf n)/r^3$。球面条件给出 $C=R^3/2$。再用

$$
\nabla\left(\frac{\mathbf u\cdot\mathbf r}{r^3}\right)
=\frac{\mathbf u-3\mathbf n(\mathbf u\cdot\mathbf n)}{r^3}
$$

求得

$$
\varphi=-\frac{R^3}{2r^2}\,\mathbf u\cdot\mathbf n,
\qquad
\mathbf v=\frac{R^3}{2r^3}
\big[3\mathbf n(\mathbf u\cdot\mathbf n)-\mathbf u\big].
$$

### 压强分布

取无穷远处压强为 $p_0$，忽略体力。将势流形式代入欧拉方程并在空间上积分，由 $\varphi$ 和 $\mathbf v$ 在远处趋于零得到

$$
p=p_0-\rho\left(\frac{|\mathbf v|^2}{2}
+\left.\frac{\partial\varphi}{\partial t}\right|_{\mathbf x}\right),
$$

其中 $\rho$ 为流体密度。求时间偏导时固定的是惯性系位置 $\mathbf x$，所以 $\partial_t\mathbf r|_{\mathbf x}=-\mathbf u$。因此即使 $\mathbf u$ 恒定，球心的移动也会贡献一项，

$$
\left.\frac{\partial\varphi}{\partial t}\right|_{\mathbf x}
=-\frac{R^3}{2r^2}\mathbf n\cdot\dot{\mathbf u}
-\mathbf u\cdot\mathbf v.
$$

令 $q=\mathbf u\cdot\mathbf n$、$u=|\mathbf u|$。在球面上，$|\mathbf v|^2=(u^2+3q^2)/4$，$\mathbf u\cdot\mathbf v=(3q^2-u^2)/2$。代入压强公式得

$$
p\big|_{r=R}
=p_0+\frac{\rho}{8}(9q^2-5u^2)
+\frac{\rho R}{2}\mathbf n\cdot\dot{\mathbf u}.
$$

当 $u\ne0$ 时，$q=u\cos\theta$，其中 $\theta$ 是外法线与球体速度的夹角。匀速运动时，最后的加速度项为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The fluid velocity must vanish at infinity. The solutions of Laplace's equation $\triangle\phi=0$ which vanish at infinity are well known to be $1/r$ and the derivatives, of various orders, of $1/r$ with respect to the coordinates (the origin is taken at the centre of the sphere). On account of the complete symmetry of the sphere, only one constant vector, the velocity u, can appear in the solution, and, on account of the linearity of both Laplace's equation and the boundary condition, $\phi$ must involve u linearly. The only scalar which can be formed from u and the derivatives of $1/r$ is the scalar product u·grad(1/r). We therefore seek $\phi$ in the form

$$
\phi = \mathbf {A} \cdot \operatorname{grad} (1 / r) = - (\mathbf {A} \cdot \mathbf {n}) / r ^ {2},
$$

where $\mathbf{n}$ is a unit vector in the direction of $\mathbf{r}$ . The constant $\mathbf{A}$ is determined from the condition that the normal components of the velocities $\mathbf{v}$ and $\mathbf{u}$ must be equal at the surface at the sphere, i.e. $\mathbf{v} \cdot \mathbf{n} = \mathbf{u} \cdot \mathbf{n}$ for $r = R$ . This condition gives $\mathbf{A} = \frac{1}{2} \mathbf{u} R^3$ , so that

<!-- Source PDF p. 34 -->

$$
\phi = - \frac {R ^ {3}}{2 r ^ {2}} \mathbf {u} \cdot \mathbf {n}, \quad \mathbf {v} = \frac {R ^ {3}}{2 r ^ {3}} [ 3 \mathbf {n} (\mathbf {u} \cdot \mathbf {n}) - \mathbf {u} ].
$$

The pressure distribution is given by equation (10.7):

$$
p = p _ {0} - \frac {1}{2} \rho v ^ {2} - \rho \partial \phi / \partial t,
$$

where $p_{0}$ is the pressure at infinity. To calculate the derivative $\partial\phi/\partial t$ , we must bear in mind that the origin (which we have taken at the centre of the sphere) moves with velocity u. Hence

$$
\partial \phi / \partial t = (\partial \phi / \partial \mathbf {u}) \cdot \dot {\mathbf {u}} - \mathbf {u} \cdot \mathbf {g r a d}   \phi .
$$

The pressure distribution over the surface of the sphere is given by the formula

$$
p = p _ {0} + \frac {1}{8} \rho u ^ {2} (9 \cos^ {2} \theta - 5) + \frac {1}{2} \rho R \mathbf {n} \cdot d \mathbf {u} / d t,
$$

where $\theta$ is the angle between $\mathbf{n}$ and $\mathbf{u}$ .

---
