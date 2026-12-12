## 题面

> [中文第 4 卷 · §35 · 第 1 题 · 原书 PDF 第 152 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s35-problems.tex) / [英文第 4 卷 · §35 · 第 1 题 · 原书 PDF 第 147 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s35-problems.tex)

求粒子在有心对称势 $U(r)\sim r^{-s}$、$s<1$ 中的波函数在 $r\to 0$ 时的形式。

## 解答

### 解题思路

狄拉克波函数的两个径向分量对应的轨道角动量相差一。把径向方程写成带积分因子的形式，先找出原点处正则解的主分量，再用另一条方程求出由它产生的小分量。

### 径向方程与原点边界条件

取 $\hbar=c=1$。设 $\varepsilon$ 为含静能的粒子能量，$m$ 为质量，$f$ 和 $g$ 分别是上下两分量的径向函数，定义中没有提出 $1/r$。记它们的轨道角动量为 $l$ 和 $l'=2j-l$。采用下分量带因子 $\mathrm{i}$ 的相位约定，径向方程为

$$
\begin{aligned}
f'+\frac{1+\kappa}{r}f&=(\varepsilon+m-U)g,\\
g'+\frac{1-\kappa}{r}g&=(m-\varepsilon+U)f.
\end{aligned}
$$

由于 $rU(r)\to0$，决定原点主导幂次的是左边的 $1/r$ 项。右边的耦合项仍然决定小分量的首个非零项。先取原解所用的弱奇异情形 $U(r)\sim A r^{-s}$，其中 $A\ne0$、$0<s<1$。

### $l<l'$ 时

此时 $l'=l+1$、$\kappa=-l-1$。第一条方程左边是 $f'-lf/r$，正则主项为 $f\sim a r^l$。第二条方程乘以积分因子 $r^{l+2}$，舍去会产生发散项 $r^{-l-2}$ 的积分常数，得到

$$
g(r)=r^{-l-2}\int_0^r x^{l+2}(m-\varepsilon+U(x))f(x)\,\mathrm dx
\sim \frac{Aa}{2l+3-s}\,r^{l+1-s}.
$$

于是 $g/f=O(r^{1-s})\to0$。将这个结果代回第一条方程，右边只给 $f$ 带来相对阶次为 $r^{2-2s}$ 的修正，因而不改变主项。

### $l>l'$ 时

此时 $l=l'+1$、$\kappa=l=l'+1$。第二条方程左边是 $g'-l'g/r$，正则主项为 $g\sim b r^{l'}$。第一条方程乘以积分因子 $r^{l'+2}$，用正则边界条件得到

$$
f(r)=r^{-l'-2}\int_0^r x^{l'+2}(\varepsilon+m-U(x))g(x)\,\mathrm dx
\sim -\frac{Ab}{2l'+3-s}\,r^{l'+1-s}.
$$

此时 $f/g=O(r^{1-s})$。所以在 $0<s<1$ 时，两种正则渐近形式为

$$
\boxed{
\begin{array}{lll}
l<l'& f\sim a r^l,& g\propto r^{l'-s},\\
l>l'& f\propto r^{l-s},& g\sim b r^{l'}.
\end{array}}
$$

第一行用到 $l+1-s=l'-s$。英文材料中间一步的 $r^{l-s}$ 与该行的角动量关系不符。

### 势在原点有界时

题面的 $s<1$ 也允许 $s\le 0$。这时令 $U_0=\lim_{r\to0}U(r)$，应保留积分中的能量和质量常数。若相应系数非零，结果为

$$
\begin{aligned}
l<l'&\quad f\sim a r^l,\qquad
g\sim \frac{(m-\varepsilon+U_0)a}{2l+3}\,r^{l'},\\
l>l'&\quad g\sim b r^{l'},\qquad
f\sim \frac{(\varepsilon+m-U_0)b}{2l'+3}\,r^l.
\end{aligned}
$$

若相应系数恰好为零，小分量由 $U(r)-U_0$ 的首个非零项决定。例如 $s<0$ 时 $U_0=0$，常数项抵消后就重新得到小分量的幂次 $l'-s$ 或 $l-s$。若 $s=0$ 且发生抵消，仅凭 $U(r)\sim U_0$ 无法确定下一幂次。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For a free particle we have, when $r$ is small, $f \sim r^l$ , $g \sim r'^l$ , so that $f \gg g$ if $l < l'$ , and $f \ll g$ if $l > l'$ . We make the assumption (which is confirmed by the result) that this relationship exists also in the field considered here. If $l < l'$ (i.e. $l = j - \frac{1}{2}$ , $\kappa = -l - 1$ ), the term in $g$ may be omitted from the first equation (35.4), so that $f \sim r^l$ as before. The second equation then gives $g \sim rfU$ , i.e. $g \sim r^{l + 1 - s} = r^{l - s}$ . The case $l > l'$ is treated similarly. The result is

$$
\begin{array}{l l} \text { for } l <   l ^ {\prime}, & f \sim r ^ {l}, \quad g \sim r ^ {l ^ {\prime} - s}; \\ \text { for } l > l ^ {\prime}, & f \sim r ^ {l - s}, \quad g \sim r ^ {l ^ {\prime}}. \end{array}
$$

---
