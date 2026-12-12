## 题面

> [中文第 6 卷 · §14 · 第 2 题 · 原书 PDF 第 63 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s14-problems.tex) / [英文第 6 卷 · §14 · 第 2 题 · 原书 PDF 第 54 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s14-problems.tex)

推导整体均匀旋转的不可压缩流体中任意小压强扰动所满足的方程。

## 解答

### 解题思路

对线性动量方程取散度，可以借助不可压缩条件把压强的拉普拉斯算子与轴向涡量联系起来。再对时间求导，用动量方程依次消去涡量和轴向速度，就能得到只含压强的方程。

### 消去速度得到压强方程

在以恒定角速度 $\boldsymbol{\Omega}=\Omega\hat{\mathbf z}$ 转动的参考系中，记均匀密度为 $\rho$，速度扰动为 $(v_x,v_y,v_z)$，压强扰动为 $p'$。忽略黏性，线性动量方程为

$$
\begin{aligned}
\partial_t v_x-2\Omega v_y&=-\frac{1}{\rho}\partial_x p',\\
\partial_t v_y+2\Omega v_x&=-\frac{1}{\rho}\partial_y p',\\
\partial_t v_z&=-\frac{1}{\rho}\partial_z p'.
\end{aligned}
$$

依次对三式取 $x$、$y$、$z$ 导数后相加。由 $\partial_xv_x+\partial_yv_y+\partial_zv_z=0$，速度散度的时间导数消失，得到

$$
\frac{1}{\rho}\Delta p'=2\Omega(\partial_x v_y-\partial_y v_x),
\qquad
\Delta=\partial_x^2+\partial_y^2+\partial_z^2.
$$

右边括号里的量是轴向涡量。由前两条动量方程，压强的混合偏导相消，因此

$$
\begin{aligned}
\frac{1}{\rho}\partial_t\Delta p'
&=2\Omega\bigl(\partial_x\partial_t v_y-\partial_y\partial_t v_x\bigr)\\
&=-4\Omega^2(\partial_xv_x+\partial_yv_y)
=4\Omega^2\partial_zv_z.
\end{aligned}
$$

再对时间求导，并用 $\partial_t v_z=-(1/\rho)\partial_z p'$ 消去 $v_z$，得

$$
\boxed{\partial_t^2\Delta p'+4\Omega^2\partial_z^2p'=0.}
$$

### 周期扰动与点源传播

设 $p'=\operatorname{Re}[P(x,y,z)e^{-i\omega t}]$，其中 $\omega>0$ 是驱动角频率。代入压强方程得到

$$
\partial_x^2P+\partial_y^2P+
\left(1-\frac{4\Omega^2}{\omega^2}\right)\partial_z^2P=0.
$$

对具有非零压强振幅的平面波 $P=P_0e^{i\mathbf k\cdot\mathbf x}$，其中 $\mathbf k=(k_x,k_y,k_z)$，上式给出惯性波色散关系

$$
\omega^2=4\Omega^2\frac{k_z^2}{|\mathbf k|^2}.
$$

当 $0<\omega<2\Omega$ 时，压强方程为双曲型。设 $r$ 为到过点源且平行于转轴的直线的距离，$z$ 从点源起算。轴对称截面上的主导二阶算符为 $\partial_r^2-\beta\partial_z^2$，其中 $\beta=4\Omega^2/\omega^2-1>0$。通过点源的特征线满足 $dr/dz=\pm1/\sqrt{\beta}$。绕轴转动这些特征线得到双圆锥，谐波点源的波束沿其母线传播。每个圆锥的半顶角 $\theta$ 满足

$$
\tan\theta=\frac{1}{\sqrt{\beta}},\qquad
\boxed{\sin\theta=\frac{\omega}{2\Omega}},
$$

所以顶角为 $2\theta$。

当 $\omega>2\Omega$ 时，令 $\alpha=1-4\Omega^2/\omega^2>0$，换用坐标 $Z=z/\sqrt{\alpha}$，压强振幅方程就化为 $(\partial_x^2+\partial_y^2+\partial_Z^2)P=0$。在无界流体中，点源的影响遍及空间，并随离源距离按幂律衰减。例如，若源项在变换后的坐标中是标量单极点源，则压强振幅正比于 $1/\sqrt{x^2+y^2+Z^2}$。在临界频率 $\omega=2\Omega$，压强方程只剩水平拉普拉斯算符，属于退化情形。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Equation (14.3) in components is

$$
\frac {\partial v _ {x}}{\partial t} - 2 \Omega v _ {y} = - \frac {1}{\rho} \frac {\partial p ^ {\prime}}{\partial x}, \quad \frac {\partial v _ {y}}{\partial t} + 2 \Omega v _ {x} = - \frac {1}{\rho} \frac {\partial p ^ {\prime}}{\partial y}, \quad \frac {\partial v _ {z}}{\partial t} = - \frac {1}{\rho} \frac {\partial p ^ {\prime}}{\partial z}.\tag{1}
$$

<!-- Source PDF p. 55 -->

Differentiating these with respect to $x, y$ , and $z$ , adding, and using $\operatorname{div} \mathbf{v} = 0$ , we find

$$
\frac {1}{\rho} \triangle p ^ {\prime} = 2 \Omega \left(\frac {\partial v _ {y}}{\partial x} - \frac {\partial v _ {x}}{\partial y}\right).
$$

Differentiation with respect to t, again using equations (1), gives

$$
\frac {1}{\rho} \frac {\partial}{\partial t} \triangle p ^ {\prime} = 4 \Omega^ {2} \frac {\partial v _ {z}}{\partial z},
$$

and by a further differentiation with respect to $t$ we arrive at the final equation

$$
\frac {\partial^ {2}}{\partial t ^ {2}} \triangle p ^ {\prime} + 4 \Omega^ {2} \frac {\partial^ {2} p ^ {\prime}}{\partial z ^ {2}} = 0.\tag{2}
$$

For periodic perturbations with frequency $\omega$ , this becomes

$$
\frac {\partial^ {2} p ^ {\prime}}{\partial x ^ {2}} + \frac {\partial^ {2} p ^ {\prime}}{\partial y ^ {2}} + \left(1 - \frac {4 \Omega^ {2}}{\omega^ {2}}\right) \frac {\partial^ {2} p ^ {\prime}}{\partial z ^ {2}} = 0.\tag{3}
$$

For waves having the form (14.5), this of course gives the known dispersion relation (14.8), with $\omega < 2\Omega$ and a negative coefficient of $\partial^2 p' / \partial z^2$ in (3). Perturbations from a point source are propagated along generators of a cone whose axis is along $\Omega$ and whose vertical angle is $2\theta$ , where $\sin \theta = \omega / 2\Omega$ .

When $\omega > 2\Omega$ , the coefficient of $\partial^2 p' / \partial z^2$ in (3) is positive, and this equation becomes Laplace's equation by an obvious change in the $z$ scale. In this case, a point source of perturbation affects the whole volume of the fluid, to an extent that decreases away from the source according to a power law.

---
