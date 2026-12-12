## 题面

> [中文第 3 卷 · §89 · 第 1 题 · 原书 PDF 第 330 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s89-problems.tex) / [英文第 3 卷 · §89 · 第 1 题 · 原书 PDF 第 358 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s89-problems.tex)

推导两个处于 $S$ 态的相同原子之间的范德瓦尔斯力公式，用原子电偶极矩的矩阵元表示结果。

## 解答

### 解题思路

取两原子的连线为 $z$ 轴，把偶极–偶极相互作用写成三个笛卡尔分量的乘积。$S$ 态没有永久电偶极矩，因此从二阶能量修正入手，并用旋转对称性化简对中间态的求和。

### 二阶相互作用能与径向力

设两原子相距 $r$，各自处于 $L=0$ 的基态 $|0\rangle$，基态能量为 $E_0$。在原子电子云重叠可忽略、相互作用的迟滞效应也可忽略的距离范围内，采用高斯单位制，偶极–偶极相互作用为

$$
\hat V=\frac{\mathbf d_1\cdot\mathbf d_2-3d_{1z}d_{2z}}{r^3}
=\frac{d_{1x}d_{2x}+d_{1y}d_{2y}-2d_{1z}d_{2z}}{r^3}.
$$

旋转不变性给出 $\langle 0|\mathbf d|0\rangle=0$，故 $\hat V$ 的一阶修正为零。设 $|n\rangle$、$|n'\rangle$ 是两个原子的中间态，能量分别为 $E_n$、$E_{n'}$。二阶能量修正为

$$
U(r)
=-\sum_{n,n'}
\frac{|\langle n,n'|\hat V|0,0\rangle|^2}
{E_n+E_{n'}-2E_0},
$$

其中求和只需包括两个原子都发生偶极跃迁的中间态。中间态磁量子数取遍所有允许值，若有连续谱，还须计入相应积分。

为看清各分量怎样相加，把单原子的中间态按能量 $\mathcal E$ 分组。令 $P_{\mathcal E}$ 为整个相应能量子空间的投影算符，则

$$
T_{ij}(\mathcal E)
=\langle 0|d_iP_{\mathcal E}d_j|0\rangle
=\sum_{n:\,E_n=\mathcal E}
\langle 0|d_i|n\rangle\langle n|d_j|0\rangle.
$$

$P_{\mathcal E}$ 和基态都具有旋转不变性，所以 $T_{ij}(\mathcal E)=T_{zz}(\mathcal E)\delta_{ij}$。二阶能量的分母对每一对能量组都是常数，故可以先在组内使用这一关系。展开分子后，交叉分量全部消失，三个同分量项分别带有权重 $1^2$、$1^2$、$(-2)^2$。这样得到

$$
U(r)
=-\frac{6}{r^6}
\sum_{n,n'}
\frac{|\langle n|d_z|0\rangle|^2
      |\langle n'|d_z|0\rangle|^2}
{E_n+E_{n'}-2E_0}.
$$

矩阵元写成模平方，在采用复波函数时也成立。电偶极算符是秩为 $1$ 的球张量，故从 $L=0$ 出发只连接 $L=1$ 的态。$d_z$ 是球分量 $q=0$，只连接其中 $m=0$ 的分量。采用本题的约化矩阵元约定，

$$
|\langle n,1,0|d_z|0,0,0\rangle|^2
=\frac13|\langle n1\|d\|00\rangle|^2.
$$

因此写成 $U(r)=-C_6/r^6$ 时，有

$$
C_6=\frac23\sum_{n,n'}
\frac{|\langle n1\|d\|00\rangle|^2
      |\langle n'1\|d\|00\rangle|^2}
{E_{n1}+E_{n'1}-2E_{00}}.
$$

这里能级指标 $nL$ 的第二项是轨道角动量 $L$，第一项代表其余量子数。基态出发的能量分母为正，故存在允许的偶极跃迁时 $C_6>0$。取径向向外为正，范德瓦尔斯力为

$$
F_r=-\frac{\mathrm dU}{\mathrm dr}=-\frac{6C_6}{r^7},
$$

负号表示吸引。

## 原始解答

> 英文版未辨出独立解答标记，保留该题原段。 公式和符号可对照上方原页链接核查。

Derive a formula giving the van der Waals forces in terms of the matrix elements of dipole moments for two like atoms in S states.

SOLUTION The answer is obtained by applying the general formula (38.10) of perturbation theory to the operator (89.1). On account of the isotropy of the atoms in the S state it is evident a priori that, on summation over all intermediate states, the squared matrix elements of the three components of each of the vectors $d_{1}$ and $d_{2}$ give equal contributions, while the terms which contain products of different components give zero. The result is

$$
U (r) = - \frac {6}{r ^ {6}} \sum_ {n, n ^ {\prime}} \frac {\langle n | d _ {z} | 0 \rangle^ {2} \langle n ^ {\prime} | d _ {z} | 0 \rangle^ {2}}{E _ {n} + E _ {n ^ {\prime}} - 2 E _ {0}},
$$

where $E_{0}$ and $E_{n}$ are the unperturbed values of the energies of the ground state and excited states of the atom. Since by hypothesis L = 0 in the ground state, the matrix elements $(d_{2})_{on}$ are non-zero only for transitions to P states (L = 1). Using formulae (29.7), we bring $U(r)$ to the final form

$$
U (r) = - \frac {2}{3 r ^ {6}} \sum_ {n, n ^ {\prime}} \frac {\langle n 1 , d _ {n} ^ {*} 0 0 \rangle^ {2} \langle n ^ {\prime} 1 | d | 0 0 \rangle^ {2}}{E _ {n 1} + E _ {n ^ {\prime} 1} - 2 E _ {0 0}},
$$

where in the suffixes nL of the energy levels and the reduced matrix elements the second suffix gives the value of L and the first represents the assembly of the remaining quantum numbers which determine the energy level.

[Source: Quantum Mechanics, §89, Problem 1, English PDF p. 358.]

---
