## 题面

> [中文第 2 卷 · §56 · 第 2 题 · 原书 PDF 第 171 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s56-problems.tex) / [英文第 2 卷 · §56 · 第 2 题 · 原书 PDF 第 152 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s56-problems.tex)

求带电粒子磁透镜的焦距。透镜由一段长为 $l$ 的纵向均匀磁场构成，见图8。可将它看成长螺线管的理想化模型，忽略两端附近磁场偏离均匀分布的区域宽度。采用高斯单位制。

![原书图 8](<../../../../ConvertedLatex(CN)/02The Classical Theory of Fields/images/p0171-0169.jpg>)

## 解答

### 解题思路

磁场保持粒子的动量大小 $p$ 不变，但会使近轴粒子绕轴转动，并改变束宽。用随粒子束转动的横向坐标可以把透镜内的运动化为简谐运动，再由入射和出射斜率求出带符号的焦距。

### 近轴运动与透镜的传递关系

取光轴为 $x$ 轴，粒子沿 $x$ 增大的方向运动。透镜占据 $0<x<l$，轴上磁场在此区间为 $H$，外部为零。设粒子电荷为 $e$，质量为 $m$，总能量为 $\mathcal E$。磁力不做功，故机械动量的大小

$$
p=\sqrt{\frac{\mathcal E^2}{c^2}-m^2c^2}
$$

为常量，且近轴时 $p_x\simeq p$。设轴上的磁场为 $H(x)$，离轴距离为 $r$。轴对称性和 $\nabla\cdot\boldsymbol H=0$ 给出近轴径向场 $H_r=-rH'(x)/2$。把端部过渡区取为很薄时，仍须保留这个径向场对粒子斜率的作用。

令 $w=y+\mathrm{i}z$，$\kappa(x)=eH(x)/(2cp)$，撇号表示对 $x$ 求导。由洛伦兹力方程 $\mathrm{d}\boldsymbol p/\mathrm{d}t=(e/c)\boldsymbol v\times\boldsymbol H$，保留横向位移和斜率的一阶项，得

$$
w''=-2\mathrm{i}\kappa(x)w'-\mathrm{i}\kappa'(x)w.
$$

第一项来自纵向磁场对横向速度的作用，第二项来自端部径向磁场对纵向速度的作用。令 $w=\mathrm{e}^{-\mathrm{i}\psi}W$，其中 $\psi'=\kappa(x)$，则

$$
w''=\mathrm{e}^{-\mathrm{i}\psi}
\bigl(W''-2\mathrm{i}\kappa W'-\mathrm{i}\kappa'W-\kappa^2W\bigr),
\qquad
W''+\kappa(x)^2W=0.
$$

因此在薄边界极限下，$W$ 和 $W'$ 都连续。透镜内 $\kappa=eH/(2cp)$ 为常量，记 $\eta=\kappa l$，则简谐运动给出

$$
\begin{pmatrix}W(l)\\ W'(l)\end{pmatrix}
=
\begin{pmatrix}
\cos\eta & \sin\eta/\kappa\\
-\kappa\sin\eta & \cos\eta
\end{pmatrix}
\begin{pmatrix}W(0)\\ W'(0)\end{pmatrix}.
$$

透镜外 $W''=0$，可将出射光线沿直线延伸到像点。固定出射截面上，实验室坐标还要乘以共同的旋转因子 $\mathrm{e}^{-\mathrm{i}\eta}$，轴上焦点的位置因此保持不变。

### 焦点位置与焦距的符号

将传递矩阵记为 $\begin{pmatrix}a&b\\d&a\end{pmatrix}$，其中 $d=-\kappa\sin\eta$，且 $a^2-bd=1$。设轴上物点的坐标为 $x_1$，像点的坐标为 $x_2$，两者均以透镜入口为原点。对于一个从 $x_1<0$ 出发的物点，入口处 $W'(0)=-W(0)/x_1$。代入传递关系，并在像点令 $W(l)+(x_2-l)W'(l)=0$，得

$$
x_2=l-\frac{ax_1-b}{dx_1-a}.
$$

分母为零时出射束平行，给出前焦点 $x_{\mathrm F}$。令 $x_1\to-\infty$，给出后焦点 $x_{\mathrm F}'$。当 $d\ne0$ 时，

$$
x_{\mathrm F}=\frac{a}{d}=-\frac{\cot\eta}{\kappa},
\qquad
x_{\mathrm F}'=l-\frac{a}{d}=l+\frac{\cot\eta}{\kappa}.
$$

利用 $a^2-bd=1$，可将成像关系化为

