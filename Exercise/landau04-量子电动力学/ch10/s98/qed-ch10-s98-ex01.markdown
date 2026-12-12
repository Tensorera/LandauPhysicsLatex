## 题面

> [中文第 4 卷 · §98 · 第 1 题 · 原书 PDF 第 446 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s98-problems.tex) / [英文第 4 卷 · §98 · 第 1 题 · 原书 PDF 第 451 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s98-problems.tex)

求极端相对论电子在原子核库仑场中发生轫致辐射时，所发射软光子的谱分布。取 $\hbar=c=1$，忽略原子核反冲。

## 解答

### 解题思路

先把固定散射角下的软光子发射概率乘以弹性散射截面。小角区里，辐射因子随散射角的平方减小，而库仑截面随散射角的四次方增大，因而需要找出产生对数的角度上下限。

### 积分光子方向

设电子质量为 $m$，初、末能量为 $\varepsilon,\varepsilon'=\varepsilon-\omega$，其中 $\varepsilon\gg m$、$\omega\ll\varepsilon$。设 $Z$ 为核电荷数，$r_e=\alpha/m$ 为经典电子半径，$\theta$ 为相应弹性过程的电子散射角。记该弹性过程中电子的初、末四速度为 $u,u'$，光子方向四矢量为 $n=(1,\hat{\mathbf k})$。软光子截面在领先阶分解为弹性截面乘以发射因子

$$
\mathrm d\sigma
=\mathrm d\sigma_{\mathrm{el}}\,
\frac{\alpha}{4\pi^2}\frac{\mathrm d\omega}{\omega}
\int \mathrm d\Omega_k
\left[-\left(\frac{u}{u\cdot n}-\frac{u'}{u'\cdot n}\right)^2\right].
$$

采用时间分量平方为正的度规。这个角积分可在 $u$ 的静止系计算，因为光行方向的立体角变换与被积式的变换相抵消。令 $u\cdot u'=\cosh t$，相对速度为 $\beta=\tanh t$。两个平方项的角平均各为 $1$，交叉项的角平均由

$$
\frac12\int_{-1}^{1}\frac{\mathrm d\mu}{1-\beta\mu}
=\frac{\operatorname{artanh}\beta}{\beta}
=t\coth t
$$

给出，其中 $\mu$ 是光子方向与 $u'$ 的空间方向夹角的余弦。因此

$$
\mathrm d\sigma=\alpha F(\xi)\frac{\mathrm d\omega}{\omega}
\,\mathrm d\sigma_{\mathrm{el}},
\qquad
F(\xi)=\frac{2}{\pi}(t\coth t-1).
$$

在弹性运动学下，$u\cdot u'=1+2\xi^2$，其中 $\xi=(p/m)\sin(\theta/2)$，$p$ 是电子动量大小。故 $t=2\operatorname{arsinh}\xi$，并有

$$
F(\xi)=\frac{2}{\pi}
\left[
\frac{1+2\xi^2}{\xi\sqrt{1+\xi^2}}
\ln\!\left(\xi+\sqrt{1+\xi^2}\right)-1
\right].
$$

### 散射角积分及其截断

当 $\theta\ll m/\varepsilon$ 时，$\xi\simeq\varepsilon\theta/(2m)\ll1$。由 $t\coth t=1+t^2/3+O(t^4)$ 得

$$
F(\xi)\simeq\frac{8}{3\pi}\xi^2.
$$

小角库仑弹性截面为 $\mathrm d\sigma_{\mathrm{el}}\simeq 4Z^2r_e^2(m^2/\varepsilon^2)\mathrm d\Omega/\theta^4$。利用 $\mathrm d\Omega\simeq2\pi\theta\,\mathrm d\theta$，得到对数区间内的谱

$$
\mathrm d\sigma_\omega
\simeq\frac{16}{3}Z^2\alpha r_e^2
\frac{\mathrm d\omega}{\omega}\frac{\mathrm d\theta}{\theta}.
$$

