## 题面

> [中文第 3 卷 · §99 · 第 1 题 · 原书 PDF 第 372 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch12-ex-s99-problems.tex) / [英文第 3 卷 · §99 · 第 1 题 · 原书 PDF 第 411 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch12-ex-s99-problems.tex)

一个原子处在具有立方旋转对称性 $O$ 的外场中，例如晶格产生的场。求给定总角动量 $J$ 的原子能级如何分裂。若外场还具有反演对称性，原能级的宇称可另行标记，它与 $J$ 无关。

## 解答

### 解题思路

同一原子能级的 $2J+1$ 个磁量子数态在立方旋转下仍相互混合。算出这些旋转在该空间上的特征标，就能把空间分解成外场所能分辨的各个不可约多重态。

### 把角动量表示限制到立方群

取原能级的基为 $\lvert J,M\rangle$，其中 $M=-J,-J+1,\ldots,J$。绕任一轴转过 $\theta$ 的算符，与绕 $z$ 轴转过同一角度的算符相似，因此其特征标为
$$
\chi_J(\theta)=\sum_{M=-J}^{J}e^{-iM\theta}
=\frac{\sin[(J+\tfrac12)\theta]}{\sin(\theta/2)},\qquad
\chi_J(0)=2J+1.
$$
对于半整数 $J$，将转角增加 $2\pi$ 会使特征标变号，因此须在 $O$ 的双群中分解。对于整数 $J$，两个相差 $2\pi$ 的提升具有相同特征标，使用普通的 $O$ 群即可。

取立方旋转的共轭类顺序为恒等、体对角线上的 $C_3$、对面中心连线上的 $C_4$、同一类四重轴上的半转 $C_2$，以及对棱中点连线上的半转 $C_2'$。计算所需的特征标如下。双值表示一栏使用与转角公式相同的提升。

| 表示 | $1$ | $8C_3$ | $6C_4$ | $3C_2$ | $6C_2'$ |
|---|---:|---:|---:|---:|---:|
| 代表转角 $\theta$ | $0$ | $2\pi/3$ | $\pi/2$ | $\pi$ | $\pi$ |
| $A_1$ | 1 | 1 | 1 | 1 | 1 |
| $A_2$ | 1 | 1 | $-1$ | 1 | $-1$ |
| $E$ | 2 | $-1$ | 0 | 2 | 0 |
| $F_1$ | 3 | 0 | 1 | $-1$ | $-1$ |
| $F_2$ | 3 | 0 | $-1$ | $-1$ | 1 |
| $E_1'$ | 2 | 1 | $\sqrt{2}$ | 0 | 0 |
| $E_2'$ | 2 | 1 | $-\sqrt{2}$ | 0 | 0 |
| $G'$ | 4 | $-1$ | 0 | 0 | 0 |

这里 $F_1$ 是普通矢量表示，$E_1'$ 由 $J=\tfrac12$ 的转角公式给出。将它与 $A_2$ 相乘得到 $E_2'$。$J=\tfrac32$ 给出的特征标是 $(4,-1,0,0,0)$，其特征标平方内积为 $(16+8)/24=1$，故给出四维不可约表示 $G'$。

### 求重数并读出简并度

设第 $c$ 类有 $n_c$ 个立方旋转，代表转角为 $\theta_c$。与 $J$ 同为单值或同为双值的不可约表示 $\alpha$ 的重数为
$$
m_\alpha(J)=\frac1{24}\sum_c n_c\,\chi_\alpha(c)^*\,\chi_J(\theta_c).
$$
对双值表示，双群的阶为 $48$，但每个旋转的两个提升会使两个特征标同时变号，乘积相同，所以可用上式按 $24$ 个旋转求和。该式给出了任意 $J$ 的分解方法。

例如 $J=\tfrac52$ 给出 $(6,0,-\sqrt2,0,0)$，因此
$$
m_{E_1'}=\frac{12-12}{24}=0,\qquad
m_{E_2'}=\frac{12+12}{24}=1,\qquad
m_{G'}=\frac{24}{24}=1.
$$
前几个 $J$ 的结果如下。外场哈密顿量与立方旋转对易，同一个不可约多重态中的各分量具有相同的能量。

| $J$ | 不可约分解 | 各分裂能级的简并度 |
|---:|---|---|
| $0$ | $A_1$ | $1$ |
| $\tfrac12$ | $E_1'$ | $2$ |
| $1$ | $F_1$ | $3$ |
| $\tfrac32$ | $G'$ | $4$ |
| $2$ | $E\oplus F_2$ | $2,3$ |
| $\tfrac52$ | $E_2'\oplus G'$ | $2,4$ |
| $3$ | $A_2\oplus F_1\oplus F_2$ | $1,3,3$ |

各行的维数之和均为 $2J+1$。当同一不可约表示出现多次时，外场可以混合这些副本，通常分裂成相应数目的同型多重态。对称性只给出多重态的类型和简并度，具体能量与排列顺序由外场决定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The wave functions of the states of an atom with angular momentum $J$ and various values $M_j$ give a $(2J + 1)$ -dimensional reducible representation of the group $O$ , with characters determined by the formula (98.3). Decomposing this representation into irreducible parts (one-valued for integral $J$ and two-valued for half-integral $J$ ), we at once find the required splitting (cf. §96). We shall list the irreducible parts of the representations corresponding to the first few values of $J$ :

$$
\begin{array}{l l} J = 0 & A _ {1} \\ 1 / 2 & E _ {1} ^ {\prime} \\ 1 & F _ {1} \\ 3 / 2 & G ^ {\prime} \\ 2 & E + F _ {2} \\ 5 / 2 & E _ {2} ^ {\prime} + G ^ {\prime} \\ 3 & A _ {2} + F _ {1} + F _ {2} \\ \dots & \dots \end{array}
$$

Original footnotes

† For example, an atom in a crystal lattice. The presence or absence of a centre of symmetry in the symmetry group of the external field is immaterial to this problem, since the behaviour of the wave function on inversion (the parity of the level) is unrelated to the angular momentum J.

[Source: Quantum Mechanics, §99, Problem 1, English PDF p. 411.]

---
