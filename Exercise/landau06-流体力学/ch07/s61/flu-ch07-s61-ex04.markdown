## 题面

> [中文第 6 卷 · §61 · 第 4 题 · 原书 PDF 第 286 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch07-ex-s61-problems.tex) / [英文第 6 卷 · §61 · 第 4 题 · 原书 PDF 第 256 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch07-ex-s61-problems.tex)

在重力场中，一块水平固体平板上覆盖着一层受热不均匀的薄液膜。温度是水平坐标 $x$ 的给定函数。由于液膜很薄，可认为温度与厚度方向的坐标 $z$ 无关。不均匀加热使液膜中出现定常流动，液膜厚度 $\zeta$ 也随 $x$ 改变。求 $\zeta(x)$。

## 解答

### 解题思路

表面张力梯度通过自由面剪应力驱动液体，液面高度和密度的变化则产生水平压强梯度。先用这两种作用求速度剖面，再把横截面的通量条件转化为关于 $\zeta^2$ 的一阶方程。

### 压强与速度剖面

取平板为 $z=0$，自由面为 $z=\zeta(x)$。由给定的温度可知密度 $\rho(x)$ 和表面张力系数 $\alpha(x)$。动力黏度 $\eta$ 在各截面上与 $z$ 无关，即使它随 $x$ 变化，下面的零通量结果也相同。设 $g$ 为重力加速度，$p_0$ 为均匀的大气压。

在薄膜的缓变、黏性主导近似下，竖直压强分布可取为静水分布，并忽略自由面曲率引起的压强变化。沿 $x$ 的速度分量记为 $v$，于是

$$
p=p_0+\rho g(\zeta-z),
\qquad
\eta\frac{\partial^2 v}{\partial z^2}
=\frac{\partial p}{\partial x}
=g\bigl[(\rho\zeta)'-z\rho'\bigr],
$$

其中撇号表示对 $x$ 求导。固壁无滑移，自由面的液体剪应力平衡表面张力梯度，因此

$$
v(x,0)=0,
\qquad
\left.\eta\frac{\partial v}{\partial z}\right|_{z=\zeta}=\alpha'.
$$

从自由面向下积分一次，再从固壁积分到高度 $z$，依次得到

