## 题面

> [中文第 2 卷 · §47 · 第 2 题 · 原书 PDF 第 139 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s47-problems.tex) / [英文第 2 卷 · §47 · 第 2 题 · 原书 PDF 第 124 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s47-problems.tex)

用哈密顿–雅可比方法求质量为 $m$、电荷为 $e$ 的粒子在平面电磁波场中的运动。波沿 $x$ 轴正向传播，矢势为 $\boldsymbol A(t-x/c)$，其中 $c$ 为光速。采用高斯单位制。

## 解答

### 解题思路

波场只依赖于 $\xi=ct-x$，可在自由粒子的作用量上加一个只依赖 $\xi$ 的修正。相位梯度是零模四矢量，代入哈密顿–雅可比方程后，修正项的导数只以一次方出现，积分即可得到作用量，再对积分常数求偏导得到轨道。

### 求哈密顿–雅可比作用量

取 $x^i=(ct,x,y,z)$，度规为 $g_{ik}=\operatorname{diag}(1,-1,-1,-1)$。令 $k_i=(1,-1,0,0)$，则 $\xi=k_i x^i$ 且 $k_i k^i=0$。对真空平面波取横向规范

$$
A^i=(0,0,A_y(\xi),A_z(\xi)),\qquad k_i A^i=0.
$$

若从洛伦兹条件 $\partial_i A^i=0$ 出发，它只给出 $\mathrm d(k_i A^i)/\mathrm d\xi=0$。还须用规范自由度去掉常数势的相应分量，才有 $k_i A^i=0$。

哈密顿–雅可比方程为

$$
g^{ik}\left(\partial_i S+\frac{e}{c}A_i\right)
       \left(\partial_k S+\frac{e}{c}A_k\right)=m^2c^2.
$$

令 $S=-f_i x^i+F(\xi)$，其中 $f^i$ 是满足 $f_i f^i=m^2c^2$ 的常四矢量。记 $\gamma=k_i f^i=f^0-f^1$，取正能量支，因此 $\gamma>0$。代入方程，利用 $k_i k^i=k_i A^i=0$，得到

$$
-2\gamma F'(\xi)-\frac{2e}{c}f_i A^i+\frac{e^2}{c^2}A_i A^i=0.
$$

记横向坐标为 $\boldsymbol r_\perp=(y,z)$，横向常数为 $\boldsymbol\kappa=(f^2,f^3)$。由质量壳条件，

$$
f^0+f^1=\frac{m^2c^2+|\boldsymbol\kappa|^2}{\gamma}.
$$

又有 $f_i A^i=-\boldsymbol\kappa\cdot\boldsymbol A$ 和 $A_i A^i=-|\boldsymbol A|^2$。将 $F$ 的积分与自由作用量合并，得

$$
S=\boldsymbol\kappa\cdot\boldsymbol r_\perp-\frac{\gamma}{2}(ct+x)
  -\frac{1}{2\gamma}\int_{\xi_0}^{\xi}Q(u)\,\mathrm du,
\qquad
Q(u)=m^2c^2+\left|\boldsymbol\kappa-\frac{e}{c}\boldsymbol A(u)\right|^2.
$$

展开平方可见，作用量中 $\int\boldsymbol\kappa\cdot\boldsymbol A\,\mathrm du$ 的系数是 $e/(c\gamma)$，英文所给展开式漏了因子 $1/\gamma$。

### 轨道、动量和能量

三个独立积分常数是 $\kappa_y,\kappa_z,\gamma$。按哈密顿–雅可比法，将作用量对它们的偏导设为常数，取偏导时保持时空坐标固定。具体地，

$$
\begin{aligned}
\frac{\partial S}{\partial\boldsymbol\kappa}
&=\boldsymbol r_\perp
  -\frac{1}{\gamma}\int_{\xi_0}^{\xi}
       \left(\boldsymbol\kappa-\frac{e}{c}\boldsymbol A(u)\right)\mathrm du,\\
\frac{\partial S}{\partial\gamma}
&=-\frac{ct+x}{2}
  +\frac{1}{2\gamma^2}\int_{\xi_0}^{\xi}Q(u)\,\mathrm du.
\end{aligned}
$$

在初始事件 $(t_0,x_0,\boldsymbol r_{\perp 0})$ 处取 $\xi_0=ct_0-x_0$，用初值确定这两个等式右侧的常数。相减并用 $ct+x=\xi+2x$，得到

$$
\begin{aligned}
\boldsymbol r_\perp-\boldsymbol r_{\perp 0}
&=\frac{1}{\gamma}\int_{\xi_0}^{\xi}
       \left(\boldsymbol\kappa-\frac{e}{c}\boldsymbol A(u)\right)\mathrm du,\\
x-x_0
&=\frac{1}{2\gamma^2}\int_{\xi_0}^{\xi}\bigl[Q(u)-\gamma^2\bigr]\,\mathrm du,
\qquad
t-t_0=\frac{\xi-\xi_0+x-x_0}{c}.
\end{aligned}
$$

