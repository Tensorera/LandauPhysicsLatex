## 题面

> [中文第 8 卷 · §86 · 第 5 题 · 原书 PDF 第 387 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s86-problems.tex) / [英文第 8 卷 · §86 · 第 5 题 · 原书 PDF 第 314 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s86-problems.tex)

光从真空正入射到一块两侧均为真空的非磁性薄片上。薄片厚度为 $h$，具有模很大的复相对介电常量 $\varepsilon$。求反射系数和透射系数，并考察薄片厚度相对于片内波长尺度的不同情形。

## 解答

### 解题思路

先将真空夹层的振幅公式写成片内相位 $\psi=(\omega h/c)\sqrt{\varepsilon}$ 的函数。当 $|\psi|\ll1$ 时，可展开正弦和余弦，但仍须保留 $\varepsilon\omega h/c$，因为它决定薄片接近透明还是接近全反射。

### 精确振幅与片内相位为一量级的情形

取时间因子 $e^{-\mathrm{i}\omega t}$，写 $\varepsilon=\varepsilon'+\mathrm{i}\varepsilon''$，被动薄片有 $\varepsilon''\ge0$。设

$$
x=\frac{\omega h}{c},\qquad N=\sqrt{\varepsilon},\qquad \psi=Nx.
$$

$N$ 取片内的传播或衰减分支。以切向电场为振幅，单界面反射振幅为

$$
r_0=\frac{1-N}{1+N}=-1+\frac{2}{N}+O(N^{-2}).
$$

英文材料中这一展开写成了含 $2\mathrm{i}\sqrt{\varepsilon}$ 的项。直接展开 $(1+N)^{-1}$ 可见，首个修正项是 $2/N$。

把 $r_0$ 代入前题的真空夹层公式，利用
$(1+r_0^2)/(1-r_0^2)=(N+N^{-1})/2$，得到

$$
\begin{aligned}
Q&=\cos\psi-\frac{\mathrm{i}}{2}(N+N^{-1})\sin\psi,\\
d&=\frac{1}{Q},\qquad
r=\frac{\mathrm{i}(N-N^{-1})\sin\psi}{2Q},\\
D&=\frac{1}{|Q|^2},\qquad
R=\frac{|N-N^{-1}|^2|\sin\psi|^2}{4|Q|^2}.
\end{aligned}
$$

当 $x\sim|\varepsilon|^{-1/2}$ 时，$|\psi|\sim1$。对 $|N|\gg1$，在 $\sin\psi$ 远离零点、满足 $|N\sin\psi|\gg|\cos\psi|$ 的区域，

$$
d\simeq-\frac{2}{N\sinh(\mathrm{i}\psi)},\qquad
D\simeq\frac{4}{|\varepsilon|\,|\sin\psi|^2}.
$$

若还要保留反射振幅偏离 $-1$ 的首个修正，可将精确式的分母改写为双曲函数形式，得

$$
r\simeq-\frac{1}{1-(2/N)\coth(\mathrm{i}\psi)},\qquad R=|r|^2.
$$

在弱吸收薄片的透射共振附近，$\sin\psi$ 可能很小，应保留 $Q$ 中的 $\cos\psi$ 项。无耗散时若 $\psi=m\pi$，精确式给出 $r=0$、$D=1$。

### 片内相位很小时的统一近似

当 $x\ll|\varepsilon|^{-1/2}$ 时，$|\psi|\ll1$。用 $\sin\psi=\psi[1+O(\psi^2)]$、$\cos\psi=1+O(\psi^2)$，并利用 $|N|\gg1$，得

$$
Q\simeq 1-\frac{\mathrm{i}}{2}\varepsilon x,\qquad
d\simeq\frac{1}{1-\mathrm{i}\varepsilon x/2},\qquad
r\simeq\frac{\mathrm{i}\varepsilon x/2}{1-\mathrm{i}\varepsilon x/2}
=-\frac{1}{1+2\mathrm{i}/(\varepsilon x)}.
$$

中文材料在这个厚度范围内的 $d$ 多了因子 $-2$。由精确式取 $h\to0$，有 $Q\to1$、$d\to1$。记 $L=|\varepsilon|^2x^2/4$，取模平方得到

$$
\boxed{
R\simeq\frac{L}{1+\varepsilon''x+L},\qquad
D\simeq\frac{1}{1+\varepsilon''x+L}.
}
$$

