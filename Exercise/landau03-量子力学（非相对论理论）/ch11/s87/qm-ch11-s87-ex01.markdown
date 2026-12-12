## 题面

> [中文第 3 卷 · §87 · 第 1 题 · 原书 PDF 第 324 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s87-problems.tex) / [英文第 3 卷 · §87 · 第 1 题 · 原书 PDF 第 351 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s87-problems.tex)

一双原子分子具有恒定的分子偶极矩。求它在外电场中属于洪特情形 $a$ 的谱项的斯塔克分裂。

## 解答

### 解题思路

电场只与偶极矩沿场方向的分量耦合。情形 $a$ 中，分子轴在总角动量方向上的投影由轴投影量子数 $\Omega$ 确定，因此可先在固定 $J$ 的子空间内将分子轴方向算符投影到总角动量上。

### 线性斯塔克位移

设 $\mathbf n$ 为沿分子轴的单位矢量，偶极矩为 $\mathbf d=d\mathbf n$。取外电场 $\boldsymbol{\mathcal E}$ 沿 $z$ 轴，则
$$
\hat V=-d\mathcal E\,n_z.
$$
以 $\hbar$ 为角动量单位，记 $M_J$ 为总角动量 $\hat{\mathbf J}$ 在场方向上的投影，$\Omega=\Lambda+\Sigma$ 为它在分子轴上的有符号投影，其中 $\Sigma$ 为自旋的轴投影。对给定的 $J,\Omega$，矢量算符 $\mathbf n$ 在该角动量空间内的投影为 $c\hat{\mathbf J}$。与 $\hat{\mathbf J}$ 作标量积，利用 $\mathbf n\cdot\hat{\mathbf J}=\Omega$，得到 $c=\Omega/[J(J+1)]$。因此
$$
\boxed{
\Delta E_{M_J,\Omega}^{(1)}
=-d\mathcal E\,\frac{M_J\Omega}{J(J+1)}
}
\qquad(J>0).
$$
外电场的轴对称性使不同 $M_J$ 的态互不混合。对同一有符号 $\Omega$，相邻 $M_J$ 分量的有符号间距为 $-d\mathcal E\,\Omega/[J(J+1)]$。当 $\Omega=0$ 时线性项为零，$J=0$ 的态也没有一阶位移。

### 轴投影双重态的适用条件

对 $\Omega\ne0$，线性式给出忽略零场双重分裂时 $\pm\Omega$ 两个取向分支的位移。若计入它们所组成的相反宇称态之间的零场分裂 $\delta$，偶极算符在每个宇称态中的对角元都为零。对固定 $J,M_J$，在宇称基底中，可取零场能量为 $\pm\delta/2$，电场的非对角元大小为
$$
w=\left|d\mathcal E\,\frac{M_J\Omega}{J(J+1)}\right|.
$$
于是相对于双重态的能量中心，两支能量为 $\pm\sqrt{(\delta/2)^2+w^2}$。当 $w\gg|\delta|/2$，且电场耦合仍远小于到其余相关能级的间距时，恢复上述线性分裂。若 $\delta\ne0$ 且 $w\ll|\delta|/2$，从各自零场能级起算的位移为二次效应。中文 OCR 中分子轴投影写作 $Q$，由投影关系可确定此处应为 $\Omega$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The energy of a dipole d in an electric field $\delta$ is $-\mathbf{d}.\delta$ . From considerations of symmetry, it is evident that the dipole moment of a diatomic molecule is directed along its axis; $\mathbf{d}=dn$ , where $d$ is a constant. Taking the direction of the field as the $z$ -axis, we obtain the perturbation operator in the form $-dn_{z}\delta$ .

Determining the diagonal matrix elements of $n_{z}$ in accordance with the formulae derived above, we find that in case a the splitting of the levels is given by the formula†

$$
\Delta E = - \varepsilon d M _ {J} \Omega_ {i} J (J + 1).
$$

[Source: Quantum Mechanics, §87, Problem 1, English PDF pp. 351–352.]

---
