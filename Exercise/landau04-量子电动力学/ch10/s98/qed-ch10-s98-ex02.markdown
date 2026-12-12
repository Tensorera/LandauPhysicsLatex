## 题面

> [中文第 4 卷 · §98 · 第 2 题 · 原书 PDF 第 447 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s98-problems.tex) / [英文第 4 卷 · §98 · 第 2 题 · 原书 PDF 第 452 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s98-problems.tex)

在两个极端相对论电子碰撞的质心系中，求同时发射两个软光子的截面。两个光子分别飞向相反的方向区域，每个区域与相应电子的运动方向成小角度。取 $\hbar=c=1$。

## 解答

### 解题思路

把两个近乎反向的辐射锥分别配给两个电子，并在固定弹性散射角下将两个软光子发射因子相乘。由于小角处有两个随 $\theta^2$ 消失的发射因子，角积分在零点收敛，计算系数时须保留发射因子的完整角度依赖。

### 两个方向区域的发射截面

设每个电子的质心系能量为 $\varepsilon\gg m$，两个光子的能量为 $\omega_1,\omega_2\ll\varepsilon$。电子质心系散射角记为 $\theta$，两条电子线的散射角相同。每个电子的主要辐射集中在它的运动方向附近，角宽量级为 $m/\varepsilon$。在一个电子的窄锥内，另一电子的软电流没有同样的共线增强。题意取两个相反方向区域内的角积分，每个区域包含相应的主辐射锥。

在领先软光子近似下，两个光子各给出一个单光子因子。以所在方向区域标记光子 $1$ 和 $2$，每个事件只计一次，故有

$$
\mathrm d\sigma
=\mathrm d\sigma_{\mathrm{el}}\,\alpha^2 F(\xi)^2
\frac{\mathrm d\omega_1}{\omega_1}\frac{\mathrm d\omega_2}{\omega_2},
\qquad
\xi=\frac{\varepsilon}{m}\sin\frac{\theta}{2},
$$

其中

$$
F(\xi)=\frac{2}{\pi}(t\coth t-1),
\qquad t=2\operatorname{arsinh}\xi.
$$

小角弹性散射由单光子交换的库仑极点主导。用 $s\simeq4\varepsilon^2$ 表示质心能量平方、$t_{\mathrm{el}}\simeq-\varepsilon^2\theta^2$ 表示弹性动量转移平方，领先振幅平方为 $4(4\pi\alpha)^2s^2/t_{\mathrm{el}}^2$。由二体截面公式得 $\mathrm d\sigma_{\mathrm{el}}/\mathrm dt_{\mathrm{el}}\simeq4\pi\alpha^2/t_{\mathrm{el}}^2$，即

$$
\mathrm d\sigma_{\mathrm{el}}\simeq
4r_e^2\frac{m^2}{\varepsilon^2}\frac{\mathrm d\Omega}{\theta^4},
\qquad r_e=\frac{\alpha}{m}.
$$

这里用沿各自入射方向的出射电子确定小散射角。对于全同电子，交换两个末态电子的标记会给出同一个末态，因而只需计入一次这个小角区。

### 计算散射角积分

由于 $F(\xi)\propto\xi^2$，截面在 $\theta\to0$ 时按 $\theta\,\mathrm d\theta$ 变化。较大角度处，积分因 $F(\xi)$ 只按对数增长而迅速收敛。于是主要贡献来自 $\theta\sim m/\varepsilon$，可在领先阶取 $\theta\simeq2m\xi/\varepsilon$，把 $\xi$ 的积分范围延伸到 $[0,\infty)$。代入 $\mathrm d\Omega\simeq2\pi\theta\,\mathrm d\theta$ 得

$$
\mathrm d\sigma_{\omega_1\omega_2}
=2\pi r_e^2\alpha^2
\frac{\mathrm d\omega_1}{\omega_1}\frac{\mathrm d\omega_2}{\omega_2}
\int_0^\infty F(\xi)^2\frac{\mathrm d\xi}{\xi^3}.
$$

令 $\xi=\sinh(t/2)$，则最后的积分为 $4J/\pi^2$，其中

$$
J=\int_0^\infty w(t)(t\coth t-1)^2\,\mathrm dt,
\qquad
w(t)=\frac{\cosh(t/2)}{2\sinh^3(t/2)}.
$$

