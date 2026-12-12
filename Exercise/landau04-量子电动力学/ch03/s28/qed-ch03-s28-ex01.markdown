## 题面

> [中文第 4 卷 · §28 · 第 1 题 · 原书 PDF 第 125 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s28-problems.tex) / [英文第 4 卷 · §28 · 第 1 题 · 原书 PDF 第 120 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s28-problems.tex)

对两个同类双线性式的缩并乘积，分别在赝标量 $P$、矢量 $V$、轴矢量 $A$ 和反对称张量 $T$ 四种情形下，推导类似于式 (28.12) 的重排公式。式 (28.12) 是标量情形的重排公式，重排时交换两个双线性式中的未加横线旋量。

## 解答

### 解题思路

先把旋量写在一旁，把问题化成四个矩阵指标的交换。用 16 个狄拉克矩阵的迹正交性投影到各类通道，系数便可由 $\gamma^\mu$ 的反对易关系算出。张量通道需要先明确一个反对称指标对计数几次。

### 矩阵基与张量归一化

取 $g=\operatorname{diag}(1,-1,-1,-1)$，$\gamma^5=\mathrm i\gamma^0\gamma^1\gamma^2\gamma^3$。按 $S,V,T,A,P$ 顺序采用矩阵

$$
I,\qquad
\gamma^\mu,\qquad
t^{\mu\nu}=\frac{\mathrm i}{2}[\gamma^\mu,\gamma^\nu],\qquad
\mathrm i\gamma^\mu\gamma^5,\qquad
\gamma^5.
$$

以 $\Gamma_X^a$ 表示通道 $X$ 的某个矩阵分量，这里的 $a$ 是矩阵分量指标。以 $J_X$ 表示 $(\bar\psi^a\Gamma_X\psi^b)(\bar\psi^c\Gamma_X\psi^d)$ 的对应洛伦兹缩并，旋量上的 $a,b,c,d$ 是旋量标签。$J'_X$ 用同一规则定义，但交换 $\psi^b$ 和 $\psi^d$ 的位置。

先令 $J_T$ 对每个独立的反对称指标对计一次，即

$$
J_T=\sum_{\mu<\nu}
(\bar\psi^a t^{\mu\nu}\psi^b)(\bar\psi^c t_{\mu\nu}\psi^d)
=\frac12\sum_{\mu,\nu}
(\bar\psi^a t^{\mu\nu}\psi^b)(\bar\psi^c t_{\mu\nu}\psi^d).
$$

这给出 $1+4+6+4+1=16$ 个基矩阵。各基矩阵的迹对偶可由相应的洛伦兹指标降低得到。例如 $\operatorname{tr}(\gamma^\mu\gamma_\nu)=4\delta^\mu{}_\nu$；轴矢量中的两个 $\mathrm i$ 给出的负号，恰好抵消把 $\gamma^5$ 移过一个 $\gamma^\mu$ 所产生的负号。

### 用迹投影计算重排系数

对任一基矩阵 $M$，定义通道 $X$ 的矩阵作用

$$
\mathcal M_X(M)=\sum_a\Gamma_{Xa}\,M\,\Gamma_X^a,
$$

其中张量按独立指标对求和。设重排后有 $4J'_X=\sum_Y f_{XY}J_Y$。在矩阵指标层面，等式左侧来自 $4\sum_a(\Gamma_X^a)_{il}(\Gamma_{Xa})_{kj}$，右侧来自 $\sum_{Y,b} f_{XY}(\Gamma_Y^b)_{ij}(\Gamma_{Yb})_{kl}$。用通道 $Y$ 的一个基矩阵 $M_{ji}$ 缩并 $i,j$，迹正交性给出

$$
\mathcal M_X(M)=f_{XY}M.
$$

因此每个系数就是相应的矩阵作用在该通道上的本征值。令 $r$ 为 $M$ 所含完全反对称 $\gamma$ 乘积的阶数，在 $S,V,T,A,P$ 五个通道中依次为 $0,1,2,3,4$。把 $\gamma^\mu$ 依次移过这 $r$ 个因子，每移过一个给一个负号，每个反对易缩并给一个度规项，得到

$$
\mathcal M_V(M)=\gamma^\mu M\gamma_\mu=(-1)^r(4-2r)M.
$$

