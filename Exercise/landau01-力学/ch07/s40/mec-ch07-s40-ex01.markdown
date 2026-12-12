## 题面

> [中文第 1 卷 · §40 · 第 1 题 · 原书 PDF 第 151 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s40-problems.tex) / [英文第 1 卷 · §40 · 第 1 题 · 原书 PDF 第 160 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s40-problems.tex)

求一个质点分别用笛卡儿坐标、柱坐标和球坐标描述时的哈密顿函数。

## 解答

### 解题思路

先在三套坐标中写出质点的速率平方，再由拉格朗日函数求各坐标的共轭动量。角坐标的动量含有相应的长度因子，把角速度换成共轭动量时，这些因子就出现在哈密顿函数的分母中。

### 勒让德变换

设质点质量为 $m$，势能 $U$ 只依赖于位置。以下三套坐标的动能 $T$ 都是广义速度的二次齐次函数。由 $L=T-U$ 及 $p_i=\partial L/\partial\dot q_i$，有 $\sum_i p_i\dot q_i=2T$。因此勒让德变换给出

$$
H=\sum_i p_i\dot q_i-L=T+U.
$$

要把它写成 $H(q,p)$，还需用共轭动量代换动能中的各广义速度。

### 笛卡儿坐标

在坐标 $(x,y,z)$ 中，速率平方为 $\dot x^2+\dot y^2+\dot z^2$，故 $p_x=m\dot x$、$p_y=m\dot y$、$p_z=m\dot z$。代入得

$$
\boxed{
H=\frac{p_x^2+p_y^2+p_z^2}{2m}+U(x,y,z)
}.
$$

英文材料中第一项重复写成了 $p_z^2$，它对应沿 $x$ 轴的运动，应为 $p_x^2$。

### 柱坐标

在坐标 $(r,\varphi,z)$ 中，$r$ 为到 $z$ 轴的距离，$\varphi$ 为方位角。速率平方为 $\dot r^2+r^2\dot\varphi^2+\dot z^2$。因此

$$
p_r=m\dot r,\qquad
p_\varphi=mr^2\dot\varphi,\qquad
p_z=m\dot z.
$$

例如，$\frac12mr^2\dot\varphi^2=p_\varphi^2/(2mr^2)$。将三项写成动量的函数，得

$$
\boxed{
H=\frac{1}{2m}
\left(p_r^2+\frac{p_\varphi^2}{r^2}+p_z^2\right)
+U(r,\varphi,z)
}.
$$

### 球坐标

在坐标 $(r,\theta,\varphi)$ 中，$r$ 为到原点的距离，$\theta$ 为从正 $z$ 轴量起的极角，$\varphi$ 为方位角。三个方向的速度分量分别为 $\dot r$、$r\dot\theta$ 和 $r\sin\theta\,\dot\varphi$，所以

$$
p_r=m\dot r,\qquad
p_\theta=mr^2\dot\theta,\qquad
p_\varphi=mr^2\sin^2\theta\,\dot\varphi.
$$

把 $\dot r=p_r/m$、$\dot\theta=p_\theta/(mr^2)$ 和 $\dot\varphi=p_\varphi/(mr^2\sin^2\theta)$ 代回动能，得

$$
\boxed{
H=\frac{1}{2m}
\left(p_r^2+\frac{p_\theta^2}{r^2}
+\frac{p_\varphi^2}{r^2\sin^2\theta}\right)
+U(r,\theta,\varphi)
}.
$$

柱坐标和球坐标的表达式分别适用于各自坐标定义良好的区域。分母在轴上或原点出现的奇异性来自坐标选取。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In Cartesian co-ordinates x, y, z,

$$
H = \frac {1}{2 m} (p _ {z} ^ {2} + p _ {y} ^ {2} + p _ {z} ^ {2}) + U (x, y, z);
$$

in cylindrical co-ordinates r, $\phi$ , z,

$$
H = \frac {1}{2 m} \Big (p _ {r ^ {2}} + \frac {p _ {\phi^ {2}}}{r ^ {2}} + p _ {z ^ {2}} \Big) + U (r, \phi , z);
$$

in spherical co-ordinates r, θ, φ,

$$
H = \frac {1}{2 m} \bigg (p r ^ {2} + \frac {p \theta^ {2}}{r ^ {2}} + \frac {p \phi^ {2}}{r ^ {2} \sin^ {2} \theta} \bigg) + U (r, \theta , \phi).
$$

[Source: Mechanics, §40, Problem 1, English PDF p. 160.]

---
