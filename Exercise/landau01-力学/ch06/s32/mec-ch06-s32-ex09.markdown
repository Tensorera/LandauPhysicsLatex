## 题面

> [中文第 1 卷 · §32 · 第 9 题 · 原书 PDF 第 121 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex) / [英文第 1 卷 · §32 · 第 9 题 · 原书 PDF 第 132 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex)

均质三轴椭球绕自身的一条主轴 $AB$ 旋转，同时 $AB$ 本身又绕过椭球中心且垂直于 $AB$ 的直线 $CD$ 转动。试求椭球的动能（图 44）。

![原书图 44](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0122-1988.jpg>)

## 解答

### 解题思路

椭球中心固定，因此只需计算转动动能。把绕 $CD$ 的角速度与绕 $AB$ 的相对角速度相加，再投影到随椭球转动的三条惯量主轴上。

### 角速度分解与动能

取过质心的主轴 $x_3$ 沿 $AB$，另外两条主轴为 $x_1,x_2$，相应主转动惯量为 $I_1,I_2,I_3$。设 $\theta$ 为绕固定直线 $CD$ 的转角，$\varphi$ 为相对随 $AB$ 转动的参考系绕 $AB$ 的转角，零点取在 $x_1$ 与 $CD$ 同向时。记沿 $CD$、$AB$ 的正向单位矢量分别为 $\mathbf e_{CD}$、$\mathbf e_3$。两次转动的瞬时角速度相加，得

$$
\boldsymbol\Omega=\dot\theta\,\mathbf e_{CD}+\dot\varphi\,\mathbf e_3.
$$

由于 $CD\perp AB$，$\mathbf e_{CD}$ 完全位于 $x_1x_2$ 平面内。它在两条横向主轴上的方向余弦平方分别为 $\cos^2\varphi$ 和 $\sin^2\varphi$，故

$$
\Omega_1^2=\dot\theta^2\cos^2\varphi,\qquad
\Omega_2^2=\dot\theta^2\sin^2\varphi,\qquad
\Omega_3^2=\dot\varphi^2.
$$

椭球中心为质心，且位于两转轴的交点，故质心平动动能为零。于是

$$
\boxed{
T=\frac12\left(I_1\cos^2\varphi+I_2\sin^2\varphi\right)\dot\theta^2
+\frac12 I_3\dot\varphi^2
}.
$$

若沿 $x_1,x_2,x_3$ 的半轴长分别为 $a,b,c$，椭球质量为 $\mu$，则 $I_1=\mu(b^2+c^2)/5$、$I_2=\mu(a^2+c^2)/5$、$I_3=\mu(a^2+b^2)/5$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the angle of rotation about CD be $\theta$ , and that about AB (i.e. the angle between CD and the x1-axis of inertia, which is perpendicular to AB) be $\phi$ . Then the components of $\Omega$ along the axes of inertia are $\theta \cos \phi$ , $\theta \sin \phi$ , $\phi$ , if the x3-axis is AB. Since the centre of mass, at the centre of the ellipsoid, is at rest, the kinetic energy is

$$
T = \frac {1}{2} (I _ {1} \cos^ {2} \phi + I _ {2} \sin^ {2} \phi) \theta^ {2} + \frac {1}{2} I _ {3} \phi^ {2}.
$$

Fig. 44 [English PDF p. 132]

[Source: Mechanics, §32, Problem 9, English PDF p. 132.]

---
