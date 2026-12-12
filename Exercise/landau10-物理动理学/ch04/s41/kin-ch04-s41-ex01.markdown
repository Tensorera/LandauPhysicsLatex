## 题面

> [中文第 10 卷 · §41 · 第 1 题 · 原书 PDF 第 172 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch04-ex-s41-problems.tex) / [英文第 10 卷 · §41 · 第 1 题 · 原书 PDF 第 182 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch04-ex-s41-problems.tex)

§34 已证明，波矢为 $\boldsymbol k$ 的电子密度微扰因朗道阻尼而消失后，分布函数的微扰仍含有振荡因子 $\exp(-i\boldsymbol k\cdot\boldsymbol v\,t)$，见式（34.16）。求在 $t\gg 1/(k\bar v)$ 时，库仑碰撞对这种振荡造成的阻尼。其中 $k=|\boldsymbol k|$，$\bar v$ 为电子的典型速率。

## 解答

### 解题思路

自由飞行的相位在速度空间产生尺度约为 $1/(kt)$ 的细结构。把这一快变相位提出来，再对朗道碰撞积分保留速度扩散的主项，就能得到随时间增长的瞬时衰减率。

### 从碰撞积分求振幅方程

设 $f_0$ 为平衡分布，$\boldsymbol p=m\boldsymbol v$ 为电子动量。写成

$$
f=f_0+\delta f,\qquad
\delta f=a(t,\boldsymbol v)
\exp(i\boldsymbol k\cdot\boldsymbol r-i\boldsymbol k\cdot\boldsymbol v\,t),
$$

其中 $\boldsymbol r$ 为位置，$a$ 在速度空间的变化尺度远大于 $1/(kt)$。自由输运算符作用于上式时，空间与时间的相位导数相消，因此

$$
\left(\partial_t+\boldsymbol v\cdot\nabla_{\boldsymbol r}\right)\delta f
=e^{i\boldsymbol k\cdot\boldsymbol r-i\boldsymbol k\cdot\boldsymbol v\,t}
\,\partial_t a.
$$

朗道碰撞项写成动量通量的负散度 $-\partial s_\alpha/\partial p_\alpha$。在线性化通量的被积式中，作用于当前动量 $\boldsymbol p$ 的导数给出大因子

$$
-f_0(\boldsymbol p')\frac{\partial\delta f(\boldsymbol p)}{\partial p_\beta}
\simeq \frac{i k_\beta t}{m}f_0(\boldsymbol p')\,\delta f(\boldsymbol p).
$$

含有 $\delta f(\boldsymbol p')$ 的项带有快变因子 $\exp(-i\boldsymbol k\cdot\boldsymbol v'\,t)$，对 $\boldsymbol p'$ 积分时受到相消抑制。对平衡分布或慢变振幅求导的项则缺少 $kt$ 的增强。把碰撞核对 $f_0(\boldsymbol p')$ 的积分记为动量扩散张量 $D_{\alpha\beta}(\boldsymbol p)$，便有

$$
s_\alpha\simeq \frac{it}{m}D_{\alpha\beta}k_\beta\,\delta f.
$$

再取负散度时，主项仍是对相位求导。令 $b_{\alpha\beta}=D_{\alpha\beta}/m^2$ 为速度扩散张量，对重复指标求和，得到

$$
\frac{\partial a}{\partial t}
=-k_\alpha k_\beta b_{\alpha\beta}(\boldsymbol v)t^2a.
$$

扩散张量半正定，故右边的实系数给出衰减。积分后，晚时渐近解为

$$
a(t,\boldsymbol v)=a_0(\boldsymbol v)
\exp\!\left[-\frac13 k_\alpha k_\beta b_{\alpha\beta}(\boldsymbol v)t^3\right].
$$

$a_0$ 是由较早时段匹配确定的振幅。若从已进入晚时区间的 $t_0$ 开始积分，指数中的 $t^3$ 应换成 $t^3-t_0^3$，振幅常数相应取为 $a(t_0,\boldsymbol v)$。

### 阻尼时间与适用范围

以 $\nu$ 表示典型碰撞频率。典型电子的速度扩散系数为 $b_{\alpha\beta}\sim\bar v^2\nu$，故衰减指数的量级是 $\nu(k\bar v)^2t^3$。令其达到单位量级，得到

$$
\tau_{\mathrm d}\sim [\nu(k\bar v)^2]^{-1/3}.
$$

在 $k\bar v\gg\nu$ 的近无碰撞条件下，$1/(k\bar v)\ll\tau_{\mathrm d}\ll1/\nu$。速度空间的细结构因此可以在通常的碰撞弛豫时间之前被抹平。

对典型速度，振幅指数在速度空间的变化须慢于自由飞行相位的变化。这要求 $\nu(k\bar v)^2t^3\ll k\bar v t$，即

$$
t\ll(\nu k\bar v)^{-1/2}.
$$

这一上限具有时间量纲，给出的英文 OCR 漏掉了指数的负号。把上限尺度代入衰减指数作量级估算，得到 $\sqrt{k\bar v/\nu}$，所以原解中的 $\exp[-\sqrt{k\bar v/\nu}]$ 描述的是接近适用上限时的衰减量级。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek the distribution function in the form

$$
f = f _ {0} + \delta f, \quad \delta f = a (t, v) e ^ {- i k _ {1} v t + i k _ {2} r}.\tag{1}
$$

where $\delta f$ is the perturbation of the equilibrium distribution $f_{\theta}$ , and $a$ is a slowly varying function of the velocity (changing appreciably only over ranges $-\hat{e} \gg 1 / kt$ ). On substituting (1) in (41.12), we need retain in the integrand only the term

$$
- f _ {0} (\mathbf {p} ^ {\prime}) \partial \delta f (\mathbf {p}) / \partial \mathbf {p} \approx (i / m) \mathbf {k} t \delta f (\mathbf {p}) f _ {0} (\mathbf {p} ^ {\prime});
$$

the remaining terms make only a small contribution, either because the integral is made small by the rapidly oscillating factor $\exp(-\mathrm{i}k\cdot\sqrt{t})$ or because they do not contain the factor $kt\gg 1/\varepsilon$ . For the latter reason, too, only the exponential factor need be differentiated in the calculation of divs. The transport equation then gives

$$
\partial a / \partial t = - k _ {o} k _ {\beta} b _ {o \beta} t ^ {2} a,
$$

where in order of magnitude the coefficients $b_{\alpha \beta} \sim \overline{e^2}\nu$ , with $\nu$ the collision frequency. Hence

$$
a (t, \mathbf {v}) = a _ {0} (\mathbf {v}) \exp \{- 1 k _ {n} k _ {p} b _ {e p} t ^ {3} \},\tag{2}
$$

and so the damping time of the oscillations is

$$
\tau_ {d} \sim \nu^ {- 1 / 3} (k \bar {v}) ^ {- 2 / 3}.
$$

Since the whole theory of Landau damping is valid only if $k\bar{\epsilon} \gg \nu$ , we have $\tau_d \ll 1 / \nu$ . The result (2) is correct if the exponent in it is small compared with the exponent $kvt$ in (1); for this to be so, we must have $t \ll (\nu k\bar{\epsilon})^{1 / 2}$ . In this time, the oscillations are damped by a factor $\exp[-\sqrt{(k\bar{\epsilon} / \nu)}]$ .

---
