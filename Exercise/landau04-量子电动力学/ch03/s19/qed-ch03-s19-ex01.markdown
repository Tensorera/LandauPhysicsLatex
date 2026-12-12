## 题面

> [中文第 4 卷 · §19 · 第 1 题 · 原书 PDF 第 92 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s19-problems.tex) / [英文第 4 卷 · §19 · 第 1 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s19-problems.tex)

推导偶秩旋量与四维张量之间的一般对应关系，包括空间反演下的变换。用 $(k,l)$ 表示具有 $k$ 个无点指标和 $l$ 个有点指标、在各组指标内分别完全对称的不可约旋量。

## 解答

### 解题思路

一个矢量指标可以写成一个无点指标与一个有点指标，而一个反对称指标对的两个对偶部分分别携带同类的两个旋量指标。先用矢量指标配掉数目相等的两类指标，再用反对称指标对容纳余下的指标，最后用张量的不可约条件确定对应的分量。

### 偶秩条件与空间反演

正时正洛伦兹群的双覆盖是 $\mathrm{SL}(2,\mathbb C)$。覆盖群中的 $-I$ 对每个旋量指标给出一个负号，因而在 $(k,l)$ 上作用为 $(-1)^{k+l}$。所以 $k+l$ 为偶数时，表示在洛伦兹群上是单值的。奇秩旋量在转动 $360^\circ$ 后变号。

空间反演交换有点指标和无点指标。以下用 $(k,l)$ 表示**指标数**，相应的两个自旋标号是 $(k/2,l/2)$。若 $k=l$，反演将表示映回自身，可选真张量或赝张量的变换律。若 $k\ne l$，反演把 $(k,l)$ 变为 $(l,k)$，两者合起来才构成含反演的表示。用 $\zeta,\chi$ 分别表示这两部分，在题给材料采用的相对相位下可写成

$$
\zeta^{\alpha_1\cdots\alpha_k\dot\beta_1\cdots\dot\beta_l}
\ \xrightarrow{P}\
(-1)^{(k-l)/2}
\chi_{\dot\alpha_1\cdots\dot\alpha_k\beta_1\cdots\beta_l}.
$$

这里按旋量约定用反对称度规升降指标。反向交换的系数为 $(-1)^{(l-k)/2}$，所以 $P^2=1$。交换两部分时的共同符号随相对相位约定而定。

### 等秩情形：对称无迹张量

用 $\sigma^\mu_{\alpha\dot\beta}=(I,\boldsymbol\sigma)_{\alpha\dot\beta}$ 把一个四维矢量指标写成一对异类旋量指标。在度规 $g=\operatorname{diag}(1,-1,-1,-1)$ 下，缩并两个矢量指标在旋量形式中正比于

$$
g_{\mu\nu}\sigma^\mu_{\alpha\dot\alpha}
\sigma^\nu_{\beta\dot\beta}
\ \propto\
\epsilon_{\alpha\beta}\epsilon_{\dot\alpha\dot\beta},
$$

其中 $\epsilon$ 是对应的反对称旋量度规。将 $(k,k)$ 旋量的指标一一配成 $k$ 个矢量指标，交换任意两个矢量指标等于同时交换两组旋量指标中的相应位置，因此所得张量对称。取迹时，反对称的 $\epsilon$ 与对称旋量指标缩并，结果为零。

旋量有 $(k+1)^2$ 个复分量，而四维秩 $k$ 对称无迹张量的独立分量数也是

$$
\binom{k+3}{3}-\binom{k+1}{3}=(k+1)^2.
$$

所以二者恰好对应。选定通常的矢量反演规则后，可给这个张量附加一个反演符号，得到真张量或赝张量。$k=0$ 时相应得到标量或赝标量。

### 不等秩情形：含反对称指标对的张量

设 $l=k+2n$，其中 $n>0$。反对称二阶张量的旋量形式为

$$
F_{\alpha\dot\alpha,\beta\dot\beta}
=\epsilon_{\dot\alpha\dot\beta}f_{\alpha\beta}
+\epsilon_{\alpha\beta}\widetilde f_{\dot\alpha\dot\beta},
\qquad
f_{\alpha\beta}=f_{\beta\alpha},\quad
\widetilde f_{\dot\alpha\dot\beta}
=\widetilde f_{\dot\beta\dot\alpha}.
$$

$f$ 和 $\widetilde f$ 对应于霍奇对偶的两个本征部分。在闵可夫斯基时空中，二形式的对偶平方为 $-1$，所以这两个部分在复化后分别对应本征值 $+\mathrm i$ 和 $-\mathrm i$。空间反演反转取向，交换二者。

现在把 $k$ 对异类旋量指标组成 $k$ 个单独的矢量指标，把多出的 $2n$ 个同类指标组成 $n$ 个同一对偶类型的反对称指标对。两种对偶类型分别给出 $(k,k+2n)$ 与 $(k+2n,k)$。所得张量的秩为 $k+2n$，其杨图的两行长度为 $(k+n,n)$，即有 $n$ 个二格列和 $k$ 个单格列。用指标对表示，它对每一对内部反对称，对各对之间的交换以及各单独指标之间的交换对称，并满足杨对称性所要求的循环恒等式。还需去掉所有度规迹。正是这个无迹的杨对称张量空间实现所求的表示。