$$
\eta\frac{\partial v}{\partial z}
=\alpha'+g(\rho\zeta)'(z-\zeta)
-\frac{g\rho'}{2}(z^2-\zeta^2),
$$

$$
\eta v=z\alpha'
-gz\left(\zeta-\frac z2\right)(\rho\zeta)'
+\frac{gz}{6}(3\zeta^2-z^2)\rho'.
$$

给定材料中的速度式三项符号均须反转，才能同时满足所列动量方程和自由面条件。例如在没有水平压强梯度时，$\alpha'>0$ 会把液体拉向表面张力较大的 $+x$ 方向。

### 用通量确定膜厚

每单位横向宽度的体积通量记为 $q=\int_0^\zeta v\,\mathrm dz$。由于 $\rho$ 在每个截面上与 $z$ 无关，质量通量为 $\rho q$。定常且无质量源时，$\rho q$ 沿 $x$ 保持常数。按原解所取的无净输运情形，例如液膜两端封闭，这一常数为零，因而 $q=0$。若两端维持贯通流，则还需给定质量通量。

对速度剖面积分得到

$$
\eta q=\frac{\zeta^2}{2}\alpha'
-\frac{g\zeta^3}{3}(\rho\zeta)'
+\frac{5g\zeta^4}{24}\rho'.
$$

令 $q=0$，再用 $(\rho\zeta)'=\rho\zeta'+\rho'\zeta$，得到

$$
\frac{\rho}{3}(\zeta^2)'
+\frac{\rho'}4\zeta^2
=\frac{\alpha'}g.
$$

令 $Y=\zeta^2$，则 $Y'+\frac34(\rho'/\rho)Y=3\alpha'/(g\rho)$。积分因子为 $\rho^{3/4}$，因此

$$
\frac{\mathrm d}{\mathrm dx}\bigl(\rho^{3/4}\zeta^2\bigr)
=\frac{3}{g}\rho^{-1/4}\alpha'.
$$

若在 $x_0$ 处膜厚为 $\zeta_0$，且 $\rho_0=\rho(x_0)$，则取正的膜厚，由下式确定

$$
\boxed{
\zeta^2(x)=
\zeta_0^2\left(\frac{\rho_0}{\rho(x)}\right)^{3/4}
+\frac{3}{g\rho(x)^{3/4}}
\int_{x_0}^{x}\rho(s)^{-1/4}\frac{\mathrm d\alpha(s)}{\mathrm ds}\,\mathrm ds
}.
$$

若给定的是液体总量，也可用总量确定同一个积分常数。积分因子确定了积分外的密度幂为 $-3/4$，英文对照式 (3) 中的 $-1/4$ 应改为 $-3/4$。

温度变化很小时，可以在积分内把 $\rho(s)^{-1/4}$ 近似为 $\rho(x)^{-1/4}$。记 $\alpha_0=\alpha(x_0)$，便得到

$$
\zeta^2(x)\simeq
\zeta_0^2\left(\frac{\rho_0}{\rho(x)}\right)^{3/4}
+\frac{3(\alpha(x)-\alpha_0)}{g\rho(x)}.
$$

这一步忽略了密度相对变化与表面张力变化的乘积。若密度恒定，上式在所用薄膜近似下就是精确的。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The fluid density $\rho$ and the surface tension $\alpha$ are, together with the temperature, known functions of x. The fluid pressure $p = p_{0} + \rho g (\zeta - z)$ , where $p_{0}$ is the atmospheric pressure (the pressure on the free surface); the variation of pressure due to the curvature of the surface may be neglected. The fluid velocity in the layer may be supposed everywhere parallel to the x-axis. The equation of motion is

$$
\eta \partial^ {2} v / \partial z ^ {2} = \partial p / \partial x = g [ d (\rho \zeta) / d x - z d \rho / d x ].\tag{1}
$$

On the solid surface $(z = 0)$ we have $v = 0$ , while on the free surface $(z = \zeta)$ the boundary condition (61.14) must be fulfilled; in this case it is $\eta[\mathrm{d}v / \mathrm{d}z]_{z = \zeta} = \mathrm{d}\alpha /\mathrm{d}x$ . Integrating equation (1) with these conditions, we obtain

$$
\eta v = g z (\zeta - \frac {1}{2} z) d (\rho \zeta) / d x - \frac {1}{6} g z (3 \zeta^ {2} - z ^ {2}) d \rho / d x - z d \alpha / d x.\tag{2}
$$

Since the flow is steady, the total mass flux through a cross-section of the layer must be zero:

$$
\int_ {0} ^ {\zeta} v \mathrm{d} z = 0.
$$

Substituting (2), we find

$$
\frac {1}{3} \rho \frac {\mathrm{d} \zeta^ {2}}{\mathrm{d} x} + \frac {1}{4} \zeta^ {2} \frac {\mathrm{d} \rho}{\mathrm{d} x} = \frac {1}{g} \frac {\mathrm{d} \alpha}{\mathrm{d} x},
$$

which determines the function $\zeta(x)$ . Integrating, we obtain

$$
g \zeta^ {2} = 3 \rho^ {- \frac {1}{4}} \left[ \int \rho^ {- \frac {1}{4}} d \alpha + c o n s t a n t \right].\tag{3}
$$

If the temperature (and therefore $\rho$ and $\alpha$ ) varies only slightly, then (3) can be written

$$
\zeta^ {2} = \zeta_ {0} ^ {2} (\rho_ {0} / \rho) ^ {\frac {3}{4}} + 3 (\alpha - \alpha_ {0}) / \rho g,
$$

where $\zeta_{0}$ is the value of $\zeta$ at a point where $\rho = \rho_{0}$ and $\alpha = \alpha_{0}$ .

---
