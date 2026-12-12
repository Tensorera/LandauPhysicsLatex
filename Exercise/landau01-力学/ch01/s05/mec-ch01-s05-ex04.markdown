## 题面

> [中文第 1 卷 · §5 · 第 4 题 · 原书 PDF 第 24 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch01-ex-s05-problems.tex) / [英文第 1 卷 · §5 · 第 4 题 · 原书 PDF 第 39 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch01-ex-s05-problems.tex)

在重力加速度大小为 $g$ 的均匀重力场中，求图 4 所示系统的拉格朗日函数。固定悬挂点 $A$ 和质点 $m_2$ 位于同一竖直轴上，两个质量均为 $m_1$ 的质点对称分布在轴的两侧。每个 $m_1$ 分别通过长为 $a$ 的线段与 $A$、$m_2$ 相连。质点 $m_2$ 可沿竖直轴运动，整个系统以给定的恒定角速度 $\Omega$ 绕该轴转动。

![原书图 4](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0024-0097.jpg>)

## 解答

### 解题思路

用上方连线与竖直方向的夹角 $\theta$ 表示系统的开合程度。先从几何关系求出两个侧方质点到轴的距离以及各质点的高度，再用这些量求速度，其中侧方质点还有绕轴转动的切向速度。

### 由几何约束求各质点的速度

取 $A$ 为原点，竖直向下为 $z$ 轴正向。令 $\theta$ 为从 $A$ 连向任一侧方质点的线段与向下竖直方向的夹角，令 $\varphi$ 为其中一个侧方质点绕轴的方位角。两个侧方质点的方位角相差 $\pi$，两者的方位角速度均为 $\dot\varphi=\Omega$。它们到轴的距离 $r$ 和向下坐标 $z_1$ 为

$$
r=a\sin\theta,\qquad z_1=a\cos\theta.
$$

同一侧的两段线段等长，侧方质点到轴的距离相同，因此两段线段的竖直投影等长。在图示的构型中，$m_2$ 位于侧方质点下方，故 $z_2=2a\cos\theta$。

每个侧方质点的径向、切向和竖直速度分量互相垂直，所以

$$
\begin{aligned}
v_1^2
&=\dot r^2+r^2\Omega^2+\dot z_1^2\\
&=a^2\cos^2\theta\,\dot\theta^2
+a^2\Omega^2\sin^2\theta
+a^2\sin^2\theta\,\dot\theta^2\\
&=a^2\bigl(\dot\theta^2+\Omega^2\sin^2\theta\bigr).
\end{aligned}
$$

轴上的质点 $m_2$ 只有竖直速度，由 $\dot z_2=-2a\sin\theta\,\dot\theta$ 得

$$
v_2^2=4a^2\sin^2\theta\,\dot\theta^2.
$$

### 合并动能和重力势能

两个侧方质点各贡献 $\tfrac12m_1v_1^2$，轴上质点贡献 $\tfrac12m_2v_2^2$。以 $A$ 的高度为势能零点，三个质点的总重力势能为

$$
U=-2m_1gz_1-m_2gz_2=-2ga(m_1+m_2)\cos\theta.
$$

绕轴转动由题设给定，将 $\dot\varphi=\Omega$ 代入动能后，以 $\theta$ 为广义坐标的拉格朗日函数为

$$
\boxed{
L=m_1a^2\bigl(\dot\theta^2+\Omega^2\sin^2\theta\bigr)
+2m_2a^2\sin^2\theta\,\dot\theta^2
+2ga(m_1+m_2)\cos\theta .
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $\theta$ be the angle between one of the segments $a$ and the vertical, and $\phi$ the angle of rotation of the system about the axis; $\dot{\phi} = \Omega$ . For each particle $m_1$ , the infinitesimal displacement is given by $\mathrm{d}l_1^2 = a^2\mathrm{d}\theta^2 + a^2\sin^2\theta \mathrm{d}\phi^2$ . The distance of $m_2$ from the point of support $A$ is $2a\cos \theta$ , and so $\mathrm{d}l_2 = -2a\sin \theta \mathrm{d}\theta$ . The Lagrangian is

$$
L = m _ {1} a ^ {2} (\dot {\theta} ^ {2} + \Omega^ {2} \sin^ {2} \theta) + 2 m _ {2} a ^ {2} \dot {\theta} ^ {2} \sin^ {2} \theta + 2 (m _ {1} + m _ {2}) g a \cos \theta .
$$

[Source: Mechanics, §5, Problem 4, English PDF p. 39.]

---
