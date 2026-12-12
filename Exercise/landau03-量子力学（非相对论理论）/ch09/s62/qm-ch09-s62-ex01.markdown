## 题面

> [中文第 3 卷 · §62 · 第 1 题 · 原书 PDF 第 227 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch09-ex-s62-problems.tex) / [英文第 3 卷 · §62 · 第 1 题 · 原书 PDF 第 247 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch09-ex-s62-problems.tex)

把电子间的相互作用视为微扰，求双电子系统能级的一阶交换分裂。

## 解答

### 解题思路

先将两个不同轨道的一电子乘积态按交换对称性组合，再用总波函数的反对称性确定各自对应的总自旋。电子间相互作用在这些态上的对角矩阵元相同，交换两个轨道所得的矩阵元则以不同符号进入能量。

### 求单重态和三重态的一阶能量

设两个电子分别占据归一且正交的轨道 $\varphi_1,\varphi_2$，考虑固定这一轨道占据的未扰动能级。令

$$
\Phi_{12}=\varphi_1(\mathbf r_1)\varphi_2(\mathbf r_2),
\qquad
\Phi_{21}=\varphi_1(\mathbf r_2)\varphi_2(\mathbf r_1).
$$

空间波函数 $\Phi_\pm=(\Phi_{12}\pm\Phi_{21})/\sqrt2$ 分别在交换两电子时取正号和负号。电子的总波函数必须反对称。因此 $\Phi_+$ 配反对称自旋单重态 $S=0$，$\Phi_-$ 配对称自旋三重态 $S=1$。

令 $U=U(\mathbf r_2-\mathbf r_1)$ 为自旋无关且在粒子交换下不变的相互作用。定义直接积分 $A$ 和交换积分 $J$，

$$
\begin{aligned}
A&=\langle\Phi_{12}|U|\Phi_{12}\rangle
=\iint U\,|\varphi_1(\mathbf r_1)|^2|\varphi_2(\mathbf r_2)|^2\,
\mathrm d^3r_1\,\mathrm d^3r_2,\\
J&=\langle\Phi_{21}|U|\Phi_{12}\rangle\\
&=\iint U\,\varphi_1(\mathbf r_1)\varphi_2^*(\mathbf r_1)
\,\varphi_1^*(\mathbf r_2)\varphi_2(\mathbf r_2)\,
\mathrm d^3r_1\,\mathrm d^3r_2.
\end{aligned}
$$

交换 $\mathbf r_1,\mathbf r_2$ 可知两个对角元均为 $A$，两个交叉元彼此相等。厄米性又使它们互为复共轭，故 $J$ 为实数。对称态和反对称态已经把这个一阶微扰矩阵对角化，

$$
\langle\Phi_\pm|U|\Phi_\pm\rangle
=\frac12(2A\pm2J)=A\pm J.
$$

所以单重态的一阶位移为 $A+J$，三重态为 $A-J$，两者的能量差为

$$
E_{S=0}-E_{S=1}=2J.
$$

若两个电子占据同一个空间轨道，只能构成自旋单重态，因而不存在这一对单重态、三重态之间的交换分裂。若还有其他简并的轨道占据，一阶微扰矩阵须包含这些态。

### 写成自旋交换算符

记 $\hat P_{12}^{(\mathrm{spin})}$ 为交换两个自旋的算符。它在三重态上的本征值为 $+1$，在单重态上为 $-1$。由 $\hat{\mathbf s}_1\cdot\hat{\mathbf s}_2$ 在这两个子空间上的本征值分别为 $\tfrac14$ 和 $-\tfrac34$，用以 $\hbar$ 为单位的自旋算符可写出

$$
\hat P_{12}^{(\mathrm{spin})}
=\frac12\mathbb 1+2\hat{\mathbf s}_1\cdot\hat{\mathbf s}_2,
\qquad
\hat V_{\mathrm{ex}}=-J\hat P_{12}^{(\mathrm{spin})}.
$$

加回公共位移 $A$ 后，$\hat V_{\mathrm{ex}}$ 的两个本征值 $+J$、$-J$ 就分别给出单重态和三重态的完整一阶位移。

### 两个分离原子上的轨道

