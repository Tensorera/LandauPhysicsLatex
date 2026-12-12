## 题面

> [中文第 6 卷 · §2 · 第 1 题 · 原书 PDF 第 19 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s02-problems.tex) / [英文第 6 卷 · §2 · 第 1 题 · 原书 PDF 第 17 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s02-problems.tex)

设 $a$ 是流体微元在时刻 $t=t_0$ 的 $x$ 坐标，称为拉格朗日坐标。以 $a$ 和 $t$ 为独立变量，写出理想流体的一维运动方程。

固定 $a$ 就是在跟踪同一个流体微元，此时对时间求导等于取物质导数。虽然这种坐标通常称为拉格朗日坐标，欧拉在得到欧拉方程时已经给出了这类形式的运动方程。

## 解答

### 解题思路

用 $x(a,t)$ 表示标号为 $a$ 的微元的位置。跟踪相邻两个标号之间的质量，就能把密度和坐标变换联系起来，再利用这一关系把欧拉方程中的空间压强梯度换成对 $a$ 的导数。

### 质量守恒与运动方程

由标号的定义，$x(a,t_0)=a$。记初始密度为 $\rho_0(a)$，令 $J=(\partial x/\partial a)_t$。在光滑运动中，微元间的距离由初始的 $\mathrm da$ 变为 $\mathrm dx=J\,\mathrm da$。按单位横截面积计算，同一微元在运动中质量守恒，因此

$$
\rho\,\mathrm dx=\rho_0\,\mathrm da,
\qquad
\rho J=\rho_0.
$$

微元的速度和加速度分别为 $v=(\partial x/\partial t)_a$ 和 $(\partial v/\partial t)_a$。将压强写成 $p(a,t)$ 后，在同一时刻应用链式法则，

$$
\left(\frac{\partial p}{\partial x}\right)_t
=\frac{1}{J}\left(\frac{\partial p}{\partial a}\right)_t.
$$

于是，无体力时的欧拉方程和绝热方程成为

$$
\left(\frac{\partial v}{\partial t}\right)_a
=-\frac{1}{\rho J}\left(\frac{\partial p}{\partial a}\right)_t
=-\frac{1}{\rho_0(a)}\left(\frac{\partial p}{\partial a}\right)_t,
\qquad
\left(\frac{\partial s}{\partial t}\right)_a=0,
$$

其中 $s$ 是单位质量的熵。因此给定状态方程 $p=p(\rho,s)$ 后，可将 $\rho=\rho_0/J$ 和 $s=s(a,t_0)$ 直接代入压强，得到关于 $x(a,t)$ 的运动方程。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In these variables the coordinate x of any fluid particle at any instant is regarded as a function of t and its coordinate a at the initial instant: $x = x(a, t)$ . The condition of conservation of mass during the motion of a fluid element (the equation of continuity) is accordingly written $\rho \, dx = \rho_{0} \, da$ , or

$$
\rho \left(\frac {\partial x}{\partial a}\right) _ {t} = \rho_ {0},
$$

where $\rho_0(a)$ is a given initial density distribution. The velocity of a fluid particle is, by definition, $v = (\partial x / \partial t)_a$ , and the derivative $(\partial v / \partial t)_a$ gives the rate of change of the velocity of the particle during its motion. Euler's equation becomes

$$
\left(\frac {\partial v}{\partial t}\right) _ {a} = - \frac {1}{\rho_ {0}} \left(\frac {\partial p}{\partial a}\right) _ {t},
$$

and the adiabatic equation is

$$
(\partial s / \partial t) _ {a} = 0.
$$

<!-- Source footnote, PDF p. 17 -->
† Although such variables are usually called Lagrangian, the equations of motion in these coordinates were first obtained by Euler, at the same time as equations (2.3).

---