可以用四维无迹杨张量的最高权重核对这个对应。两行长度 $(r_1,r_2)$ 给出的两个手征分量，其自旋标号依次为 $( (r_1+r_2)/2,(r_1-r_2)/2 )$ 及其交换。代入 $(r_1,r_2)=(k+n,n)$，得到 $( (k+2n)/2,k/2 )$ 及其交换，与上述指标构造相符。每个手征分量有 $(k+1)(k+2n+1)$ 个复分量，反演将它们配成一组。

### 前两个例子与三重反对称

$n=1$ 时，张量可写成 $a_{[\mu\nu]\rho\sigma\cdots}$。除无迹以外，对反对称指标对和任一单独指标有

$$
\varepsilon^{\lambda\mu\nu\rho}a_{[\mu\nu]\rho\sigma\cdots}=0
\quad\Longleftrightarrow\quad
a_{[\mu\nu]\rho\sigma\cdots}
+a_{[\nu\rho]\mu\sigma\cdots}
+a_{[\rho\mu]\nu\sigma\cdots}=0.
$$

$n=2$ 时，张量为 $a_{[\lambda\mu][\nu\rho]\sigma\tau\cdots}$。它在两个反对称对之间对称，所有度规迹及任意三个指标的完全反对称部分均为零。$k=0$ 时，这是无迹、满足代数比安基恒等式的曲率型张量。

材料中的“将任意三个指标配对”指对这三个指标取完全反对称部分，或等价地用四维 Levi-Civita 张量对它们取对偶。独立分类只需保留高度至多为二的列，因为四维中的三重反对称指标可对偶为一个赝矢量指标，四重反对称指标可对偶为一个赝标量因子，五重及以上的反对称分量恒为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. All spinors for which $k+l$ is even are realizations of single-valued irreducible representations of the extended Lorentz group, and are therefore equivalent to the 4-tensors which are realizations of similar representations. $^{\dagger}$

A spinor of rank $(k, k)$ can be defined so that it is transformed under inversion by

$$
\zeta^ {\alpha \beta \dots \gamma \delta \dots} \rightarrow \pm \zeta_ {\alpha \beta \dots \gamma \delta \dots}.\tag{1}
$$

Such a spinor is equivalent to a symmetrical irreducible 4-tensor of rank $k$ , which is a true tensor or a pseudotensor according to the sign in (1).

Spinors of ranks $(k, l)$ and $(l, k)$ , forming a bispinor, are transformed under inversion by

$$
\zeta^ {\overbrace {\alpha \beta \dots} ^ {k} \overbrace {\gamma \dot {\delta} \dots} ^ {l}} \rightarrow (- 1) ^ {\frac {1}{2} (k - l)} \chi_ {\underbrace {\alpha \dot {\beta} \dots} _ {k} \underbrace {\gamma \delta \dots} _ {l}}.\tag{2}
$$

When $l = k + 2$ , the bispinor is equivalent to an irreducible 4-tensor $a_{[\mu\nu]_{\rho\sigma\ldots}}$ of rank $k + 2$ , antisymmetric in the indices $[\mu\nu]$ and symmetric in all the other indices. The irreducibility of this tensor signifies that it gives zero on contraction with respect to any pair of indices and on dualization with respect to any three indices (i.e. $e^{\lambda \mu \nu\rho}a_{[\mu\nu]_{\rho\sigma\ldots}} = 0$ ); the latter condition implies that the result is zero on taking the cyclic sum over three indices, $\mu\nu$ and any one other.

When $l = k + 4$ , the bispinor is equivalent to an irreducible 4-tensor $\alpha_{[\lambda\mu][\nu\rho]\sigma\tau}\ldots$ of rank $k + 4$ , having the following properties: it is antisymmetric in the pairs of indices $[\lambda\mu]$ and $[\nu\rho]$ , symmetric in all others, symmetric for interchange of $[\lambda\mu]$ with $[\nu\rho]$ , and gives zero on contraction with respect to any pair of indices and on dualization with respect to any three indices.

Generally, when $l = k + 2n$ , the bispinor is equivalent to an irreducible 4-tensor of rank $k + 2n$ , antisymmetric in $n$ pairs of indices and symmetric in the other $k$ indices. 4-tensors antisymmetric in

$\dagger$ Spinors of odd rank are realizations of two-valued representations of the group: a spatial rotation through $360^{\circ}$ changes the sign of spinors, so that two matrices of opposite sign correspond to each element of the group.

larger numbers (threes, fours, etc.) of indices do not appear in this classification, for the obvious reason that an antisymmetric tensor of rank 3 is equivalent (dual) to a pseudovector, and an antisymmetric tensor of rank 4 reduces to a scalar (is proportional to the unit pseudotensor $e^{\lambda \mu \nu \rho}$ ); antisymmetry in a still greater number of indices is not possible in 4-space.

---
