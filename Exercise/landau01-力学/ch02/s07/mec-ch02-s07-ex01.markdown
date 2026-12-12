## 题面

> [中文第 1 卷 · §7 · 第 1 题 · 原书 PDF 第 29 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch02-ex-s07-problems.tex) / [英文第 1 卷 · §7 · 第 1 题 · 原书 PDF 第 43 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch02-ex-s07-problems.tex)

质量为 $m$ 的质点以速度 $\mathbf v_1$ 从势能为常数 $U_1$ 的半空间进入势能为常数 $U_2$ 的半空间。求质点穿过分界面时运动方向的改变。

## 解答

### 解题思路

分界面只会改变速度的法向分量。先由切向动量守恒固定速度在面内的投影，再用能量守恒求出穿越后的速率和方向。

### 穿越前后的速度与方向

取单位法向量 $\mathbf n$ 从区域 $1$ 指向区域 $2$，令 $\theta_1,\theta_2$ 分别为穿越前后的速度与 $\mathbf n$ 的夹角，$v_i=|\mathbf v_i|$。势能只随法向坐标变化，所以力沿法向，切向速度矢量守恒。结合机械能守恒，有

$$
\mathbf v_{2\parallel}=\mathbf v_{1\parallel},
\qquad
v_2^2=v_1^2+\frac{2(U_1-U_2)}{m}.
$$

因此，若质点确实进入区域 $2$，出射角由下式确定，其中取 $0\leq\theta_2<\pi/2$。

$$
\sin\theta_2
=\frac{v_1\sin\theta_1}{\sqrt{v_1^2+2(U_1-U_2)/m}}.
$$

斜入射时可等价地写成

$$
\frac{\sin\theta_1}{\sin\theta_2}
=\sqrt{1+\frac{2(U_1-U_2)}{m v_1^2}}.
$$

入射和出射速度在同一个由法线和切向速度张成的平面内，方向转过的角度为 $|\theta_2-\theta_1|$。势能升高时速度偏离法线，势能降低时速度偏向法线。正入射且能够通过时，运动方向不变。

### 穿越条件

从总速率平方中减去守恒的切向速率平方，得到

$$
v_{2n}^2=v_1^2\cos^2\theta_1-\frac{2(U_2-U_1)}{m}.
$$

进入区域 $2$ 要求右端严格为正。若右端为零，便达到法向速度为零的临界情形。若右端为负，质点在界面反射，法向速度反号，切向速度保持原值。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The potential energy is independent of the co-ordinates whose axes are parallel to the plane separating the half-spaces. The component of momentum in that plane is therefore conserved. Denoting by $\theta_{1}$ and $\theta_{2}$ the angles between the normal to the plane and the velocities $v_{1}$ and $v_{2}$ of the particle before and after passing the plane, we have $v_{1}\sin\theta_{1}=v_{2}\sin\theta_{2}$ . The relation between $v_{1}$ and $v_{2}$ is given by the law of conservation of energy, and the result is

$$
\frac {\sin \theta_ {1}}{\sin \theta_ {2}} = \sqrt {\left[ 1 + \frac {2}{m v _ {1} ^ {2}} (U _ {1} - U _ {2}) \right]}.
$$

[Source: Mechanics, §7, Problem 1, English PDF p. 43.]

---
