## 题面

> [中文第 4 卷 · §49 · 第 1 题 · 原书 PDF 第 204 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s49-problems.tex) / [英文第 4 卷 · §49 · 第 1 题 · 原书 PDF 第 199 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s49-problems.tex)

碱金属光谱中的大部分谱线，可以看成一个外层光学电子在由其余闭合电子壳层产生的自洽场中跃迁的结果。原子状态按 $LS$ 耦合确定。在这些条件下，求谱线精细结构各分量的相对强度。跃迁标号见图 1。

## 解答

### 解题思路

先用宇称和总角动量选择定则找出允许的电偶极跃迁。再分别把连接同一个初能级和同一个末能级的谱线强度相加，用这些总强度与能级简并度的关系解出各线的强度比。

### 允许的跃迁与谱线标号

闭合壳层的总轨道角动量和总自旋均为零，宇称为正。因此，全原子的 $L$、$S$ 就是外层电子的轨道角动量和自旋，其中 $S=\tfrac12$，宇称为 $(-1)^L$。电偶极算符是秩一的奇宇称算符，所以 $\Delta L=0$ 被宇称禁止，只允许 $\Delta L=\pm1$。

设两项的轨道角动量为 $L$ 和 $L-1$。当 $L>1$ 时，由 $J=L\pm\tfrac12$、$J'=(L-1)\pm\tfrac12$ 及 $|\Delta J|\le1$，图 1 的三条允许谱线可用下表表示。

| 谱线 | $L$ 项的 $J$ | $L-1$ 项的 $J'$ |
|---|---:|---:|
| $a$ | $L+\tfrac12$ | $L-\tfrac12$ |
| $b$ | $L-\tfrac12$ | $L-\tfrac12$ |
| $c$ | $L-\tfrac12$ | $L-\tfrac32$ |

第四种配对的 $|\Delta J|=2$，因此禁戒。

### 由总线强求各分量的强度比

在 $LS$ 耦合近似下，同一多重线的各分量共用轨道径向矩阵元。取对磁子能级求和的线强，并忽略精细结构引起的辐射频率因子差别。对另一项的全部末态及偶极分量求和后，平方矩阵元在初态的轨道空间中给出一个旋转标量，在自旋空间中作用为单位算符。因此每个初磁子能级贡献相同，连接同一 $J$ 的总线强正比于 $2J+1$。交换两项，也得到按 $J'$ 分组的求和规则。

按 $L$ 项和 $L-1$ 项分别分组，得到

$$
\frac{b+c}{a}=\frac{2L}{2L+2},
\qquad
\frac{a+b}{c}=\frac{2L}{2L-2}.
$$

即 $La=(L+1)(b+c)$、$Lc=(L-1)(a+b)$。将第二式代入第一式，得 $a=(L+1)(2L-1)b$，从而 $c=(L-1)(2L+1)b$。所以

$$
\boxed{a:b:c=(L+1)(2L-1):1:(L-1)(2L+1).}
$$

当 $L=1$ 时，$L-1=0$ 项只有 $J'=\tfrac12$，谱线 $c$ 不存在。按 $L$ 项分组的第一式直接给出 $a:b=2:1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The total angular momenta L and $S = \frac{1}{2}$ of the atom are equal to the orbital angular momentum and spin of the optical electron. The parity of the state is therefore $(-1)^{L}$ (the parity of the closed configuration of the rest of the atom being positive). The parity selection rules therefore forbid the dipole transition with $L' = L$ , and so only transitions with $L' - L = \pm 1$ are possible. The transitions between components of the doublet levels n, L and $n'$ , L-1 give only three lines, because of the selection rule for J (Fig. 1). Their relative intensities (denoted by a, b, c) are most simply determined from the rules (49.16), instead of using (49.15) directly. The ratios of total intensities of lines having each initial (or final) level give two equations

![Transition diagram](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/images/p0200-0749.jpg)

$$
\frac {b + c}{a} = \frac {2 L}{2 L + 2}, \quad \frac {a + b}{c} = \frac {2 L}{2 L - 2},
$$

whence

$$
a: b: c = (L + 1) (2 L - 1): 1: (L - 1) (2 L + 1).
$$

If $L = 1$ , the lower level is unsplit, line $c$ does not appear and $a / b = 2$ .

---
