## 题面

> [中文第 1 卷 · §32 · 第 3 题 · 原书 PDF 第 118 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex) / [英文第 1 卷 · §32 · 第 3 题 · 原书 PDF 第 129 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex)

试求物理摆的微振动频率。物理摆是在重力场中绕固定水平轴摆动的刚体。

## 解答

### 解题思路

以质心位于转轴正下方的位置为平衡位置，取刚体偏离它的角度为坐标。把重力势能展开到角度的二次项，再用刚体对固定轴的转动惯量确定角加速度。

### 固定轴的转动惯量与振动方程

设刚体质量为 $\mu$，质心到固定轴的垂直距离为 $l>0$，$g$ 为重力加速度。令 $\varphi$ 为从竖直向下方向量到转轴指向质心的垂线的有向角。质心沿半径为 $l$ 的圆运动，速率为 $l|\dot\varphi|$。

设 $I_1,I_2,I_3$ 为对过质心的三条惯量主轴的转动惯量，$\alpha,\beta,\gamma$ 为这三条轴与固定轴的夹角。刚体的角速度沿固定轴，三个主轴分量分别为 $\dot\varphi\cos\alpha$、$\dot\varphi\cos\beta$、$\dot\varphi\cos\gamma$。将质心平动动能与绕质心转动的动能相加，得到

$$
T=\frac12 I_{\mathrm{轴}}\dot\varphi^2,\qquad
I_{\mathrm{轴}}
=\mu l^2+I_1\cos^2\alpha+I_2\cos^2\beta+I_3\cos^2\gamma.
$$

各主轴与固定轴的夹角在运动中保持不变，故 $I_{\mathrm{轴}}$ 为常量。取最低位置的势能为零，质心升高 $l(1-\cos\varphi)$，于是

$$
U=\mu gl(1-\cos\varphi)
=\frac12\mu gl\,\varphi^2+O(\varphi^4).
$$

将二次近似下的 $L=T-U$ 代入拉格朗日方程，得

$$
I_{\mathrm{轴}}\ddot\varphi+\mu gl\,\varphi=0.
$$

所以微振动的角频率为

$$
\boxed{\omega=
\sqrt{\frac{\mu gl}
{\mu l^2+I_1\cos^2\alpha+I_2\cos^2\beta+I_3\cos^2\gamma}}}.
$$

普通频率为 $\omega/(2\pi)$。当质量集中在质心时，结果化为单摆的 $\omega=\sqrt{g/l}$。若 $l=0$，重力对固定轴的力矩恒为零，没有由重力恢复力矩产生的微振动。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $l$ be the distance between the centre of mass of the pendulum and the axis about which it rotates, and $\alpha, \beta, \gamma$ the angles between the principal axes of inertia and the axis of rotation. We take as the variable co-ordinate the angle $\phi$ between the vertical axis and a line through the centre of mass perpendicular to the axis of rotation. The velocity of the centre of mass is $V = l\phi$ , and the components of the angular velocity along the principal

axes of inertia are $\phi$ cos $\alpha$ , $\phi$ cos $\beta$ , $\phi$ cos $\gamma$ . Assuming the angle $\phi$ to be small, we find the potential energy $U = \mu gl(1 - \cos \phi) \approx \frac{1}{2}\mu gl\phi^2$ . The Lagrangian is therefore

$$
{\cal L} = \frac {1}{2} \mu l ^ {2} \phi^ {2} + \frac {1}{2} (I _ {1} \cos^ {2} \alpha + I _ {2} \cos^ {2} \beta + I _ {3} \cos^ {2} \gamma) \phi^ {2} - \frac {1}{2} \mu g l \phi^ {2}.
$$

The frequency of the oscillations is consequently

$$
\omega^ {2} = \mu g l / (\mu l ^ {2} + I _ {1} \cos^ {2} \alpha + I _ {2} \cos^ {2} \beta + I _ {3} \cos^ {2} \gamma).
$$

[Source: Mechanics, §32, Problem 3, English PDF pp. 129–130.]

---
