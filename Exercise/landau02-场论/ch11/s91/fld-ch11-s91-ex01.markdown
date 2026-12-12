## 题面

> [中文第 2 卷 · §91 · 第 1 题 · 原书 PDF 第 304 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s91-problems.tex)

求沿两条无限接近的测地世界线运动的两个粒子的四维相对加速度。

## 解答

### 解题思路

用连接两条世界线上等参数点的无穷小分离矢量 $\eta^i$ 表示相对位置，相对加速度就是它沿参考测地线的二阶协变导数。测地线方程给出每条世界线自身的加速度为零，因此应把二阶导数改写成对测地线方程的横向导数，交换求导次序时就会出现曲率。

### 从测地线族推导测地偏离方程

用 $x^i(s,v)$ 表示一族类时测地线，其中 $v$ 标记不同世界线，$s=c\tau$ 是沿各线量取的固有间隔，可从各线与同一给定超曲面的交点起算。定义

$$
u^i=\frac{\partial x^i}{\partial s},\qquad
V^i=\frac{\partial x^i}{\partial v},\qquad
\eta^i=V^i\,\delta v.
$$

这里 $\delta v$ 为常数，$\eta^i$ 在一阶近似下连接两条线上 $s$ 相同的点。用 $\nabla_X$ 表示沿矢量 $X$ 的协变导数。由于两个参数的偏导可交换，且 Levi-Civita 联络无挠，

$$
(\nabla_u V)^i-(\nabla_V u)^i
=\partial_s V^i-\partial_v u^i
 +\Gamma^i_{kl}(u^kV^l-V^ku^l)=0.
$$

按本节的曲率符号约定，$([\nabla_l,\nabla_m]W)^i=R^i{}_{klm}W^k$。沿参数方向交换协变导数时，由于 $u$、$V$ 的李括号为零，有

$$
(\nabla_u\nabla_V u)^i-(\nabla_V\nabla_u u)^i
=R^i{}_{klm}u^ku^l V^m.
$$

每个固定 $v$ 都给出一条以 $s$ 为仿射参数的测地线，故 $\nabla_u u$ 在整个测地线族上为零，它沿 $V$ 的导数也为零。因此

$$
\begin{aligned}
\frac{\mathrm D^2 V^i}{ds^2}
&=(\nabla_u\nabla_u V)^i
 =(\nabla_u\nabla_V u)^i
 =R^i{}_{klm}u^ku^l V^m.
\end{aligned}
$$

乘以 $\delta v$，得到四维相对加速度，即测地偏离方程

$$
\boxed{\frac{\mathrm D^2\eta^i}{ds^2}
=R^i{}_{klm}u^ku^l\eta^m.}
$$

若改用固有时 $\tau$，则左端写作 $\mathrm D^2\eta^i/d\tau^2$，右端两个 $u$ 相应换为四速度 $dx^i/d\tau$。平直时空中曲率为零，分离矢量的二阶协变导数也为零。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：考察一簇测地线，用某一参数 $v$ 区分它们；换句话说，世界点的坐标表示为函数 $x^{i} = x^{i}(s,v)$ 的形式。对于每一个 $v = \mathrm{const}$ ，该函数就是测地方程（其中 $s$ 是沿着世界线测量的间隔长度，以该世界线与一个给定超曲面的交点为起点）。引入四维矢量

$$
\eta^ {i} = \frac {\partial x ^ {i}}{\partial v} \delta v \equiv v ^ {i} \delta v,
$$

该矢量在与参数值 v 和 $v + \delta v$ 对应的两条无限接近的测地线上连接 s 值相同的点.

从协变导数的定义和等式 $\partial u^i / \partial v = \partial v^i / \partial s$ （其中 $u^i = \partial x^i / \partial s$ ）可以得出

$$
u ^ {i} _ {; k} v ^ {k} = v ^ {i} _ {; k} u ^ {k}.\tag{1}
$$

考虑二阶导数：

$$
\frac {\mathrm{D} ^ {2} v ^ {i}}{\mathrm{d} s ^ {2}} \equiv (v ^ {i} _ {; k} u ^ {k}) _ {; l} u ^ {l} = (u ^ {i} _ {; k} v ^ {k}) _ {; l} u ^ {l} = u ^ {i} _ {; k; l} v ^ {k} u ^ {l} + u ^ {i} _ {; k} v ^ {k} _ {; l} u ^ {l}.
$$

在第二项里再次使用（1），而在第一项里借助于（91.7）改变协变微分的次序，就得到

$$
\frac {\mathrm{D} ^ {2} v ^ {i}}{\mathrm{d} s ^ {2}} = (u _ {; l} ^ {i} u ^ {l}) _ {; k} v ^ {k} + u ^ {m} R _ {m k l} ^ {i} u ^ {k} v ^ {l}.
$$

第一项等于零，这是因为沿着测地线 $u^{i}; l u^{l} = 0$ 。引入恒定的乘数 $\delta v$ ，最终得到方程

$$
\frac {\mathrm{D} ^ {2} \eta^ {i}}{\mathrm{d} s ^ {2}} = R _ {k l m} ^ {i} u ^ {k} u ^ {l} \eta^ {m}\tag{2}
$$

(此方程被称做测地偏离方程).

---
