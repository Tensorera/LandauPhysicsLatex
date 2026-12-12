## 题面

> [中文第 6 卷 · §36 · 第 1 题 · 原书 PDF 第 181 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch03-ex-s36-problems.tex) / [英文第 6 卷 · §36 · 第 1 题 · 原书 PDF 第 163 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch03-ex-s36-problems.tex)

求从细管喷入同种静止流体的轴对称湍流射流中，湍流区外的平均速度。采用充分发展区的圆锥模型，湍流区的半张角为 $\alpha$，沿射流轴线的距离为 $x$，圆锥横截面的质量流率满足 $Q=Bx$。流体密度 $\rho$ 为常数。

## 解答

### 解题思路

由 $Q=Bx$ 可知，单位轴向长度的圆锥侧面卷吸同样多的流体，而侧面积随距离成正比。这给出了锥面上法向速度的尺度。用这一尺度构造外区的相似势流，再由上游轴线上的正则性和锥面上的卷吸量确定速度。

### 锥外速度分布

取球坐标 $(r,\theta,\varphi)$，原点在细管出口，极轴沿射流的正向，因而 $x=r\cos\theta$。在无旋流、无方位速度的轴对称射流模型中，$u_\varphi=0$。锥面上每单位 $r$ 的侧面积为 $2\pi r\sin\alpha$，而每单位 $r$ 的卷吸量为 $B\cos\alpha$。因此锥面上的 $u_\theta$ 与 $1/r$ 成正比。在充分发展区的无额外长度尺度近似下，取与这一边界条件相容的外区相似形式

$$
u_r=\frac{F(\theta)}{r},
\qquad
u_\theta=\frac{f(\theta)}{r}.
$$

锥外平均流是势流。旋度的方位分量为零，给出

$$
\frac{\partial u_r}{\partial\theta}
=\frac{\partial(ru_\theta)}{\partial r}=0.
$$

故 $F$ 为常数，写作 $F=-b$。将 $u_r=-b/r$ 代入不可压缩连续性方程，得到

