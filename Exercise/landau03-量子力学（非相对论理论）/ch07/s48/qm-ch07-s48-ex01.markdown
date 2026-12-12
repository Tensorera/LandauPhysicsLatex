## 题面

> [中文第 3 卷 · §48 · 第 1 题 · 原书 PDF 第 174 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s48-problems.tex) / [英文第 3 卷 · §48 · 第 1 题 · 原书 PDF 第 189 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s48-problems.tex)

一个粒子在满足准经典条件的三维非有心势场 $U(\mathbf r)$ 中运动。以无穷远处的势能为零，求分立能级总数的近似值。

## 解答

### 解题思路

连续谱的阈值为 $E=0$。先在每个位置 $\mathbf r$ 确定负能量经典运动允许的动量范围，再用这部分相空间的总体积除以每个量子态占据的体积 $(2\pi\hbar)^3$。

### 计算负能量区域的相空间体积

设粒子质量为 $m$。在给定位置 $\mathbf r$，哈密顿量为

$$
H(\mathbf r,\mathbf p)=\frac{p^2}{2m}+U(\mathbf r).
$$

条件 $H<0$ 要求 $U(\mathbf r)<0$，并把动量限制在半径 $p_{\max}=\sqrt{-2mU(\mathbf r)}$ 的球内。动量球的体积为 $4\pi p_{\max}^3/3$，由 $\int_0^{p_{\max}}4\pi p^2\,\mathrm{d}p$ 得出。准经典计数为

$$
N\simeq
\frac{1}{(2\pi\hbar)^3}
\int_{U<0}\frac{4\pi}{3}\bigl(-2mU(\mathbf r)\bigr)^{3/2}\,\mathrm{d}^3r
=
\frac{\sqrt{2}\,m^{3/2}}{3\pi^2\hbar^3}
\int_{U<0}\bigl(-U(\mathbf r)\bigr)^{3/2}\,\mathrm{d}^3r.
$$

体积元的系数 $4\pi/3$ 来自三维动量球，英文材料该处的 $\pi/2$ 与球体积及后续结果均不一致。公式按空间量子态计数，未计自旋。对一般没有额外简并的非有心势，每个空间量子态给出一个能级。若某些能量仍有简并，公式给出按简并度计入的总数。

### 检查长程吸引尾部

若 $U$ 在无穷远处表现为 $-C/r^s$，其中 $C>0$，则远处对相空间积分的贡献正比于

$$
\int^\infty r^{2-3s/2}\,\mathrm{d}r .
$$

当 $s<2$ 时积分发散，且在远处德布罗意波长与半径之比随 $r$ 增大而趋于零，准经典计数给出无穷多个束缚态。当 $s>2$ 时尾部积分收敛。当 $s=2$ 时相空间积分形式上对数发散，而局域波长与半径之比趋于常数，实际束缚态数还要结合反平方尾部的强度判断。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The number of states belonging to a volume of phase space which corresponds to momenta in the range $0 \leqslant p \leqslant p_{\max}$ and particle coordinates in the volume element $\mathrm{d}V$ is $\frac{1}{2}\pi p_{\max}^3 \mathrm{d}V/(2\pi\hbar)^3$ . For given $\mathbf{r}$ the particle can have (in its classical motion) a momentum satisfying the condition $E = p^2/2m + U(\mathbf{r}) \leqslant 0$ . Substituting $p_{\max} = \sqrt{[-2mU(\mathbf{r})]}$ , we obtain the total number of states of the discrete spectrum:

$$
\frac {\sqrt {2}}{3 \pi^ {2}} \frac {m ^ {3 / 2}}{\hbar^ {3}} \int (- U) ^ {3 / 2} \mathrm{d} V,
$$

where the integration is over the region of space in which U < 0. This integral diverges (i.e. the number of states is infinite) if U decreases at infinity as $r^{-s}$ with s < 2, in accordance with the results of §18.

[Source: Quantum Mechanics, §48, Problem 1, English PDF p. 189.]

---
