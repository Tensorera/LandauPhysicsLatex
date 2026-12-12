## 题面

> [中文第 6 卷 · §20 · 第 3 题 · 原书 PDF 第 89 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s20-problems.tex) / [英文第 6 卷 · §20 · 第 3 题 · 原书 PDF 第 78 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s20-problems.tex)

两个直径均为 $R$ 的平行平面圆盘上下相对，相距很近，盘间充满黏性流体。两盘以恒定的相对速度 $u$ 互相靠近，把流体从盘间挤出。求圆盘受到的阻力（O. 雷诺）。

## 解答

### 解题思路

薄间隙中的径向流速由沿间隙厚度方向的黏性剪切决定。把连续性方程沿厚度积分，就能把两盘靠近所排出的体积与径向流量联系起来，进而求出压强和阻力。

### 薄层方程与径向速度

按中文题面，记圆盘半径为 $a=R/2$，瞬时间距为 $h$，其中 $h\ll a$。取下盘静止的参考系，以其中心为柱坐标原点，$z$ 轴垂直盘面向上。上盘位于 $z=h$，其速度为 $-u\boldsymbol e_z$。令 $\eta$ 为动力黏度、$p_0$ 为盘缘外界压强。

轴对称薄层内，径向速度沿厚度方向变化最快。在低雷诺数的润滑近似下，保留径向动量方程中的跨层黏性项，压强在厚度方向近似不变。方程为

$$
\eta\frac{\partial^2v_r}{\partial z^2}=\frac{\mathrm dp}{\mathrm dr},
\qquad
\frac{\partial p}{\partial z}=0,
\qquad
\frac{1}{r}\frac{\partial(rv_r)}{\partial r}+\frac{\partial v_z}{\partial z}=0.
$$

无滑移和无穿透条件给出

$$
v_r(r,0)=v_r(r,h)=0,\qquad
v_z(r,0)=0,\quad v_z(r,h)=-u,
\qquad p(a)=p_0.
$$

将径向动量方程沿 $z$ 积分两次，并使用两个盘面上的径向速度条件，得到

$$
v_r(r,z)=\frac{1}{2\eta}\frac{\mathrm dp}{\mathrm dr}\,z(z-h).
$$

### 压强分布和圆盘阻力

沿厚度对连续性方程积分。记 $q(r)=\int_0^h v_r(r,z)\,\mathrm dz$，即半径为 $r$ 处每单位圆周长度的体积流量，则

$$
\frac{1}{r}\frac{\mathrm d(rq)}{\mathrm dr}=u,
\qquad
q(r)=-\frac{h^3}{12\eta}\frac{\mathrm dp}{\mathrm dr}.
$$

第一式积分后，圆心处的正则性要求 $rq\to 0$，所以 $q=ur/2$。这也等价于半径 $r$ 的圆周每秒排出体积 $2\pi r q=\pi r^2u$。代入第二式并使用盘缘压强条件，得到

$$
\frac{\mathrm dp}{\mathrm dr}=-\frac{6\eta u}{h^3}r,
\qquad
p(r)=p_0+\frac{3\eta u}{h^3}(a^2-r^2).
$$

盘间压强高于外界，因而两盘受到方向相反、阻碍靠近的法向力。薄层近似下，法向阻力的主项来自超压。对任一圆盘积分得

$$
F=2\pi\int_0^a (p-p_0)r\,\mathrm dr
=\frac{6\pi\eta u}{h^3}
\left[\frac{a^2r^2}{2}-\frac{r^4}{4}\right]_0^a
=\frac{3\pi\eta u a^4}{2h^3}.
$$

中文题面称 $R$ 为直径，英文题面及推导中的盘缘条件 $r=R$ 则把 $R$ 用作半径。按中文题面的直径记号，

$$
\boxed{F=\frac{3\pi\eta u R^4}{32h^3}}.
$$

若采用英文的半径记号，结果为 $F=3\pi\eta u R^4/(2h^3)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take cylindrical polar coordinates, with the origin at the centre of the lower disk, which we suppose fixed. The flow is axially symmetric and, since the fluid layer is thin, predominantly radial: $v_{z} \ll v_{r}$ , and also $\partial v_{r}/\partial r \ll \partial v_{r}/\partial z$ . Hence the equations of motion become

$$
\eta \frac {\partial^ {2} v _ {r}}{\partial z ^ {2}} = \frac {\partial p}{\partial r}, \quad \frac {\partial p}{\partial z} = 0,\tag{1}
$$

$$
\frac {1}{r} \frac {\partial (r v _ {r})}{\partial r} + \frac {\partial v _ {z}}{\partial z} = 0,\tag{2}
$$

with the boundary conditions

$$
\begin{array}{l l} \text { at } z = 0: & v _ {r} = v _ {z} = 0; \\ \text { at } z = h: & v _ {r} = 0, \quad v _ {z} = - u; \\ \text { at } r = R: & p = p _ {0}, \end{array}
$$

<!-- Source PDF p. 79 -->

where h is the distance between the disks, and $p_{0}$ the external pressure. From equations (1) we find

$$
v _ {r} = \frac {1}{2 \eta} \frac {\mathrm{d} p}{\mathrm{d} r} z (z - h).
$$

Integrating equation (2) with respect to z, we obtain

$$
u = \frac {1}{r} \frac {\mathrm{d}}{\mathrm{d} r} \int_ {0} ^ {h} r v _ {r} \mathrm{d} z = - \frac {h ^ {3}}{1 2 \eta r} \frac {\mathrm{d}}{\mathrm{d} r} \left(r \frac {\mathrm{d} p}{\mathrm{d} r}\right),
$$

whence

$$
p = p _ {0} + \frac {3 \eta u}{h ^ {3}} (R ^ {2} - r ^ {2}).
$$

The total resistance to the moving disk is

$$
F = 3 \pi \eta u R ^ {4} / 2 h ^ {3}.
$$

---