$$
\frac{1}{r^2}\frac{\partial(r^2u_r)}{\partial r}
+\frac{1}{r\sin\theta}\frac{\partial(u_\theta\sin\theta)}{\partial\theta}
=\frac{1}{r^2}\left(-b+\frac{(f\sin\theta)'}{\sin\theta}\right)=0.
$$

这里撇号表示对 $\theta$ 求导。积分得 $f\sin\theta=C-b\cos\theta$。上游轴线 $\theta=\pi$ 属于外区，要求速度有限，故 $C=-b$。于是

$$
u_r=-\frac{b}{r},
\qquad
u_\theta=-\frac{b}{r}\cot\frac{\theta}{2},
\qquad
u_\varphi=0
\qquad(\alpha\leqslant\theta\leqslant\pi).
$$

公式在 $\theta=\pi$ 处按极限取值。形式上的奇点 $\theta=0$ 位于湍流区内。沿射流轴线的速度分量以及速度大小为

$$
u_x=u_r\cos\theta-u_\theta\sin\theta=\frac{b}{r},
\qquad
|\boldsymbol u|=\frac{b}{r\sin(\theta/2)}.
$$

### 由卷吸量确定速度并比较边界与内区

锥面的外法向为 $\boldsymbol e_\theta$。锥面上一条母线长度为 $\mathrm dr$ 的环带对应 $\mathrm dx=\cos\alpha\,\mathrm dr$。穿过环带流入湍流区的质量流率为

$$
\mathrm dQ
=-\rho u_\theta(r,\alpha)\,2\pi r\sin\alpha\,\mathrm dr
=2\pi\rho b(1+\cos\alpha)\,\mathrm dr.
$$

将它与 $\mathrm dQ=B\cos\alpha\,\mathrm dr$ 相等，得

$$
b=\frac{B\cos\alpha}{2\pi\rho(1+\cos\alpha)}.
$$

由于 $b>0$，锥面上的 $u_\theta<0$，流体流向湍流区。速度与正 $x$ 轴的夹角 $\psi$ 满足 $\cos\psi=u_x/|\boldsymbol u|=\sin(\alpha/2)$，故 $\psi=(\pi-\alpha)/2$。

在同一个轴向位置 $x>0$，锥内横截面的半径为 $R=x\tan\alpha$，截面平均轴向速度为 $\bar u_x=B/(\pi\rho x\tan^2\alpha)$。锥面外侧的轴向速度为 $(u_x)_{\mathrm{pot}}=b\cos\alpha/x$，所以

$$
\frac{(u_x)_{\mathrm{pot}}}{\bar u_x}
=\frac{\cos^2\alpha\,\tan^2\alpha}{2(1+\cos\alpha)}
=\frac{1-\cos\alpha}{2}.
$$

当 $\alpha=12^\circ$ 时，锥面外侧的轴向速度约为内区截面平均轴向速度的 $1.1\%$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take spherical polar coordinates $r, \theta, \phi$ , with the polar axis along the axis of the jet, and the origin at its point of emergence. Because the jet is axially symmetrical, the component $u_{\phi}$ of the mean velocity is zero, while $u_{u}$ and $u_{r}$ are functions only of $r$ and $\theta$ . The same arguments as were used in the problem of the laminar jet (§23) show that $u_{0}$ and $u_{r}$ must have the forms $u_{0} = f(\theta)/r$ , $u_{r} = F(\theta)/r$ . Outside the turbulent region we have potential flow, i.e. curl $u = 0$ , so that $\partial u_r/\partial \theta - \partial (ru_0)/\partial r = 0$ . But $ru_{\theta}$ is independent of $r$ , so that $\partial u_r/\partial \theta = (1/r)dF/d\theta = 0$ , whence $F = constant = -b$ , say, or

$$
u _ {r} = - b / r.\tag{1}
$$

From the equation of continuity,

$$
\frac {1}{r ^ {2}} \frac {\partial}{\partial r} (r ^ {2} u _ {r}) + \frac {1}{r \sin \theta} \frac {\partial}{\partial \theta} (u _ {\theta} \sin \theta) = 0,
$$

we then obtain

$$
f = \frac {\text { constant } - b \cos \theta}{\sin \theta}.
$$

The constant of integration must be -b if the velocity is not infinite for $\theta = \pi$ (it does not matter that f is infinite for $\theta = 0$ , since the solution in question refers only to the space outside the turbulent region, whereas $\theta = 0$ lies inside that region). Thus

$$
u _ {\theta} = - \frac {b (1 + \cos \theta)}{r \sin \theta} = - \frac {b}{r} \cot \frac {1}{2} \theta .\tag{2}
$$

The component of the velocity in the direction of the jet $(u_{x})$ and its absolute magnitude are

$$
u _ {x} = \frac {b}{r} = \frac {b \cos \theta}{x}, \quad u = \frac {b}{r \sin \frac {1}{2} \theta}.\tag{3}
$$

The constant b can be related to the constant $B = \beta Q_{0}/a$ in (36.5). Let us consider a segment of the cone formed by the turbulent region, bounded by two infinitely close cross-sections of the cone. The mass of fluid entering this segment per unit time is $dQ = -2\pi r\rho \sin \alpha \cdot u_{0} dr = 2\pi b\rho (1 + \cos \alpha) dr$ , while from formula (36.5) we have $dQ = B dx = B \cos \alpha dr$ . Comparing the two expressions, we obtain

$$
b = \frac {B \cos \alpha}{2 \pi \rho (1 + \cos \alpha)}.\tag{4}
$$

At the boundary of the turbulent region, the velocity u is directed into this region, making an angle $\frac{1}{2}(\pi-\alpha)$ with the positive direction of the x-axis.

<!-- Source PDF p. 164 -->

Let us compare the mean velocity $\bar{u}_x$ inside the turbulent region (defined as $\bar{u}_x = Q / \pi \rho R^2 = B / \pi \rho x\tan^2\alpha$ ) with the velocity $(u_x)_{\mathrm{pot}}$ at the boundary of the region. Taking the first equation (3) with $\theta = \alpha$ , we find

$$
(u _ {x}) _ {\mathrm{pot}} / \bar {u} _ {x} = \frac {1}{2} (1 - \cos \alpha).
$$

For $\alpha = 12^{\circ}$ , this ratio is 0-011, i.e. the velocity at the boundary of the turbulent region is small compared with the mean velocity inside the region.

---
