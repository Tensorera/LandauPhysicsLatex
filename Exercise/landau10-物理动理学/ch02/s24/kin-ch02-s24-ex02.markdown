## 题面

> [中文第 10 卷 · §24 · 第 2 题 · 原书 PDF 第 110 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch02-ex-s24-problems.tex) / [英文第 10 卷 · §24 · 第 2 题 · 原书 PDF 第 114 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch02-ex-s24-problems.tex)

用式（24.13）的能量扩散方法求复合系数。计算受激原子与未受激原子的碰撞时，忽略电子的束缚对单次散射过程的影响，并假设输运截面与速度无关。采用高斯单位制，温度用能量单位表示。

## 解答

### 解题思路

复合对应电子由连续谱经浅束缚态向深束缚态的稳态通量。先从单次碰撞的能量增量求扩散系数 $B(\varepsilon)$，再对固定束缚能的库仑轨道作相空间平均，就能算出维持该通量所需的积分。

### 单次碰撞给出的能量扩散

记电子质量为 $m$，原子质量为 $M$，未受激原子数密度为 $N$，两原子的相对速度为 $\boldsymbol u$。在受激原子的离子芯静止系中，扰动原子以速度 $\boldsymbol u$ 运动。一次短时碰撞可在扰动原子静止系中视为弹性散射。变换回离子芯静止系后，电子的能量增量为 $\Delta\varepsilon=\boldsymbol u\cdot\Delta\boldsymbol p$，其中 $\Delta\boldsymbol p$ 是电子的动量增量。

在计算碰撞率和散射角时取电子速率为 $p/m$，并取 $|\Delta\boldsymbol p|^2=2p^2(1-\cos\chi)$，其中 $p$ 是电子在库仑轨道上的瞬时动量大小，$\chi$ 是散射角。相对速度各向同性，方向平均给出 $\langle(\Delta\varepsilon)^2\rangle_{\boldsymbol u}= \langle u^2\rangle |\Delta\boldsymbol p|^2/3$。因此，按单位时间能量增量二阶矩的一半定义扩散系数，有

$$
B(\varepsilon)=\frac{N}{3m}\langle u^2\rangle
\left\langle \sigma_{\mathrm t}p^3\right\rangle_\varepsilon,
\qquad
\sigma_{\mathrm t}=\int(1-\cos\chi)\,\mathrm d\sigma.
$$

两个同质量原子的相对速度服从约化质量为 $M/2$ 的麦克斯韦分布，故 $\langle u^2\rangle=6T/M$。

### 固定能量壳上的库仑平均

写 $\varepsilon=-E<0$、$C=ze^2$，其中 $z$ 为离子电荷数。电子的能量为 $p^2/(2m)-C/r$。定义能量壳的相空间权重

$$
\tau(\varepsilon)=\int
\delta\!\left(E+\frac{p^2}{2m}-\frac{C}{r}\right)
\,\mathrm d^3r\,\mathrm d^3p.
$$

对给定 $p$，狄拉克函数的根为 $r_*=C/(E+p^2/(2m))$。径向积分给出 $r_*^2/(C/r_*^2)=C^3/(E+p^2/(2m))^4$。对两个立体角积分后，

$$
\tau(\varepsilon)=16\pi^2 C^3\int_0^\infty
\frac{p^2\,\mathrm dp}{(E+p^2/(2m))^4}.
$$

取 $x=p/\sqrt{2mE}$。所需的两个无量纲积分为

$$
\int_0^\infty\frac{x^2\,\mathrm dx}{(1+x^2)^4}=\frac{\pi}{32},
\qquad
\int_0^\infty\frac{x^5\,\mathrm dx}{(1+x^2)^4}=\frac16.
$$

例如，令 $y=x^2$，两式分别化为 $\tfrac12\mathrm B(3/2,5/2)$ 和 $\tfrac12\mathrm B(3,1)$，其中 $\mathrm B$ 是贝塔函数。第一式给出能量壳权重。求 $p^3$ 的平均时，分子比权重积分多一个 $p^3$，于是

$$
\begin{aligned}
\tau(\varepsilon)&=\sqrt{2}\,\pi^3m^{3/2}C^3E^{-5/2},\\
\left\langle\sigma_{\mathrm t}p^3\right\rangle_\varepsilon
&=\sigma_{\mathrm t}(2mE)^{3/2}\frac{1/6}{\pi/32}
=\frac{32\sqrt{2}}{3\pi}\,\sigma_{\mathrm t}m^{3/2}E^{3/2}.
\end{aligned}
$$

由此得到

$$
B(\varepsilon)
=\frac{64\sqrt{2}}{3\pi}\,
\frac{\sqrt m\,T\sigma_{\mathrm t}N}{M}E^{3/2}.
$$

中文转写的平均值中 $m$ 的幂应为 $3/2$，因为被平均的量含有 $p^3$，而能量壳上的动量尺度是 $\sqrt{mE}$。除以碰撞速率中的质量因子后，$B(\varepsilon)$ 仍含有 $\sqrt m$，其量纲为能量平方除以时间。

