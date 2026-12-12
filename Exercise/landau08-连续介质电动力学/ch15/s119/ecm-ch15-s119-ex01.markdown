## 题面

> [中文第 8 卷 · §119 · 第 1 题 · 原书 PDF 第 540 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch15-ex-s119-problems.tex) / [英文第 8 卷 · §119 · 第 1 题 · 原书 PDF 第 440 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch15-ex-s119-problems.tex)

在计及传递给介质的动量 $\mathbf q$ 时，求各向同性介质中散射对偏振依赖的普遍形式。（Б. Я. 泽尔多维奇，1972 年）

## 解答

### 解题思路

散射振幅中，入射与出射的偏振分量各与介电常量涨落缩并一次，所以散射强度由一个四阶相关张量决定。先按指标对的对称性列出由 $\delta_{ij}$、反对称张量和动量方向组成的独立结构，再逐项与偏振矢量缩并。

### 介电涨落的相关张量及其独立结构

设 $\mathbf e,\mathbf e'$ 为入射、散射光的复单位偏振矢量，$\boldsymbol\nu=\mathbf q/q$，其中 $q=|\mathbf q|$。动量可用波矢差表示。以下动量方向采用傅里叶约定 $\mathbf q=\mathbf k'-\mathbf k$，若用介质实际获得的反冲动量方向，则为 $-\hbar\mathbf q$，相应的奇次项随方向约定变号。记频移为 $\Omega$，定义

$$
C_{il,km}(\Omega,\mathbf q)
=(\delta\varepsilon_{il}\,\delta\varepsilon_{km})_{\Omega,\mathbf q}.
$$

由于 $\delta\varepsilon_{il}=\delta\varepsilon_{li}$，$C$ 在每个指标对 $il$、$km$ 内分别对称。对这里的互易介电涨落，交换两指标对并同时反转 $\mathbf q$，张量保持不变。另由谱相关矩阵的厄米性，有 $C_{il,km}=C_{km,il}^*$。因此，关于 $\boldsymbol\nu$ 为偶的结构在两指标对交换下对称，系数为实数。关于 $\boldsymbol\nu$ 为奇的结构在交换下反对称，系数为纯虚数。固定频移下的这条互易关系适用于时间反演对称介质中的时间反演偶变量 $\delta\varepsilon_{il}$。单靠空间的旋转各向同性，还不能推出这条关系。

令 $L_{ik}=\epsilon_{pik}\nu_p$，其中 $\epsilon_{pik}$ 是取 $\epsilon_{123}=1$ 的完全反对称张量，重复指标求和。再定义 $\mathcal S$ 为分别交换 $i\leftrightarrow l$、$k\leftrightarrow m$ 后得到的四项之和。七个独立结构可写为

$$
\begin{aligned}
T_1&=\delta_{il}\delta_{km},\\
T_2&=\delta_{ik}\delta_{lm}+\delta_{lk}\delta_{im},\\
T_3&=\delta_{il}\nu_k\nu_m+\delta_{km}\nu_i\nu_l,\\
T_4&=\mathcal S(\delta_{ik}\nu_l\nu_m),\\
T_5&=\nu_i\nu_l\nu_k\nu_m,\\
T_6&=\mathcal S(L_{ik}\delta_{lm}),\\
T_7&=\mathcal S(L_{ik}\nu_l\nu_m).
\end{aligned}
$$

这个列表的完备性可沿 $\boldsymbol\nu$ 取 $z$ 轴来检验。对称二阶张量在绕 $z$ 轴旋转时分为两种标量 $A_{zz}$ 与 $A_{xx}+A_{yy}$、一对按转角 $\theta$ 旋转的分量 $(A_{xz},A_{yz})$，以及一对按 $2\theta$ 旋转的分量 $(A_{xx}-A_{yy},2A_{xy})$。不同旋转类型之间不能耦合。标量部分给出三个实对称系数，每个二维部分各给出一个实对称系数和一个纯虚反对称系数，总共七个。前五个 $T_j$ 的独立性可依次由分量 $(xx,yy)$、$(xy,xy)$、$(xx,zz)$、$(xz,xz)$、$(zz,zz)$ 检验。后两个可用 $(xx,xy)$ 与 $(xz,yz)$ 区分。

### 与入射、散射偏振缩并

偏振相关的散射强度由下式给出，整体的标量归一化可吸收到系数中

$$
\mathcal I=C_{il,km}\,e_i e_l'^* e_k^* e_m'.
$$