$$
(x_1-x_{\mathrm F})(x_2-x_{\mathrm F}')=-\frac{1}{d^2}.
$$

为确定焦距的符号，考察随束转动的坐标中的横向放大率。从物面到像面的传递矩阵左上元为 $a+(x_2-l)d$，故

$$
m_\perp=a+(x_2-l)d=-\frac{1}{d(x_1-x_{\mathrm F})}.
$$

与牛顿形式 $m_\perp=f/(x_1-x_{\mathrm F})$ 比较，得到

$$
\boxed{f=-\frac1d
=\frac{2cp}{eH\,\sin\!\left(\dfrac{eHl}{2cp}\right)}}.
$$

若将成像关系记为 $(x_1-g)(x_2+h)=-f^2$，以同一个入口原点计量 $x_1,x_2$ 时，应取 $g=-\cot\eta/\kappa$、$h=g-l$。给出的中文材料中 $h$ 的 $l$ 项符号和英文材料中 $g$ 的符号各有一处与此不符。直接把平行入射条件 $W'(0)=0$ 代入，可得 $W(l)=W(0)\cos\eta$、$W'(l)=-\kappa W(0)\sin\eta$，从而核对出后焦点是 $l+\cot\eta/\kappa$。

在弱场或短透镜极限 $|\kappa l|\ll1$ 下，$f\simeq 1/(\kappa^2 l)>0$。反转磁场或电荷的符号只会反转束的旋转方向，焦距保持不变。当 $\kappa\sin(\kappa l)=0$ 时，系统无焦。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The kinetic energy of the particle is conserved during its motion in a magnetic field; therefore the Hamilton-Jacobi equation for the reduced action $S_0(\mathbf{r})$ (where the total action is $S = -\mathcal{E}t + S_0$ ) is

$$
\left(\nabla S _ {0} - \frac {e}{c} \mathbf {A}\right) ^ {2} = p ^ {2},
$$

where

$$
p ^ {2} = \frac {\mathcal {E} ^ {2}}{c ^ {2}} - m ^ {2} c ^ {2} = \text { const. }
$$

Using formula (19.4) for the vector potential of the homogeneous magnetic field, choosing the x axis along the field direction and considering this axis as the optical axis of an axially-symmetric optical system, we get the Hamilton–Jacobi equation in the form:

$$
\left(\frac {\partial S _ {0}}{\partial x}\right) ^ {2} + \left(\frac {\partial S _ {0}}{\partial r}\right) ^ {2} + \frac {e ^ {2}}{4 c ^ {2}} H ^ {2} r ^ {2} = p ^ {2},\tag{1}
$$

where $r$ is the distance from the $x$ axis, and $S_0$ is a function of $x$ and $r$ .

For narrow beams of particles propagating close to the optical axis, the coordinate $r$ is small, so that accordingly we try to find $S_0$ as a power series in $r$ . The first two terms of this series are

$$
S _ {0} = p x + \frac {1}{2} \sigma (x) r ^ {2},\tag{2}
$$

where $\sigma (x)$ satisfies the equation

$$
p \sigma^ {\prime} (x) + \sigma^ {2} + \frac {e ^ {2}}{4 c ^ {2}} H ^ {2} = 0.\tag{3}
$$

In region 1 in front of the lens, we have:

$$
\sigma^ {(1)} = \frac {p}{x - x _ {1}},
$$

where $x_{1} < 0$ is a constant. This solution corresponds to a free beam of particles, emerging along straight line rays from the point $x = x_{1}$ on the optical axis in region 1. In fact, the action function

for the free motion of a particle with a momentum $p$ in a direction out from the point $x = x_{1}$

$$
S _ {0} = p \sqrt {r ^ {2} + (x - x _ {1}) ^ {2}} \cong p (x - x _ {1}) + \frac {p r ^ {2}}{2 (x - x _ {1})}.
$$

Similarly, in region 2 behind the lens we write:

$$
\sigma^ {(2)} = \frac {p}{x - x _ {2}},
$$

where the constant $x_{2}$ is the coordinate of the image of the point $x_{1}$ .

In region 3 inside the lens, the solution of equation (3) is obtained by separation of variables, and gives:

$$
\sigma^ {(3)} = \frac {e H}{2 c} \cot \left(\frac {e H}{2 c p} x + C\right),
$$

where $C$ is an arbitrary constant.

The constant C and $x_{2}$ (for given $x_{1}$ ) are determined by the requirements of continuity of $\sigma(x)$ for x = 0 and x = l:

$$
- \frac {p}{x _ {1}} = \frac {e H}{2 c} \cot C, \quad \frac {p}{l - x _ {2}} = \frac {e H}{2 c} \cot \left(\frac {e H}{2 c p} l + C\right).
$$

Eliminating the constant C from these equations, we find:

where†

$$
(x _ {1} - g) (x _ {2} + h) = - f ^ {2},
$$

$$
\begin{array}{c} g = \frac {2 c p}{e H} \cot \frac {e H l}{2 c p}, \qquad h = g - l, \\ f = \frac {2 c p}{e H \sin \frac {e H l}{2 c p}}. \end{array}
$$

† The value of f is given with the correct sign. However, to show this requires additional investigation.

Original footnotes

† This might be the field inside a long solenoid, when we neglect the disturbance of the homogeneity of the field near the ends of the solenoid.

[Source: The Classical Theory of Fields, §56, Problem 2, English PDF pp. 152–153.]

---
