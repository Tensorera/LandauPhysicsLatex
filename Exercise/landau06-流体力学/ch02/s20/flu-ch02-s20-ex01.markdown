## 题面

> [中文第 6 卷 · §20 · 第 1 题 · 原书 PDF 第 87 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s20-problems.tex) / [英文第 6 卷 · §20 · 第 1 题 · 原书 PDF 第 77 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s20-problems.tex)

两个同心球面的半径分别为 $R_1$ 和 $R_2$，其中 $R_2>R_1$。两球面分别以恒定角速度 $\boldsymbol\Omega_1$ 和 $\boldsymbol\Omega_2$ 绕不同的直径旋转，其间充满黏性不可压缩流体。以 $\nu$ 表示流体的运动黏度，两个雷诺数 $|\boldsymbol\Omega_1|R_1^2/\nu$ 和 $|\boldsymbol\Omega_2|R_2^2/\nu$ 都远小于 $1$。求流体的运动。

## 解答

### 解题思路

斯托克斯方程是线性的，可以先处理一个球面转动、另一个静止的流动。试把转动球面的速度形式 $\boldsymbol\Omega\times\boldsymbol r$ 乘上一个随球心距离变化的系数，再用两个球面上的无滑移条件确定它。

### 单个球面转动时的速度形式

以球心为原点，记位置矢量为 $\boldsymbol r$、其长度为 $r$。设动力黏度为 $\eta$，低雷诺数下的方程为

$$
-\nabla p+\eta\Delta\boldsymbol v=0,
\qquad
\nabla\cdot\boldsymbol v=0.
$$

对单个球面绕 $\boldsymbol\Omega$ 转动，试取 $\boldsymbol v=f(r)\boldsymbol\Omega\times\boldsymbol r$。该速度沿绕轴圆周的切线，且无散度，因为 $\nabla f$ 沿径向，而 $\boldsymbol\Omega\times\boldsymbol r$ 与径向垂直。用直角坐标逐分量计算拉普拉斯算子。$\boldsymbol\Omega\times\boldsymbol r$ 的各分量都是坐标的一次函数，故

