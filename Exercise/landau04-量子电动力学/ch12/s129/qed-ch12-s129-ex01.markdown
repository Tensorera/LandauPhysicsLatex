## 题面

> [中文第 4 卷 · §129 · 第 1 题 · 原书 PDF 第 581 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch12-ex-s129-problems.tex) / [英文第 4 卷 · §129 · 第 1 题 · 原书 PDF 第 598 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch12-ex-s129-problems.tex)

求麦克斯韦方程的非线性项对一个电量较小的静止点电荷 $e_1$ 所产生电场的修正。采用 $\hbar=c=1$ 的高斯单位制。

## 解答

### 解题思路

球对称性把修正后的高斯定律化为电场径向分量 $E(r)$ 的代数方程。用库仑场代入其中的三次项，即可求得首阶修正，再沿径向积分得到电势。

### 由高斯定律求电场和电势

静止点电荷的磁场为零。纯电场下，有效拉格朗日量密度的首项非线性修正及其产生的真空极化为

$$
L'=\frac{\alpha^2}{360\pi^2m^4}(E^2)^2,\qquad
\mathbf P=\frac{\partial L'}{\partial\mathbf E}
=\frac{\alpha^2}{90\pi^2m^4}E^2\mathbf E.
$$

记 $E(r)=\mathbf E\cdot\hat{\mathbf r}$ 为带符号的径向分量。对包围点电荷的球面，$\mathbf D=\mathbf E+4\pi\mathbf P$ 的通量为 $4\pi e_1$，因而

$$
E+\frac{2\alpha^2}{45\pi m^4}E^3=\frac{e_1}{r^2}.
$$

写成 $E=E_{\mathrm C}+\delta E$，其中 $E_{\mathrm C}=e_1/r^2$。因为三次项的系数已经是一阶修正，求这一阶时只需在三次项中取 $E=E_{\mathrm C}$。于是

$$
\delta E=-\frac{2\alpha^2}{45\pi m^4}E_{\mathrm C}^3,\qquad
\boxed{E(r)=\frac{e_1}{r^2}
\left(1-\frac{2\alpha^2e_1^2}{45\pi m^4r^4}\right).}
$$

取 $\Phi(\infty)=0$。由 $E=-\mathrm d\Phi/\mathrm dr$ 得

$$
\Phi(r)=\int_r^\infty E(s)\,\mathrm ds
=\boxed{\frac{e_1}{r}
\left(1-\frac{2\alpha^2e_1^2}{225\pi m^4r^4}\right).}
$$

这一展开适用于场弱且变化尺度远大于电子康普顿波长的区域。修正减小了电场的绝对值，电势修正正比于 $e_1^3/r^5$。库仑场非均匀性所引起的、对 $e_1$ 成线性的真空极化修正是另一贡献。中文材料末句所说的随距离衰减较慢、随 $e_1$ 增长较快，指的是这里的三次修正与该线性修正的比较，它本身在 $\alpha$ 中阶数较高。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For $\mathbf{H} = 0$ , (129.21) gives

$$
\begin{array}{r l} \mathbf {P} & = \partial L ^ {\prime} / \partial \mathbf {E} \\ & = (\alpha^ {2} / 9 0 \pi^ {2} m ^ {4}) E ^ {2} \mathbf {E}. \end{array}\tag{1}
$$

In the case of central symmetry, (129.27) gives

$$
(E + 4 \pi P) r ^ {2} = \text { constant } = e _ {1},\tag{2}
$$

the value of the constant being obtained from the condition that as $r \to \infty$ the field is the Coulomb field of the charge $e_1$ . An approximate solution of (2) is

$$
E = (e _ {1} / r ^ {2}) (1 - 2 \alpha^ {2} e _ {1} ^ {2} / 4 5 \pi m ^ {4} r ^ {4}),
$$

or

$$
\Phi = (e _ {1} / r) \left(1 - 2 \alpha^ {2} e _ {1} ^ {2} / 2 2 5 \pi m ^ {4} r ^ {4}\right).\tag{3}
$$

The correction in (3) that is non-linear in $e_{1}$ is to be distinguished from the linear correction in (114.6), due ultimately to the non-uniformity of the Coulomb field. The correction (3) is of a higher order in $\alpha$ , but decreases more slowly with increasing distance and increases more rapidly with $e_{1}$ .

---