记 $a=\boldsymbol\nu\cdot\mathbf e$、$b=\boldsymbol\nu\cdot\mathbf e'$，以及 $A=\mathbf e\cdot\mathbf e'^*$、$B=\mathbf e\cdot\mathbf e'$。例如，$T_3$ 中的 $\delta_{il}\nu_k\nu_m$ 给出 $A a^*b$，另一项给出它的复共轭。$T_4$ 的四项分别给出 $|b|^2$、$B a^*b^*$、$B^*ab$ 和 $|a|^2$。由 $L_{ik}u_iv_k=\boldsymbol\nu\cdot(\mathbf u\times\mathbf v)$，同样可把含反对称张量的项写成叉积。最终得到

$$
\begin{aligned}
\mathcal I={}&f_1|A|^2+f_2(1+|B|^2)
 +2f_3\operatorname{Re}(A a^*b)\\
&+f_4\left\{|a|^2+|b|^2+2\operatorname{Re}(B a^*b^*)\right\}
 +f_5|ab|^2\\
&+\mathrm i f_6\,\boldsymbol\nu\cdot
 \left\{\mathbf e\times\mathbf e^*
 +\mathbf e'^*\times\mathbf e'
 +\mathbf Y-\mathbf Y^*\right\}\\
&+\mathrm i f_7\,\boldsymbol\nu\cdot
 \left\{|b|^2\mathbf e\times\mathbf e^*
 +|a|^2\mathbf e'^*\times\mathbf e'
 +\mathbf Z-\mathbf Z^*\right\},
\end{aligned}
$$

其中

