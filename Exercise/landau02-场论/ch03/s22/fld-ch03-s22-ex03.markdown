## 题面

> [中文第 2 卷 · §22 · 第 3 题 · 原书 PDF 第 80 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s22-problems.tex) / [英文第 2 卷 · §22 · 第 3 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s22-problems.tex)

求非相对论带电粒子在准均匀磁场中轨道导引中心的漂移速度（H. Alfvén，1940）。

## 解答

### 解题思路

把粒子的运动分成沿磁力线的运动、绕磁力线的快速回旋和缓慢的横向漂移。先对洛伦兹力作回旋周期平均，找出磁场不均匀产生的力，再用导引中心沿弯曲磁力线运动所需的向心加速度求出漂移。

### 回旋平均产生的力

采用高斯单位制。设粒子的质量为 $m$，带符号的电荷为 $e$，导引中心的位置为 $\boldsymbol R$。记 $\boldsymbol H=\boldsymbol H(\boldsymbol R)$，$H=|\boldsymbol H|$，$\boldsymbol n=\boldsymbol H/H$，带符号的回旋角频率为 $\omega=eH/(mc)$。准均匀近似要求回旋半径以及一个回旋周期内导引中心沿场移动的距离都远小于磁场显著变化的尺度。

写成 $\boldsymbol r=\boldsymbol R+\boldsymbol\zeta$，其中 $\boldsymbol\zeta$ 为回旋位移。最低阶近似下，$\dot{\boldsymbol\zeta}=\omega\boldsymbol\zeta\times\boldsymbol n$，回旋半径为 $a=v_\perp/|\omega|$，$v_\perp$ 为回旋速率。用横线表示回旋周期平均，则

$$
\overline{\boldsymbol\zeta}=0,\qquad
\overline{\zeta_i\zeta_j}
=\frac{a^2}{2}(\delta_{ij}-n_i n_j).
$$

将磁场展开到回旋位移的一阶，$\boldsymbol H(\boldsymbol r)\simeq\boldsymbol H+(\boldsymbol\zeta\cdot\nabla)\boldsymbol H$。平均洛伦兹力时，与单个振荡量成正比的项消失。回旋速度和一阶场修正的乘积留下

$$
\boldsymbol f_{\rm g}
=\frac{e}{c}\overline{\dot{\boldsymbol\zeta}
\times(\boldsymbol\zeta\cdot\nabla)\boldsymbol H}.
$$

取局部 $z$ 轴沿 $\boldsymbol n$。此时 $\dot{\boldsymbol\zeta}=\omega(\zeta_y,-\zeta_x,0)$，且 $\overline{\zeta_x^2}=\overline{\zeta_y^2}=a^2/2$、$\overline{\zeta_x\zeta_y}=0$，所以

$$
\begin{aligned}
\boldsymbol f_{\rm g}
&=\frac{e\omega a^2}{2c}
\left(\hat{\boldsymbol x}\times\partial_y\boldsymbol H
-\hat{\boldsymbol y}\times\partial_x\boldsymbol H\right)\\
&=-\frac{m v_\perp^2}{2H}
\left(\partial_x H_z,\ \partial_y H_z,\
-\partial_x H_x-\partial_y H_y\right).
\end{aligned}
$$

在导引中心处，$\partial_i H_z=\partial_i H$。又由 $\nabla\cdot\boldsymbol H=0$，第三个分量中的 $-\partial_x H_x-\partial_y H_y$ 等于 $\partial_z H_z$。因此

$$
\boldsymbol f_{\rm g}=-\mu\nabla H,
\qquad
\mu=\frac{m v_\perp^2}{2H}.
$$

### 梯度漂移与曲率漂移

令 $v_\parallel$ 为沿 $\boldsymbol n$ 的带符号速度，$\boldsymbol v_{\rm d}$ 为导引中心垂直于场的漂移速度。沿磁力线的运动在横向需要的加速度为 $v_\parallel^2\boldsymbol\kappa$，其中

$$
\boldsymbol\kappa=(\boldsymbol n\cdot\nabla)\boldsymbol n
$$

是指向曲率中心的曲率矢量。横向运动方程保留磁场梯度的一阶项，给出

$$
m v_\parallel^2\boldsymbol\kappa
=\frac{eH}{c}\boldsymbol v_{\rm d}\times\boldsymbol n
-\mu\nabla_\perp H,
\qquad
\nabla_\perp H=\nabla H-\boldsymbol n(\boldsymbol n\cdot\nabla H).
$$

从左侧用 $\boldsymbol n$ 作叉乘，得到一般的磁场梯度漂移与曲率漂移之和

$$
\boxed{
\boldsymbol v_{\rm d}
=\frac{v_\parallel^2}{\omega}\boldsymbol n\times\boldsymbol\kappa
+\frac{v_\perp^2}{2\omega H}\boldsymbol n\times\nabla H.
}
$$

若粒子所在区域无电流，静磁场还满足 $\nabla\times\boldsymbol H=0$。此时由 $(\boldsymbol H\cdot\nabla)\boldsymbol H=\nabla(H^2/2)$ 的横向分量可得 $\nabla_\perp H=H\boldsymbol\kappa$。设 $\rho$ 为磁力线的曲率半径，$\boldsymbol\nu$ 为从曲率中心指向导引中心的单位矢量，则 $\boldsymbol\kappa=-\boldsymbol\nu/\rho$，从而

