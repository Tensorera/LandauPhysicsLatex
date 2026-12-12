## 题面

> [中文第 6 卷 · §140 · 第 1 题 · 原书 PDF 第 602 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch16-ex-s140-problems.tex) / [英文第 6 卷 · §140 · 第 1 题 · 原书 PDF 第 537 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch16-ex-s140-problems.tex)

对于不可压缩超流体，设总密度 $\rho$、超流分量密度 $\rho_{\mathrm s}$ 和正常分量密度 $\rho_{\mathrm n}$ 均为常量。将正常流动和超流流动的运动方程分离。

## 解答

### 解题思路

超流速度有势，它在总动量方程中的局部加速度和对流加速度都能写成梯度。把这些梯度并入一个辅助压强，就能单独求解正常流动，再用超流方程恢复温度。

### 不可压缩条件与总动量方程

设 $\boldsymbol v_{\mathrm s}$、$\boldsymbol v_{\mathrm n}$ 为两分量的速度，$s$ 为单位质量的熵。在不可压缩近似中，用均匀参考态的 $s$ 建立速度方程，并略去二阶耗散熵源。质量和熵的守恒式此时分别给出

$$
\nabla\cdot(\rho_{\mathrm s}\boldsymbol v_{\mathrm s}
+\rho_{\mathrm n}\boldsymbol v_{\mathrm n})=0,\qquad
\nabla\cdot(\rho s\boldsymbol v_{\mathrm n})=0.
$$

于是 $\nabla\cdot\boldsymbol v_{\mathrm n}=\nabla\cdot\boldsymbol v_{\mathrm s}=0$。这里取参考态的 $s$ 是速度方程所用的近似。若保留独立的熵变化，即使没有耗散熵源，熵方程仍含随正常分量的物质导数 $\rho(\partial_t+\boldsymbol v_{\mathrm n}\cdot\nabla)s$，密度恒定本身不足以消去该项。

取正常分量的剪切黏度 $\eta$ 为常量。两个速度散度均为零，体黏性项随之消失。剪切黏性动量流和它给出的力密度为

$$
\Pi'_{ik}=-\eta(\partial_k v_{\mathrm n i}+\partial_i v_{\mathrm n k}),
\qquad
-\partial_k\Pi'_{ik}=\eta\Delta v_{\mathrm n i}.
$$

这里出现的是作用于速度的拉普拉斯算符。由理想动量流 $p\delta_{ik}+\rho_{\mathrm s}v_{\mathrm s i}v_{\mathrm s k}+\rho_{\mathrm n}v_{\mathrm n i}v_{\mathrm n k}$ 得

$$
\begin{aligned}
&\rho_{\mathrm s}\bigl(\partial_t\boldsymbol v_{\mathrm s}
+(\boldsymbol v_{\mathrm s}\cdot\nabla)\boldsymbol v_{\mathrm s}\bigr)
+\rho_{\mathrm n}\bigl(\partial_t\boldsymbol v_{\mathrm n}
+(\boldsymbol v_{\mathrm n}\cdot\nabla)\boldsymbol v_{\mathrm n}\bigr)\\
&\hspace{3em}=-\nabla p+\eta\Delta\boldsymbol v_{\mathrm n}.
\end{aligned}
$$

### 两个独立的速度问题

在无涡、可引入速度势的区域，$\boldsymbol v_{\mathrm s}=\nabla\varphi_{\mathrm s}$，因而

$$
\boxed{\Delta\varphi_{\mathrm s}=0}.
$$

利用 $(\boldsymbol v_{\mathrm s}\cdot\nabla)\boldsymbol v_{\mathrm s}=\nabla(v_{\mathrm s}^2/2)$，定义两个辅助压强

$$
p_{\mathrm s}=-\rho_{\mathrm s}\left(
\partial_t\varphi_{\mathrm s}+\frac{v_{\mathrm s}^2}{2}\right),
\qquad
p=p_0+p_{\mathrm n}+p_{\mathrm s},
$$

其中 $p_0$ 为远处的参考压强。总动量方程中超流分量的加速度项恰为 $-\nabla p_{\mathrm s}$。消去后得到

$$
\boxed{
\partial_t\boldsymbol v_{\mathrm n}
+(\boldsymbol v_{\mathrm n}\cdot\nabla)\boldsymbol v_{\mathrm n}
=-\frac{\nabla p_{\mathrm n}}{\rho_{\mathrm n}}
+\frac{\eta}{\rho_{\mathrm n}}\Delta\boldsymbol v_{\mathrm n},
\qquad \nabla\cdot\boldsymbol v_{\mathrm n}=0
}.
$$

这是密度为 $\rho_{\mathrm n}$、黏度为 $\eta$ 的不可压缩纳维–斯托克斯方程。对不透流、无热交换的固壁，超流速度势的法向导数由壁面法向速度确定，正常分量满足通常的无滑移条件。求得两种流动后，由 $p_0+p_{\mathrm n}+p_{\mathrm s}$ 恢复实际压强。

### 温度分布

记 $\mu(p,T)$ 为相对速度为零时的单位质量化学势。在保留相对速度二次项的精度下，超流方程的空间积分为

$$
\partial_t\varphi_{\mathrm s}+\frac{v_{\mathrm s}^2}{2}
+\mu(p,T)-\frac{\rho_{\mathrm n}}{2\rho}
|\boldsymbol v_{\mathrm n}-\boldsymbol v_{\mathrm s}|^2=C(t).
$$

以远处静止流体 $(p_0,T_0)$ 为参考，选取速度势的规范使 $C(t)=\mu(p_0,T_0)$。在小压强差、小温差下，

