## 题面

> [中文第 8 卷 · §84 · 第 1 题 · 原书 PDF 第 373 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s84-problems.tex) / [英文第 8 卷 · §84 · 第 1 题 · 原书 PDF 第 302 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s84-problems.tex)

一列具有清晰前沿的平面电磁波沿法线入射到半空间 $x>0$ 的边界。半空间内充满磁导率 $\mu=1$ 的透明介质。求透射波的波阵面结构。（A. 索莫菲、L. 布里渊，1914 年。）

## 解答

### 解题思路

把突启的单色波展开成频率分量。载频附近，传播相位的一阶项给出主波到达的群延迟，二阶项决定前沿展宽的形状。真正最早到达的位置还需由高频分量确定。

### 突启信号的透射场

取波在 $t=0$ 到达边界，入射电场的复表示为 $E_0\Theta(t)e^{-i\omega_0t}$，其中 $\Theta$ 为阶跃函数，物理电场取实部。令 $a(\omega)$ 为电场透射系数，$n(\omega)$ 为介质折射率，$k(\omega)=\omega n(\omega)/c$ 为向 $+x$ 传播的波数。则透射场为

$$
E(x,t)=E_0\int_{-\infty}^{\infty}\frac{\mathrm d\omega}{2\pi}\,
a(\omega)e^{ik(\omega)x-i\omega t}
\int_0^\infty e^{i(\omega-\omega_0)\tau}\,\mathrm d\tau.
$$

内层积分可先乘收敛因子 $e^{-0^+\tau}$，再取极限。这一处方保留了入射波在 $t=0$ 突然开启的条件。

### 主波前沿的菲涅耳分布

设载频位于透明频段，$a(\omega)$ 在起主要作用的频带内缓变。定义正向群速度 $u$ 及其在载频处的频率导数 $u'$，

$$
u(\omega)=\left(\frac{\mathrm dk}{\mathrm d\omega}\right)^{-1},
\qquad
u=u(\omega_0)>0,\qquad
u'=\left.\frac{\mathrm du}{\mathrm d\omega}\right|_{\omega_0}.
$$

令 $\xi=\omega-\omega_0$。由 $k''(\omega_0)=-u'/u^2$，有

