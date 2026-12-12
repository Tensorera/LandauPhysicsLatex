## 题面

> [中文第 6 卷 · §74 · 第 4 题 · 原书 PDF 第 339 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex) / [英文第 6 卷 · §74 · 第 4 题 · 原书 PDF 第 299 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex)

平衡半径为 $R$ 的球体作小幅径向脉动，球面各点的径向速度均为给定的任意时间函数 $u(t)$。求球体辐射的声波。

## 解答

### 解题思路

球对称的向外传播波可写成一个延迟函数除以 $r$。在球面上对它求径向导数时，传播延迟和几何衰减各产生一项，两项一起给出决定波形的一阶方程。

### 求因果辐射场

设 $c$ 为声速，$\rho$ 为平衡密度。令 $s=t-(r-R)/c$，即观察点接收到的波离开球面的时刻。无入射声波时，取 $\varphi(r,t)=f(s)/r$。由

$$
v_r(r,t)=\partial_r\varphi
=-\frac{f'(s)}{cr}-\frac{f(s)}{r^2}
$$

和球面条件 $v_r(R,t)=u(t)$ 得

$$
f'(t)+\frac{c}{R}f(t)=-Rc\,u(t).
$$

乘以积分因子 $e^{ct/R}$ 并积分。取由给定球面运动激发的因果响应，即球在过去静止时流体也静止，或对持续驱动取过去有界的解，得到

$$
\boxed{
\varphi(r,t)=-\frac{cR}{r}
\int_{-\infty}^{s}e^{-c(s-\tau)/R}u(\tau)\,\mathrm d\tau .
}
$$

压强扰动为 $p'(r,t)=-\rho f'(s)/r$，径向流速由上面的求导式给出。若球在 $t=0$ 停止脉动，则在 $s>0$ 时方程只剩齐次项，于是

$$
\varphi(r,t)=\frac{f(0)}{r}e^{-cs/R},\qquad t>\frac{r-R}{c}.
$$

因此，停振的影响在 $(r-R)/c$ 后到达观察点。若 $f(0)\ne0$，此后的波尾以时间常数 $R/c$ 衰减。

### 慢变与快变极限

设 $T$ 是 $u(t)$ 显著变化的时间尺度。若 $T\gg R/c$，指数核主要采样 $s-\tau\lesssim R/c$ 的历史，可在积分中用 $u(s)$ 代替 $u(\tau)$。核的积分为 $R/c$，因此

$$
\varphi(r,t)\simeq-\frac{R^2}{r}u(s)
\simeq-\frac{R^2}{r}u\left(t-\frac{r}{c}\right).
$$

后一式省略了相对于 $T$ 很小的时间偏移 $R/c$，可用于 $r\gg R$ 的长波辐射场。

若 $T\ll R/c$，且驱动是持续时间约为 $T$ 的短脉冲，在脉冲到达期间可把积分中的指数核近似取为 $1$。这给出

$$
\varphi(r,t)\simeq-\frac{cR}{r}\int_{-\infty}^{s}u(\tau)\,\mathrm d\tau,
\qquad
v_r(r,t)\simeq\frac{R}{r}u(s).
$$

速度近似可由精确关系 $v_r=Ru(s)/r+(1/(Rr)-1/r^2)f(s)$ 看出。脉冲期间 $f$ 的典型量级为 $cRT$ 乘以球面速度的典型值，故修正项的典型相对量级为 $cT/R$。对纯高频谐波，也可用 $f'(s)\simeq-Rc\,u(s)$，并取同频的原函数。若任意波形还含有慢变分量，或要计算短脉冲过后的波尾，应使用指数核的完整表达式。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek a solution in the form $\phi = f(t') / r$ , where $t' = t - (r - R) / c$ , and determine $f$ from the boundary condition $\partial \phi / \partial r = u(t)$ for $r = R$ . This gives the equation $\mathrm{d}f / \mathrm{d}t + cf(t) / R = -Rcu(t)$ . Solving this linear equation and replacing $t$ by $t'$ in the solution for $f$ , we obtain

$$
\phi (r, t) = - \frac {c R}{r} e ^ {- c \tau^ {\prime} / R} \int_ {- \infty} ^ {t ^ {\prime}} u (\tau) e ^ {c \tau / R} d \tau .\tag{1}
$$

If the oscillations of the sphere cease at some instant, say $t = 0$ (i.e. $u(\tau) = 0$ for $\tau > 0$ ), then the potential at a distance $r$ from the centre will have the form $\phi = \text{constant} \times e^{-\alpha / R}$ after the instant $t = (r - R) / c$ , i.e. it will diminish exponentially.

Let $T$ be the time during which the velocity $u(t)$ changes appreciably. If $T \gg R/c$ , i.e. if the wavelength of the emitted waves $\lambda \sim cT \gg R$ , then we can take the slowly varying factor $u(r)$ outside the integral in (1), replacing it by $u(t')$ . For distances $r \gg R$ , we then obtain $\phi = -(R^2/r)u(t-r/c)$ , in accordance with formula (74.8). If, on the other hand, $T \ll R/c$ , we obtain in a similar manner

$$
\phi = - \frac {c R}{r} \int_ {- \infty} ^ {t ^ {\prime}} u (\tau) \mathrm{d} \tau , v = \partial \phi / \partial r = (R / r) u (t ^ {\prime}),
$$

in accordance with formula (74.4).

---