$$
\begin{aligned}
\Delta\bigl(f(r)\boldsymbol\Omega\times\boldsymbol r\bigr)
&=\left(f''+\frac{2}{r}f'\right)\boldsymbol\Omega\times\boldsymbol r
+2f'\boldsymbol\Omega\times\frac{\boldsymbol r}{r}\\
&=\left(f''+\frac{4}{r}f'\right)\boldsymbol\Omega\times\boldsymbol r.
\end{aligned}
$$

轴对称压强的梯度没有沿绕轴圆周的分量，因此上式须为零。对每个 $r$，在球面上任选一个离开旋转轴的点，就能令括号内的系数为零。轴上的叉积本来为零，速度场在轴上仍然光滑。由此得到

$$
(r^4f')'=0,
\qquad
f(r)=A+\frac{B}{r^3}.
$$

此时 $\Delta\boldsymbol v=0$，动量方程给出 $p=p_0$，其中 $p_0$ 为常量。

### 两个球面绕不同轴转动

只有内球面转动时，径向系数 $f_1$ 须满足 $f_1(R_1)=1$、$f_1(R_2)=0$。只有外球面转动时，$f_2$ 须满足 $f_2(R_1)=0$、$f_2(R_2)=1$。代入 $A+B/r^3$ 得

$$
f_1(r)=\frac{r^{-3}-R_2^{-3}}{R_1^{-3}-R_2^{-3}},
\qquad
f_2(r)=\frac{R_1^{-3}-r^{-3}}{R_1^{-3}-R_2^{-3}}.
$$

两股流动叠加后，速度和压强为

$$
\boldsymbol v(\boldsymbol r)
=\frac{
(r^{-3}-R_2^{-3})\,\boldsymbol\Omega_1\times\boldsymbol r
+(R_1^{-3}-r^{-3})\,\boldsymbol\Omega_2\times\boldsymbol r
}{R_1^{-3}-R_2^{-3}},
\qquad
p=p_0.
$$

两个权重在各自球面取 $1$、在对方球面取 $0$，因此即使旋转轴不同，速度也满足两个球面上的无滑移条件。

### 无外球面时的流动与摩擦力矩

若只有半径为 $R$ 的球体在无界流体中以 $\boldsymbol\Omega$ 转动，且流体在无穷远静止，则取 $R_1=R$、$\boldsymbol\Omega_2=0$，令 $R_2\to\infty$，得到

$$
\boldsymbol v=\frac{R^3}{r^3}\boldsymbol\Omega\times\boldsymbol r.
$$

取球坐标的极轴沿 $\boldsymbol\Omega$，记 $\Omega=|\boldsymbol\Omega|$，则 $v_r=v_\theta=0$，且

$$
v_\varphi=\frac{\Omega R^3}{r^2}\sin\theta.
$$

英文 OCR 此处的 $R^2$ 应为 $R^3$，因为 $r=R$ 处的速度必须是球面速度 $\Omega R\sin\theta$。球面上对球体施加方位向摩擦的剪应力为

$$
\sigma_{r\varphi}
=\left.\eta\left(\frac{\partial v_\varphi}{\partial r}
-\frac{v_\varphi}{r}\right)\right|_{r=R}
=-3\eta\Omega\sin\theta.
$$

用到旋转轴的力臂 $R\sin\theta$ 乘以方位向摩擦力，再沿球面积分，得到沿极轴的力矩

$$
M_z=\int_0^\pi \sigma_{r\varphi}\,(R\sin\theta)\,
2\pi R^2\sin\theta\,\mathrm d\theta
=-6\pi\eta\Omega R^3\int_0^\pi\sin^3\theta\,\mathrm d\theta
=-8\pi\eta\Omega R^3.
$$

即 $\boldsymbol M=-8\pi\eta R^3\boldsymbol\Omega$，方向与转动角速度相反。

### 无内球面时的流动

若只剩外球面，流体充满球心附近。$B/r^3$ 项会使速度在球心发散，因此 $B=0$。由外球面条件得到 $A=1$，即 $\boldsymbol v=\boldsymbol\Omega_2\times\boldsymbol r$，流体与外球面一起作刚体转动。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. On account of the linearity of the equations, the motion between two rotating spheres may be regarded as a superposition of the two motions obtained when one sphere is at rest and the other rotates. We first put $\Omega_{2}=0$ , i.e. only the inner sphere is rotating. It is reasonable to suppose that the fluid velocity at every point is along the tangent to a circle in a plane perpendicular to the axis of rotation with its centre on the axis. On account of the axial symmetry, the pressure gradient in this direction is zero. Hence the equation of motion (20.1) becomes $\triangle v=0$ . The angular velocity vector $\Omega_{1}$ is an axial vector. Arguments similar to those given previously show that the velocity can be written as

$$
\mathbf {v} = \operatorname{curl} [ f (r) \Omega_ {1} ] = \operatorname{grad} f \times \Omega_ {1}.
$$

The equation of motion then gives $\operatorname{grad}\triangle f\times\Omega_{1}=0$ . Since the vector $\operatorname{grad}\triangle f$ is parallel to the position vector, and the vector product $r\times\Omega_{1}$ cannot be zero for given $\Omega_{1}$ and arbitrary r, we must have $\operatorname{grad}\triangle f=0$ , so that

$$
\triangle f = \text { constant }.
$$

Integrating, we find

$$
f = a r ^ {2} + \frac {b}{r}, \quad \mathbf {v} = \left(\frac {b}{r ^ {3}} - 2 a\right) \boldsymbol {\Omega} _ {1} \times \mathbf {r}.
$$

The constants $a$ and $b$ are found from the conditions that $\mathbf{v} = 0$ for $r = R_{2}$ and $\mathbf{v} = \mathbf{u}$ for $r = R_{1}$ , where $\mathbf{u} = \Omega_{1} \times \mathbf{r}$ is the velocity of points on the rotating sphere. The result is

$$
\mathbf {v} = \frac {R _ {1} ^ {3} R _ {2} ^ {3}}{R _ {2} ^ {3} - R _ {1} ^ {3}} \left(\frac {1}{r ^ {3}} - \frac {1}{R _ {2} ^ {3}}\right) \boldsymbol {\Omega} _ {1} \times \mathbf {r}.
$$

The fluid pressure is constant $(p = p_0)$ . Similarly, we have for the case where the outer sphere rotates and the inner one is at rest $(\Omega_1 = 0)$

$$
\mathbf {v} = \frac {R _ {1} ^ {3} R _ {2} ^ {3}}{R _ {2} ^ {3} - R _ {1} ^ {3}} \left(\frac {1}{R _ {1} ^ {3}} - \frac {1}{r ^ {3}}\right) \boldsymbol {\Omega} _ {2} \times \mathbf {r}.
$$

In the general case where both spheres rotate, we have

$$
\mathbf {v} = \frac {R _ {1} {} ^ {3} R _ {2} {} ^ {3}}{R _ {2} {} ^ {3} - R _ {1} {} ^ {3}} \left\{\left(\frac {1}{r ^ {3}} - \frac {1}{R _ {2} {} ^ {3}}\right) \boldsymbol {\Omega} _ {1} \times \mathbf {r} + \left(\frac {1}{R _ {1} {} ^ {3}} - \frac {1}{r ^ {3}}\right) \boldsymbol {\Omega} _ {2} \times \mathbf {r} \right\}.
$$

If the outer sphere is absent ( $R_{2} = \infty$ , $\Omega_{2} = 0$ ), i.e. we have simply a sphere with radius $R$ rotating in an infinite fluid, then

$$
\mathbf {v} = (R ^ {3} / r ^ {3}) \boldsymbol {\Omega} \times \mathbf {r}.
$$

Let us calculate the moment of the frictional forces acting on the sphere in this case. If we take spherical polar coordinates with the polar axis parallel to $\Omega$ , we have $v_{r}=v_{\theta}=0$ , $v_{\phi}=v=(R^{2}\Omega/r^{2})\sin\theta$ . The frictional force on unit area of the sphere is

$$
\sigma_ {r \phi} ^ {\prime} = \eta \left(\frac {\partial v}{\partial r} - \frac {v}{r}\right) _ {r = R} = - 3 \eta \Omega \sin \theta .
$$

The total moment on the sphere is

$$
M = \int_ {0} ^ {\pi} \sigma_ {r \phi} ^ {\prime} R \sin \theta . 2 \pi R ^ {2} \sin \theta d \theta ,
$$

whence we find

$$
M = - 8 \pi \eta R ^ {3} \Omega .
$$

If the inner sphere is absent, $\mathbf{v} = \Omega_2\times \mathbf{r}$ , i.e. the fluid simply rotates rigidly with the sphere surrounding it.

---
