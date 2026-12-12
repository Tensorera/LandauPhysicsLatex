## 题面

> [中文第 4 卷 · §99 · 第 2 题 · 原书 PDF 第 452 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s99-problems.tex) / [英文第 4 卷 · §99 · 第 2 题 · 原书 PDF 第 457 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s99-problems.tex)

由光子与电子的散射截面，求一个快电子与一个初始静止的电子碰撞时的轫致辐射截面。取 $\hbar=c=1$，快电子的初始能量 $\varepsilon$ 远大于电子质量 $m$，光子能量在靶电子初始静止系中测量。沿用第 1 题的对数精度，计算各贡献时可把大对数在主导积分区的值提出积分号。

## 解答

### 解题思路

等效光子可以来自任一个电子的场。由快电子散射等效光子的贡献可沿用上一题的康普顿卷积。由靶电子散射的贡献在观测系里直接使用康普顿关系，先找出固定出射光子能量时允许的最大散射角。

### 快电子散射等效光子的贡献

记观测光子能量为 $\omega'$，$r_e=\alpha/m$。在上一题的积分中，快电子散射的主导等效光子能量约为 $m\omega'/[2(\varepsilon-\omega')]$，远小于源电子在快电子静止系中的能量。以对数精度，带电量大小为 $e$ 的靶电子给出与 $Z=1$ 的库仑源相同的等效光子谱。因此令 $\varepsilon'=\varepsilon-\omega'$，得到

$$
\mathrm d\sigma_{\mathrm{br}}^{(1)}
=4\alpha r_e^2\frac{\mathrm d\omega'}{\omega'}
\frac{\varepsilon'}{\varepsilon}
\left(\frac{\varepsilon}{\varepsilon'}+
\frac{\varepsilon'}{\varepsilon}-\frac23\right)
\ln\frac{\varepsilon\varepsilon'}{m\omega'}.
$$

这里的 $\varepsilon'$ 是上一题卷积中的能量参数。该结果适用于 $\omega'\ll\varepsilon\varepsilon'/m$ 的大对数区。

### 靶电子散射等效光子的积分范围

在靶电子初始静止系中，设 $\omega$ 为快电子场的等效光子能量，$\theta$ 为康普顿散射角。令

$$
A=1-\cos\theta
=m\left(\frac1{\omega'}-\frac1\omega\right).
$$

$0\le A\le2$ 首先要求 $\omega\ge\omega'$。若 $\omega'<m/2$，$A$ 能在有限的 $\omega$ 处达到 $2$。若 $\omega'\ge m/2$，它在 $\omega\to\infty$ 时趋向 $m/\omega'\le2$。因此康普顿运动学的积分范围为

$$
\omega'\le\omega\le
\begin{cases}
\dfrac{m\omega'}{m-2\omega'}, & 0<\omega'<m/2,\\[6pt]
\infty, & \omega'\ge m/2.
\end{cases}
$$

中英文所给的有限上限都少了分子中的 $m$。解康普顿关系可补回这一因子，有限上限才具有能量量纲。无穷上限表示康普顿运动学允许的范围。在使用等效光子谱时，贡献显著的 $\omega$ 仍须远小于 $\varepsilon$。

### 靶电子贡献的谱积分

上一题的康普顿截面现在可直接用 $\omega,\omega'$ 表示。与等效光子谱相乘得到

$$
\mathrm d\sigma_{\mathrm{br}}^{(2)}
=2\alpha r_e^2 m\,\mathrm d\omega'
\int_{\omega'}^{\omega_{\max}}\frac{\mathrm d\omega}{\omega^3}
\left(\frac{\omega}{\omega'}+\frac{\omega'}{\omega}+A^2-2A\right)
\ln\frac{\varepsilon}{\omega}.
$$

若 $\omega'\ll\varepsilon$，积分由 $\omega$ 与 $\omega'$ 同量级的区域控制。即使康普顿上限为无穷，权重的尾部也至少按 $\omega^{-2}$ 衰减。于是以对数精度把对数取为 $\ln(\varepsilon/\omega')$。令 $x=\omega'/m$，则 $\omega'/\omega=1-xA$、$\mathrm dA=m\,\mathrm d\omega/\omega^2$，从而

$$
\begin{aligned}
\mathrm d\sigma_{\mathrm{br}}^{(2)}
&\simeq 2\alpha r_e^2\frac{\mathrm d\omega'}{\omega'}
\ln\frac{\varepsilon}{\omega'}\,P(A_{\max}),\\
P(T)
&=\int_0^T\!\left[1+(1-xA)^2+(1-xA)(A^2-2A)\right]\mathrm dA\\
&=2T-(1+x)T^2+\frac{(1+x)^2}{3}T^3-\frac{x}{4}T^4,
\qquad A_{\max}=\min(2,1/x).
\end{aligned}
$$

当 $\omega'<m/2$ 时，$P(2)=\frac83(1-x+x^2)$，故

$$
\boxed{
\mathrm d\sigma_{\mathrm{br}}^{(2)}
=\frac{16}{3}\alpha r_e^2\frac{\mathrm d\omega'}{\omega'}
\left(1-\frac{\omega'}m+\frac{\omega'^2}{m^2}\right)
\ln\frac{\varepsilon}{\omega'}.
}
$$

当 $m/2\le\omega'\ll\varepsilon$ 时，$P(1/x)=4/(3x)-1/(3x^2)+1/(12x^3)$，得到

$$
\boxed{
\mathrm d\sigma_{\mathrm{br}}^{(2)}
=\frac{2}{3}\alpha r_e^2\frac{m\,\mathrm d\omega'}{\omega'^2}
\left(4-\frac{m}{\omega'}+\frac{m^2}{4\omega'^2}\right)
\ln\frac{\varepsilon}{\omega'}.
}
$$

在 $\omega'\sim m$ 的区域，最后一个对数可取为 $\ln(\varepsilon/m)$，两种取法只差一个非大对数项。两支谱在 $\omega'=m/2$ 处衔接，因为此时两支使用同一上限 $A_{\max}=2$。

在上述近似均适用的范围内，总谱的领先对数项是 $\mathrm d\sigma_{\mathrm{br}}^{(1)}+\mathrm d\sigma_{\mathrm{br}}^{(2)}$。当 $\omega'\sim\varepsilon$ 时，靶电子贡献所需的等效光子从 $\omega=\omega'$ 起就已与 $\varepsilon$ 同量级，超出了等效光子谱的适用范围。这一能区的靶电子贡献须用完整的电子–电子轫致辐射计算求得。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case, the virtual photon can be scattered either by the fast electron or by the recoil electron; the photons equivalent to the field of either electron are scattered by the other. The scattering of virtual photons by the fast electron gives the cross-section $d\sigma_{br}^{(1)}$ , which is equal to the cross-section for an electron and a nucleus with Z = 1.

The scattering of virtual photons by the recoil electron gives a cross-section

$$
d \sigma_ {\mathrm{br}} ^ {(2)} = \int d \omega \cdot n (\omega) d \sigma_ {\mathrm{sc}} (\omega , \omega^ {\prime}),
$$

with $d\sigma_{\mathrm{sc}}(\omega,\omega')$ given by (1) with the appropriate change of notation for the frequencies. The range of values of $\omega$ for given $\omega'$ is (cf. (4))

$$
\begin{array}{l l} \omega^ {\prime} \leqslant \omega \leqslant \infty & \text { for } \omega^ {\prime} > \frac {1}{2} m, \\ \omega^ {\prime} \leqslant \omega \leqslant \omega^ {\prime} / (m - 2 \omega^ {\prime}) & \text { for } \omega^ {\prime} <   \frac {1}{2} m. \end{array}
$$

When $\omega' < \frac{1}{2} m$ , integration with respect to $\omega$ gives

$$
d \sigma_ {\mathrm{br}} ^ {(2)} = \frac {1 6}{3} \alpha r _ {e} ^ {2} \frac {d \omega^ {\prime}}{\omega^ {\prime}} \left(1 - \frac {\omega^ {\prime}}{m} + \frac {\omega^ {\prime 2}}{m ^ {2}}\right) \log \frac {\varepsilon}{\omega^ {\prime}},
$$

in agreement with (97.4). But when $\omega' > \frac{1}{2} m$ we must distinguish the cases $\omega' \sim m$ and $\omega' \sim \varepsilon \gg m$ . In the former case,

$$
d \sigma_ {\mathrm{br}} ^ {(2)} = \frac {2}{3} \alpha r _ {e} ^ {2} \frac {m d \omega^ {\prime}}{\omega^ {\prime 2}} \left(4 - \frac {m}{\omega^ {\prime}} + \frac {m ^ {2}}{4 \omega^ {\prime 2}}\right) \log \frac {\varepsilon}{m},
$$

in agreement with (97.3); in the argument of the logarithm we have, with sufficient accuracy, replaced $\varepsilon/\omega'$ by $\varepsilon/m$ . In the case $\omega'\sim\varepsilon$ , the method of equivalent photons is not valid for calculating $d\sigma_{br}^{(2)}$ . The frequency $\omega$ of the virtual photons takes values beginning with $\omega'$ , and the condition (99.11) is therefore not satisfied when $\omega=\omega'\sim\varepsilon$ .

---
