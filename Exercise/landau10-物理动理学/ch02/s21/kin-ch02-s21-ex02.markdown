## 题面

> [中文第 10 卷 · §21 · 第 2 题 · 原书 PDF 第 98 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch02-ex-s21-problems.tex) / [英文第 10 卷 · §21 · 第 2 题 · 原书 PDF 第 101 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch02-ex-s21-problems.tex)

应用福克尔–普朗克方程，求重粒子在平衡轻气体中的迁移率。设轻气体的温度为 $T$，重粒子受到均匀弱外力 $\boldsymbol F$。迁移率 $b$ 定义为定态平均漂移速度与外力之间的线性系数 $\overline{\boldsymbol v}=b\boldsymbol F$。

## 解答

### 解题思路

迁移率只涉及动量分布的一阶矩。将福克尔–普朗克方程乘以动量并积分，就能直接求出气体产生的平均阻力，再用它与外力的平衡确定漂移速度。

### 平均动量的定态平衡

设重粒子质量为 $M$，$f(\boldsymbol p,t)$ 按 $\int f\,\mathrm d^3p=1$ 归一化。重粒子速率远小于轻粒子速率时，取动量扩散系数 $B$ 为常数。以 $T$ 表示能量单位下的温度，方程（21.9）加上外力项后为

$$
\partial_t f+\boldsymbol F\cdot\nabla_{\boldsymbol p}f
=
B\nabla_{\boldsymbol p}\cdot
\left(\nabla_{\boldsymbol p}f+\frac{\boldsymbol p}{MT}f\right).
$$

括号内的漂移项保证无外力时 $f_0\propto e^{-p^2/(2MT)}$ 的动量通量为零。将方程乘以 $p_i$ 后积分，分部积分的边界项在 $|\boldsymbol p|\to\infty$ 时消失。外力项在等式左边给出 $-F_i$，扩散项积分为零，漂移项给出 $-B\overline{p_i}/(MT)$。于是

$$
\frac{\mathrm d\overline{\boldsymbol p}}{\mathrm dt}
=\boldsymbol F-\frac{B}{MT}\overline{\boldsymbol p}.
$$

取定态并用 $\overline{\boldsymbol v}=\overline{\boldsymbol p}/M$，得 $\overline{\boldsymbol v}=(T/B)\boldsymbol F$。代入上一题的扩散系数，得到

$$
\boxed{
b=\frac{T}{B}
=\frac{3mT}{N\langle p'^3\sigma_{\mathrm t}(p')\rangle}
}.
$$

这里 $m$、$N$ 分别是轻粒子的质量和数密度，平均取遍轻气体的平衡动量分布，$\sigma_{\mathrm t}$ 为输运截面。$B>0$，所以平均漂移沿外力方向。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When an external field is present, a term F . ∂fl ∧ p is added to the left-hand side of (21.9), F being the force acting on the particle. Assuming this force to be small, we seek a steady solution of the equation in the form $f = f_{0} + \delta f$ , where $f_{0}$ is the Maxwellian distribution and $\delta f \ll f_{0}$ . The equation for $\delta f$ is then

$$
\mathbf {B} \frac {\partial}{\partial \mathbf {p}} \cdot \left(\frac {\partial \delta f}{\partial \mathbf {p}} + \frac {\mathbf {p}}{M T} \delta f\right) = \mathbf {F} \cdot \frac {\partial f _ {0}}{\partial \mathbf {p}}.
$$

Hence

$$
\mathbf {B} \left(\frac {\partial \delta f}{\partial \mathbf {p}} + \frac {\mathbf {p}}{M T} \delta f\right) = \mathbf {F} f _ {0},
$$

<!-- Source PDF p. 102 -->

and so $\delta f = f_{0}F$ . p/B. The mobility $b$ is the coefficient in the equation

$$
\bar {\mathbf {v}} = \int \delta f. \mathbf {v} d ^ {3} p = b \mathbf {F}.
$$

A calculation of the integral gives

$$
b = T / B = 3 m T / N (\sigma_ {i} p ^ {i}).
$$

in agreement with (12.4).

---
