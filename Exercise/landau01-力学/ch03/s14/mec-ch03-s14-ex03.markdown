## 题面

> [中文第 1 卷 · §14 · 第 3 题 · 原书 PDF 第 48 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch03-ex-s14-problems.tex) / [英文第 1 卷 · §14 · 第 3 题 · 原书 PDF 第 61 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch03-ex-s14-problems.tex)

试积分摆球质量为 $m_2$ 的平面摆的运动方程。摆长为 $l$，悬挂点处的质量为 $m_1$，可以沿摆动平面内的一条水平直线移动（见 §5 图 2）。

## 解答

### 解题思路

摆球的水平速度包含悬挂点的速度，因此两个自由度在动能中耦合。水平总动量守恒，可以用它消去悬挂点速度，留下只含摆角的能量方程。

### 由水平动量消去悬挂点运动

以悬挂点的导轨为 $y=0$，取竖直向下为 $y$ 正方向。设悬挂点横坐标为 $x$，摆角 $\varphi$ 从竖直向下量起，则摆球坐标为

$$
x_2=x+l\sin\varphi,\qquad y_2=l\cos\varphi.
$$

记 $S=m_1+m_2$。将两质点的速度代入动能，得到

$$
T=\frac S2\dot x^2+m_2l\dot x\dot\varphi\cos\varphi
+\frac{m_2l^2}{2}\dot\varphi^2,\qquad
U=-m_2gl\cos\varphi.
$$

由于 $L=T-U$ 与 $x$ 无关，水平总动量守恒。若用 $X$ 表示质心的横坐标，则

$$
P_x=S\dot x+m_2l\dot\varphi\cos\varphi=S\dot X,\qquad
X=x+\frac{m_2}{S}l\sin\varphi.
$$

所以 $X(t)=X_0+(P_x/S)(t-t_0)$。将动能中的 $\dot x$ 配成平方，可得

$$
T=\frac{P_x^2}{2S}+\frac12 I(\varphi)\dot\varphi^2,\qquad
I(\varphi)=m_2l^2\left(1-\frac{m_2}{S}\cos^2\varphi\right)
=\frac{m_2l^2}{S}\bigl(m_1+m_2\sin^2\varphi\bigr).
$$

### 摆角的时间积分与摆球轨迹

设 $E$ 为总能量扣除水平质心平动能 $P_x^2/(2S)$ 后的常量。于是

$$
\frac12 I(\varphi)\dot\varphi^2=E+m_2gl\cos\varphi.
$$

对摆角单调变化的一段，取 $s=\operatorname{sgn}\dot\varphi$，得到

$$
t-t_0=s\,l\sqrt{\frac{m_2}{2S}}
\int_{\varphi_0}^{\varphi}
\sqrt{\frac{m_1+m_2\sin^2 q}{E+m_2gl\cos q}}\,\mathrm dq.
$$

由此确定 $\varphi(t)$，再用 $x=X(t)-(m_2/S)l\sin\varphi$ 得到悬挂点的位置。普通转折点处反转 $s$，摆角恒定的平衡解为 $\varphi=0$ 或 $\pi$（模 $2\pi$）。

在随质心水平移动的惯性系中，$X$ 为常数，摆球满足

$$
x_2-X=\frac{m_1}{S}l\sin\varphi,\qquad y_2=l\cos\varphi,\qquad
\frac{(x_2-X)^2}{(lm_1/S)^2}+\frac{y_2^2}{l^2}=1.
$$

因此摆球在椭圆上运动，水平半轴为 $lm_1/S$，竖直半轴为 $l$。往复摆动只经过其中一段，连续转动则可走遍整个椭圆。在原参考系中，还应加上质心的水平匀速位移。当 $m_1\to\infty$ 时，椭圆趋于半径为 $l$ 的圆，恢复定悬点单摆的轨迹。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the Lagrangian derived in §5, Problem 2, the co-ordinate x is cyclic. The generalised momentum $P_{x}$ , which is the horizontal component of the total momentum of the system, is therefore conserved:

$$
P _ {x} = (m _ {1} + m _ {2}) \dot {x} + m _ {2} l \dot {\phi} \cos \phi = \mathrm{constant}.\tag{1}
$$

The system may always be taken to be at rest as a whole. Then the constant in (1) is zero and integration gives

$$
(m _ {1} + m _ {2}) x + m _ {2} l \sin \phi = \mathrm{constant},\tag{2}
$$

which expresses the fact that the centre of mass of the system does not move horizontally.

Using (1), we find the energy in the form

$$
E = \frac {1}{2} m _ {2} l ^ {2} \dot {\phi} ^ {2} \left(1 - \frac {m _ {2}}{m _ {1} + m _ {2}} \cos^ {2} \phi\right) - m _ {2} g l \cos \phi .\tag{3}
$$

Hence

$$
t = l \sqrt {\frac {m _ {2}}{2 (m _ {1} + m _ {2})}} \int \sqrt {\frac {m _ {1} + m _ {2} \sin^ {2} \phi}{E + m _ {2} g l \cos \phi}} \mathrm{d} \phi .
$$

Expressing the co-ordinates $x_{2}=x+l\sin\phi$ , $y=l\cos\phi$ of the particle $m_{2}$ in terms of $\phi$ by means of (2), we find that its path is an arc of an ellipse with horizontal semi-axis $lm_{1}/(m_{1}+m_{2})$ and vertical semi-axis l. As $m_{1}\to\infty$ we return to the familiar simple pendulum, which moves in an arc of a circle.

[Source: Mechanics, §14, Problem 3, English PDF pp. 61–62.]

---
