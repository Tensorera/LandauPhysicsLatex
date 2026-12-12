## 题面

> [中文第 10 卷 · §24 · 第 1 题 · 原书 PDF 第 110 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch02-ex-s24-problems.tex) / [英文第 10 卷 · §24 · 第 1 题 · 原书 PDF 第 114 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch02-ex-s24-problems.tex)

氢气温度满足 $T\ll I$，其中 $I=e^4m/(2\hbar^2)$ 是氢原子的电离能，$e$ 是元电荷，$m$ 是电子质量。采用高斯单位制，温度用能量单位表示。求电子被质子俘获并直接进入氢原子基态的辐射复合系数。

## 解答

### 解题思路

复合系数是截面与电子、质子相对速率之积的热平均。$T\ll I$ 时可用慢电子的基态俘获截面，其速率依赖为 $v^{-2}$，因此只需求麦克斯韦分布的 $\langle v^{-1}\rangle$。

### 慢电子截面的热平均

质子远重于电子，计算相对运动时取约化质量为电子质量 $m$。定义玻尔半径 $a_{\mathrm B}=\hbar^2/(me^2)$、精细结构常数 $\alpha_{\mathrm{fs}}=e^2/(\hbar c)$，其中 $c$ 为光速。用慢电子辐射俘获到基态的截面

$$
\sigma_{\mathrm{rec}}(v)=
\frac{2^{10}\pi^2}{3\exp(4)}\,
\alpha_{\mathrm{fs}}a_{\mathrm B}^2
\frac{I^2}{m^2c^2v^2}.
$$

截面中的 $I^2$ 在分子上，使 $I^2/(m^2c^2v^2)$ 成为无量纲因子。$\exp(4)$ 对应材料中以 $2.71\ldots$ 表示的自然对数底数的四次方。复合率为 $\alpha n_e n_p$，其中 $n_e$ 和 $n_p$ 分别是自由电子与质子的数密度，而 $\alpha=\langle v\sigma_{\mathrm{rec}}(v)\rangle$。归一化的麦克斯韦速率分布给出

$$
\begin{aligned}
\left\langle\frac1v\right\rangle
&=4\pi\left(\frac{m}{2\pi T}\right)^{3/2}
\int_0^\infty v\,e^{-mv^2/(2T)}\,\mathrm dv\\
&=4\pi\left(\frac{m}{2\pi T}\right)^{3/2}\frac{T}{m}
=\sqrt{\frac{2m}{\pi T}}.
\end{aligned}
$$

### 化为氢原子的特征量

利用 $I/(mc^2)=\alpha_{\mathrm{fs}}^2/2$ 和 $I=\hbar^2/(2ma_{\mathrm B}^2)$，有

$$
\frac{I^2}{m^2c^2}\sqrt{\frac{2m}{\pi T}}
=
\frac{\alpha_{\mathrm{fs}}^2}{\sqrt{\pi}}\,
\frac{a_{\mathrm B} I}{\hbar}\sqrt{\frac{I}{T}}.
$$

因此，直接俘获到基态的辐射复合系数为

$$
\boxed{
\alpha=
\frac{2^{10}\pi^{3/2}}{3\exp(4)}
\left(\frac{e^2}{\hbar c}\right)^3
\frac{a_{\mathrm B}^3 I}{\hbar}
\sqrt{\frac{I}{T}}
\simeq
35\left(\frac{e^2}{\hbar c}\right)^3
\frac{a_{\mathrm B}^3 I}{\hbar}
\sqrt{\frac{I}{T}}
}.
$$

$a_{\mathrm B}^3I/\hbar$ 的量纲为体积除以时间，与二体复合系数的定义一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The cross-section for recombination of a slow electron with a proton at rest, to the ground level of the hydrogen atom, is

$$
\sigma_ {\mathrm{rec}} = \frac {2 ^ {1 0} \pi^ {2} (e ^ {2} / \hbar c) a _ {B} ^ {2} / I ^ {2}}{3 (2 . 7 1 \dots) ^ {4} m ^ {2} c ^ {2} v _ {r} ^ {2}},
$$

where $v_{e}$ is the speed of the electron, and $a_{B}=h^{2}/me^{2}$ the Bohr radius; see RQT, formulae (56.13) and (56.14). The mean value $(v_{e}^{-b})=(2m/\pi T)^{1/2}$ . The result is, in accordance with (24.3).

$$
\alpha = \frac {2 ^ {1 0} \pi^ {3 / 2}}{3 (2 . 7 1) ^ {2}} \left(\frac {e ^ {2}}{\hbar c}\right) ^ {3} \frac {a _ {B} {} ^ {3} I}{\hbar} \left(\frac {I}{T}\right) ^ {1 / 2} = 3 5 \left(\frac {e ^ {2}}{\hbar c}\right) ^ {3} \frac {a _ {B} {} ^ {3} I}{\hbar} \left(\frac {I}{T}\right) ^ {1 / 2}
$$

---
