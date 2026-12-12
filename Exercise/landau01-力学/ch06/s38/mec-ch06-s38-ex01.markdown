## 题面

> [中文第 1 卷 · §38 · 第 1 题 · 原书 PDF 第 142 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s38-problems.tex) / [英文第 1 卷 · §38 · 第 1 题 · 原书 PDF 第 151 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s38-problems.tex)

一个均质球在给定外力 $\mathbf F$ 和关于球心的给定外力矩 $\mathbf K$ 作用下，沿固定平面作无滑动滚动。试利用达朗贝尔原理求其运动方程。

## 解答

### 解题思路

无滑动约束把球心的虚位移与球的虚转角联系起来。把这个关系代入达朗贝尔原理，接触反力便可从虚功方程中消去，剩下的方程直接给出球心加速度和球绕平面法线的转动。

### 用滚动约束消去接触反力

设球的质量为 $\mu$、半径为 $a$，从平面指向球心的单位法矢为 $\mathbf n$，球心速度为 $\mathbf V$，角速度为 $\boldsymbol\Omega$。关于球心的主转动惯量均为 $I=\frac25\mu a^2$。球心到接触点的矢量为 $-a\mathbf n$，接触点的瞬时速度为零，因此

$$
\mathbf V=a\boldsymbol\Omega\times\mathbf n,
\qquad
\delta\mathbf r=a\,\delta\boldsymbol\vartheta\times\mathbf n,
$$

其中 $\delta\mathbf r$ 是球心的容许虚位移，$\delta\boldsymbol\vartheta$ 是球的虚转角。接触点的容许虚位移为零，所以接触反力的虚功为零。达朗贝尔原理给出

$$
(\mathbf F-\mu\dot{\mathbf V})\cdot\delta\mathbf r
+(\mathbf K-I\dot{\boldsymbol\Omega})\cdot
\delta\boldsymbol\vartheta=0.
$$

代入虚位移约束，用标量三重积交换点乘的次序。虚转角可任意选取，故

$$
I\dot{\boldsymbol\Omega}
=\mathbf K+a\mathbf n\times(\mathbf F-\mu\dot{\mathbf V}).
$$

将此式与 $\mathbf n$ 作叉积，并使用 $\dot{\mathbf V}=a\dot{\boldsymbol\Omega}\times\mathbf n$。记 $\mathbf F_\parallel=\mathbf F-\mathbf n(\mathbf n\cdot\mathbf F)$，得到

$$
\left(\mu+\frac{I}{a^2}\right)\dot{\mathbf V}
=\mathbf F_\parallel+\frac{\mathbf K\times\mathbf n}{a},
\qquad
I\dot{\boldsymbol\Omega}\cdot\mathbf n=\mathbf K\cdot\mathbf n.
$$

### 分量形式与接触反力

取 $xy$ 平面为滚动平面，$z$ 轴沿 $\mathbf n$。代入 $I=\frac25\mu a^2$ 后，运动方程为

$$
\dot V_x=\frac{5}{7\mu}\left(F_x+\frac{K_y}{a}\right),
\qquad
\dot V_y=\frac{5}{7\mu}\left(F_y-\frac{K_x}{a}\right),
\qquad
\frac25\mu a^2\dot\Omega_z=K_z.
$$

球心位置由 $\dot x=V_x$、$\dot y=V_y$ 确定，高度保持为 $a$。其余角速度分量由滚动约束给出 $\Omega_x=-V_y/a$、$\Omega_y=V_x/a$。

若记接触反力为 $\mathbf R$，由 $\mu\dot{\mathbf V}=\mathbf F+\mathbf R$ 可得

$$
R_x=\frac{5K_y}{7a}-\frac{2F_x}{7},
\qquad
R_y=-\frac{5K_x}{7a}-\frac{2F_y}{7},
\qquad
R_z=-F_z.
$$

英文 OCR 的 $R_y$ 式写成了 $K_z$。因为 $(\mathbf K\times\mathbf n)_y=-K_x$，应为 $K_x$。$K_z$ 只进入绕接触法线的转动方程。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The constraint equation is (38.3). Denoting the reaction force at the point of contact between the sphere and the plane by $\mathbf{R}$ , we have equations (38.6) in the form

$$
\mu \mathrm{d} \mathbf {V} / \mathrm{d} t = \mathbf {F} + \mathbf {R},\tag{1}
$$

$$
I \mathrm{d} \Omega / \mathrm{d} t = \mathbf {K} - a \mathbf {n} \times \mathbf {R},\tag{2}
$$

where we have used the facts that $\mathbf{P} = \mu \mathbf{V}$ and, for a spherical top, $\mathbf{M} = I\Omega$ . Differentiating the constraint equation (38.3) with respect to time, we have $\dot{\mathbf{V}} = a\hat{\Omega} \times \mathbf{n}$ . Substituting in equation (1) and eliminating $\hat{\Omega}$ by means of (2), we obtain $(I(a\mu)(F + R) = K \times n - aR + + a\cdot n(n \cdot R))$ , which relates $\mathbf{R}, \mathbf{F}$ and $\mathbf{K}$ . Writing this equation in components and substituting $I = \frac{t}{2}\mu a^2$ (§32, Problem 2(b)), we have

$$
R _ {x} = \frac {5}{7 a} K _ {y} - \frac {2}{7} F _ {x}, R _ {y} = - \frac {5}{7 a} K _ {z} - \frac {2}{7} F _ {y}, R _ {z} = - F _ {z},
$$

where the plane is taken as the xy-plane. Finally, substituting these expressions in (1), we

obtain the equations of motion involving only the given external force and torque:

$$
\frac {\mathrm{d} V _ {x}}{\mathrm{d} t} = \frac {5}{7 \mu} \left(F _ {x} + \frac {K _ {y}}{a}\right),
$$

$$
\frac {\mathrm{d} V _ {y}}{\mathrm{d} t} = \frac {5}{7 \mu} \left(F _ {y} - \frac {K _ {x}}{a}\right).
$$

The components $\Omega_x, \Omega_y$ of the angular velocity are given in terms of $V_x, V_y$ by the constraint equation (38.3); for $\Omega_z$ we have the equation $\frac{2}{5}\mu a^2\mathrm{d}\Omega_z/\mathrm{d}t = K_z$ , the $z$ -component of equation (2).

[Source: Mechanics, §38, Problem 1, English PDF pp. 151–152.]

---
