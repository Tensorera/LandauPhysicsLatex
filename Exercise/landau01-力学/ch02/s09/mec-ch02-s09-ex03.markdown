## 题面

> [中文第 1 卷 · §9 · 第 3 题 · 原书 PDF 第 34 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch02-ex-s09-problems.tex) / [英文第 1 卷 · §9 · 第 3 题 · 原书 PDF 第 48 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch02-ex-s09-problems.tex)

质点在下列各场中运动时，动量 $\mathbf P$ 和角动量 $\mathbf M$ 的哪些分量守恒？

a. 无限大均匀平面的场。
b. 无限长均匀圆柱的场。
c. 无限长均匀棱柱的场。
d. 两个点源的场。
e. 无限大均匀半平面的场。
f. 均匀圆锥的场。
g. 均匀圆环的场。
h. 无限长均匀圆柱形螺旋线的场。

## 解答

### 解题思路

沿一个方向任意平移而势能不变，对应这个方向的动量守恒。绕一条轴任意转动而势能不变，对应绕该轴的角动量守恒。对螺旋线，考察能使场保持不变的转动与平移的组合。

### a 至 g：平移与转动对称性

设 $U$ 为质点在给定场中的势能。若 $U$ 对沿某坐标轴的平移不变，该方向的力为零，相应的动量分量守恒。对于绕 $z$ 轴的转动，在柱坐标中有

$$
L=\frac{m}{2}\left(\dot r^2+r^2\dot\varphi^2+\dot z^2\right)-U,
\qquad
\frac{\mathrm d M_z}{\mathrm dt}
=\frac{\partial L}{\partial\varphi}
=-\frac{\partial U}{\partial\varphi},
$$

其中 $M_z=mr^2\dot\varphi$。因此，绕 $z$ 轴任意转动的对称性使 $M_z$ 守恒。逐一考察各场的连续对称性，得到对一般轨道成立的结果。

| 小问 | 坐标选择 | 使场保持不变的连续变换 | 守恒分量 |
|---|---|---|---|
| a | 平面为 $xy$ 平面 | 在平面内任意平移，绕 $z$ 轴任意转动 | $P_x,\ P_y,\ M_z$ |
| b | 圆柱轴为 $z$ 轴 | 沿轴任意平移，绕轴任意转动 | $P_z,\ M_z$ |
| c | 棱柱的纵棱平行于 $z$ 轴 | 沿纵棱方向任意平移 | $P_z$ |
| d | 两点源的连线为 $z$ 轴 | 绕连线任意转动，两点源的位置各自不变 | $M_z$ |
| e | 半平面位于 $xy$ 平面，边界为 $y$ 轴 | 沿边界任意平移 | $P_y$ |
| f | 圆锥轴为 $z$ 轴 | 绕轴任意转动 | $M_z$ |
| g | 圆环的对称轴为 $z$ 轴 | 绕轴任意转动 | $M_z$ |

即使棱柱的横截面是正多边形，它也只在若干离散转角下保持不变。由这种离散对称性不能推出 $M_z$ 守恒。

### h：螺旋对称性

取螺旋轴为 $z$ 轴，把 $\varphi$ 增大 $2\pi$ 时螺旋线沿轴的坐标增量记为 $h$。绕轴转过 $\delta\varphi$，同时沿轴平移 $\delta z=(h/2\pi)\delta\varphi$，会把无限均匀螺旋线映到自身。这两个坐标增量都是常量，因此相应的广义速度不变，拉格朗日函数的变化为

$$
0=\delta L
=\left(\frac{\partial L}{\partial\varphi}
+\frac{h}{2\pi}\frac{\partial L}{\partial z}\right)\delta\varphi.
$$

由欧拉－拉格朗日方程，$\partial L/\partial\varphi=\dot M_z$，$\partial L/\partial z=\dot P_z$。于是

$$
M_z+\frac{h}{2\pi}P_z=\text{常数}.
$$

对通常的非退化螺旋线，单独的任意轴向平移和单独的任意绕轴转动都不是连续对称性，因此 $P_z$ 和 $M_z$ 各自一般会随时间改变。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. (a) $P_{x}, P_{y}, M_{z}$ (if the plane is the $xy$ -plane), (b) $M_{z}, P_{z}$ (if the axis of the cylinder is the $z$ -axis), (c) $P_{z}$ (if the edges of the prism are parallel to the $z$ -axis), (d) $M_{z}$ (if the line joining the points is the $z$ -axis), (e) $P_{y}$ (if the edge of the half-plane is the $y$ -axis), (f) $M_{z}$ (if the axis of the cone is the $z$ -axis), (g) $M_{z}$ (if the axis of the torus is the $z$ -axis), (h) the Lagrangian is unchanged by a rotation through an angle $\delta\phi$ about the axis of the helix (let this be the $z$ -axis) together with a translation through a distance $h\delta\phi/2\pi$ along the axis (h being the pitch of the helix). Hence $\delta L = \delta z\,\partial L/\partial z + \delta\phi\,\partial L/\partial\phi = \delta\phi(h\dot P_z/2\pi+\dot M_z)=0$, so that $M_z+hP_z/2\pi=$ constant.

[Source: Mechanics, §9, Problem 3, English PDF pp. 48–49.]

---