$$
\mathbf Y=B^*(\mathbf e\times\mathbf e'),
\qquad
\mathbf Z=a^*b^*(\mathbf e\times\mathbf e').
$$

$f_1,\ldots,f_7$ 为 $\Omega$、$q$ 的实函数。最后两个花括号里是纯虚矢量，乘以 $\mathrm i$ 后给出实强度。有反演对称性时，$\mathbf q$ 反转，相关张量的四个极性指标合计给出正号，所以 $f_6=f_7=0$。当入射光与散射光都为线偏振时，可各自选取整体相位使 $\mathbf e,\mathbf e'$ 为实矢量，此时这两项也都消失。

### 忽略频移对动量方向的影响

若在计算 $\mathbf q$ 时令 $k'=k$，则

$$
\boldsymbol\nu
=\frac{\mathbf n'-\mathbf n}{|\mathbf n'-\mathbf n|},
\qquad
\mathbf n=\frac{\mathbf k}{k},
\qquad
\mathbf n'=\frac{\mathbf k'}{k}.
$$

要检验 $f_7$ 项，令 $\mathbf X=b^*\mathbf e+a\mathbf e'^*$。直接展开 $\mathbf X\times\mathbf X^*$，恰好得到 $f_7$ 后花括号内的矢量。只需确定 $\mathbf X$ 在垂直于 $\boldsymbol\nu$ 的平面上的投影。

对一般散射角，取 $\mathbf u$ 沿 $\mathbf n+\mathbf n'$，有 $\mathbf u\perp\boldsymbol\nu$，并可写成

$$
\mathbf n=s\mathbf u-t\boldsymbol\nu,\qquad
\mathbf n'=s\mathbf u+t\boldsymbol\nu,\qquad s^2+t^2=1.
$$

由光波的横向条件 $\mathbf n\cdot\mathbf e=\mathbf n'\cdot\mathbf e'=0$ 得

$$
\mathbf u\cdot\mathbf e=\frac{t}{s}a,\qquad
\mathbf u\cdot\mathbf e'=-\frac{t}{s}b,\qquad
\mathbf u\cdot\mathbf X=b^*\frac{t}{s}a-a\frac{t}{s}b^*=0.
$$

因此 $\mathbf X$ 和 $\mathbf X^*$ 垂直于 $\boldsymbol\nu$ 的投影都沿散射平面的法线，故 $\boldsymbol\nu\cdot(\mathbf X\times\mathbf X^*)=0$。在正后向散射时，$\boldsymbol\nu$ 与传播方向平行，横向条件直接给出 $a=b=0$。严格正前向且 $k'=k$ 时 $\mathbf q=0$，$\boldsymbol\nu$ 无定义，但从非零散射角趋向该点时，$f_7$ 对应的偏振因子恒为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The problem amounts to that of finding all the independent rank-four tensor combinations having the symmetry of the tensor $(\delta_{ii},\delta_{km})_{iM}$ which can be formed from the unit tensor $\delta_{ia}$ , the antisymmetric unit tensor $e_{ia}$ and the components of the vector $v = q / g$ ; they must be symmetrical in each pair of suffixes $i$ and $km$ , and invariant under interchange of these two pairs (which is equivalent to interchanging the points $r_1$ and $r_2$ , and therefore to changing the sign of r) with a simultaneous change in the sign of v. These conditions are satisfied by the combinations

(1) $\delta_{a}\delta_{km}$ ,

(2) $\delta_{ik}\delta_{lm} + \delta_{lk}\delta_{im},$

(3) $\delta_{ii}\nu_k\nu_m + \delta_{km}\nu_i\nu_l,$

(4) $\delta_{ik}\nu_l\nu_m + \dots,$

(5) $v_{i}v_{k}v_{l}v_{m},$

(6) $\nu_{p}e_{plk}\delta_{lm} + \dots$

(7) $v_{p}e_{pik}v_{l}v_{m}+ \ldots;$

<!-- Source PDF p. 441 -->

three terms obtained by symmetrization have been omitted from (4), (6) and (7). These combinations together correspond to an angular distribution

$$
\begin{array}{r l}&{f _ {1} \left| \mathbf {e} \cdot \mathbf {e} ^ {*} \right| ^ {2} + f _ {2} \left\{1 + | \mathbf {e} \cdot \mathbf {e} ^ {*} | ^ {2} \right\} + f _ {3} \left\{\left(\mathbf {e} \cdot \mathbf {e} ^ {*}\right) (\mathbf {v} \cdot \mathbf {e} ^ {*}) (\mathbf {v} \cdot \mathbf {e} ^ {*}) + \mathbf {c . c .} \right\} + f _ {4} \left\{\left| \mathbf {v} \cdot \mathbf {e} \right| ^ {2} + | \mathbf {v} \cdot \mathbf {e} ^ {*} | ^ {2} + \right.}\\&{\left[ (\mathbf {e} \cdot \mathbf {e} ^ {*}) (\mathbf {v} \cdot \mathbf {e} ^ {*}) (\mathbf {v} \cdot \mathbf {e} ^ {*}) + \mathbf {c . c .} \right]\left. \right\} + f _ {5} | \left| \right. \mathbf {v} \cdot \mathbf {e} \left. \right\rangle (\mathbf {v} \cdot \mathbf {e} ^ {*}) | ^ {2} + i f _ {6} \mathbf {v} \cdot \left\{\mathbf {e} \times \mathbf {e} ^ {*} + \mathbf {e} ^ {*} \times \mathbf {e} ^ {*} + \right.}\\&{\left[ \mathbf {e} \times \mathbf {e} ^ {*} (\mathbf {e} ^ {*} \cdot \mathbf {e} ^ {*}) - \mathbf {c . c .} \right]\left. \right\} + i f _ {7} \mathbf {v} \cdot \left\{\mathbf {e} ^ {*} \times \mathbf {e} ^ {*} (\mathbf {v} \cdot \mathbf {e}) (\mathbf {v} \cdot \mathbf {e} ^ {*}) + \mathbf {e x e x e} ^ {*} (\mathbf {v} \cdot \mathbf {e} ^ {*}) (\mathbf {v} \cdot \mathbf {e} ^ {*}) + [ \mathbf {e x e x e} ^ {*} (\mathbf {v} \cdot \mathbf {e} ^ {*}) (\mathbf {v} \cdot \mathbf {e} ^ {*}) - \mathbf {c . c .} ] \right\}}\end{array}
$$

in which $f_1, \ldots, f_n$ are real functions of $\Omega$ and $q$ . In a medium which allows inversion, only the first five terms appear, and the first two are equivalent to the first two in (117.18). In a medium having no centre of symmetry, the last two terms also occur, but they are zero if the polarizations $e$ and $e'$ are both linear. If the difference between the frequencies $\omega$ and $\omega'$ is neglected in $\mathbf{q}$ , then $v = (\mathbf{n}' - \mathbf{n}') / [\mathbf{n}' - \mathbf{n}]$ , where $\mathbf{n} = \mathbf{k}/k$ , $\mathbf{n}' = \mathbf{k}'/k$ . In this approximation, the term in $f_j$ is identically zero, as may be shown by a somewhat lengthy calculation in which each of the vectors $e$ and $e'$ is resolved into two components in the scattering plane and perpendicular to it.

---