$$
\mu(p,T)-\mu(p_0,T_0)
=\frac{p-p_0}{\rho}-s(T-T_0).
$$

代入积分式，并用 $\partial_t\varphi_{\mathrm s}+v_{\mathrm s}^2/2=-p_{\mathrm s}/\rho_{\mathrm s}$，得

$$
\boxed{
T-T_0=\frac{\rho_{\mathrm n}}{\rho s}
\left(
\frac{p_{\mathrm n}}{\rho_{\mathrm n}}
-\frac{p_{\mathrm s}}{\rho_{\mathrm s}}
-\frac{|\boldsymbol v_{\mathrm n}-\boldsymbol v_{\mathrm s}|^2}{2}
\right)
}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The dissipative terms in the entropy equation are second-order small quantities and can be omitted here; then s = constant also, and from equations (139.3) and (139.5) we have $divv_{s} = divv_{n} = 0$ . In the momentum flux density tensor, we retain the term linear in the velocity gradients which arises from the viscosity of the normal flow:

$$
\Pi_ {i k} ^ {\prime} = - \eta \left(\frac {\partial v _ {n i}}{\partial x _ {k}} + \frac {\partial v _ {n k}}{\partial x _ {i}}\right).
$$

Substitution of this, with $\Pi_{ik}$ from (139.12), gives

$$
\begin{array}{r l} \rho_ {s} \partial \mathbf {v} _ {s} / \partial t + \rho_ {n} \partial \mathbf {v} _ {n} / \partial t + \rho_ {s} (\mathbf {v} _ {s} \cdot \mathbf {g r a d}) \mathbf {v} _ {s} + \rho_ {n} (\mathbf {v} _ {n} \cdot \mathbf {g r a d}) \mathbf {v} _ {n} \\ = - \mathbf {g r a d} p + \eta \operatorname{div} \mathbf {v} _ {n}, \end{array}
$$

<!-- Source PDF p. 538 -->

or

$$
\begin{array}{r l} \rho_ {n} \partial \mathbf {v} _ {n} / \partial t + \rho_ {n} (\mathbf {v} _ {n} \cdot \mathbf {g r a d}) \mathbf {v} _ {n} + \rho_ {s} \mathbf {g r a d} \frac {1}{2} v _ {s} ^ {2} + \rho_ {s} \mathbf {g r a d} \partial \phi / \partial t \\ = - \mathbf {g r a d} p + \eta \operatorname{div} \mathbf {v} _ {n}, \end{array}
$$

with the superfluid flow potential according to $\mathbf{v}_s = \text{grad} \phi_s$ , using the fact that $(\mathbf{v}_s \cdot \text{grad})\mathbf{v}_s = \text{grad} \frac{1}{2}\mathbf{v}_s^2$ . Since $\text{div} \mathbf{v}_s = 0$ , the potential $\phi_s$ satisfies Laplace's equation, $\triangle \phi_s = 0$ . We use as auxiliary quantities the "pressures" $p_n$ and $p_s$ of the normal and superfluid flows: $p = p_0 + p_n + p_s$ , where $p_0$ is the pressure at infinity, and $p_s$ is given by the usual formula for an ideal fluid:

$$
p _ {s} = - \rho_ {s} \partial \phi_ {s} / \partial t - \frac {1}{2} \rho_ {s} v _ {s} ^ {2}.
$$

The equation for the velocity $v_{n}$ then becomes

$$
\frac {\partial \mathbf {v} _ {n}}{\partial t} + (\mathbf {v} _ {n} \cdot \mathbf {g r a d}) \mathbf {v} _ {n} = - \frac {1}{\rho_ {n}} \mathbf {g r a d} p _ {n} + \frac {\eta}{\rho_ {n}} \triangle \mathbf {v} _ {n}.
$$

This equation is formally identical with the Navier-Stokes equation for a fluid with density $\rho_{s}$ and viscosity $\eta$ . Thus the problem of the flow of incompressible helium II reduces to two problems of ordinary fluid dynamics, one for an ideal fluid and the other for a viscous fluid. The superfluid flow is determined by Laplace's equation with a boundary condition on the normal derivative $\partial\phi_{s}/\partial n$ , as in the ordinary problem of potential flow of an ideal fluid past a body. The normal flow is determined by the Navier-Stokes equation, with the same boundary condition on $v_{s}$ (in the absence of heat exchange between the surface and the fluid) as in ordinary flow of a viscous fluid. The pressure distribution is then determined by $p_{0} + p_{s} + p_{s}$ .

To determine the temperature distribution, we write in (139.6), with $\mu$ from (139.14), $\mathbf{v}_{\mathrm{s}} = \mathbf{grad}\phi_{s}$ and, integrating, we obtain $\mu(p,T)+\frac{1}{2}v_{s}^{2}-\frac{1}{2}(\rho_{n}/\rho)(\mathbf{v}_{n}-\mathbf{v}_{s})^{2}+\partial\phi_{s}/\partial t=\text{constant}$ . The changes of temperature and pressure in an incompressible fluid are small, and we have as far as terms of the first order $\mu-\mu_{0}=-s(T-T_{0})+p-p_{0})/\rho$ , where $T_{0}$ and $p_{0}$ are the temperature and pressure at infinity. Substituting this expression in the above integral, and using $p_{s}$ and $p_{s}$ , we obtain

$$
T - T _ {0} = \frac {\rho_ {n}}{\rho s} \left[ \frac {p _ {n}}{\rho_ {n}} - \frac {p _ {s}}{\rho_ {s}} - \frac {1}{2} (\mathbf {v} _ {n} - \mathbf {v} _ {s}) ^ {2} \right].
$$

---