$\gamma^5$ 与每个 $\gamma^\mu$ 反对易，而 $(\gamma^5)^2=I$，从而

$$
\mathcal M_P(M)=(-1)^rM,\qquad
\mathcal M_A(M)=(-1)^r\mathcal M_V(M).
$$

张量一行可从两次矢量作用求出。将 $\gamma^\mu\gamma^\nu$ 分解为度规项与反对称项，度规项给 $4M$，反对称项给 $\sum_{\mu,\nu}t^{\mu\nu}M t_{\mu\nu}$。因此

$$
\mathcal M_T(M)
=\frac{\mathcal M_V^2(M)-4M}{2}
=\frac{(4-2r)^2-4}{2}M.
$$

标量作用为 $\mathcal M_S(M)=M$。代入各通道的 $r$，得到

$$
\boxed{
\begin{aligned}
4J'_S &= J_S+J_V+J_T+J_A+J_P,\\
4J'_V &= 4J_S-2J_V+2J_A-4J_P,\\
4J'_T &= 6J_S-2J_T+6J_P,\\
4J'_A &= 4J_S+2J_V-2J_A-4J_P,\\
4J'_P &= J_S-J_V+J_T-J_A+J_P.
\end{aligned}}
$$

第一式就是标量情形的式 (28.12)。

### 全指标求和与费米场的符号

题给材料中的张量乘积若按通常的爱因斯坦约定对 $\mu,\nu$ 各自从 $0$ 到 $3$ 求和，就等于这里的 $2J_T$。记该乘积为 $J_T^{\mathrm{全}}$，则标量行和赝标量行中的 $J_T$ 都应换成 $J_T^{\mathrm{全}}/2$，张量行应写成

$$
4(J_T^{\mathrm{全}})'=12J_S-2J_T^{\mathrm{全}}+12J_P.
$$

矢量行与轴矢量行保持原式。所给系数表对应的是每个独立指标对计一次。上述乘积公式适用于分量可交换的外部波函数；若各旋量是 Grassmann 奇场，为把场因子排成交换后的乘积次序还需一次奇置换，因此各重排式右端另乘一个负号。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We use the notation

$$
\begin{array}{r l r} & & {J _ {S} = (\bar {\psi} ^ {\alpha} \psi^ {b}) (\bar {\psi} ^ {c} \psi^ {d}), \qquad J _ {P} = (\bar {\psi} ^ {a} \gamma^ {5} \psi^ {b}) (\bar {\psi} ^ {c} \gamma^ {5} \psi^ {d}),} \\ & & {J _ {V} = (\bar {\psi} ^ {a} \gamma^ {\mu} \psi^ {b}) (\bar {\psi} ^ {c} \gamma_ {\mu} \psi^ {d}), \qquad J _ {A} = (\bar {\psi} ^ {i} i \gamma^ {\mu} \gamma^ {5} \psi^ {b}) (\bar {\psi} ^ {c} i \gamma_ {\mu} \gamma^ {5} \psi^ {d}),} \\ & & {J _ {T} = (\bar {\psi} ^ {a} i \sigma^ {\mu \nu} \psi^ {b}) (\bar {\psi} ^ {c} i \sigma_ {\mu \nu} \psi^ {d}),} \end{array}
$$

and the same symbols with primes to denote the products with $\psi^b$ and $\psi^d$ interchanged. The method used above gives

$$
\begin{array}{l} 4 J _ {S} ^ {\prime} = J _ {S} + J _ {V} + J _ {T} + J _ {A} + J _ {P}, \\ 4 J _ {V} ^ {\prime} = 4 J _ {S} - 2 J _ {V} + 2 J _ {A} - 4 J _ {P}, \\ 4 J _ {T} ^ {\prime} = 6 J _ {S} - 2 J _ {T} + 6 J _ {P}, \\ 4 J _ {A} ^ {\prime} = 4 J _ {S} + 2 J _ {V} - 2 J _ {A} - 4 J _ {P}, \\ 4 J _ {P} ^ {\prime} = J _ {S} - J _ {V} + J _ {T} - J _ {A} + J _ {P}, \end{array}
$$

the first of these equations being the same as (28.12).

---
