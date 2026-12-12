## 题面

> [中文第 1 卷 · §35 · 第 1 题 · 原书 PDF 第 128 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s35-problems.tex) / [英文第 1 卷 · §35 · 第 1 题 · 原书 PDF 第 139 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s35-problems.tex)

试将下端点固定的对称重陀螺的运动问题约化为积分问题（图 48）。

![原书图 48](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0128-2122.jpg>)

## 解答

### 解题思路

用欧拉角描述陀螺后，重力势能只依赖对称轴的倾角，而进动角和自转角都是循环坐标。先用两个守恒的共轭动量解出进动角速度和自转角速度，再代入能量方程，使倾角满足一个可分离变量的一阶方程。

### 欧拉角与守恒量

取固定点 $O$ 为原点，固定轴 $Z$ 竖直向上，体轴 $x_3$ 沿陀螺的对称轴，由 $O$ 指向质心。设陀螺质量为 $\mu$，质心距 $O$ 为 $l$。用 $\theta$ 表示 $x_3$ 与 $Z$ 的夹角，$\varphi$ 表示绕 $Z$ 的进动角，$\psi$ 表示绕 $x_3$ 的欧拉自转角。设过质心的横向主转动惯量为 $I_1=I_2$，轴向主转动惯量为 $I_3$。由平行轴定理，对固定点 $O$ 的横向主转动惯量为

$$
I_1'=I_1+\mu l^2,
$$

而轴向转动惯量仍为 $I_3$。进动角速度 $\dot\varphi$ 在 $x_3$ 上的投影为 $\dot\varphi\cos\theta$，横向投影的大小为 $|\dot\varphi|\sin\theta$。改变倾角的角速度沿节线，垂直于 $Z$ 和 $x_3$，故也垂直于进动角速度的横向投影。因此陀螺角速度的轴向分量为 $\dot\psi+\dot\varphi\cos\theta$，横向分量的平方为 $\dot\theta^2+\dot\varphi^2\sin^2\theta$。

质心相对 $O$ 的高度为 $l\cos\theta$。记 $G=\mu gl$，则拉格朗日函数为

