## 题面

> [中文第 3 卷 · §84 · 第 3 题 · 原书 PDF 第 316 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s84-problems.tex) / [英文第 3 卷 · §84 · 第 3 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s84-problems.tex)

求介于洪特情形 $a$ 和 $b$ 之间的 $^{3}\Sigma$ 能级各分量的间距。

## 解答

### 解题思路

转动能和自旋–自旋相互作用大小相近，要在固定总角动量 $J$ 的空间内同时处理。先求 $\mathbf n\cdot\hat{\mathbf S}$ 的矩阵，再将它平方，就会看到 $K=J$ 单独给出一个能级，$K=J\pm1$ 混合给出另外两个。

### 求自旋投影及其平方的矩阵

设 $\mathbf n$ 为沿分子轴的单位矢量，$B_{\mathrm e}$ 和 $\alpha_{\mathrm e}$ 为平衡核距处的转动常量和自旋–自旋耦合常量。角动量以 $\hbar$ 为单位。要对角化的算符为
$$
\hat V=B_{\mathrm e}\hat{\mathbf K}^{\,2}
+\alpha_{\mathrm e}(\mathbf n\cdot\hat{\mathbf S})^2,
\qquad
\hat{\mathbf J}=\hat{\mathbf K}+\hat{\mathbf S},
\qquad S=1.
$$
对 $^{3}\Sigma$ 谱项，$\Lambda=0$，因此 $J$ 在分子轴上的投影 $\Omega$ 等于自旋投影 $\sigma$。在这个基底中，$\sigma$ 可取 $0,\pm1$，所以
$$
(\mathbf n\cdot\hat{\mathbf S})^2=I-|\sigma=0\rangle\langle\sigma=0|
$$
在固定 $J$ 的空间内成立。这个写法只要求出 $\sigma=0$ 态在 $K$ 基底中的分量。

对 $J\ge1$，允许 $K=J-1,J,J+1$。将分子坐标系中的投影 $\Lambda=0$ 和 $\sigma=0$ 耦合到 $\Omega=0$，两个基底的重叠系数为
$$
\langle K|\sigma=0\rangle
=\sqrt{\frac{2K+1}{2J+1}}\,C_{K0,\,10}^{J0},
$$
其中 $C_{K0,\,10}^{J0}$ 是角动量耦合系数，根号因子来自归一化转动波函数。三个系数的模平方可由球谐函数乘以 $\cos\theta$ 的递推式求出。具体地说，$C_{K0,\,10}^{J0}$ 等于 $\cos\theta\,Y_{K0}$ 中 $Y_{J0}$ 的系数，因为球谐函数乘积公式中两个投影为零的耦合系数相同，其平方满足
$$
\bigl|\langle Y_{J0}|\cos\theta|Y_{K0}\rangle\bigr|^2
=\frac{2K+1}{2J+1}\bigl|C_{K0,\,10}^{J0}\bigr|^4.
$$
直接使用耦合系数
$$
\bigl|C_{J-1,\,0;\,1,\,0}^{J0}\bigr|^2=\frac{J}{2J-1},
\qquad
C_{J0,\,10}^{J0}=0,
\qquad
\bigl|C_{J+1,\,0;\,1,\,0}^{J0}\bigr|^2=\frac{J+1}{2J+3},
$$
可得 $\sigma=0$ 态在 $K=J-1,J,J+1$ 上的权重依次为 $J/(2J+1),0,(J+1)/(2J+1)$。中间系数为零也可由角动量耦合中三个零投影要求 $K+1+J$ 为偶数看出。

因此 $K=J$ 态的能量为 $B_{\mathrm e}J(J+1)+\alpha_{\mathrm e}$，它与另外两态之间的矩阵元为零。对 $K=J-1,J+1$，适当选择相位后，矩阵为
$$
\begin{pmatrix}
B_{\mathrm e}(J-1)J+\alpha_{\mathrm e}\dfrac{J+1}{2J+1}
&
\alpha_{\mathrm e}\dfrac{\sqrt{J(J+1)}}{2J+1}
\\[5pt]
\alpha_{\mathrm e}\dfrac{\sqrt{J(J+1)}}{2J+1}
&
B_{\mathrm e}(J+1)(J+2)+\alpha_{\mathrm e}\dfrac{J}{2J+1}
\end{pmatrix}.
$$
这里非对角元的分母 $2J+1$ 在根号外。它来自两个投影振幅相乘，因而可用投影算符的归一化核对。

### 对角化并求间距

