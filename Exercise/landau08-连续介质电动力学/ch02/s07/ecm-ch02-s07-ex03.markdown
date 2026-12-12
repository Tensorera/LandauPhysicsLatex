## 题面

> [中文第 8 卷 · §7 · 第 3 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s07-problems.tex) / [英文第 8 卷 · §7 · 第 3 题 · 原书 PDF 第 52 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s07-problems.tex)

在介电常量为 $\varepsilon_1$ 的均匀介质中，一根带电的无限长直导线与半径为 $a$、介电常量为 $\varepsilon_2$ 的无限长圆柱平行，导线和圆柱轴的距离为 $b>a$。求两种介质中的电场。采用高斯单位制，界面上没有自由面电荷。图 12 是垂直于轴线的截面，实际导线通过 $O$，圆柱轴通过圆心 $O'$。

原题脚注指出，点电荷靠近介电球的类似问题一般不能用有限形式解出。

## 解答

### 解题思路

对数势的大小由到线电荷的距离决定。先在圆内找一个反演点，使它和实际导线到圆周各点的距离保持固定比例；再在圆心放入第二条虚导线，使外场在远处保留实际导线的总自由线电荷。

### 反演点的几何关系

记实际导线的单位长度电荷为 $e$。在射线 $O'O$ 上取点 $A$，令 $O'A=d=a^2/b$，所以 $A$ 在圆内。以 $O'$ 为原点，观察点的极坐标为 $(s,\theta)$，$\theta=0$ 指向 $O$。设观察点到 $O,A$ 的距离分别为 $r,r'$。在 $s=a$ 处，

$$
r^2=a^2+b^2-2ab\cos\theta,\qquad
r'^2=a^2+d^2-2ad\cos\theta=\frac{a^2}{b^2}r^2.
$$

因此沿圆周有 $\ln r'=\ln r+\ln(a/b)$。匹配法向电位移还需要法向导数的关系。先保留变量 $s$ 再求导，有

$$
\left.\partial_s\ln r\right|_a=\frac{a-b\cos\theta}{r^2},\qquad
\left.\partial_s\ln r'\right|_a=\frac{a-d\cos\theta}{r'^2}
=\frac1a-\left.\partial_s\ln r\right|_a.
$$

### 确定虚导线并求场

设外部电势由通过 $O,A,O'$ 的三条导线产生，单位长度电荷依次为 $e,e',-e'$。两条虚导线在圆内，且总电荷为零，满足远处高斯定律所要求的总自由线电荷 $e$。设圆内电势由通过 $O$ 的虚导线 $e''$ 产生。于是

$$
\begin{aligned}
\varphi_1
&=-\frac{2}{\varepsilon_1}
\left[e\ln\frac r a+e'\ln\frac{r'}a-e'\ln\frac s a\right]+c_1,\\
\varphi_2
&=-\frac{2e''}{\varepsilon_2}\ln\frac r a+c_2.
\end{aligned}
$$

沿圆周，$\ln(r'/a)$ 与 $\ln(r/a)$ 只相差一个常数，且 $\ln(s/a)=0$。因此电势的角向变化一致，要求 $(e+e')/\varepsilon_1=e''/\varepsilon_2$，余下的常数差由 $c_1,c_2$ 吸收。法向电位移为 $D_s=-\varepsilon\partial_s\varphi$。利用上面的导数恒等式，圆外一侧为 $2(e-e')\partial_s\ln r$，圆内一侧为 $2e''\partial_s\ln r$。从而

$$
e-e'=e'',\qquad
e'=e\frac{\varepsilon_1-\varepsilon_2}{\varepsilon_1+\varepsilon_2},
\qquad
e''=\frac{2\varepsilon_2e}{\varepsilon_1+\varepsilon_2}.
$$

记 $\mathbf R_O,\mathbf R_A,\mathbf R_{O'}$ 为从相应点指向观察点的横向位移，则

$$
\boxed{
\begin{aligned}
\mathbf E_1&=\frac{2}{\varepsilon_1}
\left(e\frac{\mathbf R_O}{r^2}
+e'\frac{\mathbf R_A}{r'^2}
-e'\frac{\mathbf R_{O'}}{s^2}\right),\\
\mathbf E_2&=\frac{2e''}{\varepsilon_2}\frac{\mathbf R_O}{r^2}.
\end{aligned}}
$$