$$
L=\frac{I_1'}2\bigl(\dot\theta^2+\dot\varphi^2\sin^2\theta\bigr)
+\frac{I_3}2(\dot\psi+\dot\varphi\cos\theta)^2-G\cos\theta.
$$

$L$ 不显含 $\psi$、$\varphi$，所以对应的共轭动量守恒，分别是绕 $O$ 的角动量在 $x_3$ 和 $Z$ 上的分量

$$
\begin{aligned}
M_3=p_\psi&=I_3(\dot\psi+\dot\varphi\cos\theta),\\
M_Z=p_\varphi&=I_1'\dot\varphi\sin^2\theta+M_3\cos\theta.
\end{aligned}
$$

在 $0<\theta<\pi$ 内可解得

$$
\dot\varphi=\frac{M_Z-M_3\cos\theta}{I_1'\sin^2\theta},\qquad
\dot\psi=\frac{M_3}{I_3}
-\cos\theta\frac{M_Z-M_3\cos\theta}{I_1'\sin^2\theta}.
$$

### 将三个欧拉角写成积分

系统的机械能 $E=T+U$ 守恒。代入上式消去 $\dot\varphi$ 和 $\dot\psi$ 后，得到

$$
E=\frac{I_1'}2\dot\theta^2
+\frac{(M_Z-M_3\cos\theta)^2}{2I_1'\sin^2\theta}
+\frac{M_3^2}{2I_3}+G\cos\theta.
$$

将恒定的轴向转动动能和竖直向上时的重力势能移到左边，定义

$$
\begin{aligned}
E'&=E-\frac{M_3^2}{2I_3}-G,\\
U_{\mathrm{eff}}(\theta)
&=\frac{(M_Z-M_3\cos\theta)^2}{2I_1'\sin^2\theta}
-G(1-\cos\theta).
\end{aligned}
$$

于是 $E'=\tfrac12 I_1'\dot\theta^2+U_{\mathrm{eff}}(\theta)$。在倾角单调变化的一段运动上，令 $\sigma=\operatorname{sgn}\dot\theta$，并记

$$
F(\theta)=\sqrt{\frac{2}{I_1'}\bigl(E'-U_{\mathrm{eff}}(\theta)\bigr)}.
$$

由 $\mathrm dt=\mathrm d\theta/(\sigma F(\theta))$，给定初值 $(t_0,\theta_0,\varphi_0,\psi_0)$ 后，有

$$
\begin{aligned}
t-t_0&=\int_{\theta_0}^{\theta}\frac{\mathrm d\eta}{\sigma F(\eta)},\\
\varphi-\varphi_0&=\int_{\theta_0}^{\theta}
\frac{M_Z-M_3\cos\eta}{I_1'\sin^2\eta}\,
\frac{\mathrm d\eta}{\sigma F(\eta)},\\
\psi-\psi_0&=\frac{M_3}{I_3}(t-t_0)
-\int_{\theta_0}^{\theta}
\frac{\cos\eta\,(M_Z-M_3\cos\eta)}{I_1'\sin^2\eta}\,
\frac{\mathrm d\eta}{\sigma F(\eta)}.
\end{aligned}
$$

在普通转折点处，$\dot\theta$ 换号，用新的 $\sigma$ 继续积分。若倾角恒定，则直接以该倾角代入 $\dot\varphi$、$\dot\psi$ 两式，得到匀速变化的进动角和自转角。令 $u=\cos\theta$，倾角方程还可写成

$$
\dot u^2
=\frac{2}{I_1'}(1-u^2)\bigl(E'+G(1-u)\bigr)
-\frac{(M_Z-M_3u)^2}{(I_1')^2}.
$$

右边是关于 $u$ 的三次多项式，因此时间积分一般是椭圆积分。

### 倾角范围与轴线轨迹

倾角的允许范围由 $E'\ge U_{\mathrm{eff}}(\theta)$ 决定。有效势在 $\theta\to0$ 时发散的条件是 $M_Z\ne M_3$，在 $\theta\to\pi$ 时发散的条件是 $M_Z\ne -M_3$。这两个条件分别来自分子在两端的取值。若相应的等式成立，分子与分母中的零点可以约去，有效势在该端具有有限极限。能否到达该极点还取决于能量，且应把欧拉角在极点的坐标奇异性与陀螺本身的运动区分开。

当两端都发散时，可用下式判断极小值的个数

$$
\frac{(M_Z-M_3u)^2}{1-u^2}
=\frac{(M_Z-M_3)^2}{2(1-u)}
+\frac{(M_Z+M_3)^2}{2(1+u)}
-M_3^2.
$$

右边在 $-1<u<1$ 内严格凸，重力项关于 $u$ 是线性的，所以有效势只有一个极小值。当 $E'$ 高于该极小值时，有两个转折角 $\theta_1<\theta_2$，陀螺轴在其间往返，这种倾角振荡称为章动。能量恰等于极小值时，倾角恒定。

对两个转折角均在 $0<\theta<\pi$ 内的章动，$\dot\varphi$ 的符号由 $M_Z-M_3\cos\theta$ 决定。若它在章动区间内保持同号，陀螺轴边章动边沿同一方向进动，对应图 49a。若它在区间内部变号，两个转折圆附近的进动方向相反，轨迹形成环路，对应图 49b。若它恰在一个普通转折角为零，则该处 $\dot\theta$ 和 $\dot\varphi$ 同时为零，轴线在球面上的轨迹出现尖点，对应图 49c。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the common origin of the moving and fixed systems of co-ordinates at the fixed point $O$ of the top, and the $Z$ -axis vertical. The Lagrangian of the top in a gravitational field is $L = \frac{1}{2}(I_1 + \mu l^2)(\theta^2 + \phi^2 \sin^2 \theta) + \frac{1}{2} I_3(\psi + \phi \cos \theta)^2 - \mu gl \cos \theta$ , where $\mu$ is the mass of the top and $l$ the distance from its fixed point to the centre of mass.

FIG. 48 [English PDF p. 139]

The co-ordinates $\psi$ and $\phi$ are cyclic. Hence we have two integrals of the motion:

$$
p _ {\psi} = \partial L / \partial \dot {\psi} = I _ {3} (\dot {\psi} + \dot {\phi} \cos \theta) = \mathrm{constant} = M _ {3}\tag{1}
$$

$$
p _ {\phi} = \partial L / \partial \dot {\phi} = (I _ {1} ^ {\prime} \sin^ {2} \theta + I _ {3} \cos^ {2} \theta) \dot {\phi} + I _ {3} \dot {\psi} \cos \theta = \text { constant } \equiv M _ {z},\tag{2}
$$

where $I_1' = I_1 + \mu I^2$ ; the quantities $p_{\psi}$ and $p_{\phi}$ are the components of the rotational angular momentum about $O$ along the $x_3$ and $Z$ axes respectively. The energy

$$
E = \frac {1}{2} I _ {1} ^ {\prime} (\dot {\theta} ^ {2} + \dot {\phi} ^ {2} \sin^ {2} \theta) + \frac {1}{2} I _ {3} (\dot {\psi} + \dot {\phi} \cos \theta) ^ {2} + \mu g l \cos \theta\tag{3}
$$

is also conserved.

From equations (1) and (2) we find

$$
\dot {\phi} = (M _ {z} - M _ {3} \cos \theta) / I _ {1} ^ {\prime} \sin^ {2} \theta ,\tag{4}
$$

$$
\dot {\psi} = \frac {M _ {3}}{I _ {3}} - \cos \theta \frac {M _ {z} - M _ {3} \cos \theta}{I _ {1} ^ {\prime} \sin^ {2} \theta},\tag{5}
$$

Eliminating $\phi$ and $\psi$ from the energy (3) by means of equations (4) and (5), we obtain

$$
E ^ {\prime} = \frac {1}{2} I _ {1} ^ {\prime} \dot {\theta} ^ {2} + U _ {\mathrm{eff}} (\theta),
$$

where

$$
E ^ {\prime} = E - \frac {M _ {3} {} ^ {2}}{2 I _ {3}} - \mu g l,\tag{6}
$$

$$
U _ {\mathrm{eff}} = \frac {(M _ {z} - M _ {3} \cos \theta) ^ {2}}{2 I _ {1} ^ {\prime} \sin^ {2} \theta} - \mu g l (1 - \cos \theta).
$$

Thus we have

$$
t = \int \frac {\mathrm{d} \theta}{\sqrt {\left\{2 \left[ E ^ {\prime} - U _ {\mathrm{eff}} (\theta) \right] / I _ {1} ^ {\prime} \right\}}};\tag{7}
$$

this is an elliptic integral. The angles $\psi$ and $\phi$ are then expressed in terms of $\theta$ by means of integrals obtained from equations (4) and (5).

The range of variation of $\theta$ during the motion is determined by the condition $E' \geqslant U_{\mathrm{eff}}(\theta)$ . The function $U_{\mathrm{eff}}(\theta)$ tends to infinity (if $M_3 \neq M_d$ ) when $\theta$ tends to 0 or $\pi$ , and has a minimum between these values. Hence the equation $E' = U_{\mathrm{eff}}(\theta)$ has two roots, which determine the limiting values $\theta_1$ and $\theta_2$ of the inclination of the axis of the top to the vertical.

When $\theta$ varies from $\theta_{1}$ to $\theta_{2}$, the derivative $\dot{\phi}$ changes sign if and only if the difference $M_z-M_3\cos\theta$ changes sign in that range of $\theta$. If it does not change sign, the axis of the top precesses monotonically about the vertical, at the same time oscillating up and down. The latter oscillation is called nutation; see Fig. 49a, where the curve shows the track of the axis on the surface of a sphere whose centre is at the fixed point of the top. If $\dot{\phi}$ does change sign, the direction of precession is opposite on the two limiting circles, and so the axis of the top describes loops as it moves round the vertical (Fig. 49b). Finally, if one of $\theta_{1}$, $\theta_{2}$ is a zero of $M_z-M_3\cos\theta$, $\dot{\phi}$ and $\dot{\theta}$ vanish together on the corresponding limiting circle, and the path of the axis is of the kind shown in Fig. 49c.

Fig. 49 [English PDF p. 140]

[Source: Mechanics, §35, Problem 1, English PDF pp. 139–140.]

---
