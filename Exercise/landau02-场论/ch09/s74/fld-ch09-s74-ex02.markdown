## 题面

> [中文第 2 卷 · §74 · 第 2 题 · 原书 PDF 第 241 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s74-problems.tex) / [英文第 2 卷 · §74 · 第 2 题 · 原书 PDF 第 214 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s74-problems.tex)

带电粒子在均匀磁场中以速度 $v$ 作圆周运动。求大谐波次数 $n$ 时，第 $n$ 次谐波的总辐射功率 $I_n$ 的渐近公式。采用高斯单位制。中文题面取 $v\ll c$；英文题面取速度不接近光速，下面同时给出公式适用的更广范围。

## 解答

### 解题思路

第 $n$ 次谐波的角分布含有 $J_n(n\beta\cos\theta)$，其中 $\theta$ 从轨道平面量起。大 $n$ 时，这个函数在轨道平面附近最大；先求指数在 $\theta=0$ 附近的曲率，再对这一窄角区作高斯积分。

### 谐波的角分布与贝塞尔渐近式

设粒子的质量、电荷为 $m,e$，磁场大小为 $H$。记 $\beta=v/c$、$s=\sqrt{1-\beta^2}$，轨道角频率为 $\Omega=|e|Hs/(mc)$。对圆周轨道的延迟相位作傅里叶展开，两个横向偏振的振幅分别正比于 $\beta J_n'(z)$ 和 $\tan\theta\,J_n(z)$，其中 $z=n\beta\cos\theta$，撇号表示对整个自变量微分。按正频率谐波计算实场的周期平均能流，得到

$$
\frac{\mathrm d I_n}{\mathrm d\Omega_{\rm s}}
=\frac{e^2n^2\Omega^2}{2\pi c}
\left[\beta^2 J_n'(z)^2+\tan^2\theta\,J_n(z)^2\right],
$$

其中 $\mathrm d\Omega_{\rm s}$ 为立体角元。令 $\varepsilon=\beta\cos\theta$、$q=\sqrt{1-\varepsilon^2}$，并记

$$
F(\varepsilon)=q+\ln\frac{\varepsilon}{1+q}.
$$

在 $nq^3\gg1$ 时，大阶贝塞尔渐近式及其导数的首项为

$$
J_n(n\varepsilon)\sim\frac{\exp[nF(\varepsilon)]}{\sqrt{2\pi n q}},
\qquad
J_n'(n\varepsilon)\sim\frac{q}{\varepsilon}J_n(n\varepsilon).
$$

导数的首项来自指数，因为 $F'(\varepsilon)=q/\varepsilon$，而对 $n\varepsilon$ 微分时要乘 $1/n$。英文转录把指数中的 $\varepsilon^2$ 误写成了 $\varepsilon^9$。这里的指数和导数都由同一个 $q=\sqrt{1-\varepsilon^2}$ 确定。

### 对观察方向积分

在 $\theta=0$ 附近，$\varepsilon=\beta(1-\theta^2/2+\cdots)$，从而

$$
F(\beta\cos\theta)=F(\beta)-\frac{s}{2}\theta^2+O(\theta^4)
$$

（展开系数取固定 $\beta$）。平方振幅的角宽约为 $(ns)^{-1/2}$。在 $ns^3\gg1$ 时，角宽远小于 $s$，所以主贡献区内 $\beta^2J_n'^2\simeq s^2J_n^2$，而 $\tan^2\theta\,J_n^2$ 相对较小。用 $\mathrm d\Omega_{\rm s}=2\pi\cos\theta\,\mathrm d\theta$ 进行积分，得到

$$
I_n\sim
\frac{e^2n\Omega^2s}{2\pi c}\exp[2nF(\beta)]
\int_{-\infty}^{\infty}e^{-ns\theta^2}\,\mathrm d\theta
=\frac{e^2\Omega^2\sqrt{ns}}{2\sqrt\pi\,c}\exp[2nF(\beta)].
$$

代入 $\Omega$，结果为

$$
\boxed{\displaystyle
I_n\sim\frac{e^4H^2\sqrt n}{2\sqrt\pi\,m^2c^3}
(1-\beta^2)^{5/4}
\left[
\frac{\beta}{1+\sqrt{1-\beta^2}}
\exp\!\left(\sqrt{1-\beta^2}\right)
\right]^{2n},
\qquad n(1-\beta^2)^{3/2}\gg1.}
$$

英文转录的前因子误把 $m^2c^3$ 放进了平方根。由 $e^2\Omega^2/c$ 的功率量纲以及 $\Omega=|e|Hs/(mc)$ 可确定分母应为 $\sqrt\pi\,m^2c^3$。当 $\beta\ll1$ 时，方括号的首项为 $\beta\exp(1)/2$；若要在 $2n$ 次幂内只保留这个首项，还需 $n\beta^2\ll1$。在接近光速的另一端，$F(\beta)=s-\operatorname{artanh}s=-s^3/3+O(s^5)$，所以在与超相对论高频近似重叠的区间内，指数因子化为 $\exp(-2ns^3/3)$。把它用作整个指数因子的相对近似时，还要求 $ns^5\ll1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We use the well known asymptotic formula of the theory of Bessel functions

$$
J _ {n} (n \varepsilon) = \frac {1}{\sqrt {2 \pi n} (1 - \varepsilon^ {2}) ^ {1 / 4}} \left[ \frac {\varepsilon}{1 + \sqrt {1 - \varepsilon^ {2}}} e ^ {\sqrt {1 - \varepsilon^ {9}}} \right] ^ {n},
$$

which is valid for $n(1 - \varepsilon^2)^{3/2} \gg 1$ . Using this formula, we find from (74.9):

$$
I _ {n} = \frac {e ^ {4} H ^ {2} n ^ {1 / 2}}{2 \sqrt {\pi m ^ {2} c ^ {3}}} \left(1 - \frac {v ^ {2}}{c ^ {2}}\right) ^ {5 / 4} \left[ \frac {\frac {v}{c}}{1 + \sqrt {1 - \frac {v ^ {2}}{c ^ {2}}}} e ^ {\sqrt {1 - \frac {v ^ {2}}{c ^ {2}}}} \right] ^ {2 n}.
$$

This formula is applicable for $n[1-(v^{2}/c^{2})]^{3/2} \gg 1$ ; if in addition $1-(v^{2}/c^{2})$ is small, the formula goes over into (74.15).

[Source: The Classical Theory of Fields, §74, Problem 2, English PDF p. 214.]

---