由正则动量 $\boldsymbol P=\nabla S=\boldsymbol p+e\boldsymbol A/c$ 和能量 $\mathcal E=-\partial S/\partial t$，求得

$$
\boldsymbol p_\perp=\boldsymbol\kappa-\frac{e}{c}\boldsymbol A,\qquad
p_x=\frac{Q-\gamma^2}{2\gamma},\qquad
\mathcal E=\frac{c(Q+\gamma^2)}{2\gamma}=c(\gamma+p_x).
$$

因此，$\gamma$ 就是守恒量 $\mathcal E/c-p_x$，量纲为动量。轨道还满足 $\mathrm dt/\mathrm d\xi=(Q+\gamma^2)/(2c\gamma^2)>0$，所以 $\xi$ 可以连续标记粒子的运动。

### 周期波中无平均漂移的情形

对于周期波，以 $\langle\cdot\rangle_\xi$ 表示对 $\xi$ 的一个周期作均匀平均。可通过移去常数矢势选取 $\langle\boldsymbol A\rangle_\xi=0$，同时相应调整 $\boldsymbol\kappa$，使机械动量保持原值。由轨道积分可见，一个周期内的净位移为零，等价于 $\langle\boldsymbol p\rangle_\xi=0$。于是

$$
\boldsymbol\kappa=0,\qquad
\gamma^2=m^2c^2+\frac{e^2}{c^2}\left\langle|\boldsymbol A|^2\right\rangle_\xi.
$$

这里 $\gamma^2$ 的各项都具有动量平方的量纲，英文给出的式子在波场项中漏了 $1/c^2$。在此参考系中，

$$
\begin{aligned}
\boldsymbol r_\perp-\boldsymbol r_{\perp 0}
&=-\frac{e}{c\gamma}\int_{\xi_0}^{\xi}\boldsymbol A(u)\,\mathrm du,\\
x-x_0
&=\frac{e^2}{2\gamma^2c^2}\int_{\xi_0}^{\xi}
 \left[|\boldsymbol A(u)|^2-\left\langle|\boldsymbol A|^2\right\rangle_\xi\right]\mathrm du,\qquad
c(t-t_0)=\xi-\xi_0+x-x_0,\\
\boldsymbol p_\perp&=-\frac{e}{c}\boldsymbol A,\qquad
p_x=\frac{e^2}{2\gamma c^2}
  \left(|\boldsymbol A|^2-\left\langle|\boldsymbol A|^2\right\rangle_\xi\right),\qquad
\mathcal E=c(\gamma+p_x).
\end{aligned}
$$

原解将这里的平均称为“时间平均”。上述公式采用匀相位平均，对应坐标时间内的平均速度为零。若在坐标时间 $t$ 内对动量取平均，须用 $\mathrm dt/\mathrm d\xi=(\gamma+p_x)/(c\gamma)$ 加权。例如，在上述无漂移参考系中，$\langle p_x\rangle_t=\langle p_x^2\rangle_\xi/\gamma$，有纵向振荡时该值为正。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We write the Hamilton–Jacobi equation in four-dimensional form:

$$
g ^ {i k} \left(\frac {\partial S}{\partial x ^ {i}} + \frac {e}{c} A _ {i}\right) \left(\frac {\partial S}{\partial x ^ {k}} + \frac {e}{c} A _ {k}\right) = m ^ {2} c ^ {2}.\tag{1}
$$

The fact that the field is a plane wave means that the $A^{i}$ are functions of one independent variable, which can be written in the form $\xi = k_{i} x^{i}$ , where $k^{i}$ is a constant four-vector with its square equal to zero, $k_{i} k^{i} = 0$ (see the following section). We subject the potentials to the Lorentz condition

$$
\frac {\partial A ^ {i}}{\partial x ^ {i}} = \frac {d A ^ {i}}{d \xi} k _ {i} = 0;
$$

for the variables field this is equivalent to the condition $A^{i}k_{i}=0$ .

We seek a solution of equation (1) in the form

$$
S = - f _ {i} x ^ {i} + F (\xi),
$$

where $f^{i}=(f^{0},\mathbf{f})$ is a constant vector satisfying the condition $f_{i}f^{i}=m^{2}c^{2}$ ( $S=-f_{i}x^{i}$ is the solution of the Hamilton–Jacobi equation for a free particle with four-momentum $p^{i}=f^{i}$ ). Substitution in (1) gives the equation

$$
\frac {e ^ {2}}{c ^ {2}} A _ {i} A ^ {i} - 2 \gamma \frac {d F}{d \xi} - \frac {2 e}{c} f _ {i} A ^ {i} = 0,
$$

where the constant $\gamma = k_{i} f^{i}$ . Having determined F from this equation, we get

$$
S = - f _ {i} x ^ {i} - \frac {e}{c \gamma} \int f _ {i} A ^ {i} d \xi + \frac {e ^ {2}}{2 \gamma c ^ {2}} \int A _ {i} A ^ {i} d \xi .\tag{2}
$$

