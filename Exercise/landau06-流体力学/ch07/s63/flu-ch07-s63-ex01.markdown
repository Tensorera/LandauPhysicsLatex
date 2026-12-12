## 题面

> [中文第 6 卷 · §63 · 第 1 题 · 原书 PDF 第 293 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch07-ex-s63-problems.tex) / [英文第 6 卷 · §63 · 第 1 题 · 原书 PDF 第 261 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch07-ex-s63-problems.tex)

两个容器由一条又深又长的槽道相连。槽道的两侧壁是平行平面，槽宽为 $a$，槽长为 $l$。容器和槽道中的液面均被吸附膜覆盖，两个容器中膜物质的表面浓度分别为 $\gamma_1$ 和 $\gamma_2$。浓度差使槽道中的液体在表面附近流动。求这种流动每单位时间输运的吸附膜物质量。

## 解答

### 解题思路

浓度差通过表面张力梯度在液面施加切向应力。先由这个应力求出液面的速度分布，再沿槽宽积分得到膜物质通量，最后利用定常通量沿槽不变把结果写成两端浓度的函数。

### 由表面应力求槽内速度

取 $x$ 轴沿槽道从容器 2 指向容器 1，侧壁为 $y=0,a$，液面为 $z=0$，液体在 $z<0$。设 $\eta$ 为液体的动力黏度，$\alpha=\alpha(\gamma)$ 为膜浓度 $\gamma$ 下的表面张力。按长槽近似，忽略端部效应和沿槽方向的黏性扩散，取各截面上的 $\gamma$ 为只随 $x$ 缓变的量。无沿槽压强梯度时，主导速度分量 $v$ 沿 $x$ 方向，满足

$$
\partial_y^2v+\partial_z^2v=0,
\qquad
v(x,0,z)=v(x,a,z)=0,
\qquad
v\to0\quad(z\to-\infty).
$$

在液面上，表面张力梯度给出切向应力，故 $\eta\,\partial_z v|_{z=0}=\mathrm d\alpha/\mathrm dx$。记 $G(x)=\mathrm d\alpha/\mathrm dx$。满足侧壁条件和深处衰减条件的分离变量解可展开为

$$
v=\sum_{m=1}^{\infty}C_m(x)e^{m\pi z/a}\sin\frac{m\pi y}{a}.
$$

液面上的 $G$ 在 $0<y<a$ 内为常数。它的第 $m$ 个正弦系数为

$$
\frac{2}{a}\int_0^a G\sin\frac{m\pi y}{a}\,\mathrm dy
=\frac{2G}{m\pi}\bigl(1-(-1)^m\bigr).
$$

所以只有奇数模态存在。由于每一模态在 $z=0$ 处求 $z$ 导数会乘上 $m\pi/a$，速度分布为

$$
v(x,y,z)=\frac{4aG(x)}{\eta\pi^2}
\sum_{n=0}^{\infty}
\frac{e^{(2n+1)\pi z/a}\sin\bigl((2n+1)\pi y/a\bigr)}{(2n+1)^2}.
$$

### 由定常输运求通量

膜物质由液面速度输运。忽略沿槽方向的表面扩散，带符号的输运率为

$$
Q=\int_0^a\gamma\,v(x,y,0)\,\mathrm dy
=\frac{8a^2}{\eta\pi^3}
\left(\sum_{n=0}^{\infty}\frac{1}{(2n+1)^3}\right)
\gamma\frac{\mathrm d\alpha}{\mathrm dx}.
$$

这里用到了奇数模态的正弦函数在槽宽上的积分 $2a/((2n+1)\pi)$。定常且槽内膜物质无源汇时，$Q$ 沿槽不变，故 $\gamma\,\mathrm d\alpha/\mathrm dx$ 也是常数。将它沿槽取平均，并记 $\alpha_i=\alpha(\gamma_i)$，得到

$$
\gamma\frac{\mathrm d\alpha}{\mathrm dx}
=\frac{1}{l}\int_0^l\gamma(x)\frac{\mathrm d\alpha}{\mathrm dx}\,\mathrm dx
=\frac{1}{l}\int_{\alpha_2}^{\alpha_1}\gamma\,\mathrm d\alpha.
$$

