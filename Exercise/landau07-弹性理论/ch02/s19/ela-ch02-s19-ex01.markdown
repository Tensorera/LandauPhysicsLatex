## 题面

> [中文第 7 卷 · §19 · 第 1 题 · 原书 PDF 第 96 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex) / [英文第 7 卷 · §19 · 第 1 题 · 原书 PDF 第 95 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex)

一根圆截面弹性杆在集中力作用下，在一个平面内发生大挠度弯曲。把确定杆形状的问题化为积分。

## 解答

### 解题思路

在相邻集中力作用点之间，内力为常向量。用中心线的切线角描述姿态，把弯矩平衡化为切线角的二阶方程，再乘以角度对弧长的导数，得到可直接分离变量的第一积分。

### 杆段的平衡方程与第一积分

在细杆近似下忽略轴向伸长和剪切变形，但保留有限转角。取弯曲平面为 $xy$ 平面，$l$ 为中心线弧长，$E$ 为杨氏模量，$I$ 为截面对弯曲轴的面积二次矩，记 $B=EI$。在两个相邻集中力作用点之间，内力 $\mathbf F$ 为常向量。取 $y$ 轴沿它的方向，记 $F=|\mathbf F|$，用从 $+y$ 朝 $+x$ 量取的角 $\theta$ 表示切线方向，则

$$
\mathbf t=(\sin\theta,\cos\theta,0),\qquad
\frac{\mathrm dx}{\mathrm dl}=\sin\theta,\qquad
\frac{\mathrm dy}{\mathrm dl}=\cos\theta.
$$

在右手坐标系中，$\mathbf t\times\mathbf t'=-\theta'\mathbf e_z$，其中撇号表示对 $l$ 求导。内弯矩为 $\mathbf M=-B\theta'\mathbf e_z$，弯矩平衡为 $\mathbf M'+\mathbf t\times\mathbf F=0$，因此

$$
B\theta''-F\sin\theta=0.
$$

乘以 $\theta'$ 并积分得

$$
\frac{B}{2}(\theta')^2+F\cos\theta=c_1.
$$

若把朝 $-z$ 的弯矩分量定义为有符号的标量弯矩，则 $M=B\theta'$，弯矩大小为 $B|\theta'|$。

### 弧长与中心线坐标的积分

在 $\theta$ 单调的一段上，从参考点 $(l_*,x_*,y_*)$ 及其切线角 $\theta_*$ 起积分。令 $\eta=\operatorname{sgn}(\theta')$，则

$$
l-l_*=\eta\sqrt{\frac B2}\int_{\theta_*}^{\theta}
\frac{\mathrm dt}{\sqrt{c_1-F\cos t}}.
$$

将 $\mathrm dl/\mathrm d\theta$ 代入 $\mathrm dx/\mathrm dl=\sin\theta$ 和 $\mathrm dy/\mathrm dl=\cos\theta$。当 $F\ne0$ 时，利用 $\mathrm d(c_1-F\cos t)=F\sin t\,\mathrm dt$ 可直接求得

$$
\begin{aligned}
x-x_*&=\eta\frac{\sqrt{2B}}{F}
\left[\sqrt{c_1-F\cos\theta}-\sqrt{c_1-F\cos\theta_*}\right],\\
y-y_*&=\eta\sqrt{\frac B2}\int_{\theta_*}^{\theta}
\frac{\cos t\,\mathrm dt}{\sqrt{c_1-F\cos t}}.
\end{aligned}
$$

这些积分给出中心线的参数式，弧长和纵坐标一般可用椭圆积分表示。若切线角在某处达到转折值，应在转折点两侧分别选择与 $\theta'$ 一致的符号。恒定切线角的平衡解满足 $F\sin\theta=0$。若某段 $F=0$，则由 $B\theta''=0$ 直接得到常曲率，中心线为直线或圆弧。各段的积分常数由端部条件以及集中力作用点处的位置、切线和弯矩连续条件确定，这里假定作用点无附加集中力偶。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let us consider a portion of the rod lying between points where the forces are applied; on such a portion $\mathbf{F}$ is constant. We take the plane of the bent rod as the $xy$ -plane, with the $y$ -axis parallel to the force $\mathbf{F}$ , and introduce the angle $\theta$ between the tangent to the rod and the $y$ -axis. Then $\mathrm{d}x / \mathrm{d}l = \sin \theta$ , $\mathrm{d}y / \mathrm{d}l = \cos \theta$ , where $x, y$ are the co-ordinates of a point on the rod. Expanding the vector products in (19.10), we obtain the following equation for $\theta$ as a function of the arc length $l: E I d^{2} \theta / d l^{2} - F \sin \theta = 0$ . A first integration gives $\frac{1}{2} E I (\mathrm{d}\theta / \mathrm{d}l)^{2} + F \cos \theta = c_{1}$ , and

$$
l = \pm \sqrt {\left(\frac {1}{2} E I\right)} \int \frac {\mathrm{d} \theta}{\sqrt {\left(c _ {1} - F \cos \theta\right)}} + c _ {2}.\tag{1}
$$

The function $\theta(l)$ can be obtained in terms of elliptic functions. The co-ordinates

$$
x = \int \sin \theta d l, \quad y = \int \cos \theta d l
$$

are

$$
x = \pm \sqrt {[ 2 E I (c _ {1} - F \cos \theta) / F ^ {2} ]} + \text { constant },
$$

$$
y = \pm \sqrt {\left(\frac {1}{2} E I\right)} \int \frac {\cos \theta d \theta}{\sqrt {\left(c _ {1} - F \cos \theta\right)}} + \text { constant }.\tag{2}
$$

The moment M (19.9) is parallel to the z-axis, and its magnitude is $M = EI \, d\theta / dl$ .

---
