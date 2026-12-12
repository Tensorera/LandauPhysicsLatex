## 题面

> [中文第 6 卷 · §61 · 第 1 题 · 原书 PDF 第 284 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch07-ex-s61-problems.tex) / [英文第 6 卷 · §61 · 第 1 题 · 原书 PDF 第 254 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch07-ex-s61-problems.tex)

一个液膜张在两个具有公共对称轴的平行圆框之间。图 41 表示液膜的子午截线。求液膜的形状。

## 解答

### 解题思路

在液膜两侧压强相等、忽略液膜自重的模型中，表面能与面积成正比。先在固定圆框的条件下求旋转曲面的面积驻值，再判定有两条悬链面分支时哪条能稳定存在。

### 面积驻值与悬链面

以两圆框的公共轴为 $z$ 轴，记圆框的轴向位置为 $z_1,z_2$，半径为 $R_1,R_2$。液膜的子午截线写为 $r=r(z)$，它经过图 41 中对应两个圆框的端点 $A=(z_1,R_1)$ 和 $B=(z_2,R_2)$。旋转曲面面积为

$$
\mathcal A=2\pi\int_{z_1}^{z_2}F(r,r')\,\mathrm dz,
\qquad
F=r\sqrt{1+r'^2},
\qquad
r'=\frac{\mathrm dr}{\mathrm dz}.
$$

液膜两个表面的共同面积因子只会把表面能乘上一个常数。由于 $F$ 不显含 $z$，欧拉方程有首次积分

$$
F-r'\frac{\partial F}{\partial r'}
=\frac{r}{\sqrt{1+r'^2}}=a,
$$

其中 $a>0$ 为常量。欧拉方程还给出 $rr''=1+r'^2$。结合首次积分，$r''=r/a^2$，且 $r^2-a^2r'^2=a^2$。因此

$$
\boxed{r(z)=a\cosh\!\left(\frac{z-z_c}{a}\right).}
$$

液膜是悬链线绕公共轴旋转而成的悬链面。常量 $a$ 是整张悬链面延拓后的最小半径，$z_c$ 是该处的轴向坐标。两者由

$$
R_i=a\cosh\!\left(\frac{z_i-z_c}{a}\right),
\qquad i=1,2
$$

确定。改变 $z$ 的坐标原点会平移 $z_c$ 的数值。

### 分支与稳定性

令 $h=z_2-z_1$，并设 $R_1\le R_2$。对给定 $a\le R_1$，记 $b_i=\operatorname{arcosh}(R_i/a)$。若两个圆框在喉部同侧，$h=a(b_2-b_1)$。若分列喉部两侧，$h=a(b_1+b_2)$。前一支在 $R_1<R_2$ 时随 $a$ 单调上升，因为

$$
\frac{\mathrm d}{\mathrm da}\bigl[a(b_2-b_1)\bigr]
=(b_2-\coth b_2)-(b_1-\coth b_1)>0.
$$

后一支的导数为 $b_1+b_2-\coth b_1-\coth b_2$。每个 $b_i$ 随 $a$ 减小，$b-\coth b$ 随 $b$ 增大，所以后一支的导数随 $a$ 从正变负，给出唯一的最大间距。

稳定性可用面积二阶变分判定。令 $t=(z-z_c)/a$，$\eta(t,\varphi)$ 为在两端圆框上消失的法向位移。省略整体正因子后，面积二阶变分为

$$
\delta^2\mathcal A
=\int_0^{2\pi}\int_{t_1}^{t_2}
\left[(\partial_t\eta)^2+(\partial_\varphi\eta)^2
-2\operatorname{sech}^2t\,\eta^2\right]\mathrm dt\,\mathrm d\varphi.
$$

这个式子可由径向图形的面积密度 $\sqrt{r^2(1+r_z^2)+r_\varphi^2}$ 展开得到，其中径向扰动为 $\eta\cosh t$。角向变化只增加正的梯度项，故先检查轴对称扰动。对应的零本征值方程为

$$
y''+2\operatorname{sech}^2t\,y=0,
$$

两个独立解是 $\tanh t$ 和 $1-t\tanh t$。一维二阶变分的判据是，从左端为零、向区间内为正的解出发，若其首个后续零点在右端之外，则二阶变分为正。若零点恰在右端，则出现零模。若零点在区间内部，则已有负本征值。

当圆框在喉部同侧时，可用在区间内保持同号的解 $\tanh t$ 验证稳定性。若圆框分列喉部两侧，区间为 $[-b_1,b_2]$，取左端为零的解

$$
y(t)=1-(t+b_1-\coth b_1)\tanh t.
$$

它在 $-b_1<t\le0$ 为正。对 $t>0$，其符号由严格递减的 $\coth t-t-b_1+\coth b_1$ 决定。在右端 $t=b_2$，这一量正好等于 $-\mathrm dh/\mathrm da$。因此，两侧分支在 $\mathrm dh/\mathrm da<0$、也就是较大 $a$ 的一侧稳定，较小 $a$ 的一侧不稳定。两支合并时出现零模。

### 等半径圆框的最大间距

若两框半径均为 $R$，取中点为原点，则 $z_c=0$。令 $b=h/(2a)$，边界方程化为

$$
R=a\cosh b,
\qquad
\frac hR=\frac{2b}{\cosh b}.
$$

最大间距满足 $\mathrm d(b/\cosh b)/\mathrm db=0$，即 $b\tanh b=1$。其正根约为 $1.200$，所以

$$
\boxed{h_{\max}\simeq1.325R\simeq1.33R.}
$$

超过该间距时，边界方程已无悬链面解。若允许液膜断开，每个圆框各自张一张平面圆盘膜。$h_{\max}$ 是连通悬链面的存在极限，连通膜与两张圆盘膜的面积何时相等则需用两者的面积另行比较。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The problem amounts to that of finding the surface having the smallest area that can be formed by the revolution about the line r = 0 of a curve $z = z(r)$ which passes between two given points A and B. The area of a surface of rotation is

$$
f = 2 \pi \int_ {z _ {1}} ^ {z _ {2}} F (r, r ^ {\prime}) \mathrm{d} z, \quad F = r (1 + r ^ {\prime 2}) ^ {\frac {1}{2}},
$$

where $r' \equiv dr / dz$ . The first integral of Euler's equation for the problem of minimizing such an integral (with $F$ independent of $z$ ) is

$$
\boldsymbol {F} - \boldsymbol {r} ^ {\prime} \partial \boldsymbol {F} / \partial \boldsymbol {r} ^ {\prime} = \text { constant }.
$$

In the present case, this gives

$$
r = c _ {1} (1 + r ^ {\prime 2}) ^ {\frac {1}{2}},
$$

whence we have by integration $r = c_1 \cosh [k - c_2] / c_1]$ . Thus the required surface (called a catenoid) is that formed by the revolution of a catenary. The constants $c_1$ and $c_2$ must be chosen so that the curve $r(z)$ passes through the given points $A$ and $B$ . The value of $c_2$ depends only on the choice of the origin of $z$ . For the constant $c_1$ , however, two values are obtained, of which the larger must be chosen (the smaller does not give a minimum of the integral).

When the distance h between the frames increases, it reaches a value for which the equation for the constant $c_{1}$ no longer has a real root. For greater values of h, only the shape consisting of one film on each frame is stable. For example, for two frames with equal radius R the catenoid form is impossible for a distance h between the frames greater than $1\cdot33R$ .

---
