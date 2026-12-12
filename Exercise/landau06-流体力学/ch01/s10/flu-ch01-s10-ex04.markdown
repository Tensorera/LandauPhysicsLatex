## 题面

> [中文第 6 卷 · §10 · 第 4 题 · 原书 PDF 第 39 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex) / [英文第 6 卷 · §10 · 第 4 题 · 原书 PDF 第 34 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex)

椭球形容器绕它的一条主轴以角速度 $\Omega$ 旋转，内部充满不可压缩理想流体。求流体的势流，并计算流体相对于椭球中心的总角动量。

## 解答

### 解题思路

容器壁只规定流体速度的法向分量。用椭球方程的梯度表示法向，壁面速度与法向的点积正比于 $xy$，由此可试取调和势 $\varphi=Kxy$，再用所得速度计算角动量。

### 速度势与绝对速度

在给定时刻，取坐标轴沿椭球的三条主轴，以椭球中心为原点，令 $z$ 轴为转轴，$a,b,c$ 分别为三个半轴。壁面方程及其一个非单位外法向量为

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1,
\qquad
\mathbf N=\left(\frac{x}{a^2},\frac{y}{b^2},\frac{z}{c^2}\right).
$$

壁面速度为 $\mathbf u=\Omega(-y,x,0)$。用同一个 $\mathbf N$ 点乘壁面速度和流体速度，得到边界条件

$$
\frac{x}{a^2}\frac{\partial\varphi}{\partial x}
+\frac{y}{b^2}\frac{\partial\varphi}{\partial y}
+\frac{z}{c^2}\frac{\partial\varphi}{\partial z}
=\Omega xy\left(\frac{1}{b^2}-\frac{1}{a^2}\right).
$$

由于 $\nabla^2(xy)=0$，取 $\varphi=Kxy$，则左边为 $Kxy(1/a^2+1/b^2)$。因此

$$
K=\Omega\frac{a^2-b^2}{a^2+b^2},
\qquad
\varphi=\Omega\frac{a^2-b^2}{a^2+b^2}xy,
\qquad
\mathbf v=(Ky,Kx,0).
$$

这里的 $\mathbf v$ 是惯性系中的绝对速度，分量沿容器主轴的瞬时方向给出。

### 总角动量

设液体密度为 $\rho$，椭球体积为 $V=4\pi abc/3$。由 $\mathbf r\times\mathbf v=K(-xz,yz,x^2-y^2)$ 可知，前两个分量的体积分因对称性为零。因此角动量沿转轴，

$$
L_z=\rho K\int_V(x^2-y^2)\,\mathrm dV.
$$

作变换 $x=a\xi,\ y=b\eta,\ z=c\zeta$，积分区域变为单位球。由球对称性，$\xi^2$ 在单位球上的平均值是径向平方平均值的三分之一，即 $(3/5)/3=1/5$，$\eta^2$ 的平均值也相同。故 $\int_V x^2\,\mathrm dV=Va^2/5$，$\int_V y^2\,\mathrm dV=Vb^2/5$，从而

$$
\mathbf L
=\frac{\rho V\Omega}{5}
\frac{(a^2-b^2)^2}{a^2+b^2}\,\mathbf e_z.
$$

当 $a=b$ 时，壁面运动处处沿壁面切向，所得势流的绝对速度和总角动量均为零。

### 相对于容器的流动

从绝对速度减去坐标系随容器转动的速度 $\Omega\mathbf e_z\times\mathbf r$，得到相对速度

$$
v'_x=\frac{2\Omega a^2}{a^2+b^2}y,\qquad
v'_y=-\frac{2\Omega b^2}{a^2+b^2}x,\qquad
v'_z=0.
$$

沿相对运动迹线有 $\dot x=v'_x$、$\dot y=v'_y$。因此

$$
\frac{\mathrm d}{\mathrm dt}\left(\frac{x^2}{a^2}+\frac{y^2}{b^2}\right)
=\frac{2xv'_x}{a^2}+\frac{2yv'_y}{b^2}=0.
$$

微元保持在同一 $z$ 截面内。转动时，除截面中心的静止点外，相对运动的迹线是与该截面的边界椭圆相似的椭圆。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take Cartesian coordinates x, y, z along the axes of the ellipsoid at a given instant, the z-axis being the axis of rotation. The velocity of points in the vessel wall is

$$
\mathbf {u} = \boldsymbol {\Omega} \times \mathbf {r},
$$

so that the boundary condition $v_{n} = \partial \phi / \partial n = u_{n}$ is

$$
\partial \phi / \partial n = \Omega (x n _ {y} - y n _ {x}),
$$

or, using the equation of the ellipsoid $x^{2} / a^{2} + y^{2} / b^{2} + z^{2} / c^{2} = 1$ ,

$$
\frac {x}{a ^ {2}} \frac {\partial \phi}{\partial x} + \frac {y}{b ^ {2}} \frac {\partial \phi}{\partial y} + \frac {z}{c ^ {2}} \frac {\partial \phi}{\partial z} = x y \Omega \left(\frac {1}{b ^ {2}} - \frac {1}{a ^ {2}}\right).
$$

The solution of Laplace's equation which satisfies this boundary condition is

$$
\phi = \Omega \frac {a ^ {2} - b ^ {2}}{a ^ {2} + b ^ {2}} x y.\tag{1}
$$

The angular momentum of the fluid in the vessel is

$$
M = \rho \int (x v _ {y} - y v _ {x}) d V.
$$

<!-- Source PDF p. 35 -->

Integrating over the volume V of the ellipsoid, we have

$$
M = \frac {\Omega \rho V}{5} \frac {(a ^ {2} - b ^ {2}) ^ {2}}{a ^ {2} + b ^ {2}}.
$$

Formula (1) gives the absolute motion of the fluid relative to the instantaneous position of the axes x, y, z which are fixed to the rotating vessel. The motion relative to the vessel (i.e. relative to a rotating system of coordinates x, y, z) is found by subtracting the velocity $\Omega \times r$ from the absolute velocity; denoting the relative velocity of the fluid by $v'$ , we have

$$
v _ {x} ^ {\prime} = \frac {\partial \phi}{\partial x} + y \Omega = \frac {2 \Omega a ^ {2}}{a ^ {2} + b ^ {2}} y, \quad v _ {y} ^ {\prime} = - \frac {2 \Omega b ^ {2}}{a ^ {2} + b ^ {2}} x, \quad v _ {z} ^ {\prime} = 0.
$$

The paths of the relative motion are found by integrating the equations $\dot{x} = v_x'$ , $\dot{y} = v_y'$ , and are the ellipses $x^2 / a^2 + y^2 / b^2 = \text{constant}$ , which are similar to the boundary ellipse.

---
