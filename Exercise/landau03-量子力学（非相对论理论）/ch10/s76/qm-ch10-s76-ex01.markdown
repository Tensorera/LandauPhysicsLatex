## 题面

> [中文第 3 卷 · §76 · 第 1 题 · 原书 PDF 第 277 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s76-problems.tex) / [英文第 3 卷 · §76 · 第 1 题 · 原书 PDF 第 300 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s76-problems.tex)

求同一多重能级各精细结构组分的斯塔克分裂与总角动量 $J$ 的关系。谱项的轨道角动量 $L$ 和自旋 $S$ 固定，电场引起的位移相对于各组分之间的精细结构间隔足够小。

## 解答

### 解题思路

均匀电场的二阶斯塔克作用由极化率张量决定。先用轨道角动量写出这个张量，再沿用 §75 第1题的投影方法，把它限制到每个固定 $J$ 的组分，最后求最大分裂所需的各 $M_J$ 位移。

### 投影极化率张量

设静电场为 $\boldsymbol{\mathcal E}$，二阶斯塔克算符为

$$
\hat V_{\mathrm{St}}=-\frac12\mathcal E_i\mathcal E_k\hat\alpha_{ik}.
$$

在计算极化率时忽略中间态能量分母中的精细结构修正。在固定 $L,S$ 的谱项内，电偶极作用与自旋无关。极化率张量的对称部分可写成

$$
\hat\alpha_{ik}=a\delta_{ik}+b\hat T_{ik}(\boldsymbol L),
\qquad
\hat T_{ik}(\boldsymbol K)=
\hat K_i\hat K_k+\hat K_k\hat K_i
-\frac23\delta_{ik}\hat{\boldsymbol K}^{2}.
$$

这里的角动量算符以 $\hbar$ 为单位，$a,b$ 由整个谱项决定。投影到固定 $J$ 后，标量部分保持 $a\delta_{ik}$，二阶张量部分写成 $\beta_J\hat T_{ik}(\boldsymbol J)$。投影保留各个 $M_J$ 态，因而可以求它们之间的分裂。英文材料中的 $M_L$ 在此应为 $M_J$。

记 $u=J(J+1)$、$v=L(L+1)$、$X=\frac12[u+v-S(S+1)]$。按 §75 第1题，将张量左乘 $\hat J_i$、右乘 $\hat J_k$ 并求和，有

$$
b\left(2X^2-X-\frac23uv\right)
=\beta_J\frac{u}{3}(2J-1)(2J+3).
$$

故对 $J\geq1$，

$$
\boxed{
\beta_J=b\,
\frac{3X(2X-1)-2J(J+1)L(L+1)}
{J(J+1)(2J-1)(2J+3)}
}.
$$

$J<1$ 的组分容不下二阶张量，投影后只剩标量极化率 $a$。

### 各磁子能级的位移

取 $z$ 轴沿电场，记场强为 $\mathcal E$。在 $|J,M_J\rangle$ 态上，

$$
\boxed{
\Delta E_{J,M_J}
=-\frac12a\mathcal E^2
-\beta_J\mathcal E^2
\left[M_J^2-\frac13J(J+1)\right]
}\qquad(J\geq1).
$$

同一 $J$ 组分中，投影为 $M_J$ 和 $M'_J$ 的能级之差为 $-\beta_J\mathcal E^2(M_J^2-M_J'^2)$，故 $\pm M_J$ 位移相同。$J=0,\frac12$ 时，各态都只有共同位移 $-a\mathcal E^2/2$，组分内部没有分裂。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The problem is conveniently solved by changing the order in which the perturbations are applied; we first consider the Stark splitting of the level in the absence of fine

structure, and then bring in the spin-orbit interaction. Since the spin of the atom does not interact with the external electric field, the Stark splitting of a level with orbital angular momentum L is given by a formula of the same form (76.2), with a tensor $\hat{a}_{lk}$ which is expressed in terms of the operator $\hat{L}$ in the same way as $\hat{a}_{lk}$ in (76.6) is expressed in terms of $\hat{J}$ :

$$
\hat {\alpha} _ {i k} = a \delta_ {i k} + b (\hat {L} _ {i} \hat {L} _ {k} + \hat {L} _ {k} \hat {L} _ {i} - \frac {2}{3} \delta_ {i k} \hat {L} ^ {2}),
$$

the suffixes $n$ being everywhere omitted. When the spin-orbit interaction is included, the states of the atom must be described by the total angular momentum $J$ . The averaging of the operator $\lambda_{i}$ over states with a given value of the angular momentum $J$ (but not of its component $M_{L}$ ) is formally identical with the averaging carried out in §75, Problem 1. We thus return to formulae (76.6), (76.7), with constants $\alpha, \beta$ which are given in terms of the constants $a, b$ by

$$
\alpha = a, \beta = b \frac {3 \mathbf {J} . \mathbf {L} [ 2 \mathbf {J} . \mathbf {L} - 1 ] - 2 J (J + 1) L (L + 1)}{J (J + 1) (2 J - 1) (2 J + 3)}.
$$

This determines the splitting as a function of $J$ (but not of $L$ and $S$ , of course; these are characteristics of the unsplit term on which the constants $a$ and $b$ also depend).

[Source: Quantum Mechanics, §76, Problem 1, English PDF pp. 300–301.]

---
