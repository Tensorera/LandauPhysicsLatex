## 题面

> [中文第 2 卷 · §117 · 第 3 题 · 原书 PDF 第 446 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch14-ex-s117-problems.tex) / [英文第 2 卷 · §113 · 第 1 题 · 原书 PDF 第 378 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s113-problems.tex)

设物质均匀分布在式（117.8）给出的卡斯纳空间中。采用 $c=1$、号差 $(+---)$，其度规为
$$
ds^2=dt^2-t^{2p_1}(dx^1)^2-t^{2p_2}(dx^2)^2-t^{2p_3}(dx^3)^2,
\qquad \sum_\alpha p_\alpha=\sum_\alpha p_\alpha^2=1.
$$
求物质密度在 $t\to0^+$ 时随时间变化的规律。

## 解答

### 解题思路

把物质视作卡斯纳背景上的均匀流体，由能量守恒和空间平移对称性求出两个守恒关系。再用四速度的归一化判断，趋近 $t=0$ 时，流体相对坐标系的运动是否会改变密度的幂律。

### 得到均匀流体的守恒量

令 $a_\alpha=t^{p_\alpha}$，$\varepsilon$ 为流体自身静止系中的能量密度，$p_{\mathrm f}$ 为压强。采用奇点附近的极端相对论物态方程 $p_{\mathrm f}=\varepsilon/3$，并先忽略流体对度规的反作用。度规给出
$$
\sqrt{-g}=a_1a_2a_3=t,\qquad
u^0=u_0,\qquad u^\alpha=-\frac{u_\alpha}{a_\alpha^2}.
$$
理想流体的能量守恒为 $u^i\partial_i\varepsilon+(\varepsilon+p_{\mathrm f})\nabla_i u^i=0$。代入压强，便可改写为 $\nabla_i(\varepsilon^{3/4}u^i)=0$。由于各量只依赖 $t$，
$$
t\,u^0\varepsilon^{3/4}=S
$$
是常数。空间平移对称性又给出 $\partial_t(t T^0{}_\alpha)=0$，而 $T^0{}_\alpha=(4/3)\varepsilon u^0u_\alpha$。用这三个守恒式分别除以上式，可得
$$
u_\alpha\varepsilon^{1/4}=C_\alpha,\qquad \alpha=1,2,3.
$$

### 求一般运动下的渐近密度

四速度归一化 $u_i u^i=1$ 在此号差下给出
$$
(u^0)^2=1+\sum_\alpha \frac{u_\alpha^2}{a_\alpha^2}.
$$
将守恒量代入，可把问题化成关于 $\varepsilon(t)$ 的一个代数方程
$$
S^2=t^2\varepsilon^{3/2}
+t^2\varepsilon\sum_\alpha C_\alpha^2t^{-2p_\alpha}.
$$
按 $p_1\le p_2\le p_3$ 排列。对于 $C_3\ne0$ 的一般流动，和式由最大指数 $p_3$ 对应的项主导。若最大指数重复，就把该指数下所有 $C_\alpha^2$ 相加。非平凡的卡斯纳指数满足 $p_3>1/3$，因此第二项先达到常数阶，给出
$$
\boxed{
\varepsilon\propto t^{-2(1-p_3)},\qquad
u_\alpha=C_\alpha\varepsilon^{-1/4}\propto t^{(1-p_3)/2}.
}
$$
代回检验，第一项为 $O(t^{3p_3-1})$，趋于零。归一化式中的主导关系相应是 $(u^0)^2\simeq -u_3u^3=u_3^2/a_3^2$，其中最后一步假定最大指数只有一个。对于 $(0,0,1)$ 且 $C_3\ne0$，密度趋于有限值。此时 $dt^2-t^2(dx^3)^2$ 是平直时空的一块坐标表示，$t=0$ 处没有曲率奇点。

