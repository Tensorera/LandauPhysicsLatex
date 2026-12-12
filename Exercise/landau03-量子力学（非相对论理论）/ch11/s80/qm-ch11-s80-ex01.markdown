## 题面

> [中文第 3 卷 · §80 · 第 1 题 · 原书 PDF 第 299 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s80-problems.tex) / [英文第 3 卷 · §80 · 第 1 题 · 原书 PDF 第 323 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s80-problems.tex)

求两个基态原子结合成 $\mathrm H_2$、$\mathrm N_2$、$\mathrm O_2$ 和 $\mathrm{Cl}_2$ 时所能得到的全部分子电子谱项。

## 解答

### 解题思路

从分离原子的轨道角动量和自旋出发，先数出核轴投影与总自旋的组合。两个相同原子还要考虑中心反演会互换两核，因此须把轨道与自旋的交换因子连同电子波函数的反对称性一起计入。

### 确定谱项的对称性

采用 $LS$ 耦合的谱项记号，忽略自旋–轨道分裂。设每个原子的轨道角动量和自旋量子数分别为 $\ell$ 和 $s$，耦合成轨道角动量 $L$ 和总自旋 $S$。$L$ 是分离原子极限下用来计数的标签。在分子中，轨道角动量沿核轴的投影绝对值 $\Lambda$ 标记谱项，$\Lambda=0,1,2$ 分别写作 $\Sigma,\Pi,\Delta$，自旋多重度为 $2S+1$。

设每个原子有 $N$ 个电子。中心反演互换两核，两个相同原子的内禀宇称相乘为 $+1$。交换两个各含 $N$ 个电子的电子组给出费米符号 $(-1)^{N^2}=(-1)^N$，而耦合的轨道态和自旋态在交换两个原子标签时分别给出 $(-1)^{2\ell-L}$ 和 $(-1)^{2s-S}$。因此分子电子态的反演本征值为

$$
(-1)^N(-1)^{2\ell-L}(-1)^{2s-S}=(-1)^{L+S}.
$$

这里 $2\ell$ 为偶数，$N$ 与 $2s$ 同奇偶。反演本征值 $+1$ 和 $-1$ 分别记为 $g$ 和 $u$。

对 $\Sigma$ 态还要确定包含核轴的平面反射下的符号。这个反射保持两个原子中心各自不动，在每个中心可写成局域空间反演与绕垂直于该平面的轴旋转 $\pi$ 的乘积。两个原子的局域宇称相乘为 $+1$，旋转给轨道耦合态 $|L,0\rangle$ 一个 $(-1)^L$ 的因子。因此偶 $L$ 给 $\Sigma^+$，奇 $L$ 给 $\Sigma^-$。

### 氢分子和氮分子

氢原子的基态为 $1s\,{}^2S$，故 $\ell=0$、$s=1/2$。两原子结合时只有 $L=0$，而 $S=0,1$。由反演本征值 $(-1)^S$ 得

$$
\mathrm H_2:\qquad {}^1\Sigma_g^+,\quad {}^3\Sigma_u^+.
$$

英文材料中的氢原子基态 ${}^3S$ 与单电子自旋 $1/2$ 冲突，应为 ${}^2S$。

氮原子的基态为 $2p^3\,{}^4S$，省略了闭壳层。两原子仍只有 $L=0$，而两个 $s=3/2$ 可耦合成 $S=0,1,2,3$，依次得到

$$
\mathrm N_2:\qquad
{}^1\Sigma_g^+,\quad {}^3\Sigma_u^+,\quad
{}^5\Sigma_g^+,\quad {}^7\Sigma_u^+.
$$

### 氧分子和氯分子

氧原子基态为 $2p^4\,{}^3P$，氯原子基态为 $3p^5\,{}^2P$，均省略闭壳层。英文材料把氯原子的基态写为 ${}^3P$，但氯有奇数个电子，原子总自旋为半整数，此处 $s=1/2$，故为 ${}^2P$。

两类分子的原子都有 $\ell=1$，所以 $L=0,1,2$。每个 $L$ 各有一个零投影态，非零的投影 $\pm\Lambda$ 成对构成一个 $\Pi$ 或 $\Delta$ 谱项。省略自旋多重度，轨道态的计数为

| $L$ | 偶数 $S$ | 奇数 $S$ |
| --- | --- | --- |
| $0$ | $\Sigma_g^+$ | $\Sigma_u^+$ |
| $1$ | $\Sigma_u^-,\ \Pi_u$ | $\Sigma_g^-,\ \Pi_g$ |
| $2$ | $\Sigma_g^+,\ \Pi_g,\ \Delta_g$ | $\Sigma_u^+,\ \Pi_u,\ \Delta_u$ |