$$
k(\omega_0+\xi)
=k(\omega_0)+\frac{\xi}{u}-\frac{u'}{2u^2}\xi^2+O(\xi^3).
$$

在 $t\approx x/u$ 的区域，取 $a(\omega)\approx a(\omega_0)$，并保留传播相位到二阶。设 $u'\ne0$，记 $B=x|u'|/u^2$、$s=\operatorname{sgn}(u')$ 和 $y=\tau-t+x/u$。提出载波相位后，频率积分是振荡高斯积分，

$$
\int_{-\infty}^{\infty}\frac{\mathrm d\xi}{2\pi}\,
e^{i\xi y-isB\xi^2/2}
=\frac{e^{-is\pi/4}}{\sqrt{2\pi B}}e^{is y^2/(2B)}.
$$

随后以 $\eta=(\tau-t+x/u)/\sqrt{2B}$ 积分，$\tau=0$ 对应于下限 $w$。由此得到

$$
\frac{E(x,t)}
{E_0a(\omega_0)e^{ik(\omega_0)x-i\omega_0t}}
\simeq
\frac{e^{-is\pi/4}}{\sqrt{\pi}}
\int_w^\infty e^{is\eta^2}\,\mathrm d\eta,
\qquad
w=\frac{x-ut}{\sqrt{2x|u'|}}.
$$

记稳态透射强度为 $I_{\rm ss}$。在同一窄频带近似下，取载波周期平均，并利用两个符号对应的菲涅耳积分互为复共轭，得到

$$
\boxed{
\frac{I(x,t)}{I_{\rm ss}}
\simeq
\frac{1}{\pi}\left|\int_w^\infty e^{i\eta^2}\,\mathrm d\eta\right|^2.
}
$$

在 $w=0$，积分恰为全实轴积分的一半，故 $I=I_{\rm ss}/4$。在主波前方 $w>0$，强度随 $w$ 增大而单调减小。可令 $v=\eta^2-w^2$ 验证这一点。强度对 $w$ 的导数与 $\int_0^\infty \cos v\, (w^2+v)^{-1/2}\,\mathrm dv$ 的负值成正比。对该积分分部积分后，$\sin v$ 的相邻正负半周期由递减的正权重加权，总积分为正。在主波后方 $w<0$，菲涅耳尾项与稳态振幅干涉，使强度围绕 $I_{\rm ss}$ 作衰减振荡。固定 $x$ 时，前沿的特征时间宽度为 $\sqrt{2x|u'|}/u$。若 $u'=0$，二阶展宽消失，前沿形状需由更高阶色散或完整的透射积分确定。

### 最早到达的波前

阶跃开启包含任意高的频率。对具有高频极限 $\varepsilon(\omega)\to1$ 的因果介质，出射波满足 $n(\omega)\to1$，高频传播相位趋于真空形式 $\omega x/c$。从透射积分中提出真空延迟因子 $e^{-i\omega(t-x/c)}$ 后，可用上半平面的因果解析性判断，当 $t<x/c$ 时透射场为零。因此最早的信号前沿以 $c$ 传播。若 $u<c$，最早前沿附近的高频前兆早于 $t=x/u$ 的主波到达。菲涅耳公式只描述载频附近形成的主波前沿，前兆的具体波形取决于更宽频带内的介电响应。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the wave be incident on the boundary of the medium at time $t = 0$ , so that at $x = 0$ the field $(E \text{ or } H)$ of the incident wave is $E = 0$ for $t < 0$ , $E \propto e^{-\omega t_{0}}$ for $t > 0$ . Expanding this field as a Fourier integral with respect to time, we reduce the problem to that of waves of various frequencies and infinite extent incident on the boundary. The amplitude of the Fourier component with frequency $\omega$ is proportional to

$$
\int_ {0} ^ {\infty} e ^ {i (\omega - \omega_ {0}) \tau} \mathrm{d} \tau .
$$

When a wave of frequency $\omega$ is incident, the transmitted wave is of the form $a(\omega)e^{-i\omega t + i\omega x / c}$ , where the amplitude $a(\omega)$ is a slowly varying function of frequency. Hence the wave field in the medium in the present problem is

$$
E \propto \int_ {- \infty} ^ {\infty} \mathrm{d} \omega a (\omega) e ^ {- i \omega t + i \cos x / c} \int_ {0} ^ {\infty} e ^ {i (\omega - \omega_ {0}) \tau} \mathrm{d} \tau .
$$

In the region near the wave front, the important values of $\omega$ in this integral are those close to $\omega_0$ . Using a new variable $\xi = \omega - \omega_0$ , we replace $a(\omega)$ by $a(\omega_0)$ , and expand the exponent in powers of $\xi$ . Omitting unimportant constants and phase factors, we have

$$
E \propto \int_ {0} ^ {\infty} \int_ {- \infty} ^ {\infty} \exp \left\{i \xi \left(\tau - t + \frac {x}{u}\right) - \frac {1}{2} i \xi^ {2} x \frac {u ^ {\prime}}{u ^ {2}} \right\} d \xi d \tau ,
$$

where $u = u(\omega_0)$ is the velocity of propagation (83.10), and $u' = [\mathrm{d}u / \mathrm{d}\omega]_{\omega = \omega_0}$ . Effecting the integration over $E$ we easily bring $E$ to the form

$$
E \propto \int_ {w} ^ {\infty} e ^ {\pm i \eta^ {2}} \mathrm{d} \eta , \qquad w = (x - u t) / \sqrt {(2 x | u ^ {\prime} |)},
$$

<!-- Source PDF p. 303 -->

the sign in the exponent depending on that of $u'$ . The intensity distribution near the wave front is given by

$$
I \propto \left| \int_ {w} ^ {\infty} e ^ {i \eta^ {2}} \mathrm{d} \eta \right| ^ {2}.
$$

This expression is of the same form as that which gives the intensity distribution near the edge of the shadow in Fresnel diffraction (see Fields, §60). For $w > 0$ the intensity decreases monotonically with increasing $w$ , but for $w < 0$ it oscillates with decreasing amplitude about a constant value to which it tends as $w \to -\infty$ .

At large distances preceding the front here considered there are found "precursors" propagated with velocity $c$ . These correspond to the high-frequency Fourier components, for which $\varepsilon \to 1$ .

---
