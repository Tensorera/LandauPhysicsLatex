## 题面

> [中文第 7 卷 · §25 · 第 9 题 · 原书 PDF 第 132 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex) / [英文第 7 卷 · §25 · 第 9 题 · 原书 PDF 第 128 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex)

求圆截面、椭圆截面、等边三角形截面及窄矩形截面杆的扭转振动传播速度。窄矩形截面的杆形如长而薄的矩形板。

## 解答

### 解题思路

杆的一段绕轴转动时，回复力矩由截面的扭转刚度决定，角加速度则由截面的转动惯量决定。先由力矩平衡写出波速，再对四种截面分别求这两个量。

### 波速与截面量的关系

取杆轴为 $z$ 轴，设截面绕轴的转角为 $\theta(z,t)$，材料的剪切模量为 $\mu$，密度为 $\rho$。记截面区域为 $\Omega$，以截面形心为横坐标原点。单位长度杆的转动惯量为 $\rho I$，其中

$$
I=\int_\Omega (x^2+y^2)\,\mathrm dA.
$$

在细杆的长波近似下，扭矩为 $M=C\,\partial_z\theta$，其中 $C$ 是扭转刚度。杆元两端扭矩的差提供转动所需的力矩，故

$$
\rho I\,\frac{\partial^2\theta}{\partial t^2}
=C\,\frac{\partial^2\theta}{\partial z^2},\qquad
v=\sqrt{\frac{C}{\rho I}}
=c_t\sqrt{\frac{J}{I}},\qquad
J=\frac{C}{\mu},\quad c_t=\sqrt{\frac{\mu}{\rho}}.
$$

为了计算截面扭转常数 $J$，令单位长度扭转角为 $\gamma$，把剪应力写成 $\sigma_{xz}=\mu\gamma\,\partial_y\psi$、$\sigma_{yz}=-\mu\gamma\,\partial_x\psi$。均匀扭转时，横向位移可取 $u_x=-\gamma zy$、$u_y=\gamma zx$，轴向翘曲位移可写为 $u_z=\gamma W(x,y)$。由剪切应力与位移梯度的关系，

$$
\partial_y\psi=\partial_xW-y,\qquad
-\partial_x\psi=\partial_yW+x.
$$

消去 $W$ 得 $\Delta_\perp\psi=-2$。侧面无牵引要求 $\psi$ 沿截面边界为常数，可取为零。将剪应力代入扭矩积分并分部积分，得到

$$
J=-\int_\Omega(x\partial_x\psi+y\partial_y\psi)\,\mathrm dA
=2\int_\Omega\psi\,\mathrm dA.
$$

### 圆截面与椭圆截面

对半径为 $R$ 的圆，取 $\psi=(R^2-x^2-y^2)/2$，它满足截面内的方程和边界条件。用极坐标积分得

$$
J=2\pi\int_0^R(R^2-r^2)r\,\mathrm dr=\frac{\pi R^4}{2},
\qquad
I=2\pi\int_0^R r^3\,\mathrm dr=\frac{\pi R^4}{2}.
$$

因此圆截面杆的波速为 $\boxed{v=c_t}$。

对半轴为 $a,b$ 的椭圆，可取

$$
\psi=\frac{a^2b^2}{a^2+b^2}
\left(1-\frac{x^2}{a^2}-\frac{y^2}{b^2}\right).
$$

以 $x=a r\cos\varphi$、$y=b r\sin\varphi$ 将椭圆积分化为单位圆盘积分，面积元为 $ab r\,\mathrm dr\,\mathrm d\varphi$，得

$$
J=\frac{\pi a^3b^3}{a^2+b^2},\qquad
I=\frac{\pi ab}{4}(a^2+b^2).
$$

所以

$$
\boxed{v=\frac{2ab}{a^2+b^2}\,c_t.}
$$

当 $a=b$ 时，结果回到圆截面杆的波速。

### 等边三角形截面

设边长为 $s$，高为 $H=\sqrt{3}\,s/2$，截面面积为 $S$。用 $d_1,d_2,d_3$ 表示截面内一点到三条边的距离。它们满足 $d_1+d_2+d_3=H$，各自的梯度是对应边的内法向单位矢量，任意两个梯度的点积为 $-1/2$。因此

$$
\Delta_\perp(d_1d_2d_3)=-(d_1+d_2+d_3)=-H,
\qquad
\psi=\frac{2d_1d_2d_3}{H}.
$$

令 $q_i=d_i/H$，它们是三角形的重心坐标。由 $\mathrm dA=2S\,\mathrm dq_1\,\mathrm dq_2$ 和 $q_3=1-q_1-q_2$，

$$
\int_\Omega q_1q_2q_3\,\mathrm dA
=2S\int_0^1\!\mathrm dq_1\int_0^{1-q_1}
q_1q_2(1-q_1-q_2)\,\mathrm dq_2
=\frac{S}{60}.
$$

由此 $J=SH^2/15=Ss^2/20$。为求 $I$，记三个顶点相对形心的位置矢量为 $\mathbf r_i$，则截面内的位置为 $\sum_iq_i\mathbf r_i$。同样积分得截面平均值 $\langle q_i^2\rangle=1/6$、$\langle q_iq_j\rangle=1/12$（$i\ne j$）。利用 $\sum_i\mathbf r_i=0$ 和 $|\mathbf r_i|^2=s^2/3$，得 $I=Ss^2/12$。因此

$$
\boxed{v=\sqrt{\frac35}\,c_t.}
$$

### 窄矩形截面

设截面宽为 $d$、厚为 $h$，且 $h\ll d$。取 $y$ 沿厚度方向。离两条短边较远时，截面近似为无限宽的条带，$\psi$ 只依赖 $y$。由 $\psi''=-2$ 和 $\psi(\pm h/2)=0$ 得 $\psi=h^2/4-y^2$。短边处为满足 $\psi=0$ 所需的修正满足拉普拉斯方程，沿厚度方向的最低波数为 $\pi/h$，故修正在离短边约几个 $h$ 的范围内衰减。于是主阶结果为

$$
J\simeq 2d\int_{-h/2}^{h/2}
\left(\frac{h^2}{4}-y^2\right)\mathrm dy
=\frac{dh^3}{3},\qquad
I=\frac{dh(d^2+h^2)}{12}\simeq\frac{d^3h}{12}.
$$

所以

$$
\boxed{v\simeq 2\frac{h}{d}\,c_t\qquad(h/d\ll1).}
$$

中英材料末句的严格不等式应限于非圆椭圆、等边三角形和上述窄矩形。圆截面的结果恰为 $c_t$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For a circular cross-section of radius $R$ , the moment of inertia is $I = \frac{1}{2}\pi R^4$ ; $C$ is given in §16, Problem 1, and we find the velocity to be $\sqrt{(\mu/\rho)}$ , which is the same as the velocity $c_t$ .

Similarly (using the results of §16, Problems 2 to 4), we find for a rod of elliptical cross-section the velocity $[2ab / (a^2 + b^2)]\sqrt{(\mu/\rho)}$ , for one with an equilateral triangular cross-section $\sqrt{(3\mu/5\rho)}$ , and for one which is a long rectangular plate $(2h/d)\sqrt{(\mu/\rho)}$ . All these are less than $c_t$ .

---
