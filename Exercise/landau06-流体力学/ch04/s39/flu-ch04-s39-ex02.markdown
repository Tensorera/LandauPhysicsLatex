## 题面

> [中文第 6 卷 · §39 · 第 2 题 · 原书 PDF 第 194 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch04-ex-s39-problems.tex) / [英文第 6 卷 · §39 · 第 2 题 · 原书 PDF 第 174 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch04-ex-s39-problems.tex)

两个不平行平板组成一个收缩渠道，见 §23 图 8。求渠道壁面附近的层流边界层流动。（K. 波尔豪森，1921）

## 解答

### 解题思路

以两壁相交处为原点，渠道横截面的尺度随距离 $x$ 成正比，故外缘速度与 $1/x$ 成正比。把层内速度写成外缘速度乘以 $y/x$ 的函数，先用连续性方程消去法向速度，再积分求切向速度剖面。

### 相似形式与边界层方程

沿所考察的平板，从图 8 的顶点 $O$ 向外取坐标 $x$，从壁面向流体取法向坐标 $y$。设两板的总夹角为 $\alpha$，$\rho$ 为密度，$\nu$ 为运动黏度。令 $Q$ 为穿过渠道、按垂直于图面的单位长度计的有向质量流率，以远离顶点为正。在薄边界层近似下，外部主流可取为理想径向流。半径为 $x$ 的截面圆弧长为 $\alpha x$，故外缘切向速度及其所决定的压强项为

$$
U=\frac{Q}{\alpha\rho x},
\qquad
-\frac{1}{\rho}\frac{\mathrm dp}{\mathrm dx}
=U\frac{\mathrm dU}{\mathrm dx}=-\frac{U^2}{x}.
$$

收缩流朝向顶点，所以 $Q<0$、$U<0$。稳态二维边界层方程为

$$
\partial_xv_x+\partial_yv_y=0,
\qquad
v_x\partial_xv_x+v_y\partial_yv_x
=-\frac{U^2}{x}+\nu\partial_y^2v_x.
$$

令 $\xi=y/x$，取 $v_x=Uf(\xi)$、$v_y=Uf_1(\xi)$。撇号以下表示对 $\xi$ 求导。因为 $\partial_x\xi=-\xi/x$、$\partial_y\xi=1/x$，连续性方程化为

$$
f_1'=f+\xi f'=(\xi f)'.
$$

壁面无滑移、无穿透，故 $f(0)=f_1(0)=0$，从而 $f_1=\xi f$。对流项中的剖面导数恰好抵消，

