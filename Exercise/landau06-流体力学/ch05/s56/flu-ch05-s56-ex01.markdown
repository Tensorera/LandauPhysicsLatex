## 题面

> [中文第 6 卷 · §56 · 第 1 题 · 原书 PDF 第 258 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s56-problems.tex) / [英文第 6 卷 · §56 · 第 1 题 · 原书 PDF 第 231 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s56-problems.tex)

竖直平板表面发生自由对流。假设流速和温差只在紧贴平板的一层很薄的边界层中显著，把求努塞尔数的问题化为求解相应的常微分方程（E. 波尔豪森，1921）。

## 解答

### 解题思路

热板使流体沿板上升，边界层随下游距离增厚。先用惯性、黏性和浮力的平衡找出厚度随距离的变化，再用流函数建立相似方程，最后由无量纲壁面温度梯度求平均努塞尔数。

### 边界层方程与相似变量

考虑温度为 $T_1$ 的均匀加热平板，远处静止流体的温度为 $T_0$，令 $\Delta T=T_1-T_0>0$。取原点在板的下缘，$x$ 轴沿板向上，$y$ 轴垂直于板指向流体，板高为 $h$。设 $\beta$ 为体膨胀系数，$g$ 为重力加速度大小，$\nu$ 和 $\chi$ 分别为运动黏度和热扩散率。采用布辛涅斯克近似，在薄层精度下，板外静止流体的静水压强给出层内的压强，扣除静水压强后，沿板动量方程保留浮力项 $g\beta(T-T_0)$。边界层方程为

$$
\begin{aligned}
v_x\partial_xv_x+v_y\partial_yv_x
&=\nu\partial_y^2v_x+g\beta(T-T_0),\\
v_x\partial_xT+v_y\partial_yT
&=\chi\partial_y^2T,\\
\partial_xv_x+\partial_yv_y&=0.
\end{aligned}
$$

在 $y=0$ 处，$v_x=v_y=0$、$T=T_1$。在边界层外缘，$v_x\to0$、$T\to T_0$。

估计边界层特征速度 $V$ 和厚度 $\delta$ 时，惯性、黏性与浮力的平衡给出 $V^2/x\sim\nu V/\delta^2\sim g\beta\Delta T$，因此 $\delta\propto x^{1/4}$。定义

$$
Gr=\frac{g\beta\Delta T\,h^3}{\nu^2},\qquad
Pr=\frac{\nu}{\chi},\qquad
a(x)=\left(\frac{Gr}{4xh^3}\right)^{1/4},
\qquad \xi=a(x)y.
$$

用流函数 $\psi$ 令 $v_x=\partial_y\psi$、$v_y=-\partial_x\psi$，连续性方程便自动满足。取

$$
\psi=4\nu x a(x)\varphi(\xi),\qquad
T=T_0+\Delta T\,\theta(\xi).
$$

以下撇号均表示对 $\xi$ 求导。由 $a'(x)=-a/(4x)$，得到

