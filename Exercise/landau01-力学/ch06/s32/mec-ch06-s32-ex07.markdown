## 题面

> [中文第 1 卷 · §32 · 第 7 题 · 原书 PDF 第 120 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex) / [英文第 1 卷 · §32 · 第 7 题 · 原书 PDF 第 131 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex)

试求均质圆锥在平面上滚动时的动能。圆锥与平面沿母线 $OA$ 接触，如图 42 所示。

## 解答

### 解题思路

母线 $OA$ 上各点在纯滚动时瞬时静止，顶点 $O$ 因而固定。先由接触母线转过的角度求质心速度，再用质心到母线的距离求角速率，并把角速度分解到惯量主轴上。

### 接触母线与角速度

设圆锥质量为 $\mu$，高度为 $h$，底面半径为 $R$，顶角为 $2\alpha$，所以 $R=h\tan\alpha$。记质心为 $G$，$a=|OG|$，$\theta$ 为接触母线 $OA$ 相对平面上某固定方向的有向角。圆锥轴与平面的夹角为 $\alpha$，$OG$ 在平面上的投影沿 $OA$。因此 $G$ 高度恒为 $a\sin\alpha$，绕过 $O$ 的平面法线运动的半径为 $a\cos\alpha$。又因 $G$ 到瞬时转轴 $OA$ 的距离为 $a\sin\alpha$，故

$$
V=a\cos\alpha\,|\dot\theta|,\qquad
|\boldsymbol\Omega|=\frac{V}{a\sin\alpha}
=|\dot\theta|\cot\alpha.
$$

取过质心的 $x_3$ 轴沿圆锥轴，$x_2$ 轴垂直于圆锥轴和接触母线。记过质心的横向主转动惯量为 $I_1=I_2$，轴向主转动惯量为 $I_3$。$\boldsymbol\Omega$ 沿接触母线，故三个主轴分量的平方为

$$
\Omega_1^2=\dot\theta^2\cos^2\alpha,\qquad
\Omega_2^2=0,\qquad
\Omega_3^2=\dot\theta^2\cos^2\alpha\cot^2\alpha.
$$

### 圆锥的主转动惯量与动能

从顶点沿轴量取坐标 $z$。均质圆锥在 $z$ 处的截面是半径 $Rz/h$ 的圆盘，所以薄片质量正比于 $z^2\,\mathrm dz$。以质量为权重，轴向坐标的均值和平方均值为

$$
a=\langle z\rangle=\frac{\int_0^h z^3\,\mathrm dz}{\int_0^h z^2\,\mathrm dz}
=\frac{3h}{4},\qquad
\langle z^2\rangle=\frac{\int_0^h z^4\,\mathrm dz}{\int_0^h z^2\,\mathrm dz}
=\frac{3h^2}{5}.
$$

截面上任一横向坐标的平方均值等于该截面半径平方的四分之一，所以全锥体的横向平方均值为 $3R^2/20$。轴向坐标相对质心的平方均值为 $\langle z^2\rangle-a^2=3h^2/80$。由转动惯量的定义，

$$
I_1=I_2=\frac{3\mu R^2}{20}+\frac{3\mu h^2}{80},
\qquad
I_3=\frac{3\mu R^2}{10}.
$$

总动能为质心平动动能与绕质心转动动能之和。代入 $a$、$I_1$、$I_3$ 和 $R=h\tan\alpha$，得

$$
\begin{aligned}
T&=\frac12\cos^2\alpha
\left(\mu a^2+I_1+I_3\cot^2\alpha\right)\dot\theta^2\\
&=\frac{3\mu h^2}{40}
\left(6\cos^2\alpha+\sin^2\alpha\right)\dot\theta^2\\
&=\boxed{\frac{3\mu h^2}{40}(1+5\cos^2\alpha)\dot\theta^2}.
\end{aligned}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We denote by $\theta$ the angle between the line $OA$ in which the cone touches the plane and some fixed direction in the plane (Fig. 42). The centre of mass is on the axis of the cone, and its velocity $V = a^{\theta} \cos \alpha$ , where $2\alpha$ is the vertical angle of the cone and $a$ the

Fig. 42 [English PDF p. 131]

distance of the centre of mass from the vertex. The angular velocity can be calculated as that of a pure rotation about the instantaneous axis $OA$ : $\Omega = V / a \sin \alpha = \theta \cot \alpha$ . One of the principal axes of inertia $(x_{3})$ is along the axis of the cone, and we take another $(x_{4})$ perpendicular to the axis of the cone and to the line $OA$ . Then the components of the vector $\Omega$ (which is parallel to $OA$ ) along the principal axes of inertia are $\Omega \sin \alpha, 0, \Omega \cos \alpha$ . The kinetic energy is thus

$$
\begin{array}{r l} & T = \frac {1}{2} \mu a ^ {2} \dot {\theta} ^ {2} \cos^ {2} \alpha + \frac {1}{2} I _ {1} \dot {\theta} ^ {2} \cos^ {2} \alpha + \frac {1}{2} I _ {3} \dot {\theta} ^ {2} \frac {\cos^ {4} \alpha}{\sin^ {2} \alpha} \\ & = 3 \mu h ^ {2} \dot {\theta} ^ {2} (1 + 5 \cos^ {2} \alpha) / 4 0, \end{array}
$$

where h is the height of the cone, and $I_{1}$ , $I_{3}$ and a have been given in Problem 2(e).

[Source: Mechanics, §32, Problem 7, English PDF p. 131.]

---