### 导线所受的力和平面极限

在 $O$ 点，两条虚导线产生的电场都沿 $O'O$ 所在直线。以从圆柱轴指向导线为正，扣除自场后，单位长度上的力为

$$
\begin{aligned}
F&=\frac{2ee'}{\varepsilon_1}\left(\frac{1}{b-a^2/b}-\frac1b\right)\\
&=\boxed{\frac{2e^2(\varepsilon_1-\varepsilon_2)a^2}
{\varepsilon_1(\varepsilon_1+\varepsilon_2)b(b^2-a^2)}}.
\end{aligned}
$$

当 $a,b\to\infty$ 且 $b-a\to h$ 时，$b^2-a^2=(b-a)(b+a)$，上式趋于 $e^2(\varepsilon_1-\varepsilon_2)/[\varepsilon_1(\varepsilon_1+\varepsilon_2)h]$。材料末句所指的平面极限对应本节第 2 题的平面与线电荷问题，第 1 题的源是点电荷。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek the field in medium 1 as that produced in a homogeneous dielectric (with $\varepsilon_1$ ) by the actual wire (passing through $O$ in Fig. 12), with charge $e$ per unit length, and two fictitious wires with charges $e'$ and $-e'$ per unit length, passing through $A$ and $O'$ respectively. The point $A$ is at a distance $a^2 / b$ from the axis of the cylinder. Then, for all points on the circumference, the distances $r$ and $r'$ from $O$ and $A$ are in a constant ratio $r' / r = a / b$ , and so it is possible to satisfy the boundary conditions on this circumference. In medium 2 we seek the field as that produced in a homogeneous medium (with $\varepsilon_2$ ) by a fictitious charge $e''$ on the wire passing through $O$ .

The boundary conditions on the surface of separation are conveniently formulated in terms of the potential $\phi$ ( $\mathbf{E} = -\text{grad}\phi$ ) and the vector potential A (cf. §3), defined by $\mathbf{D} = \text{curl}\mathbf{A}$ (in accordance with the equation div $\mathbf{D} = 0$ ). In a two-dimensional problem, A is in the $z$ -direction (perpendicular to the plane of the figure). The conditions of continuity for the tangential components of E and the normal component of D are equivalent to $\phi_1 = \phi_2$ , $A_1 = A_2$ .

For the field of a charged wire we have in polar coordinates $r$ , $\theta$ the equation $\phi = -(2e / \varepsilon)\log r + \text{constant}$ , $A = 2e\theta + \text{constant}$ ; cf. (3.18). Hence the boundary conditions are

$$
\begin{array}{c} \frac {2}{\varepsilon_ {1}} (- e \log r - e ^ {\prime} \log r ^ {\prime} + e ^ {\prime} \log a) = - \frac {2 e ^ {\prime \prime}}{\varepsilon_ {2}} \log r + \text { constant }, \\ 2 [ e \theta + e ^ {\prime} \theta^ {\prime} - e ^ {\prime} (\theta + \theta^ {\prime}) ] = 2 e ^ {\prime \prime} \theta , \end{array}
$$

<!-- Source figure: PDF p. 52, v08_0001_0160, block 809, bbox [250, 709, 760, 904] -->
FIG. 12

<!-- Source PDF p. 53 -->

where the angles are as shown in Fig. 12, and we have used the fact that $OO'B$ and $BO'A$ are similar triangles. Hence $\varepsilon_2(e + e') = \varepsilon_1e'', e - e' = e''$ , and the expressions for $e'$ and $e''$ are again formulae (1) of Problem 1.

The force acting on unit length of the charged wire is parallel to $OO'$ , and is

$$
F = e E = \frac {2 e e ^ {\prime}}{\varepsilon_ {1}} \left(\frac {1}{O A} - \frac {1}{O O ^ {\prime}}\right) = \frac {2 e ^ {2} (\varepsilon_ {1} - \varepsilon_ {2}) a ^ {2}}{\varepsilon_ {1} (\varepsilon_ {1} + \varepsilon_ {2}) b (b ^ {2} - a ^ {2})};
$$

$F > 0$ corresponds to repulsion. In the limit $a, b \to \infty, b - a \to h$ , this gives the result in Problem 1.

<!-- Source footnote, PDF p. 52 -->
† The corresponding problem of a point charge near a dielectric sphere cannot be solved in closed form.

---