Changing to three-dimensional notation with a fixed reference frame, we choose the direction of propagation of the wave as the x axis. Then $\xi = ct - x$ , while the constant $\gamma = f^{0} - f^{1}$ . Denoting the two-dimensional vector $f_{y}, f_{z}$ by k, we find from the condition $f_{i}f^{i} = (f^{0})^{2} - (f^{1})^{2} - \kappa^{2} = m^{2}c^{2}$ ,

$$
f ^ {0} + f ^ {1} = \frac {m ^ {2} c ^ {2} + \kappa^ {2}}{\gamma},
$$

We choose the potentials in the gauge in which $\phi = 0$ , while $\mathbf{A}(\xi)$ lies in the $yz$ plane. Then equation (2) takes the form:

$$
S = \kappa \cdot \mathbf {r} - \frac {\gamma}{2} (c t + x) - \frac {m ^ {2} c ^ {2} + \kappa^ {2}}{2 \gamma} \xi + \frac {e}{c} \int \kappa \cdot \mathbf {A} d \xi - \frac {e ^ {2}}{2 \gamma c ^ {2}} \int \mathbf {A} ^ {2} d \xi .
$$

According to the general rules (Mechanics, § 47), to determine the motion we must equate the derivatives $\partial S / \partial \kappa$ , $\partial S / \partial \gamma$ to certain new constants, which can be made to vanish by a suitable choice of the coordinate and time origins. We thus obtain the parametric equations in $\xi$ :

$$
\begin{array}{c} y = \frac {1}{\gamma} \kappa_ {y} \xi - \frac {e}{c \gamma} \int A _ {y} d \xi , \qquad z = \frac {1}{\gamma} \kappa_ {z} \xi - \frac {e}{c \gamma} \int A _ {z} d \xi , \\ x = \frac {1}{2} \left(\frac {m ^ {2} c ^ {2} + \kappa^ {2}}{\gamma^ {2}} - 1\right) \xi - \frac {e}{c \gamma^ {2}} \int \mathbf {k} \cdot \mathbf {A} d \xi + \frac {e ^ {2}}{2 \gamma^ {2} c ^ {2}} \int \mathbf {A} ^ {2} d \xi , \qquad c t = \xi + x. \end{array}
$$

The generalized momentum $\mathbf{P}=\mathbf{p}+(e/c)\mathbf{A}$ and the energy $\varepsilon$ are found by differentiating the action with respect to the coordinates and the time; this gives:

$$
\begin{array}{c} p _ {y} = \kappa_ {y} - \frac {e}{c} A _ {y}, \quad p _ {z} = \kappa_ {z} - \frac {e}{c} A _ {z}, \\ p _ {x} = - \frac {\gamma}{2} + \frac {m ^ {2} c ^ {2} + \kappa^ {2}}{2 \gamma} - \frac {e}{c \gamma} \mathbf {k} \cdot \mathbf {A} + \frac {e ^ {2}}{2 \gamma c ^ {2}} \mathbf {A} ^ {2}, \\ \mathcal {E} = (\gamma + p _ {x}) c. \end{array}
$$

If we average these over the time, the terms of first degree in the periodic function $\mathbf{A}(\xi)$ vanish. We assume that the reference system has been chosen so that the particle is at rest in it on the average, i.e. so that its averaged momentum is zero. Then

$$
\kappa = 0, \quad \gamma^ {2} = m ^ {2} c ^ {2} + e ^ {2} \overline {{{A ^ {2}}}}.
$$

The final formulas for determining the motion have the form:

$$
\begin{array}{c} {x = \frac {e ^ {2}}{2 \gamma^ {2} c ^ {2}} \int (\mathbf {A} ^ {2} - \overline {{{{\mathbf {A} ^ {2}}}}}) d \xi , \qquad y = - \frac {e}{c \gamma} \int A _ {y} d \xi , \qquad z = - \frac {e}{c \gamma} \int A _ {z} d \xi ,} \\ {c t = \xi + \frac {e ^ {2}}{2 \gamma^ {2} c ^ {2}} \int (\mathbf {A} ^ {2} - \overline {{{{\mathbf {A} ^ {2}}}}}) d \xi ;} \\ {p _ {x} = \frac {e ^ {2}}{2 \gamma c ^ {2}} (\mathbf {A} ^ {2} - \overline {{{{\mathbf {A} ^ {2}}}}}), \qquad p _ {y} = - \frac {e}{c} A _ {y}, \qquad p _ {z} = - \frac {e}{c} A _ {z},} \\ {\mathcal {E} = c \gamma + \frac {e ^ {2}}{2 \gamma c} (\mathbf {A} ^ {2} - \overline {{{{\mathbf {A} ^ {2}}}}}).} \end{array}\tag{3}
$$

(4)

[Source: The Classical Theory of Fields, §47, Problem 2, English PDF pp. 124–126.]

---
