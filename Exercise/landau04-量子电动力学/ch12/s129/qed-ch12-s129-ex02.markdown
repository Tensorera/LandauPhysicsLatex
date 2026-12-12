## 题面

> [中文第 4 卷 · §129 · 第 2 题 · 原书 PDF 第 582 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch12-ex-s129-problems.tex) / [英文第 4 卷 · §129 · 第 2 题 · 原书 PDF 第 598 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch12-ex-s129-problems.tex)

在准经典近似下直接估计弱的均匀恒定电场中产生电子–正电子对的概率，求到指数精确性（F. Sauter，1931）。采用 $\hbar=c=1$。

## 解答

### 解题思路

在静电势中固定电子的守恒能量，找出负能支与正能支之间纵向动量为虚数的区间。产对的指数由穿过这个区间的准经典作用量决定。

### 确定禁阻区和转折点

取电场沿 $+z$ 方向，大小为 $E>0$，静电势为 $\varphi=-Ez$。电子电荷是 $-|e|$，故势能为 $|e|Ez$。在静态规范中，正、负能支可用同一个守恒能量 $\varepsilon$ 表示。横向动量 $\mathbf p_\perp$ 也守恒，令 $m_\perp^2=m^2+\mathbf p_\perp^2$，则

$$
\varepsilon=|e|Ez\pm\sqrt{m_\perp^2+p_z^2(z)},\qquad
p_z^2(z)=(\varepsilon-|e|Ez)^2-m_\perp^2.
$$

负能支的允许区在右侧，正能支的允许区在左侧。两侧的转折点分别为

$$
z_1=\frac{\varepsilon+m_\perp}{|e|E},\qquad
z_2=\frac{\varepsilon-m_\perp}{|e|E}.
$$

在 $z_2<z<z_1$ 内，$p_z^2<0$。负能态到正能态的跃迁穿过这段禁阻区，在粒子解释下对应于产生一个电子–正电子对。

### 计算隧穿指数

振幅在禁阻区衰减为 $\exp(-\int |p_z|\,\mathrm dz)$，因此概率的指数是振幅指数的两倍。取无量纲变量 $\xi=(|e|Ez-\varepsilon)/m_\perp$，得到

$$
2\int_{z_2}^{z_1}|p_z(z)|\,\mathrm dz
=\frac{2m_\perp^2}{|e|E}\int_{-1}^{1}\sqrt{1-\xi^2}\,\mathrm d\xi
=\frac{\pi(m^2+\mathbf p_\perp^2)}{|e|E}.
$$

均匀电场中，改变 $\varepsilon$ 只会平移这个积分区间。对横向动量积分时，最小作用量出现在 $\mathbf p_\perp=0$，所以产对概率在指数精确性下为

$$
\boxed{w\propto\exp\left(-\frac{\pi m^2}{|e|E}\right).}
$$

弱场条件 $|e|E\ll m^2$ 保证隧穿作用量远大于 $1$。中间式的分母应为 $|e|E$，由转折点间距 $2m_\perp/(|e|E)$ 可直接看出。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The motion is quasi-classical in a weak field E (which has a slowly varying potential $\phi = -E \cdot r = -Ez$ ). Since the reaction amplitude contains the wave function of the final positron as the initial “negative-frequency” function, pair production may be regarded as a transition of an electron from a “negative-frequency” to a “positive-frequency” state. In the former state, with the field present, the quasi-classical momentum is determined by the equation

$$
\varepsilon = - \sqrt {[ p ^ {2} (z) + m ^ {2} ]} + | e | E z,\tag{1}
$$

and in the latter state by

$$
\varepsilon = + \sqrt {[ p ^ {2} (z) + m ^ {2} ]} + | e | E z.\tag{2}
$$

The change from the first to the second state implies a passage through a potential barrier (the region of imaginary $p(z)$ ), which separates the regions where the functions (1) and (2) apply with real $p(z)$ for a given $\varepsilon$ . The boundaries $z_{1}$ and $z_{2}$ of this barrier occur at $p(z)=0$ , i.e.

$$
\varepsilon = - m + | e | E z _ {1}, \quad \varepsilon = + m + | e | E z _ {2}.
$$

The probability of passage through a quasi-classical barrier is

$$
\begin{array}{l} w \propto \exp \left(- 2 \int_ {z _ {2}} ^ {z _ {1}} | p (z) | d z\right) \\ = \exp \left(- 4 \frac {m ^ {2}}{e E} \int_ {0} ^ {1} \sqrt {(1 - \xi^ {2})} d \xi\right), \end{array}
$$

whence

$$
w \propto \exp (- \pi m ^ {2} / | e | E),
$$

in agreement with (129.22).

---