这里的线性项来自 $|1-\mathrm{i}\varepsilon x/2|^2$，其符号对被动介质为正，系数是虚部 $\varepsilon''$。

### 两个更薄的厚度范围

当 $x\ll|\varepsilon|^{-1}$ 时，$|\varepsilon|x\ll1$。反射振幅一阶正比于 $h$，而强度是振幅的模平方，所以

$$
R\simeq\frac{|\varepsilon|^2x^2}{4}
=\frac{\omega^2h^2}{4c^2}|\varepsilon|^2,\qquad
D=1-\varepsilon''x+O(|\varepsilon|^2x^2).
$$

英文材料把这一线性衰减中的 $\varepsilon''$ 写成了 $\varepsilon'$。若 $\varepsilon''=0$，线性项消失，此时 $D=1-R$，首个透射损失为二阶反射项。

当 $|\varepsilon|^{-1}\ll x\ll|\varepsilon|^{-1/2}$ 时，$L\gg1$，所以

$$
D\simeq\frac{4}{|\varepsilon|^2x^2},\qquad R\simeq1.
$$

若要求 $1-R$ 的首项，需要比较透射与吸收。在距第一界面 $z$ 处，将电场除以入射振幅后写成

$$
E(z)=d\left[\cos\bigl(k_0N(h-z)\bigr)
-\frac{\mathrm{i}}{N}\sin\bigl(k_0N(h-z)\bigr)\right],
\qquad k_0=\frac{\omega}{c}.
$$

该式在 $z=h$ 处满足 $E(h)=d$、$E'(h)=\mathrm{i}k_0d$，与真空透射波相接。由于 $|\psi|\ll1$，片内有 $|E(z)|^2=D[1+O(x+|\psi|^2)]$。平均耗散功率密度为 $\omega\varepsilon''|E|^2/(8\pi)$，用真空入射能流归一化后，吸收份额为

$$
1-R-D=k_0\varepsilon''\int_0^h |E(z)|^2\,\mathrm{d}z
=\varepsilon''xD\,[1+O(x+|\psi|^2)].
$$

因此在这个厚度范围内，

$$
1-R\simeq\frac{4(1+\varepsilon''x)}{|\varepsilon|^2x^2}.
$$

当 $\varepsilon''x\gg1$ 时，吸收占主导，化为题给结果
$R\simeq1-4c\varepsilon''/(\omega h|\varepsilon|^2)$。当 $\varepsilon''x\lesssim1$ 时，透射对 $1-R$ 的贡献也必须保留。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case $r_{12} = (1 - \sqrt{\varepsilon}) / (1 + \sqrt{\varepsilon}) \cong -(1 - 2i\sqrt{\varepsilon})$ , and formula (9) of Problem 4 gives $r = -[1 - (2/\sqrt{\varepsilon})\coth i\psi]^{-1}$ , $\psi = (\omega h/c)\sqrt{\varepsilon}$ . If the slab is so thin that $\omega h/c \ll 1/\sqrt{|\varepsilon|}$ , then we can put $r = -[1 + 2ic/\varepsilon\omega h]^{-1}$ , and distinguish two cases:

$$
\begin{array}{l l} \text {for} 1 / | \varepsilon | \ll \omega h / c \ll 1 / \sqrt {| \varepsilon |}, & R = 1 - 4 c \varepsilon^ {\prime \prime} / \omega h | \varepsilon | ^ {2}, \\ \text {for} \omega h / c \ll 1 / | \varepsilon |, & R = \omega^ {2} h ^ {2} | \varepsilon | ^ {2} / 4 c ^ {2}. \end{array}
$$

The transmission coefficient is, by formula (10).

$$
\begin{array}{l l} \text {for} \omega h / c \sim 1 / \sqrt {| \varepsilon |}, & d = - 2 / \sqrt {\varepsilon} \sinh i \psi , \\ \text {for} \omega h / c \ll 1 / \sqrt {| \varepsilon |}, & d = (1 - i \varepsilon \omega h / 2 c) ^ {- 1}. \end{array}
$$

Again two cases can be distinguished:

$$
\begin{array}{l l} \text {for} 1 / | \varepsilon | \ll \omega h / c \ll 1 / \sqrt {| \varepsilon |}, & D = 4 c ^ {2} / \omega^ {2} h ^ {2} | \varepsilon | ^ {2}, \\ \text {for} \omega h / c \ll 1 / | \varepsilon |, & D = 1 - \varepsilon^ {\prime} \omega h / c. \end{array}
$$

---