$$
v_x=4\nu x a^2\varphi'
=\frac{2\nu}{h^{3/2}}Gr^{1/2}\sqrt{x}\,\varphi',
\qquad
v_y=\nu a(\xi\varphi'-3\varphi).
$$

所给英文式的根号把 $\varphi'$ 也括了进去。直接对流函数求导可见，$v_x$ 与 $\varphi'$ 成正比，$\sqrt{x}$ 只属于速度的尺度因子。

### 常微分方程与边界条件

利用 $\partial_x\xi=-\xi/(4x)$、$\partial_y\xi=a$，将速度和温度的相似形式代入，两个对流项中的显式 $\xi$ 项分别相消，得到

$$
\begin{aligned}
v_x\partial_xv_x+v_y\partial_yv_x
&=4\nu^2xa^4(2\varphi'^2-3\varphi\varphi''),\\
v_x\partial_xT+v_y\partial_yT
&=-3\nu a^2\Delta T\,\varphi\theta'.
\end{aligned}
$$

另一方面，$\nu\partial_y^2v_x=4\nu^2xa^4\varphi'''$，$g\beta\Delta T=4\nu^2xa^4$，而 $\chi\partial_y^2T=\chi a^2\Delta T\,\theta''$。约去公因子即得

$$
\boxed{
\begin{aligned}
\varphi'''+3\varphi\varphi''-2\varphi'^2+\theta&=0,\\
\theta''+3Pr\,\varphi\theta'&=0.
\end{aligned}}
$$

相应的五个边界条件为

$$
\varphi(0)=0,\qquad \varphi'(0)=0,\qquad \theta(0)=1,
\qquad \varphi'(\infty)=0,\qquad \theta(\infty)=0.
$$

对于给定的 $Pr$，速度层和温度层的厚度都由相应的无量纲剖面宽度乘以 $a^{-1}(x)$ 得到。因此在板的大部分区域，$Gr$ 足够大时可满足薄层近似。沿 $x$ 方向的局部近似还要求层厚远小于 $x$，在紧邻下缘处会失效。相似解的热流按 $x^{-1/4}$ 变化，在下缘可积，其前缘薄层失效区不改变大 $Gr$ 下的主导平均热流。

### 平均壁面热流与努塞尔数

记 $\varkappa$ 为热导率。离开壁面、进入流体的局部热流密度为

$$
q_w(x)=-\varkappa\left.\partial_y T\right|_{y=0}
=-\varkappa\Delta T\,a(x)\theta'(0;Pr).
$$

热板的温度沿离壁方向下降，故 $\theta'(0;Pr)<0$，热流为正。用 $\int_0^h x^{-1/4}\,\mathrm dx=\frac43h^{3/4}$ 得到单位板面积的平均热流

$$
\bar q=\frac1h\int_0^h q_w(x)\,\mathrm dx
=-\frac43\,\varkappa\Delta T\,\theta'(0;Pr)
\left(\frac{Gr}{4h^4}\right)^{1/4}.
$$

所给中文平均热流式的根号内写成了 $Gr/(4h)$，英文式还把外部指数写成了 $1/2$。积分后的因子必须具有长度的负一次方量纲，上述结果满足这一要求。以板高为特征长度，平均努塞尔数为

$$
\boxed{
Nu=\frac{\bar q h}{\varkappa\Delta T}
=f(Pr)\,Gr^{1/4},
\qquad
f(Pr)=-\frac{4}{3\,4^{1/4}}\theta'(0;Pr).}
$$

因此，对每个给定的 $Pr$，只需解上述常微分方程边值问题并读出壁面的温度斜率。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the origin on the lower edge of the wall, the x-axis vertical, and the y-axis perpendicular to the wall. The pressure in the boundary layer does not vary along the y-axis (cf. §39), and therefore is everywhere equal to the hydrostatic pressure $p_{0}(x)$ , i.e. $p' = 0$ . With the usual accuracy of boundary-layer theory, equations (56.6)–(56.8) become

$$
\left. \begin{array}{c} v _ {x} \frac {\partial v _ {x}}{\partial x} + v _ {y} \frac {\partial v _ {x}}{\partial y} = v \frac {\partial^ {2} v _ {x}}{\partial y ^ {2}} + \beta g (T - T _ {0}), \\ v _ {x} \frac {\partial T}{\partial x} + v _ {y} \frac {\partial T}{\partial y} = \chi \frac {\partial^ {2} T}{\partial y ^ {2}}, \\ \frac {\partial v _ {x}}{\partial x} + \frac {\partial v _ {y}}{\partial y} = 0, \end{array} \right\}
$$

(1)

with the boundary conditions $v_{x} = v_{y} = 0$ and $T = T_{1}$ for $y = 0$ ( $T_{1}$ being the temperature of the wall), $v_{x} = 0$ and $T = T_{0}$ for $y = \infty$ ( $T_{0}$ being the fluid temperature at a great distance). These equations can be converted into ordinary differential equations by introducing as the independent variable

$$
\xi = \mathbf {G} ^ {\frac {1}{4}} y / (4 x h ^ {3}) ^ {\frac {1}{4}}, \quad \mathbf {G} = \beta g (T _ {1} - T _ {0}) h ^ {3} / v ^ {2},\tag{2}
$$

where $h$ is the height of the wall. We put

$$
\left. \begin{array}{c} v _ {x} = (2 v / h ^ {3 / 2}) \sqrt {(\mathbf {G} x) \phi^ {\prime} (\xi)}, \\ T - T _ {0} = (T _ {1} - T _ {0}) \theta (\xi). \end{array} \right\}\tag{3}
$$

The last equation (1) then gives

$$
v _ {y} = v \mathbf {G} ^ {\frac {1}{4}} (\xi \phi^ {\prime} - 3 \phi) / (4 x h ^ {3}) ^ {\frac {1}{4}},
$$

and the first two give equations for $\phi (\xi)$ and $\theta (\xi)$ :

$$
\phi^ {\prime \prime \prime} + 3 \phi \phi^ {\prime \prime} - 2 \phi^ {\prime 2} + \theta = 0, \quad \theta^ {\prime \prime} + 3 \mathbf {P} \phi \theta^ {\prime} = 0.\tag{4}
$$

<!-- Source PDF p. 232 -->

It follows from (3) and (4) that the boundary layer thickness $\delta \sim (xh^3 / G)^4$ . The condition $\delta \ll h$ for the solution to be valid is satisfied when $G$ is sufficiently large.

The total heat flux per unit area of the wall is

$$
\begin{array}{l} q = - \frac {1}{h} \int_ {0} ^ {h} \kappa \left(\frac {\partial T}{\partial y}\right) _ {y = 0} \mathrm{d} x \\ = - \frac {4}{3} \kappa \theta^ {\prime} (0, P) (T _ {1} - T _ {0}) (G / 4 h) ^ {\frac {1}{2}}. \end{array}
$$

The Nusselt number is

$$
\mathbf {N} = f (\mathbf {P}) \mathbf {G} ^ {\frac {1}{4}},
$$

where $f(\mathbf{P})$ is determined by solving the equations (4).

---