氧原子的 $s=1$，故 $\mathrm O_2$ 的 $S=0,1,2$。逐列加上相应的多重度，得到

$$
\begin{aligned}
\mathrm O_2:\qquad
&2\,{}^1\Sigma_g^+,\quad {}^1\Sigma_u^-,\quad
{}^1\Pi_g,\quad {}^1\Pi_u,\quad {}^1\Delta_g,\\
&2\,{}^3\Sigma_u^+,\quad {}^3\Sigma_g^-,\quad
{}^3\Pi_g,\quad {}^3\Pi_u,\quad {}^3\Delta_u,\\
&2\,{}^5\Sigma_g^+,\quad {}^5\Sigma_u^-,\quad
{}^5\Pi_g,\quad {}^5\Pi_u,\quad {}^5\Delta_g.
\end{aligned}
$$

氯原子的 $s=1/2$，故 $\mathrm{Cl}_2$ 的 $S=0,1$，得到

$$
\begin{aligned}
\mathrm{Cl}_2:\qquad
&2\,{}^1\Sigma_g^+,\quad {}^1\Sigma_u^-,\quad
{}^1\Pi_g,\quad {}^1\Pi_u,\quad {}^1\Delta_g,\\
&2\,{}^3\Sigma_u^+,\quad {}^3\Sigma_g^-,\quad
{}^3\Pi_g,\quad {}^3\Pi_u,\quad {}^3\Delta_u.
\end{aligned}
$$

前置的 $2$ 表示同类谱项出现两次。例如，$\mathrm{Cl}_2$ 的两个 ${}^1\Sigma_g^+$ 分别来自 $S=0$ 时的 $L=0,2$，所以英文材料所列的两个 ${}^1\Sigma_u^+$ 应改为 ${}^1\Sigma_g^+$。对任一固定的 $S$，三个 $\Sigma$、两个 $\Pi$ 和一个 $\Delta$ 共给出 $3+2\times2+2=9$ 个轨道分量，等于两个 $P$ 态的轨道分量数 $3\times3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to the rules given above, we find the following possible terms: $H_{2}$ molecule (atoms in the $^{3}S$ state):

$$
{ } ^ { 1 } \Sigma _ { g } ^ { + } , \quad { } ^ { 3 } \Sigma _ { u } ^ { + } ;
$$

$N_{2}$ molecule (atoms in the $^{4}S$ state):

$$
{ } ^ { 1 } \Sigma _ { g } ^ { + } , \quad { } ^ { 3 } \Sigma _ { u } ^ { + } , \quad { } ^ { 5 } \Sigma _ { g } ^ { + } , \quad { } ^ { 7 } \Sigma _ { u } ^ { + } ;
$$

Cl₂ molecule (atoms in the ³P state):

$$
2 ^ {1} \Sigma_ {u} ^ {+}, \quad {} ^ {1} \Sigma_ {u} ^ {-}, \quad {} ^ {1} \Pi_ {g}, \quad {} ^ {1} \Pi_ {u}, \quad {} ^ {1} \Delta_ {g}, \quad 2 ^ {3} \Sigma_ {u} ^ {+}, \quad {} ^ {3} \Sigma_ {g} ^ {-}, \quad {} ^ {3} \Pi_ {g}, \quad {} ^ {3} \Pi_ {u}, \quad {} ^ {3} \Delta_ {u};
$$

$O_{2}$ molecule (atoms in the $^{3}P$ state):

$$
\begin{array}{r l} {2 ^ {1} \Sigma_ {g} ^ {+},} & {^ {1} \Sigma_ {- u} ^ {-}, ^ {1} \Pi_ {g}, ^ {1} \Pi_ {u}, ^ {1} \Delta_ {g}, 2 ^ {3} \Sigma_ {u} ^ {+}, ^ {3} \Sigma_ {g} ^ {-}, ^ {3} \Pi_ {u}, ^ {3} \Pi_ {g}, ^ {3} \Delta_ {u},} \\ & {2 ^ {5} \Sigma_ {g} ^ {+}, ^ {8} \Sigma_ {- u} ^ {-}, ^ {5} \Pi_ {g}, ^ {5} \Pi_ {u}, ^ {5} \Delta_ {g}.} \end{array}
$$

The figures in front of the symbols indicate the number of terms of the type concerned, if this number exceeds unity.

[Source: Quantum Mechanics, §80, Problem 1, English PDF p. 323.]

---
