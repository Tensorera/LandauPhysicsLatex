## 题面

> [中文第 6 卷 · §141 · 第 3 题 · 原书 PDF 第 609 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch16-ex-s141-problems.tex) / [英文第 6 卷 · §141 · 第 3 题 · 原书 PDF 第 543 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch16-ex-s141-problems.tex)

设充满氦 II 的毛细管直径远小于黏性穿透深度 $\delta\sim\sqrt{\eta/(\rho_{\mathrm n}\omega)}$，其中 $\eta$ 是正常分量的剪切黏度，$\rho_{\mathrm n}$ 是其质量密度，$\omega$ 是声波的角频率。求沿毛细管传播的声速（K. R. 阿特金斯，1959）。

这种声波称为第四声。沿固体表面的氦 II 薄膜传播的波称为第三声，其中薄膜与固体之间的范德瓦尔斯相互作用很重要。

## 解答

### 解题思路

管径很小时，壁面的黏滞作用几乎锁住整个截面上的正常分量。此时超流仍能输运质量，而熵密度在一阶波动中保持不变，可先由这个约束消去温度扰动，再求压强的波动方程。

### 管壁约束及线性方程

取轴向坐标 $x$，以撇号表示对均匀静止态的小扰动，$v_{\mathrm s}$ 为超流轴向速度，$\rho$ 为总密度，$s$ 为单位质量的熵。令 $v_{\mathrm n}=0$，则质量守恒、超流运动方程和无耗散熵方程分别为

$$
\partial_t\rho'+\rho_{\mathrm s}\partial_x v_{\mathrm s}=0,\qquad
\partial_t v_{\mathrm s}+\frac{1}{\rho}\partial_x p'-s\partial_x T'=0,\qquad
\partial_t(\rho s'+s\rho')=0.
$$

最后一式来自熵流 $\rho s v_{\mathrm n}$ 为零，且超流方程使用 $\mathrm d\mu=\mathrm dp/\rho-s\,\mathrm dT$。管壁会吸收流体的轴向动量，要维持毛细管静止就须由外部支承提供反作用力。因此，应用于自由体相的总动量方程 (141.3) 在这里须计入壁力。

### 消去温度与速度扰动

对于振荡部分，$\rho s'+s\rho'=0$。忽略热膨胀后，设 $u_1$ 为体相第一声速度，$c$ 为单位质量定压比热，则 $\rho'=p'/u_1^2$、$s'=cT'/T$。因此

$$
T'=-\frac{Ts}{\rho c u_1^2}\,p'.
$$

对质量方程再作一次时间微分，对超流方程作一次空间微分，消去 $v_{\mathrm s}$，得

$$
\frac{1}{u_1^2}\partial_t^2p'
=\rho_{\mathrm s}\partial_x^2\left(\frac{p'}{\rho}-sT'\right).
$$

代入温度扰动，并用同一近似下的体相第二声速度 $u_2^2=(\rho_{\mathrm s}/\rho_{\mathrm n})Ts^2/c$，得到

$$
\partial_t^2p'-u_4^2\partial_x^2p'=0,\qquad
\boxed{
u_4=\sqrt{\frac{\rho_{\mathrm s}}{\rho}u_1^2+
\frac{\rho_{\mathrm n}}{\rho}u_2^2}
}.
$$

压缩造成 $T'<0$，所以化学势扰动中的 $-sT'$ 增强恢复力，给出第四声速平方中正的第二声项。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Under the conditions stated, it can be assumed that the normal flow in the capillary is completely stopped by friction against the walls ( $v_{n}=0$ ). The linearized equations (141.1), (141.2), and (141.4) become‡

$$
\begin{array}{l l} \dot {\rho} ^ {\prime} + \rho_ {s} \operatorname{div} \mathbf {v} _ {s} = 0, & \dot {\mathbf {v}} _ {s} + \mathbf {g r a d} \mu^ {\prime} = \dot {\mathbf {v}} _ {s} - s \mathbf {g r a d} T ^ {\prime} + \frac {1}{\rho} \mathbf {g r a d} p ^ {\prime} = 0, \\ & \partial (s \rho) / \partial t = \rho \ddot {s} ^ {\prime} + s \dot {\rho} ^ {\prime} = 0, \end{array}
$$

where the prime denotes the variable parts of quantities in the wave. Again neglecting the thermal expansion of the fluid, we find from the third equation $p^{\prime}s/u_{1}^{2}=-T^{\prime}\rho c/T$ . Now, eliminating $v_{x}$ from the first two equations, we obtain the wave equation $\vec{p}^{\prime}-u^{2}\triangle p^{\prime}=0$ , in which the velocity of propagation u is given by

$$
u ^ {2} = (\rho_ {s} / s) u _ {1} ^ {2} + (\rho_ {n} / \rho) u _ {2} ^ {2}.
$$

<!-- Source footnote, PDF p. 543 -->
† This is usually called fourth sound. The name third sound is given to waves propagated in a film of helium II on a solid surface; they depend considerably on the van der Waals interaction between the fluid in the film and the solid.

<!-- Source footnote, PDF p. 543 -->
‡ The momentum conservation equation (141.3) is to be omitted: it does not apply in these conditions, where an external force has to be exerted on the capillary in order to keep it at rest.

---
