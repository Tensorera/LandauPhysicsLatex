## 题面

> [中文第 1 卷 · §39 · 第 1 题 · 原书 PDF 第 147 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s39-problems.tex) / [英文第 1 卷 · §39 · 第 1 题 · 原书 PDF 第 156 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s39-problems.tex)

假定地球自转角速度很小，求地球自转使物体从静止释放后在自由下落过程中偏离释放点铅垂线的方向和距离。

## 解答

### 解题思路

先用忽略地球自转时的竖直速度计算科里奥利加速度，再把这个加速度积分两次。落地偏移已经是自转角速度的一阶量，因此计算它时可以采用零阶下落时间。

### 科里奥利加速度和落地偏移

取地面上释放点正下方为原点，$z$ 轴竖直向上，$x$ 轴水平指向北，$y$ 轴水平指向西，构成右手坐标系。设释放高度为 $h$，当地纬度为 $\lambda$，地球自转角速度矢量为 $\boldsymbol{\Omega}$，其大小为 $\Omega$。在下落范围内把重力加速度视为常量，则

$$
\boldsymbol g=-g\boldsymbol e_z,
\qquad
\boldsymbol{\Omega}=\Omega\cos\lambda\,\boldsymbol e_x
+\Omega\sin\lambda\,\boldsymbol e_z.
$$

在随地球转动的参考系中，略去与 $\Omega^2$ 成正比的离心项，运动方程为

$$
\dot{\boldsymbol v}=\boldsymbol g+2\boldsymbol v\times\boldsymbol{\Omega}.
$$

把速度写成零阶项 $\boldsymbol v^{(0)}$ 和一阶修正 $\delta\boldsymbol v$。由静止释放可知 $\boldsymbol v^{(0)}=\boldsymbol g t$。由于 $\delta\boldsymbol v$ 本身已是一阶量，它在叉积中的贡献属于二阶。因此

$$
\delta\dot{\boldsymbol v}
=2t\,\boldsymbol g\times\boldsymbol{\Omega}.
$$

初始速度修正和位移修正都为零，两次积分得到

$$
\delta\boldsymbol v=t^2\boldsymbol g\times\boldsymbol{\Omega},
\qquad
\delta\boldsymbol r=\frac{t^3}{3}\boldsymbol g\times\boldsymbol{\Omega}.
$$

由 $\boldsymbol e_z\times\boldsymbol e_x=\boldsymbol e_y$，可得 $\boldsymbol g\times\boldsymbol{\Omega}=-g\Omega\cos\lambda\,\boldsymbol e_y$。于是保留到一阶时，

$$
x=0,\qquad
y=-\frac{g\Omega\cos\lambda}{3}t^3,\qquad
z=h-\frac{gt^2}{2}.
$$

令 $z=0$，得下落时间 $t_{\mathrm f}\simeq\sqrt{2h/g}$。落地时向东偏移的距离为

$$
\boxed{
d_{\text{东}}=\frac{g\Omega\cos\lambda}{3}
\left(\frac{2h}{g}\right)^{3/2}
=\frac{2}{3}\Omega h\cos\lambda\sqrt{\frac{2h}{g}}
}.
$$

同一高度下，赤道处的一阶偏移最大，两极处为零。英文材料的重力分量一处重复写了 $g_z$，水平分量应为 $g_x=g_y=0$。其中偏移式里的 $1/4$ 和时间幂次也有误，随时间线性增长的侧向加速度经两次积分给出 $t^3/3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In a gravitational field $U = -mg \cdot r$ , where g is the gravity acceleration vector; neglecting the centrifugal force in equation (39.9) as containing the square of $\Omega$ , we have the equation of motion

$$
\dot {\mathbf {v}} = 2 \mathbf {v} \times \boldsymbol {\Omega} + \mathbf {g}.\tag{1}
$$

This equation may be solved by successive approximations. To do so, we put $\mathbf{v} = \mathbf{v}_1 + \mathbf{v}_2$ , where $\mathbf{v}_1$ is the solution of the equation $\dot{\mathbf{v}}_1 = \mathbf{g}$ , i.e. $\mathbf{v}_1 = g t + \mathbf{v}_0$ ( $\mathbf{v}_0$ being the initial velocity). Substituting $\mathbf{v} = \mathbf{v}_1 + \mathbf{v}_2$ in (1) and retaining only $\mathbf{v}_1$ on the right, we have for $\mathbf{v}_2$ the equation $\dot{\mathbf{v}}_2 = 2\mathbf{v}_1 \times \Omega = 2tg \times \Omega + 2\mathbf{v}_0 \times \Omega$ . Integration gives

$$
\mathbf {r} = \mathbf {h} + \mathbf {v} _ {0} t + \frac {1}{2} g t ^ {2} + \frac {1}{3} t ^ {3} \mathbf {g} \times \boldsymbol {\Omega} + t ^ {2} \mathbf {v} _ {0} \times \boldsymbol {\Omega},\tag{2}
$$

where $\mathbf{h}$ is the initial radius vector of the particle.

Let the $z$ -axis be vertically upwards, and the $x$ -axis towards the pole; then $g_{z} = g_{y} = 0$ , $g_{z} = -g$ ; $\Omega_{x} = \Omega \cos \lambda$ , $\Omega_{y} = 0$ , $\Omega_{z} = \Omega \sin \lambda$ , where $\lambda$ is the latitude (which for definiteness we take to be north). Putting $\mathbf{v}_0 = 0$ in (2), we find $x = 0$ , $y = -\frac{1}{4} f^2 g\Omega \cos \lambda$ . Substitution of the time of fall $t \approx \sqrt{(2h/g)}$ gives finally $x = 0$ , $y = -\frac{1}{4}(2h'g)^{3/2}g\Omega \cos \lambda$ , the negative value indicating an eastward deflection.

[Source: Mechanics, §39, Problem 1, English PDF p. 156.]

---
