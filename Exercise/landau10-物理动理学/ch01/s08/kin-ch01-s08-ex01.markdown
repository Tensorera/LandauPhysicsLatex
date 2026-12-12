## 题面

> [中文第 10 卷 · §8 · 第 1 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s08-problems.tex) / [英文第 10 卷 · §8 · 第 1 题 · 原书 PDF 第 35 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s08-problems.tex)

证明由极端相对论性粒子组成的气体的第二黏度为零。（И. М. Халатников，1955）

## 解答

### 解题思路

第二黏度描述各向同性膨胀或压缩引起的耗散。只保留速度梯度的迹，计算它对局部平衡分布的驱动，并用绝热膨胀引起的温度变化检验这个驱动是否抵消。

### 局部平衡分布的变化

取 $k_{\mathrm B}=1$，保留光速 $c$。设粒子的能量、动量和速度分别为 $\varepsilon$、$\mathbf p$ 和 $\mathbf v=\partial\varepsilon/\partial\mathbf p$，气体的宏观速度为 $\mathbf V$。在 $\mathbf V$ 的一阶近似下，粒子在气体局部静止系中的能量为
$$
\varepsilon'=\varepsilon-\mathbf p\cdot\mathbf V.
$$

极端相对论极限下，$\varepsilon=cp$，其中 $p=|\mathbf p|$。局部平衡分布可以写成 $f^{(0)}=nZ(T)^{-1}\exp(-\varepsilon'/T)$，其中 $n$ 是粒子数密度，$Z(T)\propto\int_0^\infty p^2 e^{-cp/T}\,dp\propto T^3$。对 $Z$ 求温度导数即得每粒子的平均能量 $\bar\varepsilon=3T$ 和定容热容 $c_v=3$。由各向同性分布的动量通量得到压强 $P=n\langle pv\rangle/3=nT$。

在所考察点取 $\mathbf V=0$，只保留各向同性的速度梯度
$$
\frac{\partial V_\beta}{\partial x_\alpha}
=\frac{\delta_{\alpha\beta}}{3}\,\vartheta,
\qquad
\vartheta=\nabla\cdot\mathbf V.
$$
这里取 $n$、$T$ 的空间梯度为零，因而该点也没有压强梯度和流体加速度。计算一阶黏性驱动时，宏观量的时间导数用无耗散方程给出。连续性方程和每粒子的绝热能量方程分别给出
$$
\partial_t\ln n=-\vartheta,
\qquad
3\,\partial_t T=-P\,\partial_t(1/n)
=-\frac{P}{n}\vartheta=-T\vartheta.
$$

### 体积形变的驱动项

在固定 $\mathbf p$ 下，输运算符作用于局部平衡分布，得到
$$
\begin{aligned}
\frac{(\partial_t+\mathbf v\cdot\nabla)f^{(0)}}{f^{(0)}}
&=\partial_t\ln n
+\left(\frac{\varepsilon}{T}-3\right)\frac{\partial_t T}{T}
+\frac{v_\alpha p_\beta}{T}
 \frac{\partial V_\beta}{\partial x_\alpha}\\
&=\frac{\vartheta}{T}
\left(\frac{\mathbf v\cdot\mathbf p}{3}-\frac{\varepsilon}{c_v}\right).
\end{aligned}
$$
重复的空间指标求和。括号中的两项分别来自流速的空间变化和绝热温度变化。在极端相对论极限，$\mathbf v=c\mathbf p/p$，所以 $\mathbf v\cdot\mathbf p=\varepsilon$。结合 $c_v=3$，驱动项对每个动量都为零。

此时线性化碰撞方程只剩齐次方程。碰撞守恒量对应的零模由局部平衡参数吸收，因为这些参数已经按实际粒子数、能量和动量密度确定。于是各向同性膨胀没有产生一阶非平衡修正，第二黏度为
$$
\boxed{\zeta=0}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The energy $\epsilon$ of a relativistic particle in a frame of reference $K$ in which the gas moves with a (non-relativistic) velocity $\mathbf{V}$ is related to its energy $\epsilon'$ in the frame $K'$ in which the gas is at rest by $\epsilon' = \epsilon - p, V$ , where $p$ is the momentum of the particle in the frame $K$ ; this is the Lorentz transformation formula with the terms above the first order in $\mathbf{V}$ omitted. The distribution function in the frame $K$ is $f_{0}(\epsilon - p, V)$ , where $f_{0}(\epsilon')$ is the Boltzmann distribution.

Considering only the viscosity, we can immediately assume that the gradients of all macroscopic quantities are zero except that of the velocity V; then $\partial V/\partial t = 0$ , and the last term in (6.10) vanishes. In (6.11), the first two terms are also absent, and the third becomes

$$
\mathbf {v} \cdot \nabla (\mathbf {p}, \mathbf {V}) = v _ {\alpha} p _ {\beta} \partial V _ {\beta} / \partial x _ {\alpha} = v _ {\alpha} p _ {\beta} V _ {\alpha \beta};
$$

the directions of v and p are the same, and so $p_{\alpha}v_{\beta}=p_{\beta}v_{\alpha}$ . The equations of continuity and entropy conservation in the form used in §6 remain valid in the motion of a relativistic gas (with small velocities V). The formulae (6.16) therefore remain valid also. The transport equation thus becomes

$$
(v _ {\alpha} p _ {\beta} - \delta_ {\alpha \beta} \epsilon / c _ {1}) V _ {\alpha \beta} = I (\chi).
$$

In the second-viscosity problem, we must put $V_{\alpha\beta} = \frac{1}{3}\delta_{\alpha\beta}$ div V, and then

$$
(1 v p - \epsilon / c _ {s}) \operatorname{div} V = I (\chi).
$$

In an ultra-relativistic gas, $v = c$ , $\epsilon = cp$ , and the specific heat $c_v = 3$ (see SP 1, §44, Problem); the left-hand side of the equation, and therefore $\chi$ , are then zero.

---
