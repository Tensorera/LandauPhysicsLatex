## 题面

> [中文第 1 卷 · §32 · 第 8 题 · 原书 PDF 第 121 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex) / [英文第 1 卷 · §32 · 第 8 题 · 原书 PDF 第 131 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex)

试求均质圆锥的动能。圆锥以底面圆周在平面上滚动，顶点与平面的距离始终等于底面半径，因而圆锥轴平行于平面（图 43）。英文题面还明确规定顶点固定在这一高度。

## 解答

### 解题思路

在顶点固定的条件下，顶点和底面圆周上的接触点都瞬时静止，连接它们的母线就是瞬时转轴。先用圆锥轴转过的角度求质心速度，再由质心到该母线的距离求角速度。

### 固定顶点时的动能

记固定顶点为 $O$，底面圆周与平面的接触点为 $A$，圆锥质量为 $\mu$，高度为 $h$，顶角为 $2\alpha$，底面半径为 $R=h\tan\alpha$。沿用第 7 题的记号，质心距顶点 $a=3h/4$，对过质心的横向轴和对称轴的转动惯量分别为

$$
I_1=I_2=\frac{3\mu R^2}{20}+\frac{3\mu h^2}{80},
\qquad
I_3=\frac{3\mu R^2}{10}.
$$

令 $\theta$ 为圆锥轴相对平面上某固定方向的有向角。由于轴始终平行于平面，质心绕过 $O$ 的平面法线在半径为 $a$ 的圆上运动，速率为 $V=a|\dot\theta|$。纯滚动使 $A$ 点瞬时静止，故 $\boldsymbol\Omega$ 沿母线 $OA$。质心到 $OA$ 的垂直距离为 $a\sin\alpha$，所以

$$
|\boldsymbol\Omega|
=\frac{V}{a\sin\alpha}
=\frac{|\dot\theta|}{\sin\alpha}.
$$

分母中的 $a$ 是长度。取 $x_3$ 沿圆锥轴，$x_2$ 垂直于圆锥轴和 $OA$，则三个主轴分量的平方为 $\dot\theta^2$、$0$、$\dot\theta^2\cot^2\alpha$。于是

$$
\begin{aligned}
T&=\frac12\left(\mu a^2+I_1+I_3\cot^2\alpha\right)\dot\theta^2\\
&=\frac{3\mu h^2}{40}(6+\tan^2\alpha)\dot\theta^2\\
&=\boxed{\frac{3\mu h^2}{40}(5+\sec^2\alpha)\dot\theta^2}.
\end{aligned}
$$

### 顶点仅保持定高时

中文题面只明说顶点定高。若允许顶点沿平面方向移动，$\dot\theta$ 单独不足以确定动能。例如圆锥轴的方向可以保持不变，底面圆周像直立的轮子一样无滑动地直线滚动。此时 $\dot\theta=0$，但若轴向自转角速率为 $|\Omega_3|$，质心速率便为 $R|\Omega_3|$，动能为 $\tfrac12(\mu R^2+I_3)\Omega_3^2$。因此只含 $\dot\theta$ 的结果使用了英文题面明确给出的固定顶点条件。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We use the angle $\theta$ between a fixed direction in the plane and the projection of the axis of the cone on the plane (Fig. 43). Then the velocity of the centre of mass is $V = a\theta$ .

the notation being as in Problem 7. The instantaneous axis of rotation is the generator OA which passes through the point where the cone touches the plane. The centre of mass is at a distance $a$ sin $\alpha$ from this axis, and so $\Omega = V / a$ sin $\alpha = \theta/\sin \alpha$ . The components of the vector $\Omega$ along the principal axes of inertia are, if the $x_{2}$ -axis is taken perpendicular to the axis of the cone and to the line OA, $\Omega$ sin $\alpha = \theta$ , 0, $\Omega$ cos $\alpha = \theta$ cot $\alpha$ . The kinetic energy is therefore

$$
\begin{array}{r l} & T = \frac {1}{2} \mu a ^ {2} \dot {\theta} ^ {2} + \frac {1}{2} I _ {1} \dot {\theta} ^ {2} + \frac {1}{2} I _ {3} \dot {\theta} ^ {2} \cot^ {2} \alpha \\ & = 3 \mu h ^ {2} \dot {\theta} ^ {2} (\sec^ {2} \alpha + 5) / 4 0. \end{array}
$$

FIG. 43 [English PDF p. 132]

[Source: Mechanics, §32, Problem 8, English PDF pp. 131–132.]

---