两态矩阵的半迹为 $B_{\mathrm e}[J(J+1)+1]+\alpha_{\mathrm e}/2$，按所列顺序的半对角差为 $-B_{\mathrm e}(2J+1)+\alpha_{\mathrm e}/[2(2J+1)]$。本征值偏离半迹的大小为
$$
\begin{aligned}
R_J
&=\sqrt{\left(-B_{\mathrm e}(2J+1)
+\frac{\alpha_{\mathrm e}}{2(2J+1)}\right)^2
+\frac{\alpha_{\mathrm e}^{\,2}J(J+1)}{(2J+1)^2}}\\
&=\sqrt{B_{\mathrm e}^{\,2}(2J+1)^2
-\alpha_{\mathrm e}B_{\mathrm e}+\frac{\alpha_{\mathrm e}^{\,2}}4}.
\end{aligned}
$$
三个能量同时减去 $\alpha_{\mathrm e}$ 后，可以写成
$$
E_1=B_{\mathrm e}J(J+1),\qquad
E_\pm=B_{\mathrm e}[J(J+1)+1]-\frac{\alpha_{\mathrm e}}2\pm R_J.
$$
所求能量差为
$$
\boxed{
E_\pm-E_1=B_{\mathrm e}-\frac{\alpha_{\mathrm e}}2\pm R_J,
\qquad E_+-E_-=2R_J
}
\qquad(J\ge1).
$$
当 $J=0$ 时，只允许 $K=1$、$\Omega=0$。共同平移前，这一能量为 $2B_{\mathrm e}$。

在情形 $b$ 极限，可按固定 $K$ 重新比较三个分量。把 $J=K$ 分量的自旋–自旋位移 $\alpha_{\mathrm e}$ 作为参照。$J=K+1$ 对应矩阵中的 $K=J-1$ 态，其一阶位移为 $\alpha_{\mathrm e}(K+2)/(2K+3)$。$J=K-1$ 对应 $K=J+1$ 态，其一阶位移为 $\alpha_{\mathrm e}(K-1)/(2K-1)$。分别减去参照值，得到
$$
E_{J=K+1}-E_{J=K}=-\alpha_{\mathrm e}\frac{K+1}{2K+3},
\qquad
E_{J=K-1}-E_{J=K}=-\alpha_{\mathrm e}\frac{K}{2K-1},
$$
恢复了情形 $b$ 的分裂。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As in Problem 2, the rotational energy and the energy of the spin-spin interaction are considered together in the perturbation theory. The perturbation operator is of the form

$$
\hat {V} = B _ {e} \hat {\mathbf {R}} ^ {2} + \alpha_ {e} (\mathbf {n}. \bar {\mathbf {S}}) ^ {2}.
$$

As wave functions in the zero-order approximation we use those of case $b$ . The matrix elements $\langle K|\mathbf{n}.\mathbf{S}|K\rangle$ (we omit all suffixes with respect to which the matrix is diagonal) are again calculated from (109.5) and (87.4), this time with $\Lambda = 0$ , $S = 1$ . The non-zero elements are of the form

$$
\langle J | \mathbf {n} \cdot \mathbf {S} | J - 1 \rangle = \sqrt {[ (J + 1) / (2 J + 1) ]}, \quad \langle J | \mathbf {n} \cdot \mathbf {S} | J + 1 \rangle = \sqrt {[ J / (2 J + 1) ]}.
$$

For a given $J$ , the number $K$ can take the values $K = J, J \pm 1$ . For the matrix elements $\langle K|V|K' \rangle$ we find

$$
\begin{array}{r l} & {\langle J | V | J \rangle = B _ {e} J (J + 1) + \alpha_ {e}, \quad \langle J - 1 | V | J - 1 \rangle = B _ {e} (J - 1) J + \alpha_ {e} (J + 1) / (2 J + 1),} \\ & {\langle J + 1 | V | J + 1 \rangle = B _ {e} (J + 1) (J + 2) + \alpha_ {e} J / (2 J + 1),} \\ & {\langle J - 1 | V | J + 1 \rangle = \langle J + 1 | V | J - 1 \rangle = \alpha_ {e} \sqrt {[ J (J + 1) / (2 J + 1) ]}.} \end{array}
$$

We see that there are no transitions between states with $K = J$ and those with $K = J \pm 1$ . Hence one of the levels is simply $E_1 = \langle J|V|J\rangle$ . The other two $(E_2, E_3)$ are obtained by solving the quadratic secular equation formed from the matrix elements for transitions between states $J \pm 1$ . Since we are here interested only in the relative position of the components of the triplet, we subtract the constant $x_e$ from all three energies $E_1, E_2, E_3$ . As a result we obtain

$$
E _ {1} = B _ {\epsilon} J (J + 1),
$$

$$
E _ {2, 3} = B _ {e} (J ^ {2} + J + 1) - \frac {1}{2} \alpha_ {e} \pm \sqrt {[ B _ {e} ^ {2} (2 J + 1) ^ {2} - \alpha_ {e} B _ {e} + \frac {1}{4} \alpha_ {e} {} ^ {2} ]}.
$$

In case $b$ ( $\alpha$ small), by considering three levels with the same $K$ and different $J$ ( $J = K, K \pm 1$ ), we again obtain the formulae of Problem 1.

[Source: Quantum Mechanics, §84, Problem 3, English PDF pp. 342–343.]

---
