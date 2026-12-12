## 题面

> [中文第 3 卷 · §63 · 第 2 题 · 原书 PDF 第 234 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch09-ex-s63-problems.tex) / [英文第 3 卷 · §63 · 第 2 题 · 原书 PDF 第 254 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch09-ex-s63-problems.tex)

系统由自旋为 $1$ 的粒子组成。分别在粒子数为 $2$、$3$ 和 $4$ 时，求各种置换对称类型的自旋函数所具有的总自旋 $S$。

## 解答

### 解题思路

先用两粒子交换时的相位，把 $S=0,1,2$ 分到对称和反对称两类。每加入一个自旋为 $1$ 的粒子，一方面按角动量加法列出总自旋，另一方面在杨图上加一格，再利用完全反对称图的已知结果确定各个图的自旋。

### 两个粒子

用 $[\lambda_1,\lambda_2,\ldots]$ 表示各行分别有 $\lambda_1,\lambda_2,\ldots$ 格的杨图。两个相同自旋 $s$ 耦合成总自旋 $S$ 后，交换两粒子产生因子 $(-1)^{2s-S}$。取 $s=1$，角动量加法给出 $S=0,1,2$，其中 $S=0,2$ 的交换因子为 $+1$，$S=1$ 的交换因子为 $-1$。所以

$$
[2]\colon S=0,2,\qquad [1,1]\colon S=1.
$$

### 三个粒子

从两粒子的图各加一格，可得到

$$
\begin{aligned}
[2]\otimes[1]&=[3]\oplus[2,1],\\
[1,1]\otimes[1]&=[2,1]\oplus[1,1,1].
\end{aligned}
$$

单粒子的自旋空间 $V$ 有三个基态。全反对称的三粒子空间 $\bigwedge^3 V$ 只有一个维度，因此只能有 $S=0$。第二式左边将 $S=1$ 与单粒子自旋 $1$ 耦合，给出 $0,1,2$；其中 $0$ 归入 $[1,1,1]$，留下 $1,2$ 归入 $[2,1]$。

第一式左边的 $S=0$ 与 $1$ 耦合给出 $1$，$S=2$ 与 $1$ 耦合给出 $1,2,3$。两个 $S=1$ 来自不同的两粒子母态，须各计一次。从 $1,1,2,3$ 中扣去 $[2,1]$ 的 $1,2$，得到

$$
[3]\colon S=1,3,\qquad
[2,1]\colon S=1,2,\qquad
[1,1,1]\colon S=0.
$$

### 四个粒子

同一列中的自旋指标要反对称化。单粒子自旋空间只有三个维度，含四格长列的图给出零。所有有效的加格关系为

$$
\begin{aligned}
[3]\otimes[1]&=[4]\oplus[3,1],\\
[2,1]\otimes[1]&=[3,1]\oplus[2,2]\oplus[2,1,1],\\
[1,1,1]\otimes[1]&=[2,1,1].
\end{aligned}
$$

最后一式是 $S=0$ 与 $1$ 的耦合，立即给出 $[2,1,1]$ 只有 $S=1$。

图 $[2,2]$ 与两粒子的图 $[2]$ 互补，合成三行两列的矩形。这个互补关系可用三维自旋空间中的全反对称张量理解。每个两格反对称列可用该张量换成一个对偶自旋指标，两个这样的指标按 $[2]$ 对称化。具体地，$\bigwedge^2 V$ 与 $V^*$ 在旋转下等价，而两个两格列的对称积正给出 $[2,2]$。因此它的自旋内容与两个自旋 $1$ 的对称积相同，即 $S=0,2$。

第二式左边有 $1\otimes1$ 给出的 $0,1,2$，以及 $2\otimes1$ 给出的 $1,2,3$。从中扣去 $[2,2]$ 的 $0,2$ 和 $[2,1,1]$ 的 $1$，得到 $[3,1]$ 的 $1,2,3$。第一式左边由 $1\otimes1$ 和 $3\otimes1$ 给出 $0,1,2,2,3,4$，再扣去 $[3,1]$ 的 $1,2,3$，得到 $[4]$ 的 $0,2,4$。四粒子的结果为

| 杨图 | 总自旋 $S$ |
|---|---|
| $[4]$ | $0,2,4$ |
| $[3,1]$ | $1,2,3$ |
| $[2,2]$ | $0,2$ |
| $[2,1,1]$ | $1$ |

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For two particles, the correspondence is established by the fact that the factor by which the spin function is multiplied when the particles are interchanged must be $(-1)^{2s - s}$ (see the end of §62). For particles with spin $s = 1$ this gives

[Illustration, English PDF p. 254]

$$
\begin{array}{c} \text {(b)} \\ S = 1 \end{array}
$$

$$
S = 0 \text {   or   } 2\tag{1}
$$

The Young diagrams for a system of three particles are obtained by adding to the diagrams (1) one cell in every possible way. The result may be written as the symbolic equations

[Illustration, English PDF p. 254]

[Illustration, English PDF p. 254]

The values of $S$ are shown beneath each diagram, and the values of the total spin of the system of three particles (the diagrams on the right) are found from the spins of the two-particle and one-particle systems (the diagrams on the left) by the rule of addition of angular momenta.† The distribution of the resulting values of $S$ among the diagrams on the right is established by noting that diagram (c) (a column of three cells) corresponds to $S = 0$ , and (b) therefore to the remaining values 1 and 2 in the second equation, while (a) belongs to the

Second quantization. The case of Bose statistics

values 1 and 3 that are left after (b) has been labelled in the first equation:

(a)

[Illustration, English PDF p. 255]

$$
S = 1 \text {   or   } 3
$$

(b)

$$
S = 1 \text {   or   } 2
$$

[Illustration, English PDF p. 255]

(2)

The Young diagrams for a system of four particles are obtained by adding one cell to the diagrams (2), with the condition that no column should contain more than three cells:

[Illustration, English PDF p. 255]

[Illustration, English PDF p. 255]

[Illustration, English PDF p. 255]

Diagram (c) can be added to (a) in (1) to form a rectangle with three-cell columns, and therefore corresponds to the same values S = 0, 2. The values of S for diagram (b) are found from the remainder of the second equation, and then those for (a) from the remainder of the first equation:

[Illustration, English PDF p. 255]

Original footnotes

† The repetition of 1 beneath the right-hand diagrams occurs because this value of the angular momentum comes firstly from adding the angular momenta 0 and 1, and secondly from adding 2 and 1.

[Source: Quantum Mechanics, §63, Problem 2, English PDF pp. 254–255.]

---
