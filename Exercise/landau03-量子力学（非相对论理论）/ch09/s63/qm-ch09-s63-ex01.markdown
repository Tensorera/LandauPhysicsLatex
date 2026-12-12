## 题面

> [中文第 3 卷 · §63 · 第 1 题 · 原书 PDF 第 234 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch09-ex-s63-problems.tex) / [英文第 3 卷 · §63 · 第 1 题 · 原书 PDF 第 253 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch09-ex-s63-problems.tex)

一个系统由 $N$ 个自旋为 $\frac12$ 的粒子组成。求具有各个总自旋 $S$ 的能级数，以及这些能级的总数。

## 解答

### 解题思路

固定总自旋投影 $M_S$ 时，可以直接数有多少种向上和向下的自旋排布。一个总自旋多重态在每个允许的投影上恰好贡献一个态，因此比较 $M_S=S$ 和 $M_S=S+1$ 的态数，就能筛出总自旋恰为 $S$ 的多重态。

### 固定投影的态数与总自旋的多重度

以 $\hbar$ 为自旋投影的单位。若有 $k$ 个粒子的投影为 $+\frac12$，其余 $N-k$ 个为 $-\frac12$，则

$$
M_S=\frac{k}{2}-\frac{N-k}{2}=k-\frac N2.
$$

从 $N$ 个位置中选出 $k$ 个放置向上的自旋，得到投影为 $M_S$ 的子空间维数

$$
f(M_S)=\binom{N}{N/2+M_S}
=\frac{N!}{(N/2+M_S)!\,(N/2-M_S)!}.
$$

对超出允许范围的投影，规定 $f(M_S)=0$。设 $n(S)$ 为总自旋 $S$ 的多重态数。每个自旋为 $J$ 的多重态在 $M_S=-J,-J+1,\ldots,J$ 上各提供一个态。因此，对非负的允许投影 $M_S$，

$$
f(M_S)=\sum_{J\ge M_S}n(J).
$$

两个相邻投影的计数相减，给出

$$
\begin{aligned}
n(S)
&=f(S)-f(S+1)\\
&=f(S)\left(1-\frac{N/2-S}{N/2+S+1}\right)\\
&=\frac{N!\,(2S+1)}
{(N/2+S+1)!\,(N/2-S)!}.
\end{aligned}
$$

$N$ 为偶数时，$S=0,1,\ldots,N/2$；$N$ 为奇数时，$S=\frac12,\frac32,\ldots,N/2$。取 $S=N/2$ 得 $n(N/2)=1$，与全体自旋向上的态只有一个相符。

### 各个总自旋的能级数求和

记允许的最小总自旋为 $S_{\min}$。求和时，相邻的 $f(S)$ 项逐项抵消，最高端的 $f(N/2+1)$ 为零，因此

$$
n=\sum_S n(S)=f(S_{\min})
=
\begin{cases}
\displaystyle \frac{N!}{[(N/2)!]^2}, & N\text{ 为偶数},\\[6pt]
\displaystyle \frac{N!}{[(N+1)/2]!\,[(N-1)/2]!}, & N\text{ 为奇数}.
\end{cases}
$$

这里的“能级数”按整个自旋空间中总自旋多重态的份数计，每个多重态包含 $2S+1$ 个投影态。若要确定有多少个互异的能量数值，还需要给定哈密顿量，因为若干多重态可能具有同一能量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. A given value of the projection of the total spin of the system, $M_{S} = \Sigma \sigma$ , can be obtained in

$$
f (M _ {S}) = N! / (\frac {1}{2} N + M _ {S})! (\frac {1}{2} N - M _ {S})!
$$

ways, with $\frac{1}{2} N + M_S$ particles taken to have $\sigma = \frac{1}{2}$ and the remainder $\sigma = -\frac{1}{2}$ . To each energy level with a given $S$ , there correspond $2S + 1$ states with $M_S = S$ , $S - 1, \ldots, -S$ . Hence it is easy to see that the number of different energy levels with a given value of $S$ is

$$
n (S) = f (S) - f (S + 1) = N! (2 S + 1) / (\frac {1}{2} N + S + 1)! (\frac {1}{2} N - S)!
$$

The total number of different energy levels is

$$
n = \sum_ {S} n (S) = f (0) = N! / [ (\frac {1}{2} N)! ] ^ {2}
$$

for even $N$ , and

$$
n = f (\frac {1}{2}) = N! / (\frac {1}{2} N + \frac {1}{2})! (\frac {1}{2} N - \frac {1}{2})!
$$

for odd N.

[Source: Quantum Mechanics, §63, Problem 1, English PDF pp. 253–254.]

---
