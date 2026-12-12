## 题面

> [中文第 1 卷 · §32 · 第 1 题 · 原书 PDF 第 116 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex) / [英文第 1 卷 · §32 · 第 1 题 · 原书 PDF 第 128 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex)

将分子视为原子间距离固定的质点系，求下列分子相对于质心的主转动惯量。

a) 各原子位于同一条直线上。

b) 三个原子位于等腰三角形的顶点，如图 36。底边长为 $a$，高为 $h$，两个底角处的原子质量均为 $m_1$，顶角处的原子质量为 $m_2$。

c) 四个原子位于正三棱锥的顶点，如图 37。等边底面边长为 $a$，锥高为 $h$，锥顶在底面中心正上方。三个底面原子的质量均为 $m_1$，锥顶原子的质量为 $m_2$。考察等质量的正四面体特例。

## 解答

### 解题思路

先利用质量分布的对称性找质心和主轴，再把每个原子的质量乘以它到相应轴的垂直距离平方。共线情形还可以消去质心坐标，把答案写成原子两两距离的函数。

### a) 共线分子

设总质量为 $\mu=\sum_a m_a$，各原子沿直线的坐标为 $z_a$，质心坐标为 $Z=\sum_a m_a z_a/\mu$。取分子所在直线为第 3 主轴，过质心且与之垂直的任意两条正交轴为第 1、2 主轴，则
$$
I_3=0,\qquad
I_1=I_2=\sum_a m_a(z_a-Z)^2
=\sum_a m_a z_a^2-\frac{(\sum_a m_a z_a)^2}{\mu}.
$$
将最后一式配成两两距离的平方，得到
$$
\boxed{I_1=I_2
=\frac{1}{2\mu}\sum_{a,b}m_a m_b(z_a-z_b)^2
=\frac{1}{\mu}\sum_{a<b}m_a m_b l_{ab}^2,\qquad I_3=0.}
$$
这里 $l_{ab}=|z_a-z_b|$。材料中用 $a\ne b$ 表示每对原子只计一次，写成 $a<b$ 可明确计数。如果按有序对求和，就要保留系数 $1/2$。对间距为 $l$ 的双原子分子，上式化为
$$
I_1=I_2=\frac{m_1m_2}{m_1+m_2}l^2.
$$

### b) 等腰三角形分子

先以底边中点为原点，在三角形平面内取 $x_1$ 平行于底边，$x_2$ 指向顶角，$x_3$ 垂直于该平面。三个原子的平面坐标为 $(\pm a/2,0)$ 和 $(0,h)$，故
$$
\mu=2m_1+m_2,\qquad X_2=\frac{m_2h}{\mu}.
$$
将坐标轴平移到质心。底边两个原子对 $x_1x_2$ 乘积矩的贡献互相抵消，含 $x_3$ 的乘积矩为零，所以这三条轴是主轴。沿 $x_2$ 的质心位移只影响平行于底边的轴和垂直于分子平面的轴。各惯量为
$$
\begin{aligned}
I_1&=2m_1X_2^2+m_2(h-X_2)^2
= m_2h^2-\mu X_2^2=\frac{2m_1m_2}{\mu}h^2,\\
I_2&=2m_1\left(\frac a2\right)^2=\frac{m_1a^2}{2},\\
I_3&=I_1+I_2.
\end{aligned}
$$
最后一式来自平面质点系中每个质点到法向轴的距离平方 $x_1^2+x_2^2$。

### c) 正三棱锥分子

以底面中心为原点，$x_3$ 轴指向锥顶。总质量和质心高度为
$$
\mu=3m_1+m_2,\qquad X_3=\frac{m_2h}{\mu}.
$$
三重旋转对称性使 $x_3$ 成为主轴，并使过质心、平行于底面的任意两条正交轴具有相同惯量。底面顶点到对称轴的距离是等边三角形的外接圆半径 $a/\sqrt3$，所以
$$
I_3=3m_1\left(\frac a{\sqrt3}\right)^2=m_1a^2.
$$
以质心为原点时，底面三个顶点在 $x_1,x_2$ 方向的加权坐标平方和各为 $I_3/2$。对任一平行于底面的主轴，高度差的贡献为
$$
3m_1X_3^2+m_2(h-X_3)^2
=m_2h^2-\mu X_3^2=\frac{3m_1m_2}{\mu}h^2.
$$
故
$$
\boxed{I_1=I_2=\frac{m_1a^2}{2}+\frac{3m_1m_2}{\mu}h^2,\qquad I_3=m_1a^2.}
$$

若四个原子质量均为 $m_1$，且棱锥是正四面体，则侧棱与底边同长，由 $h^2+a^2/3=a^2$ 得 $h=a\sqrt{2/3}$。英文材料中将长度 $a$ 写进根号的形式量纲不符。代入 $\mu=4m_1$，得到 $I_1=I_2=I_3=m_1a^2$。这里的等质量是质量分布具有四面体对称性的条件。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. (a)

$$
I _ {1} = I _ {2} = \frac {1}{\mu} \sum_ {a \neq b} m _ {a} m _ {b} l _ {a b} ^ {2}, \quad I _ {3} = 0,
$$

where $m_a$ is the mass of the $a$ th atom, $l_{ab}$ the distance between the $a$ th and $b$ th atoms, and the summation includes one term for every pair of atoms in the molecule.

For a diatomic molecule there is only one term in the sum, and the result is obvious: it is the product of the reduced mass of the two atoms and the square of the distance between them: $I_{1} = I_{2} = m_{1}m_{2}l^{2}j(m_{1} + m_{2})$ .

(b) The centre of mass is on the axis of symmetry of the triangle, at a distance $X_{2} = m_{2}h / \mu$ from its base ( $h$ being the height of the triangle). The moments of inertia are $I_{1} = 2m_{1}m_{2}h^{2} / \mu$ , $I_{2} = \frac{1}{2} m_{1}a^{2}$ , $I_{3} = I_{1} + I_{2}$ .

(c) The centre of mass is on the axis of symmetry of the tetrahedron, at a distance $X_{3} = m_{2}h / \mu$ from its base ( $h$ being the height of the tetrahedron). The moments of inertia

are $I_1 = I_2 = 3m_1m_9h^2 /\mu +\frac{1}{2} m_1a^2$ , $I_3 = m_1a^2$ . If $m_{1} = m_{2}$ , $h = \sqrt{(2 / 3)a}$ , the molecule is a regular tetrahedron and $I_{1} = I_{2} = I_{3} = m_{1}a^{2}$ .

[Source: Mechanics, §32, Problem 1, English PDF pp. 128–129.]

---