### 稳态复合通量

设 $f(\varepsilon)$ 是每个离子周围按 $\mathrm d^3r\,\mathrm d^3p$ 归一化的电子相空间分布。能量扩散在热平衡时应使 $f\propto e^{-\varepsilon/T}$ 的通量为零。因此沿能量减小方向的稳态通量 $J>0$ 可写为

$$
J=B(\varepsilon)\tau(\varepsilon)
\left(\frac{\mathrm df}{\mathrm d\varepsilon}+\frac{f}{T}\right).
$$

把括号写成 $e^{-\varepsilon/T}\mathrm d(e^{\varepsilon/T}f)/\mathrm d\varepsilon$。连续谱边界 $\varepsilon=0$ 处，$f(0)=n_e/(2\pi mT)^{3/2}$，其中 $n_e$ 是自由电子数密度。深束缚态视为吸收端，当吸收能量深度远大于 $T$ 时，可把积分下限延到 $-\infty$。对每个离子有 $J=\alpha n_e$，于是式（24.13）的稳态通量关系为

$$
\alpha=\frac{1}{(2\pi mT)^{3/2}}
\left[
\int_{-\infty}^0
\frac{e^{\varepsilon/T}}{B(\varepsilon)\tau(\varepsilon)}
\,\mathrm d\varepsilon
\right]^{-1}.
$$

利用 $B(\varepsilon)\tau(\varepsilon)=128\pi^2m^2 C^3T\sigma_{\mathrm t}N/(3ME)$，能量积分中只剩下 $\int_0^\infty E e^{-E/T}\,\mathrm dE=T^2$。最终

$$
\boxed{
\alpha=
\frac{32\sqrt{2\pi}\,m^{1/2}(ze^2)^3\sigma_{\mathrm t}N}
{3MT^{5/2}}
}.
$$

### 忽略束缚对散射影响的条件

稳态积分主要取样 $E\sim T$。若扰动原子在距离尺度 $d$ 内经过电子，扰动频率的量级为 $\bar u/d$，其中 $\bar u\sim\sqrt{T/M}$。束缚能为 $E$ 的库仑轨道具有尺度 $r\sim ze^2/E$ 和速率 $v\sim\sqrt{E/m}$，故轨道频率量级为 $E^{3/2}/(ze^2\sqrt m)$。要求前者远大于后者，在 $E\sim T$ 时给出

$$
T\ll\frac{ze^2}{d}\sqrt{\frac{m}{M}}.
$$

对单价离子，这就是 $T\ll(e^2/d)\sqrt{m/M}$。材料中出现的倒数 $d/\bar u$ 具有时间量纲，表示扰动持续时间。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The "diffusion coefficient" $B(\epsilon)$ is calculated as in §22; the result is

$$
B (\epsilon) = (N / 3 m) \langle v _ {a t} ^ {2} \rangle \langle \sigma_ {i} p ^ {3} \rangle ,\tag{1}
$$

where $N$ is the density of atoms in the gas, $m$ the electron mass and $\nu_{\mathrm{B}}$ the relative speed of the excited and unexcited atoms. The speeds $\upsilon_{\mathrm{A}}$ have a Maxwellian distribution, with the particle mass represented by the reduced mass $\frac{1}{2}M$ (where $M$ is the mass of the atom); hence $\langle v_{\mathrm{A}}^2\rangle = 6\pi /M$ . Next, $p$ in (1) is the electron momentum in the field of the ion; the averaging of $\sigma p^{\mathrm{b}}$ is taken over the region of the electron phase space $\tau (\epsilon)$ corresponding to a given value of $|\epsilon |.$ With $\alpha_{3} =$ constant, we find

$$
\begin{array}{r l} & {(\sigma_ {t} p ^ {3}) = \frac {\sigma_ {t}}{\tau (\epsilon)} \int p ^ {3} \delta \left(| \epsilon | + \frac {p ^ {2}}{2 m} - \frac {z e ^ {2}}{r}\right) d ^ {3} x d ^ {3} p} \\ & {\qquad = \frac {3 2 \sqrt {2}}{3 \pi} \sigma_ {t} m | \epsilon | ^ {m}.} \end{array}
$$

<!-- Source PDF p. 115 -->

Thus

$$
B = 6 4 \sqrt {2} T \sigma_ {1} N | \epsilon | ^ {3 / 2} / 3 \pi M,
$$

and a calculation from (24.13) then gives finally

$$
\alpha = 3 2 \sqrt {(2 \pi) m ^ {1 / 2} (z e ^ {2}) ^ {1} \sigma_ {i} N / 3 M T ^ {5 / 2}}.\tag{2}
$$

The neglect of the electron binding in the atom is legitimate if the perturbation frequency caused by the atom near the electron ( $\sim d/\tilde{E}_{at}$ , where d is the atomic dimension) is large in comparison with the frequency of rotation of an electron with energy $|e| \sim T$ . This leads to the condition $T \propto (\epsilon^{T}/d)(m/M)^{1/2}$ .

---