若用浓度作为积分变量，最后的积分也可写成 $\int_{\gamma_2}^{\gamma_1}\gamma\,(\mathrm d\alpha/\mathrm d\gamma)\,\mathrm d\gamma$。因此

$$
\boxed{
Q=\frac{8a^2}{\eta l\pi^3}
\left(\sum_{n=0}^{\infty}\frac{1}{(2n+1)^3}\right)
\int_{\alpha_2}^{\alpha_1}\gamma\,\mathrm d\alpha
\simeq 0.27\,\frac{a^2}{\eta l}
\int_{\alpha_2}^{\alpha_1}\gamma\,\mathrm d\alpha
}.
$$

当 $\alpha_1>\alpha_2$ 时，膜物质从容器 2 向容器 1 输运，即流向表面张力较大的一端。数值式中的平方因子是槽宽的平方 $a^2$，它来自速度分布和槽宽积分各提供的一个 $a$。中文材料中的 $\alpha^2$ 与此推导及通量的量纲均不符。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the plane of one wall of the channel as the $xz$ -plane, and the surface of the liquid as the $xy$ -plane, so that the $x$ -axis is along the channel; the liquid is in the region $z < 0$ . There is no pressure gradient, so that the equation of steady flow is (cf. §17)

$$
\frac {\partial^ {2} v}{\partial y ^ {2}} + \frac {\partial^ {2} v}{\partial z ^ {2}} = 0,\tag{1}
$$

where v is the liquid velocity, which is evidently in the x-direction. There is a concentration gradient dy/dx along the channel. At the surface of the liquid in the channel we have the boundary condition

$$
\eta \partial v / \partial z = d \alpha / d x \quad \text { for } \quad z = 0.\tag{2}
$$

At the channel walls the liquid must be at rest, i.e.

$$
v = 0 \quad \text { for } \quad y = 0 \quad \text { and } \quad y = a.\tag{3}
$$

The channel depth is supposed infinite, and so

$$
v = 0 \quad \text { for } \quad z \to - \infty .\tag{4}
$$

Particular solutions of equation (1) which satisfy the conditions (3) and (4) are

$$
v _ {n} = \text { constant } \times \exp [ (2 n + 1) \pi z / a ] \sin (2 n + 1) \pi y / a,
$$

with $n$ integral. The condition (2) is satisfied by the sum

$$
v = \frac {4 a}{\eta \pi^ {2}} \frac {\mathrm{d} \alpha}{\mathrm{d} x} \sum_ {n = 0} ^ {\infty} \frac {\exp [ (2 n + 1) \pi z / a ] \sin (2 n + 1) \pi y / a}{(2 n + 1) ^ {2}}.
$$

The amount of film material transferred per unit time is

$$
Q = \int_ {0} ^ {a} \gamma [ v ] _ {z = 0} d y = \frac {8 a ^ {2}}{\eta \pi^ {3}} \left(\sum_ {n = 0} ^ {\infty} \frac {1}{(2 n + 1) ^ {3}}\right) \gamma \frac {d \alpha}{d x},
$$

the motion being in the direction of $\alpha$ increasing. The value of $Q$ must obviously be constant along the channel. Hence we can write

$$
\gamma \frac {\mathrm{d} \alpha}{\mathrm{d} x} = \text { constant } \equiv \frac {1}{l} \int_ {0} ^ {l} \gamma \frac {\mathrm{d} \alpha}{\mathrm{d} x} \mathrm{d} x = \frac {1}{l} \int_ {\alpha_ {2}} ^ {\alpha_ {1}} \gamma \mathrm{d} \alpha ,
$$

where $\alpha_{1} = \alpha (\gamma_{1}),\alpha_{2} = \alpha (\gamma_{2})$ , and we assume that $\alpha_{1} > \alpha_{2}$ . Thus we have finally

$$
Q = \frac {8 a ^ {2}}{\eta l \pi^ {3}} \left(\sum_ {n = 0} ^ {\infty} \frac {1}{(2 n + 1) ^ {3}}\right) \int_ {\alpha_ {2}} ^ {\alpha_ {1}} \gamma d \alpha = 0. 2 7 \frac {a ^ {2}}{\eta l} \int_ {\alpha_ {2}} ^ {\alpha_ {1}} \gamma d \alpha .
$$

---
