## 题面

> [中文第 8 卷 · §88 · 第 1 题 · 原书 PDF 第 397 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s88-problems.tex) / [英文第 8 卷 · §88 · 第 1 题 · 原书 PDF 第 322 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s88-problems.tex)

两个均匀介质以平面为界，相对介电常量分别为 $\varepsilon_1>0$ 和 $\varepsilon_2=-|\varepsilon_2|<0$。在本节所用的非磁性、无耗散近似下，沿界面可传播一种表面 $H$ 波，其振幅向两侧介质内部都衰减。求这种波的频率 $\omega$ 与沿界面的波数 $k$ 之间的关系。

## 解答

### 解题思路

把磁场写成沿界面传播、沿法向指数衰减的形式，用两侧各自的波动方程求衰减常量。再令切向电场连续，检查两个衰减常量是否能同时取正值。

### 衰减形式与色散关系

取界面为 $z=0$，正介电常量介质位于 $z>0$。设波沿 $x$ 方向传播，时间因子为 $e^{-\mathrm{i}\omega t}$。表面 $H$ 波的磁场沿 $y$ 轴，令

$$
H_{1y}=H_0e^{\mathrm{i}kx-\kappa_1z},\qquad
H_{2y}=H_0e^{\mathrm{i}kx+\kappa_2z},
\qquad \kappa_1,\kappa_2>0.
$$

两侧在界面上取同一个 $H_0$，已经满足无外加面电流时切向磁场连续的条件。将上式代入各介质中的波动方程 $(\partial_x^2+\partial_z^2+\varepsilon_j\omega^2/c^2)H_{jy}=0$，得到

$$
\kappa_1^2=k^2-\frac{\omega^2}{c^2}\varepsilon_1,\qquad
\kappa_2^2=k^2+\frac{\omega^2}{c^2}|\varepsilon_2|.
$$

由 $\nabla\times\boldsymbol{H}=-\mathrm{i}\omega\varepsilon_j\boldsymbol{E}/c$ 可得 $E_x=-\mathrm{i}c\,\partial_z H_y/(\omega\varepsilon_j)$。切向电场连续要求

$$
-\frac{\kappa_1}{\varepsilon_1}
=\frac{\kappa_2}{\varepsilon_2},
\qquad\text{即}\qquad
\frac{\kappa_1}{\varepsilon_1}=\frac{\kappa_2}{|\varepsilon_2|}.
$$

两侧的法向导数符号相反，介电常量的异号使上述条件能够成立。又因 $\kappa_2>\kappa_1$，必须有 $|\varepsilon_2|>\varepsilon_1$。令 $B=|\varepsilon_2|$、$k_0=\omega/c$，平方并代入衰减常量，

$$
B^2(k^2-k_0^2\varepsilon_1)=\varepsilon_1^2(k^2+k_0^2B).
$$

整理并约去 $B+\varepsilon_1$，得到

$$
\boxed{
k^2=\frac{\omega^2}{c^2}\,
\frac{\varepsilon_1|\varepsilon_2|}
     {|\varepsilon_2|-\varepsilon_1},
\qquad |\varepsilon_2|>\varepsilon_1.
}
$$

代回可得 $\kappa_1=k_0\varepsilon_1/\sqrt{B-\varepsilon_1}$、$\kappa_2=k_0B/\sqrt{B-\varepsilon_1}$，两者满足平方前的条件。若介电常量随频率变化，应在同一 $\omega$ 处取其值，将上式作为 $k$ 与 $\omega$ 的隐式色散关系。

### 表面 $E$ 波的存在条件

表面 $E$ 波的电场沿 $y$ 轴，切向 $E_y$ 连续使两侧具有相同的界面振幅。由 $\nabla\times\boldsymbol{E}=\mathrm{i}\omega\mu_j\boldsymbol{H}/c$，切向 $H_x$ 连续要求

$$
-\frac{\kappa_1}{\mu_1}=\frac{\kappa_2}{\mu_2}.
$$

本题两边均有 $\mu_j=1$，而 $\kappa_1,\kappa_2$ 必须为正，因此该条件无法满足。具有同号正磁导率的两侧也有相同结论。若允许磁导率异号，则需按这个边界条件另行判断。

## 原始解答

> 英文版未辨出独立解答标记，保留该题原段。 公式和符号可对照上方原页链接核查。

<!-- Source: Vol 8 - Landau, Lifshitz - Electrodynamics Of Continuous Media (2ed, 1984).pdf | §88, problem 1 | PDF p. 322 -->

A surface $H$ wave can be propagated along a plane boundary between two media whose permittivities $\varepsilon_{1}$ and $-|\varepsilon_{2}|$ are of opposite signs. The wave is damped in both media. Determine the relation between the frequency and the wave number.

SOLUTION We take the boundary surface as the $xy$ -plane, the wave being propagated in the $x$ -direction and the field $\mathbf{H}$ being in the $y$ -direction. Let the half-space $z > 0$ contain the medium with the positive permittivity $\varepsilon_{1}$ , and the half-space $z < 0$ that with the negative permittivity $\varepsilon_{2}$ . We seek the field in the wave damped as $z \to \pm \infty$ in the form

$$
\begin{array}{l l} H _ {1} = H _ {0} e ^ {i k x - \kappa_ {1} z}, & \kappa_ {1} = \sqrt {(k ^ {2} - \omega^ {2} \varepsilon_ {1} / c ^ {2})} \quad \text {for z > 0}, \\ H _ {2} = H _ {0} e ^ {i k x + \kappa_ {2} z}, & \kappa_ {2} = \sqrt {(k ^ {2} + \omega^ {2} | \varepsilon_ {2} | / c ^ {2})} \quad \text {for z <   0}, \end{array}
$$

where $k, \kappa_{1}$ and $\kappa_{2}$ are real. The boundary condition that $H_{y} = H$ be continuous is already satisfied, and the continuity condition on $E_{x}$ gives $(1 / \varepsilon_{1})\partial H_{1} / \partial z = (1 / \varepsilon_{2})\partial H_{2} / \partial z$ for $z = 0$ , or $\kappa_{1} / \varepsilon_{1} = \kappa_{2} / |\varepsilon_{2}|$ . This equation can be satisfied if $\varepsilon_{1} < |\varepsilon_{2}|$ (and if $\varepsilon_{1}\varepsilon_{2} < 0$ , as has been assumed). The relation between $k$ and $\omega$ is

$$
k ^ {2} = \omega^ {2} \varepsilon_ {1} | \varepsilon_ {2} | / c ^ {2} (| \varepsilon_ {2} | - \varepsilon_ {1}).
$$

It is easily seen that surface E waves cannot be propagated.

---
