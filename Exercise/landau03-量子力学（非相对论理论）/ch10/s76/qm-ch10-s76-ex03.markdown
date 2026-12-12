## 题面

> [中文第 3 卷 · §76 · 第 3 题 · 原书 PDF 第 279 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s76-problems.tex) / [英文第 3 卷 · §76 · 第 3 题 · 原书 PDF 第 301 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s76-problems.tex)

求轴对称电场中原子能级由电四极矩相互作用引起的分裂。原子位于外部电荷以外的区域，以电场的对称轴为 $z$ 轴。

提示（原脚注）　任意场的情形见 §103 例题6。

## 解答

### 解题思路

四极矩能量由原子四极矩张量与外电势的二阶导数收缩得到。轴对称性和无源区的拉普拉斯方程确定二阶导数的比例，再利用四极矩张量无迹，就能把相互作用化为只含 $\hat Q_{zz}$ 的算符。

### 从外电势梯度求能级位移

令外电势为 $\varphi$，所有导数在原子中心取值。轴对称性给出 $\partial_x^2\varphi=\partial_y^2\varphi=a$，并使混合二阶导数为零。由 $\nabla^2\varphi=0$ 得 $\partial_z^2\varphi=-2a$。四极矩能量算符为

$$
\hat V_Q=\frac16\hat Q_{ik}\partial_i\partial_k\varphi
=\frac a6(\hat Q_{xx}+\hat Q_{yy}-2\hat Q_{zz})
=-\frac a2\hat Q_{zz}.
$$

这里用到了 $\hat Q_{xx}+\hat Q_{yy}+\hat Q_{zz}=0$。英文材料中的 $\hat Q_{xz}$ 应为 $\hat Q_{xx}$，因为轴对称场的 $\partial_x\partial_z\varphi$ 为零。

对固定 $J\geq1$ 的能级，记其最大投影态的四极矩为 $Q=\langle J,J|\hat Q_{zz}|J,J\rangle$。角动量仍以 $\hbar$ 为单位。由 §75 的张量表达式，

$$
\hat Q_{zz}
=\frac{Q}{J(2J-1)}
\left(3\hat J_z^2-\hat{\boldsymbol J}^{2}\right).
$$

因此 $\hat V_Q$ 在 $|J,M_J\rangle$ 基底中已对角化，各能级的一阶位移为

$$
\boxed{
\Delta E_{J,M_J}
=\frac{aQ}{2J(2J-1)}
\left[J(J+1)-3M_J^2\right]
}.
$$

最大投影态 $M_J=J$ 的位移为 $-aQ/2$，与定义直接相符。$\pm M_J$ 保持简并。对 $J=0$ 或 $J=\frac12$，固定 $J$ 子空间内没有四极矩张量，因此没有这种分裂。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In a field symmetrical about the z-axis we have $\partial^{2}\phi.\partial x^{2}=\partial^{2}\phi/\partial y^{2}=a$ , $\partial^{2}\phi/\partial z^{2}=-2a$ , the remaining second derivatives being zero. The quadrupole energy operator (76.8) is

$$
\frac {a}{6} (\dot {Q} _ {x z} + \dot {Q} _ {y y} - 2 \dot {Q} _ {z z}) = \frac {Q a}{2 J (2 J - 1)} (\mathbf {\hat {J}} ^ {2} - 3 \dot {J} _ {z} ^ {2}).
$$

Replacing the operators by their eigenvalues, we obtain for the displacement of the levels

$$
\Delta E = a \frac {Q}{2 J (2 J - 1)} [ J (J + 1) - 3 M _ {J} ^ {2} ].
$$

Original footnotes

† A similar problem for any field is in §103, Problem 6.

[Source: Quantum Mechanics, §76, Problem 3, English PDF pp. 301–302.]

---