上限由 $\xi\sim1$ 给出，即 $\theta_{\max}\sim m/\varepsilon$。再增大散射角时，$F$ 的增长变为 $F\sim(4/\pi)\ln\xi$，角积分的尾部按 $\theta^{-3}$ 乘一个对数衰减，只给出非对数项。

下限由发射光子时核所受的纵向动量转移决定。对近共线发射，用 $p\simeq\varepsilon-m^2/(2\varepsilon)$ 和 $p'\simeq\varepsilon'-m^2/(2\varepsilon')$，得

$$
q_{\parallel,\min}=p-p'-\omega
\simeq\frac{m^2\omega}{2\varepsilon\varepsilon'}.
$$

在光子的主要辐射角 $\sim m/\varepsilon$ 内，非零发射角带来的纵向转移仍为这个量级。用 $q_\perp\simeq\varepsilon\theta$ 表示相应弹性过程的横向转移。只有 $q_\perp$ 大于纵向转移，库仑分母才可按纯横向转移计算并产生上述对数。因此 $\theta_{\min}\sim m^2\omega/\varepsilon^3$。中文所给式 (3) 的下限少了一个 $\varepsilon$，原写法有能量量纲，而这里的角度下限是无量纲的。

以对数精度取上下限之比，得到

$$
\boxed{
\mathrm d\sigma_\omega
=\frac{16}{3}Z^2\alpha r_e^2\frac{\mathrm d\omega}{\omega}
\ln\frac{\varepsilon^2}{m\omega}
\quad\text{（对数精度）}.
}
$$

上下限附近的完整运动学决定对数以外的常数项。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Integration of (98.8) over $d_{ok}$ gives

$$
d \sigma = \alpha F (\xi) (d \omega / \omega) d \sigma_ {\mathrm{el}},\tag{1}
$$

where

$$
\left. \begin{array}{c} F (\xi) = \frac {2}{\pi} \left[ \frac {2 \xi^ {2} + 1}{\xi \sqrt {(\xi^ {2} + 1)}} \log (\xi + \sqrt {(\xi^ {2} + 1)}) - 1 \right], \\ \xi = \frac {| \mathbf {p} |}{m} \sin \frac {1}{2} \theta , \end{array} \right\}\tag{2}
$$

p being the electron momentum and $\theta$ the scattering angle. In the ultra-relativistic case, the most important range of angles is

$$
m ^ {2} \omega / \varepsilon^ {3} \ll \theta \ll m / \varepsilon ;\tag{3}
$$

the lower limit is given by the condition (98.10), and the upper limit is discussed below. Here $\xi \approx \varepsilon \theta / 2m \ll 1$ , so that

$$
F (\xi) \approx (8 / 3 \pi) \xi^ {2},
$$

and the electron-nucleus elastic scattering cross-section is (see (80.10))

$$
d \sigma_ {\mathrm{el}} \approx 4 Z ^ {2} r _ {e} ^ {2} \frac {m ^ {2}}{\varepsilon^ {2}} \frac {d o}{\theta^ {4}}.\tag{4}
$$

The integral

$$
d \sigma_ {\omega} = \frac {1 6}{3} Z ^ {2} \alpha r _ {e} ^ {2} \frac {d \omega}{\omega} \int \frac {d \theta}{\theta}
$$

diverges logarithmically; it is cut off below at angles $\theta \sim m^2\omega/\varepsilon^3$ and above at $\xi \sim 1$ , i.e. at angles $\theta \sim m/\varepsilon$ . When $\xi \to \infty$ , $F \sim (4/\pi)\log\xi$ and the integral converges. Thus we have, with logarithmic accuracy,

$$
d \sigma_ {\omega} = \frac {1 6}{3} Z ^ {2} \alpha r _ {e} ^ {2} \frac {d \omega}{\omega} \log \frac {\varepsilon^ {2}}{m \omega},\tag{5}
$$

which agrees with the logarithmic part of formula (93.17) (where we must put $\varepsilon \approx \varepsilon'$ ). Non-logarithmic accuracy can be achieved only by going beyond the quasi-classical range.

‡ The following applications of formula (98.7) are due to V. N. Ba'er and V. M. Galitskii (1964).

---
