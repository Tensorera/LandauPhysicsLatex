## 题面

> [中文第 3 卷 · §55 · 第 3 题 · 原书 PDF 第 203 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch08-ex-s55-problems.tex) / [英文第 3 卷 · §55 · 第 3 题 · 原书 PDF 第 220 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch08-ex-s55-problems.tex)

对任意自旋量子数 $s$，自旋投影算符 $\hat s_z$ 的哪些幂线性独立？自旋投影以 $\hbar$ 为单位。

## 解答

### 解题思路

把算符的多项式作用到 $\hat s_z$ 的本征态上，多项式就变成了各本征值上的普通数值。用本征值的个数判断最低几次幂的线性独立性，并构造一个能消去高次幂的多项式。

### 用本征值构造最低次数的零多项式

题面中的自旋算符按单个分量理解，以下取 $\hat s_z$。任取其他方向的投影也有相同的谱。$\hat s_z$ 有 $2s+1$ 个不同本征值 $m=-s,-s+1,\ldots,s$，所以

$$
P(\hat s_z)=\prod_{m=-s}^{s}(\hat s_z-m\mathbb 1)=0.
$$

因为对每一个本征态，乘积中都有一个因子使它变成零，而这些本征态张成整个自旋空间。$P$ 的最高项为 $\hat s_z^{2s+1}$，故可将这一幂写成低次幂的线性组合。再乘以 $\hat s_z$ 并反复代入，就能化简所有更高次幂。

反过来，若 $\sum_{k=0}^{2s}c_k\hat s_z^k=0$，让它作用于各个本征态，便得到

$$
\sum_{k=0}^{2s}c_km^k=0,\qquad m=-s,-s+1,\ldots,s.
$$

次数至多为 $2s$ 的多项式有 $2s+1$ 个不同的根，只能恒等于零。因此全部系数 $c_k$ 都为零。一组线性独立且能表示所有幂的基是

$$
\mathbb 1,\ \hat s_z,\ \hat s_z^2,\ \ldots,\ \hat s_z^{2s}.
$$

若按题解只列正次幂，则从一次到 $2s$ 次可作为独立生成元。零次幂另计。$s=0$ 时，只有单位算符需要保留。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The operator

$$
(\hat {s} _ {z} - s) (\hat {s} _ {z} - s + 1) \dots (\hat {s} _ {z} + s),
$$

formed from the differences between $\hat{s}_z$ and all possible eigenvalues $s_z$ , gives zero when it is applied to any wave function, and is therefore itself zero. Hence it follows that $(\hat{s}_z)^{2s+1}$ is expressed in terms of lower powers of the operator $\hat{s}_z$ , so that only its powers from 1 to 2s are independent.

[Source: Quantum Mechanics, §55, Problem 3, English PDF p. 220.]

---
