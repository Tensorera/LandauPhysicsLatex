## 题面

> [中文第 3 卷 · §39 · 第 1 题 · 原书 PDF 第 142 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s39-problems.tex) / [英文第 3 卷 · §39 · 第 1 题 · 原书 PDF 第 154 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s39-problems.tex)

求一个两重简并能级在微扰下的零级近似波函数，以及能量本征值的一级修正。

## 解答

### 解题思路

未扰动哈密顿量在两维简并空间内等于同一个能量乘单位算符，所以零级波函数可以是两基态的任意线性组合。把一级薛定谔方程投影到这个空间，微扰矩阵的本征值就是一级能移，本征矢则给出应选取的线性组合。

### 建立久期方程并求一级能移

设未扰动能量为 $E_0$，取简并空间的一组正交归一基 $\psi_1^{(0)},\psi_2^{(0)}$。用 $\lambda$ 标记微扰阶数，写 $\hat H=\hat H_0+\lambda\hat V$、$E=E_0+\lambda E^{(1)}+\cdots$ 和 $\psi=\psi^{(0)}+\lambda\psi^{(1)}+\cdots$，其中 $\psi^{(0)}=c_1\psi_1^{(0)}+c_2\psi_2^{(0)}$。一级方程为

$$
(\hat H_0-E_0)\psi^{(1)}+(\hat V-E^{(1)})\psi^{(0)}=0.
$$

分别左乘 $\langle\psi_i^{(0)}|$，第一项为零，因为 $\langle\psi_i^{(0)}|\hat H_0=E_0\langle\psi_i^{(0)}|$。记 $V_{ij}=\langle\psi_i^{(0)}|\hat V|\psi_j^{(0)}\rangle$，便有

$$
\begin{pmatrix}
V_{11}-E^{(1)} & V_{12}\\
V_{21} & V_{22}-E^{(1)}
\end{pmatrix}
\begin{pmatrix}c_1\\c_2\end{pmatrix}=0.
$$

英文材料的久期行列式中写成了 $E^{(0)}$。上面的投影说明，此处的未知量是已经扣除共同能量 $E_0$ 后的一级修正 $E^{(1)}$。利用厄米性 $V_{21}=V_{12}^*$，令矩阵行列式为零，得到 $(V_{11}-E^{(1)})(V_{22}-E^{(1)})-|V_{12}|^2=0$，故

$$
\boxed{
E_\pm^{(1)}=\frac{V_{11}+V_{22}}{2}\pm\frac{D}{2},
\qquad
D=\sqrt{(V_{11}-V_{22})^2+4|V_{12}|^2}.
}
$$

$D=E_+^{(1)}-E_-^{(1)}$ 是一级分裂的能量间隔，也可记作 $\hbar\omega^{(1)}$。

### 求归一化的零级波函数

先设 $V_{12}\ne0$。记 $d=V_{11}-V_{22}$、$q=V_{12}/|V_{12}|$，并定义两个非负实数

$$
u=\sqrt{\frac{D+d}{2D}},\qquad v=\sqrt{\frac{D-d}{2D}}.
$$

第一行方程给出 $c_2/c_1=(E_\pm^{(1)}-V_{11})/V_{12}$。对上支，利用 $(D-d)(D+d)=4|V_{12}|^2$，可将该比值写成 $q^*v/u$。取 $c_1=qu$、$c_2=v$ 后，归一化自动成立。在同一两维空间内取与之正交的归一化向量，即得下支。两支波函数为

$$
\boxed{
\begin{aligned}
\psi_+^{(0)}&=qu\,\psi_1^{(0)}+v\,\psi_2^{(0)},\\
\psi_-^{(0)}&=qv\,\psi_1^{(0)}-u\,\psi_2^{(0)}.
\end{aligned}
}
$$

每支波函数都可以乘任意整体相位，但两个系数的相对相位由久期方程固定。中文材料在两个系数的根号内都用了 $V_{12}/|V_{12}|$，对于一般复数 $V_{12}$，这样会把所需的相对相位消去。英文材料第二个根号内用的是共轭因子 $V_{21}/|V_{12}|$。给两处平方根选取互为共轭的相位后，英文形式与上式只相差整体相位。

若 $V_{12}=0$ 且 $V_{11}\ne V_{22}$，原来两个基态已经是所求的零级波函数，一级能移分别为 $V_{11}$ 和 $V_{22}$。若 $D=0$，则 $V_{12}=0$ 且 $V_{11}=V_{22}$，两态在一级获得相同能移，简并空间内任意一组正交归一基都满足一级方程。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Equation (39.2) here has the form

$$
\left| \begin{array}{c c} V _ {1 1} - E ^ {(0)} & V _ {1 2} \\ V _ {2 1} & V _ {2 2} - E ^ {(0)} \end{array} \right| = 0
$$

(the suffixes 1 and 2 correspond to two arbitrarily chosen unperturbed eigenfunctions $\psi_{1}^{(0)}$ and $\psi_{2}^{(0)}$ of the degenerate level in question). Solving, we find

$$
E ^ {(1)} = \frac {1}{2} [ (V _ {1 1} + V _ {2 2}) \pm \hbar \omega^ {(1)} ],\tag{1}
$$

with the notation

$$
\hbar \omega^ {(1)} = \sqrt {\{(V _ {1 1} - V _ {2 2}) ^ {2} + 4 | V _ {1 2} | ^ {2} \}}
$$

for the difference between the two values of the correction $E^{(1)}$ . Solving also equations (39.1) with these values of $E^{(1)}$ , we obtain for the coefficients in the correct normalized function in the zeroth approximation, $\psi^{(0)} = c_{1}^{(0)}\psi_{1}^{(0)} + c_{2}^{(0)}\psi_{2}^{(0)}$ , the values

$$
c _ {1} ^ {(0)} = \left\{\frac {V _ {1 2}}{2 | V _ {1 2} |} \left[ 1 \pm \frac {V _ {1 1} - V _ {2 2}}{\hbar \omega^ {(1)}} \right] \right\} ^ {1 / 2},\tag{2}
$$

$$
c _ {2} ^ {(0)} = \pm \left\{\frac {V _ {2 1}}{2 | V _ {1 2} |} \left[ 1 \mp \frac {V _ {1 1} - V _ {2 2}}{\hbar \omega^ {(1)}} \right] \right\} ^ {1 / 2}.
$$

[Source: Quantum Mechanics, §39, Problem 1, English PDF p. 154.]

---