均匀性容许某些 $C_\alpha$ 为零。若至少一个非零，记 $p_*$ 为这些非零分量所对应的最大指数。令 $\varepsilon=t^{-4/3}y$，上面的代数方程化为
$$
S^2=y^{3/2}+y\sum_\alpha C_\alpha^2t^{2/3-2p_\alpha}.
$$
因此 $p_*>1/3$ 时，密度按 $t^{-2(1-p_*)}$ 变化。$p_*\le 1/3$ 时，$y$ 趋于有限正值，密度按 $t^{-4/3}$ 变化。完全共动的流体有 $C_\alpha=0$、$u^0=1$，同样给出 $\varepsilon\propto t^{-4/3}$。

### 检验忽略物质反作用的近似

在与卡斯纳坐标系共动的局部正交标架中，应力能量张量各分量的量级至多为 $\varepsilon(u^0)^2$。在 $p_*>1/3$ 的分支，
$$
\varepsilon(u^0)^2
=\varepsilon+\varepsilon^{1/2}\sum_\alpha C_\alpha^2t^{-2p_\alpha}
=O(t^{-1-p_*}).
$$
当 $p_*<1$ 时，这比几何演化方程各主导项的 $t^{-2}$ 量级增长得慢。$p_*\le 1/3$ 或完全共动时，应力能量张量为 $O(t^{-4/3})$，也低于该量级。平直的 $(0,0,1)$ 情形若有 $C_3\ne0$，则 $p_*=1$，上述阶数比较无法证明反作用可忽略，有限密度是给定背景上的流体解。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Denote the time factors in (103.9) by $a = t^{p_{1}}$ , $b = t^{p_{2}}$ , $c = t^{p_{3}}$ . Since all quantities depend only on the time, and -g = abc, equations (113.29) give

$$
\frac {\partial}{\partial t} (a b c u _ {0} \varepsilon^ {3 / 4}) = 0, \quad 4 \varepsilon \frac {\partial u _ {\alpha}}{\partial t} + u _ {\alpha} \frac {\partial \varepsilon}{\partial t} = 0.
$$

Then

$$
\begin{array}{c} a b c u _ {0} \varepsilon^ {3 / 4} = \text { const }, \\ u _ {\alpha} \varepsilon^ {1 / 4} = \text { const }. \end{array}\tag{1}
$$

(2)

According to (2) all the covariant components $u_{\alpha}$ have the same order of magnitude. Among the contravariant components, the largest (when $t \to 0$ ) is $u^3 = u_3 / c^2$ . Keeping only the largest terms in the identity $u_1u^i = 1$ , we get $u_0^2 \approx u_3u^3 = u / _3^2c^2$ , and then, from (1) and (2),

$$
\varepsilon \sim 1 / a ^ {2} b ^ {2}, \quad u _ {\alpha} \sim \sqrt {a b},\tag{3}
$$

or

$$
\varepsilon \sim t ^ {- 2 (p _ {1} + p _ {2})} = t ^ {- 2 (1 - p _ {3})}, \quad u _ {\alpha} \sim t ^ {- (1 - p _ {3}) / 2}.\tag{4}
$$

As it should, $\varepsilon$ goes to infinity when $t \to 0$ for all values of $p_3$ except $p_3 = 1$ , in accordance with the fact that the singularity in the metric with exponents $(0, 0, 1)$ is unphysical.

The validity of this approximation is verified by estimating the components $T_{k}^{i}$ omitted on the right sides of (103.3–4). The leading terms are:

$$
\begin{array}{c c} T _ {0} ^ {0} \sim \varepsilon u _ {0} ^ {2} \sim t ^ {- (1 + p _ {3})}, & T _ {1} ^ {1} \sim \varepsilon \sim t ^ {- 2 (1 - p _ {3})}, \\ T _ {2} ^ {2} \sim \varepsilon u _ {2} u ^ {2} \sim t ^ {- (1 + 2 p _ {2} - p _ {3})}, & T _ {3} ^ {3} \sim \varepsilon u _ {3} u ^ {3} \sim t ^ {- (1 + p _ {3})}. \end{array}
$$

They all actually increase more slowly, when $t \to 0$ , than the left sides of the equations, which increase like $t^{-2}$ .

[Source: The Classical Theory of Fields, §113, Problem 1, English PDF p. 378.]

---
