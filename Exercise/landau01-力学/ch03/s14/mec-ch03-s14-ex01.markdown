## 题面

> [中文第 1 卷 · §14 · 第 1 题 · 原书 PDF 第 47 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch03-ex-s14-problems.tex) / [英文第 1 卷 · §14 · 第 1 题 · 原书 PDF 第 60 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch03-ex-s14-problems.tex)

球面摆是指质量为 $m$ 的质点在重力场中沿半径为 $l$ 的球面运动。试积分球面摆的运动方程。

## 解答

### 解题思路

以竖直向下为极轴，球面摆绕这条轴转动时，重力势能保持不变。因此可以先用竖直角动量消去方位角的速度，再用能量守恒求极角随时间的变化。

### 用守恒量分离变量

取球心为原点，$\theta$ 为与竖直向下方向的夹角，$\varphi$ 为方位角。质点的竖直向下坐标为 $l\cos\theta$，故拉格朗日函数为

$$
L=\frac{ml^2}{2}\bigl(\dot\theta^2+\sin^2\theta\,\dot\varphi^2\bigr)
   +mgl\cos\theta.
$$

$\varphi$ 是循环坐标，其共轭动量就是沿极轴的角动量分量 $M_z$。把它代入能量，得

$$
M_z=ml^2\sin^2\theta\,\dot\varphi,\qquad
E=\frac{ml^2}{2}\dot\theta^2+U_{\mathrm{eff}}(\theta),\qquad
U_{\mathrm{eff}}(\theta)
=\frac{M_z^2}{2ml^2\sin^2\theta}-mgl\cos\theta.
$$

在 $\theta$ 单调变化的一段上，记 $s=\operatorname{sgn}\dot\theta$，以 $t_0,\theta_0,\varphi_0$ 为该段的参考值。由能量式解出 $\dot\theta$，再用 $\mathrm d\varphi=\dot\varphi\,\mathrm dt$，得到

$$
\begin{aligned}
t-t_0
&=s\int_{\theta_0}^{\theta}
\frac{\mathrm d\vartheta}
{\sqrt{2\bigl[E-U_{\mathrm{eff}}(\vartheta)\bigr]/(ml^2)}},\\
\varphi-\varphi_0
&=\frac{sM_z}{l\sqrt{2m}}
\int_{\theta_0}^{\theta}
\frac{\mathrm d\vartheta}
{\sin^2\vartheta\,\sqrt{E-U_{\mathrm{eff}}(\vartheta)}}.
\end{aligned}
$$

到达普通转折点后，取该点为下一段的起点并反转 $s$。两式的根号都来自 $\dot\theta^2$，所以方位角积分的分母也取平方根。

### 椭圆积分与运动范围

令 $u=\cos\theta$，则

$$
\dot u^2=P(u),\qquad
P(u)=\frac{2}{ml^2}(E+mgl\,u)(1-u^2)-\frac{M_z^2}{m^2l^4}.
$$

时间积分化为 $\mathrm du/\sqrt{P(u)}$ 型。方位角积分还多出因子 $1/(1-u^2)$，它可拆成 $1/(1-u)$ 与 $1/(1+u)$ 的半和。对非退化运动，这两种积分分别化为第一类和第三类椭圆积分。

当 $M_z\ne0$ 时，$P(-1)$ 和 $P(1)$ 都为负。若 $\theta$ 确实振荡，则 $P$ 在允许区间内部为正，因此在 $-1<u<1$ 内有两个转折根。两根对应两条纬线，轨道位于这两条纬线之间并在转折时到达纬线。若 $E$ 恰等于有效势的最小值，两根合并，$\theta$ 恒定，质点沿一条纬线匀速转动。

当 $M_z=0$ 时，质点在一个竖直平面内运动。若经过球极，可用该平面内从竖直向下量起的有向角 $q$ 连续描述运动，以 $E=ml^2\dot q^2/2-mgl\cos q$ 积分。球极处的方位角坐标本身没有定义。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In spherical co-ordinates, with the origin at the centre of the sphere and the polar axis vertically downwards, the Lagrangian of the pendulum is

$$
\frac {1}{2} m l ^ {2} (\dot {\theta} ^ {2} + \dot {\phi} ^ {2} \sin^ {2} \theta) + m g l \cos \theta .
$$

The co-ordinate $\phi$ is cyclic, and hence the generalised momentum $p_{\phi}$ , which is the same as the $z$ -component of angular momentum, is conserved:

$$
m l ^ {2} \dot {\phi} \sin^ {2} \theta = M _ {z} = \mathrm{constant}.\tag{1}
$$

The energy is

(2)

Hence

$$
t = \int \frac {\mathrm{d} \theta}{\sqrt {\left\{2 [ E - U _ {\mathrm{eff}} (\theta) ] ^ {\prime} m l ^ {2} \right\}}},\tag{3}
$$

where the "effective potential energy" is

$$
U _ {\mathrm{eff}} (\theta) = \frac {1}{2} M z ^ {2} m l ^ {2} \sin^ {2} \theta - m g l \cos \theta .
$$

For the angle $\phi$ we find, using (1),

$$
\phi = \frac {M _ {z}}{l \sqrt {(2 m)}} \int \frac {\mathrm{d} \theta}{\sin^ {2} \theta \sqrt [ 3 ]{\left[ E - U _ {\mathrm{eff}} (\theta) \right]}}.\tag{4}
$$

The integrals (3) and (4) lead to elliptic integrals of the first and third kinds respectively.

The range of $\theta$ in which the motion takes place is that where $E > U_{eff}$ , and its limits are given by the equation $E = U_{eff}$ . This is a cubic equation for $\cos\theta$ , having two roots between -1 and +1; these define two circles of latitude on the sphere, between which the path lies.

[Source: Mechanics, §14, Problem 1, English PDF pp. 60–61.]

---