交换积分在两个积分坐标处各含一个过渡密度 $\varphi_1\varphi_2^*$ 或其共轭，因此对轨道的空间重叠很敏感。若电子束缚能 $E_i<0$ 以各自的连续谱阈值为零点，远离原子时，定态薛定谔方程给出轨道尾部的指数衰减常数

$$
\kappa_i=\frac{\sqrt{2m|E_i|}}{\hbar},
$$

其中 $m$ 为电子质量，$\kappa_i$ 的量纲为长度的倒数。英文对照的 $\hbar$ 位置与这一量纲不符。

两原子相距 $R$ 时，若两个积分坐标分别位于两个原子附近，交换积分中有一条尾部跨越 $R$，贡献因子 $e^{-\kappa_1R}$，另一条贡献 $e^{-\kappa_2R}$，得到 $e^{-(\kappa_1+\kappa_2)R}$。当两轨道有相同的衰减常数 $\kappa$ 时，设某点到两原子的距离为 $r_A,r_B$，有 $r_A+r_B\ge R$，所以每个过渡密度的指数因子至多为 $e^{-\kappa R}$。在领先贡献未因对称性消失的情形下，交换积分由此具有 $e^{-2\kappa R}$ 的指数尺度。若 $\kappa_1\ne\kappa_2$，两个积分坐标也可能都靠近同一个原子，让衰减较慢的轨道尾部出现两次。此时要结合轨道、正交化和相互作用判断哪一区域主导，单凭两个尾部衰减常数无法确定整个积分的领先指数。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the particles be (when their interaction is neglected) in states with orbital wave functions $\phi_{1}(\mathbf{r})$ and $\phi_{2}(\mathbf{r})$ . The states of the system with total spin $S = 0$ and $S = 1$ correspond to symmetrized and antisymmetrized products respectively:

$$
\phi = \frac {1}{\sqrt {2}} [ \phi_ {1} (\mathbf {r} _ {1}) \phi_ {2} (\mathbf {r} _ {2}) \pm \phi_ {1} (\mathbf {r} _ {2}) \phi_ {2} (\mathbf {r} _ {1}) ].
$$

The mean value of the operator of the interaction $U(\mathbf{r}_{2}-\mathbf{r}_{1})$ of the particles in these states is $A \pm J$ , where

$$
A = \int \int U | \phi_ {1} (\mathbf {r} _ {1}) | ^ {2} | \phi_ {2} (\mathbf {r} _ {2}) | ^ {2} \mathrm{d} V _ {1} \mathrm{d} V _ {2},
$$

$$
J = \int \int U \phi_ {1} (\mathbf {r} _ {1}) \phi_ {1} ^ {\bullet} (\mathbf {r} _ {2}) \phi_ {2} (\mathbf {r} _ {2}) \phi_ {2} ^ {\bullet} (\mathbf {r} _ {1}) d V _ {1} d V _ {2},
$$

the latter being called the exchange integral. Omitting the additive constant A, which is not an exchange term, we therefore find the level shifts $\Delta E_{0} = J$ , $\Delta E_{1} = -J$ (where the suffix indicates the value of S). These quantities can be represented as the eigenvalues of the spin exchange operator†

$$
\hat {V} _ {\mathrm{exch}} = - \frac {1}{2} J (1 + 4 \hat {s} _ {1}, \hat {s} _ {2});\tag{1}
$$

the eigenvalues of the product $s_{1}$ . $s_{2}$ are derived in §55, Problem 2.

If the electrons belong to different atoms, for example, the exchange integral decreases exponentially with increasing distance R between the atoms. It is clear from the form of the integrand that this integral is determined by the "overlap" of the wave functions of the states $\phi_{1}(r_{1})$ and $\phi_{2}(r_{2})$ ; using the asymptotic law of decrease of the wave functions of states of a discrete spectrum (cf. (21.6)), we find that

$$
J \sim e ^ {- (\kappa_ {1} + \kappa_ {2}) R}, \quad \kappa_ {1} = \sqrt {(2 m | E _ {1} |) / \hbar}, \quad \kappa_ {2} = \sqrt {(2 m | E _ {2} |) / \hbar},
$$

where $E_{1}$ and $E_{2}$ are the energy levels of the electron in the two atoms.

Original footnotes

† First used by Dirac.

[Source: Quantum Mechanics, §62, Problem 1, English PDF p. 247.]

---