$$
\boxed{
\boldsymbol v_{\rm d}
=\frac{1}{\omega\rho}
\left(v_\parallel^2+\frac{v_\perp^2}{2}\right)
\boldsymbol\nu\times\boldsymbol n.
}
$$

这个只含曲率半径的形式采用了无电流条件。磁场恒定本身只说明它不随时间变化，在有电流的区域应使用分别包含梯度和曲率的公式。两项漂移都在电荷反号时反向。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We assume first that the particle is moving in a circular orbit, i.e. its velocity has no longitudinal component (along the field). We write the equation of the trajectory in the form $\mathbf{r} = \mathbf{R}(t) + \zeta(t)$ , where $\mathbf{R}(t)$ is the radius vector of the guiding center (a slowly varying function of the time), while $\zeta(t)$ is a rapidly oscillating quantity describing the rotational motion about the guiding center. We average the force $(e/c)\dot{\mathbf{r}} \times \mathbf{H}(\mathbf{r})$ acting on the particle over a period of the oscillatory (circular) motion (compare Mechanics, § 30). We expand the function $\mathbf{H}(\mathbf{r})$ in this expression in powers of e:

$$
\mathbf {H} (\mathbf {r}) = \mathbf {H} (\mathbf {R}) + (\boldsymbol {\zeta} \cdot \nabla) \mathbf {H} (\mathbf {R}).
$$

On averaging, the terms of first order in $\mathbf{e}(t)$ vanish, while the second-degree terms give rise to an additional force

$$
\mathbf {f} = \frac {e}{c} \dot {\boldsymbol {\zeta}} \times (\boldsymbol {\zeta} \cdot \nabla) \mathbf {H}.
$$

For a circular orbit

$$
\zeta = \omega \zeta \times \mathbf {n}, \quad \zeta = \frac {v _ {\perp}}{\omega},
$$

where $\mathbf{n}$ is a unit vector along $\mathbf{H}$ ; the frequency $\omega = eH / mc$ ; $v_{\perp}$ is the velocity of the particle in its circular motion. The average values of products of components of the vector $\zeta$ , rotating in a plane (the plane perpendicular to $\mathbf{n}$ ), are:

$$
\overline {{{{\zeta_ {\alpha} \zeta}}}} _ {\beta} = \frac {1}{2} \zeta^ {2} \delta_ {\alpha \beta},
$$

where $\delta_{\alpha \beta}$ is the unit tensor in this plane. As a result we find:

$$
\mathbf {f} = - \frac {m v _ {\perp} ^ {2}}{2 H} (\mathbf {n} \times \nabla) \times \mathbf {H}.
$$

Because of the equations $\operatorname{div} \mathbf{H} = 0$ and $\operatorname{curl} \mathbf{H} = 0$ which the constant field $\mathbf{H}(\mathbf{R})$ satisfies, we have:

$$
(\mathbf {n} \times \nabla) \times \mathbf {H} = - \mathbf {n} \operatorname{div} \mathbf {H} + (\mathbf {n} \cdot \nabla) \mathbf {H} + \mathbf {n} \cdot (\nabla \times \mathbf {H}) = (\mathbf {n} \cdot \nabla) \mathbf {H} = H (\mathbf {n} \cdot \nabla) \mathbf {n} + \mathbf {n} (\mathbf {n} \cdot \nabla \mathbf {H}).
$$

We are interested in the force transverse to n, giving rise to a shift of the orbit; it is equal to

$$
\mathbf {f} = - \frac {m v _ {\perp} ^ {2}}{2} (\mathbf {n} \cdot \nabla) \mathbf {n} = \frac {m v _ {\perp} ^ {2}}{2 \rho} \mathbf {v},
$$

where $\rho$ is the radius of curvature of the force line of the field at the given point, and v is a unit vector directed from the center of curvature to this point.

The case where the particle also has a longitudinal velocity $v_{\parallel}$ (along n) reduces to the previous case if we go over to a reference frame which is rotating about the instantaneous center of curvature of the force line (which is the trajectory of the guiding center) with angular velocity $v_{\parallel}/\rho$ . In this reference system the particle has no longitudinal velocity, but there is an additional transverse force, the centrifugal force $emv_{\parallel}^{2}/\zeta$ . Thus the total transverse force is

$$
\mathbf {f} _ {\perp} = \mathbf {v} \frac {m}{\rho} \left(v + \frac {v _ {\perp} ^ {2}}{2}\right).
$$

This force is equivalent to a constant electric field of strength $f_{\perp}/e$ . According to (22.40) it causes a drift of the guiding center of the orbit with a velocity

$$
\boldsymbol {v} _ {\mathrm{d}} = \frac {1}{\omega_ {\rho}} \left(v _ {\parallel} ^ {2} + \frac {v _ {\perp} ^ {2}}{2}\right) \mathbf {v} \times \mathbf {n}.
$$

The sign of this velocity depends on the sign of the charge.

[Source: The Classical Theory of Fields, §22, Problem 3, English PDF pp. 71–72.]

---
