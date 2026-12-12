## 题面

> [中文第 1 卷 · §5 · 第 3 题 · 原书 PDF 第 24 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch01-ex-s05-problems.tex) / [英文第 1 卷 · §5 · 第 3 题 · 原书 PDF 第 38 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch01-ex-s05-problems.tex)

在重力加速度大小为 $g$ 的均匀重力场中，有一个摆长为 $l$、摆球质量为 $m$ 的平面摆。求悬挂点按下列规律运动时，摆的拉格朗日函数。

a. 悬挂点沿摆的运动平面内半径为 $a$ 的竖直圆，以恒定角频率 $\gamma$ 运动（图 3）。

b. 悬挂点在摆的运动平面内沿水平方向振动，水平位移为 $a\cos\gamma t$。

c. 悬挂点沿竖直方向振动，竖直位移为 $a\cos\gamma t$。

![原书图 3](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0024-0096.jpg>)

## 解答

### 解题思路

三个小问都可以先把摆球的位置写成悬挂点的位置加上长度为 $l$ 的相对位移。动能中的速度交叉项可以用乘积求导改写成一个时间全导数和一个含悬挂点加速度的项，这样只需求出各小问的悬挂点加速度。

### 化简任意给定悬挂点运动的拉格朗日函数

取 $x$ 轴水平向右，$y$ 轴竖直向下，摆角 $\varphi$ 从竖直向下方向朝 $x$ 轴正向量起。记悬挂点的位置为 $\mathbf R(t)=(X(t),Y(t))$，摆球相对悬挂点的位移为 $\boldsymbol{\rho}=l(\sin\varphi,\cos\varphi)$。摆球的位置是 $\mathbf R+\boldsymbol{\rho}$。由 $|\dot{\boldsymbol{\rho}}|^2=l^2\dot\varphi^2$，得到

$$
L=\frac{ml^2}{2}\dot\varphi^2
+m\dot{\mathbf R}\cdot\dot{\boldsymbol{\rho}}
+mgl\cos\varphi
+\frac{m}{2}|\dot{\mathbf R}|^2+mgY.
$$

最后两项仅依赖时间，所以它们的时间积分在变分中固定。对速度交叉项使用乘积求导，

$$
m\dot{\mathbf R}\cdot\dot{\boldsymbol{\rho}}
=\frac{d}{dt}\bigl(m\dot{\mathbf R}\cdot\boldsymbol{\rho}\bigr)
-m\ddot{\mathbf R}\cdot\boldsymbol{\rho}.
$$

时间全导数只给作用量增加端点项，固定端点的摆角时可将它略去。于是可取

$$
L=\frac{ml^2}{2}\dot\varphi^2+mgl\cos\varphi
-ml\bigl(\ddot X\sin\varphi+\ddot Y\cos\varphi\bigr).
$$

### a. 悬挂点沿竖直圆匀速运动

取圆心为原点，选取与题给坐标一致的初相位和转向，令 $X=a\cos\gamma t$、$Y=-a\sin\gamma t$。于是

$$
\ddot X=-a\gamma^2\cos\gamma t,\qquad
\ddot Y=a\gamma^2\sin\gamma t.
$$

代入通式，加速度项化为 $mla\gamma^2(\cos\gamma t\sin\varphi-\sin\gamma t\cos\varphi)=mla\gamma^2\sin(\varphi-\gamma t)$，所以

$$
\boxed{
L_a=\frac{ml^2}{2}\dot\varphi^2
+mla\gamma^2\sin(\varphi-\gamma t)+mgl\cos\varphi .
}
$$

在这组坐标下，$m\dot{\mathbf R}\cdot\boldsymbol{\rho}=-mla\gamma\cos(\varphi-\gamma t)$，所以实际省略的是这个带负号的函数的时间全导数。材料中所列的全导数差一个负号，所得 $L_a$ 与上式一致。

### b. 悬挂点水平振动

取 $X=a\cos\gamma t$、$Y=0$，则 $\ddot X=-a\gamma^2\cos\gamma t$、$\ddot Y=0$。加速度只与 $\boldsymbol{\rho}$ 的水平分量 $l\sin\varphi$ 形成点积。代入得

$$
\boxed{
L_b=\frac{ml^2}{2}\dot\varphi^2
+mla\gamma^2\cos\gamma t\sin\varphi+mgl\cos\varphi .
}
$$

### c. 悬挂点竖直振动

沿向下的 $y$ 轴量位移，取 $X=0$、$Y=a\cos\gamma t$，则 $\ddot X=0$、$\ddot Y=-a\gamma^2\cos\gamma t$。加速度项与重力项都正比于摆球相对悬挂点的向下位移 $l\cos\varphi$，故

$$
\boxed{
L_c=\frac{ml^2}{2}\dot\varphi^2
+ml\bigl(g+a\gamma^2\cos\gamma t\bigr)\cos\varphi .
}
$$

括号内是随悬挂点平动的参考系中的有效向下重力加速度 $g-\ddot Y$。当 $a=0$ 时，三个结果都还原为固定悬挂点的单摆拉格朗日函数。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. (a) The co-ordinates of $m$ are $x = a\cos \gamma t + l\sin \phi$ , $y = -a\sin \gamma t + l\cos \phi$ . The Lagrangian is

$$
L = \frac {1}{2} m l ^ {2} \dot {\phi} ^ {2} + m l a \gamma^ {2} \sin (\phi - \gamma t) + m g l \cos \phi ;
$$

here terms depending only on time have been omitted, together with the total time derivative of $mla\gamma \cos(\phi-\gamma t)$.

(b) The co-ordinates of $m$ are $x = a\cos \gamma t + l\sin \phi, y = l\cos \phi$ . The Lagrangian is (omitting total derivatives)

$L = \frac{1}{2} ml^2\dot{\phi}^2 +mla\gamma^2\cos \gamma t\sin \phi +mgl\cos \phi .$

(c) Similarly

$L = \frac{1}{2} ml^2\dot{\phi}^2 +mla\gamma^2\cos \gamma t\cos \phi +mgl\cos \phi .$

FIG. 3 [English PDF p. 39]

[Source: Mechanics, §5, Problem 3, English PDF pp. 38–39.]

---