$$
v_x\partial_xv_x+v_y\partial_yv_x
=\frac{U^2}{x}\bigl[-f(f+\xi f')+\xi ff'\bigr]
=-\frac{U^2}{x}f^2.
$$

又有 $\partial_y^2v_x=(U/x^2)f''$，所以

$$
\frac{\rho\nu\alpha}{Q}f''=1-f^2,
\qquad
f(0)=0,\qquad f(\infty)=1.
$$

这里的 $\xi\to\infty$ 是薄边界层相似解与外部主流的匹配条件，在实际渠道内指离壁距离已经远大于边界层厚度、同时仍处于该壁附近的范围。

### 速度剖面

方程乘以 $f'$ 后积分。由于 $f\to1$，首次积分要求 $f'^2$ 趋于一个极限，而 $f$ 收敛又要求这个极限为零。以 $f=1$、$f'=0$ 确定积分常数，得到

$$
\frac{\rho\nu\alpha}{2Q}f'^2
=f-\frac{f^3}{3}-\frac{2}{3}
=-\frac{(1-f)^2(f+2)}{3}.
$$

当 $0\leqslant f<1$ 时右端为负，因此这种满足壁面与外缘匹配条件的解要求 $Q<0$。定义无量纲雷诺数 $\mathrm{Re}=|U|x/\nu=|Q|/(\rho\alpha\nu)$。取从 $0$ 上升到 $1$ 的分支，有

$$
f'=\sqrt{\frac{2\mathrm{Re}}{3}}(1-f)\sqrt{f+2}.
$$

令 $w=\sqrt{(f+2)/3}$，则 $f=3w^2-2$，上式化为 $w'=\sqrt{\mathrm{Re}/2}\,(1-w^2)$。由 $w(0)=\sqrt{2/3}$ 得

$$
f(\xi)=3\tanh^2\left(\ln(\sqrt{2}+\sqrt{3})+\xi\sqrt{\frac{\mathrm{Re}}{2}}\right)-2.
$$

因此 $v_x=(Q/\alpha\rho x)f(y/x)$，$v_y=(y/x)v_x$。相似变量以 $\xi\sqrt{\mathrm{Re}}$ 的形式进入解，所以 $\delta\sim x/\sqrt{\mathrm{Re}}$。该近似要求边界层厚度远小于渠道的横向尺度。若夹角很小，这意味着 $\mathrm{Re}^{-1/2}\ll\alpha$。

英文对照中，雷诺数式的分母角度因子和双曲正切中的根号范围有歧义。由 $|U|x/\nu$ 得到的因子是 $\alpha$，而积分给出的自变量增量是 $\xi\sqrt{\mathrm{Re}/2}$。后者也保证了壁面处导数有限。

### 壁面摩擦

由首次积分可取 $f'(0)=2\sqrt{\mathrm{Re}/3}$。设动力黏度为 $\eta=\rho\nu$。由于 $v_y$ 沿壁面恒为零，壁面处的切应力为

$$
\sigma_{xy}\big|_{y=0}
=\eta\frac{U}{x}f'(0)
=-\frac{2}{x^2}\sqrt{\frac{\eta|Q|^3}{3\alpha^3\rho^2}}.
$$

负号表示液体施于壁面的摩擦沿 $-x$ 方向，即朝向顶点。摩擦力的单位面积大小为

$$
|\sigma_{xy}|=\sqrt{\frac{4\eta\rho |U|^3}{3x}}.
$$

在以远离顶点为 $x$ 正向的约定下，原解根号中的速度应读作速率 $|U|$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Considering the boundary layer along one of the planes, we measure the coordinate x along that plane from the point O (Fig. 8, §23). For an ideal fluid we should have the velocity U = Q/αxρ; this simply expresses the conservation of the discharge Q in the flow, α being the angle between the planes. Thus we have on the right-hand side of (39.5) $UdU/dx = -Q^{2}/\alpha^{2}\rho^{2}x^{3}$ . It is easily seen that equations (39.5) and (39.6) then become invariant under the transformation $x \to ax$ , $y \to ay$ , $v_{x} \to v_{x}/a$ , $v_{y} \to v_{y}/a$ , a being any constant. This means that we can look for $v_{x}$ and $v_{y}$ in the forms

$$
v _ {x} = (Q / \alpha \rho x) f (\xi), \quad v _ {y} = (Q / \alpha \rho x) f _ {1} (\xi), \quad \xi = y / x,
$$

which is likewise invariant under the transformation mentioned. From the continuity equation (39.6) we find that $f_{1} = \xi f$ , and then (39.5) gives the following equation for $f(\xi)$ :

$$
(\rho v \alpha / Q) f ^ {\prime \prime} = 1 - f ^ {2}.\tag{1}
$$

<!-- Source PDF p. 175 -->

The boundary conditions (39.8) show that we must have $f(0) = 0$ , $f(\infty) = 1$ . The first integral of (1) is

$$
(\rho v \alpha / 2 Q) f ^ {\prime 2} = f - \frac {1}{3} f ^ {3} + \text { constant }.
$$

Since, as $\xi \to \infty$ , $f$ tends to unity, we see that $f'$ also tends to a definite limit, and it is clear that this can only be zero. The constant is thus determined, and

$$
(\rho \nu \alpha / 2 Q) f ^ {\prime 2} = - \frac {1}{3} (f - 1) ^ {2} (f + 2).\tag{2}
$$

Since the right-hand side is negative in the range $0 \leqslant f \leqslant 1$ , we must have $Q < 0$ : a boundary layer of the type under consideration is formed only in converging flow (with large Reynolds numbers $\mathbf{R} = |Q| / \rho x v$ ), not in diverging flow, in agreement with the results of §23. A further integration gives finally

$$
f = 3 \tanh ^ {2} [ \tanh ^ {- 1} \sqrt {(2 / 3)} + \sqrt {(\frac {1}{2} R) \xi} ] - 2.\tag{3}
$$

The thickness of the boundary layer $\delta \sim x / \sqrt{R}$ . The derivative $f'(0) = 2\sqrt{\left(\frac{1}{3} R\right)}$ , as is seen from (2). The frictional force per unit wall area is therefore

$$
\sigma_ {x y} = (\eta U / x) f ^ {\prime} (0) = \sqrt {(4 U ^ {3} \eta \rho / 3 x)} = (2 / x ^ {2}) \sqrt {(\eta | Q | ^ {3} / 3 \alpha^ {3} \rho^ {2})}.
$$

---