为求 $J$，先从 $t=\delta>0$ 积分，再令 $\delta\to0$，以保留展开后各项在小 $t$ 处的抵消。令 $q=e^{-t}$，由 $w=2q(1+q)/(1-q)^3$ 和 $\coth t=(1+q^2)/(1-q^2)$ 展开得

$$
\begin{aligned}
w&=\sum_{n=1}^{\infty}2n^2q^n,\\
w\coth t&=\sum_{n=1}^{\infty}\frac{2n^3+4n}{3}q^n,\\
w\coth^2t&=\sum_{n=1}^{\infty}
\left[\frac{n^4}{6}+\frac{4n^2}{3}+\frac{1-(-1)^n}{4}\right]q^n.
\end{aligned}
$$

将级数代入 $w(t)(t\coth t-1)^2$。记 $S_j(\delta)=\sum_{n\ge1}n^j e^{-n\delta}$，逐项积分 $t^2e^{-nt}$、$te^{-nt}$ 和 $e^{-nt}$，可将多项式系数的贡献合并为

$$
\frac{\delta^2}{6}S_3-\delta S_2+S_1+\frac{4\delta^2}{3}S_1.
$$

由 $S_0=1/(e^\delta-1)$ 逐次微分，得 $S_1=\delta^{-2}-1/12+O(\delta^2)$、$S_2=2\delta^{-3}+O(\delta)$、$S_3=6\delta^{-4}+O(1)$。发散项相消，有限部分为 $-1/12+4/3=5/4$。其余只含奇数 $n$ 的贡献可直接取 $\delta=0$，用 $\int_0^\infty t^2e^{-nt}\,\mathrm dt=2/n^3$ 得 $\sum_{n\text{ 为奇数}}1/n^3=(7/8)\zeta(3)$。故

$$
J=\frac54+\frac78\zeta(3).
$$

代回得到同时发射的截面

$$
\boxed{
\mathrm d\sigma_{\omega_1\omega_2}
=\frac{2}{\pi}\left[5+\frac72\zeta(3)\right]
r_e^2\alpha^2
\frac{\mathrm d\omega_1}{\omega_1}\frac{\mathrm d\omega_2}{\omega_2}
\simeq 5.9\,r_e^2\alpha^2
\frac{\mathrm d\omega_1}{\omega_1}\frac{\mathrm d\omega_2}{\omega_2}.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Photons moving in opposite directions are emitted by different electrons, each in the direction of its motion. The cross-section for simultaneous emission is

$$
\left. \begin{array}{l} d \sigma = d \sigma_ {\mathrm{el}} \cdot \alpha F (\xi) \frac {d \omega_ {1}}{\omega_ {1}} \cdot \alpha F (\xi) \frac {d \omega_ {2}}{\omega_ {2}}, \\ \xi = (\varepsilon / m) \sin \frac {1}{2} \theta , \end{array} \right\}\tag{6}
$$

where $\varepsilon$ is the energy of each electron, $\theta$ the scattering angle in the centre-of-mass system; $\theta$ is the same for each electron. No factor $\frac{1}{2}$ is needed in the cross-section, since the photons are certainly emitted in different directions. The cross-section for elastic scattering of the electrons through small angles in the centre-of-mass system, in the ultra-relativistic case, is the same as (4); cf. (81.11). Unlike (1), the cross-section (6) behaves as $\theta d\theta$ when $\theta \to 0$ , and the integral therefore converges. On the one hand, this enables us to extend the integration to $\theta = 0$ , without any difficulty that the method might cease to be applicable. On the other hand, the main contribution to the integrated cross-section now comes from the region $\theta \sim m/\varepsilon$ , not $\theta \ll m/\varepsilon$ , and so the exact expression (2) has to be used. The result of integrating the cross-section over scattering angles is

$$
\begin{array}{r l} d \sigma_ {\omega_ {1} \omega_ {2}} & = \frac {2}{\pi} [ 5 + \frac {7}{2} \zeta (3) ] r _ {e} ^ {2} \alpha^ {2} \frac {d \omega_ {1}}{\omega_ {1}} \frac {d \omega_ {2}}{\omega_ {2}} \\ & = 5. 9 r _ {e} ^ {2} \alpha^ {2} \frac {d \omega_ {1}}{\omega_ {1}} \frac {d \omega_ {2}}{\omega_ {2}}, \end{array}
$$

the value of the Riemann zeta function being $\zeta(3)=1.202$ .

---
