## 题面

> [中文第 3 卷 · §84 · 第 2 题 · 原书 PDF 第 315 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s84-problems.tex) / [英文第 3 卷 · §84 · 第 2 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s84-problems.tex)

求介于洪特情形 $a$ 和 $b$ 之间的双重谱项的能量，其中分子轴上的电子轨道角动量投影 $\Lambda\ne 0$（E. Hill 和 J. H. van Vleck，1928）。

## 解答

### 解题思路

对给定的总角动量 $J$，自旋 $S=\tfrac12$ 通常允许两个 $K$ 值。转动能在这个基底中是对角的，自旋–轴相互作用会混合这两个态，因此要把两种作用放进同一个矩阵求本征值。

### 建立固定 $J$ 的能量矩阵

角动量以 $\hbar$ 为单位。选取 $\Lambda>0$ 的投影分支，设 $\mathbf n$ 为分子轴的单位矢量，$\hat{\mathbf J}=\hat{\mathbf K}+\hat{\mathbf S}$，其中 $\hat{\mathbf K}$ 是不含自旋的角动量。设 $B_{\mathrm e}$、$A_{\mathrm e}$ 分别为平衡核距处的转动常量和自旋–轴耦合常量。固定电子谱项和振动能级后，要对角化的算符为
$$
\hat V=B_{\mathrm e}\hat{\mathbf K}^{\,2}
+A_{\mathrm e}\,\mathbf n\cdot\hat{\mathbf S}.
$$
令 $x=J+\tfrac12$，则 $K_+=x$、$K_-=x-1$。先考虑两态都存在的情形 $x\ge\Lambda+1$。

在固定 $K$ 的子空间内，矢量算符 $\mathbf n$ 的投影必与 $\hat{\mathbf K}$ 成正比。由 $\mathbf n\cdot\hat{\mathbf K}=\Lambda$，得到比例系数 $\Lambda/[K(K+1)]$。因此
$$
\langle K|\mathbf n\cdot\hat{\mathbf S}|K\rangle
=\frac{\Lambda}{K(K+1)}
\frac{J(J+1)-K(K+1)-\tfrac34}{2}.
$$
对 $K_+$、$K_-$ 代入，分别得 $-\Lambda/(2x)$、$\Lambda/(2x)$。另一方面，在沿分子轴量子化的基底中，$\mathbf n\cdot\hat{\mathbf S}$ 的两个本征值是 $\pm\tfrac12$，对应于总角动量的轴投影 $\Omega=\Lambda\pm\tfrac12$。若非对角元为 $c$，则该算符的行列式满足
$$
-\frac{\Lambda^2}{4x^2}-|c|^2=-\frac14.
$$
适当选择基矢相位可令 $c$ 为非负实数。于是，在 $K_+,K_-$ 的顺序下，
$$
V=
\begin{pmatrix}
B_{\mathrm e}x(x+1)-\dfrac{A_{\mathrm e}\Lambda}{2x}
&
\dfrac{A_{\mathrm e}}{2x}\sqrt{x^2-\Lambda^2}
\\[4pt]
\dfrac{A_{\mathrm e}}{2x}\sqrt{x^2-\Lambda^2}
&
B_{\mathrm e}x(x-1)+\dfrac{A_{\mathrm e}\Lambda}{2x}
\end{pmatrix}.
$$

### 对角化及最低 $J$ 的能级

矩阵的半迹是 $B_{\mathrm e}x^2$。半对角差的平方加上非对角元的平方为
$$
\left(B_{\mathrm e}x-\frac{A_{\mathrm e}\Lambda}{2x}\right)^2
+\frac{A_{\mathrm e}^{\,2}}{4x^2}(x^2-\Lambda^2)
=B_{\mathrm e}^{\,2}x^2-A_{\mathrm e}B_{\mathrm e}\Lambda
+\frac{A_{\mathrm e}^{\,2}}{4}.
$$
加上振动能 $\hbar\omega_{\mathrm e}(v+\tfrac12)$，并把 $B_{\mathrm e}x^2=B_{\mathrm e}J(J+1)+B_{\mathrm e}/4$ 中的共同常数 $B_{\mathrm e}/4$ 吸收到能量基准 $U_{\mathrm e}$ 中，得到
$$
\boxed{
E_\pm=U_{\mathrm e}+\hbar\omega_{\mathrm e}\left(v+\frac12\right)
+B_{\mathrm e}J(J+1)
\pm\sqrt{
B_{\mathrm e}^{\,2}\left(J+\frac12\right)^2
-A_{\mathrm e}B_{\mathrm e}\Lambda+\frac{A_{\mathrm e}^{\,2}}{4}}
}
\qquad\left(J\ge\Lambda+\frac12\right).
$$
共同常数也可直接由半迹核对，其值为 $B_{\mathrm e}/4$。

最低的 $J=\Lambda-\tfrac12$ 只允许 $K=\Lambda$，因为 $K$ 必须至少等于轴投影的大小 $\Lambda$。此时只有 $\Omega=\Lambda-\tfrac12$ 对应的态。设 $U_0=U_{\mathrm e}-B_{\mathrm e}/4$ 为吸收常数前的能量基准，则这一能量为
$$
E=U_0+\hbar\omega_{\mathrm e}\left(v+\frac12\right)
+B_{\mathrm e}\Lambda(\Lambda+1)-\frac{A_{\mathrm e}}{2}.
$$

当 $|A_{\mathrm e}|\gg B_{\mathrm e}(J+\tfrac12)$ 时，沿分子轴的两个自旋投影给出情形 $a$ 的主分裂。当 $|A_{\mathrm e}|\ll B_{\mathrm e}(J+\tfrac12)$ 时，取 $A_{\mathrm e}\to0$ 就恢复 $B_{\mathrm e}K_\pm(K_\pm+1)$ 两个转动能，属于情形 $b$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since the rotational energy and the energy of the spin-axis interaction are supposed of the same order of magnitude, they must be considered together in perturbation theory, so that the perturbation operator is of the form†

$$
\hat {V} = B _ {\epsilon} \hat {K} ^ {2} + A _ {c} n. \hat {S}
$$

As wave functions in the zero-order approximation it is convenient to use those of states in which the angular momenta $K$ and $J$ have definite values (i.e. those of case b). Since $S = \frac{1}{2}$ for a doublet term, the quantum number $K$ , for a given $J$ , can take the values $K = \pm \frac{1}{2}$ . To construct the secular equation, we must calculate the matrix elements $\langle nSK|J|\nu nSK'\rangle$ (n denoting the assembly of quantum numbers defining the system), where $K_{\mathrm{e}}$ take absolute values. The matrix of the comparator $K$ is diagonal; the diagonal elements are as $K(K_{\mathrm{e}})$ . The matrices are calculated from the general formula (109,1). We must put $J_{\mathrm{i}} = S_{j_{\mathrm{i}}} = K$ ; the reduced matrix elements of are given by (87.4). Calculation gives the secular equation

$$
\left| \begin{array}{c c} B _ {e} (J + \frac {1}{2}) (J + \frac {2}{3}) - A _ {e} \Lambda^ {\prime} (2 J + 1) - E ^ {(1)} & A _ {e} \Lambda^ {\prime} [ (J + \frac {1}{2}) ^ {2} - \Lambda^ {2} ] / (2 J + 1) \\ A _ {e} \Lambda^ {\prime} [ (J + \frac {1}{2}) ^ {2} - \Lambda^ {2} ] / (2 J + 1) & B _ {e} (J + \frac {1}{2}) (J - \frac {1}{2}) + A _ {e} \Lambda / (2 J + 1) - E ^ {(1)} \end{array} \right| = 0.
$$

Solving this equation and adding $E^{(1)}$ to the unperturbed energy, we have

$$
E = U _ {e} + \hbar \omega_ {e} (r + \frac {1}{2}) + B _ {e} J (J + 1) \pm \sqrt {[ B _ {e} ^ {2} (J + \frac {1}{2}) ^ {2} - A _ {e} B _ {e} \Lambda + \frac {1}{4} A _ {e} ^ {2} ]};
$$

a constant $\frac{1}{2} B_{e}$ is included in $U_{e}$ . The inequality $A_{e} \gg B_{e}J$ corresponds to case $a$ , and the opposite one to case $b$ .

[Source: Quantum Mechanics, §84, Problem 2, English PDF p. 342.]

---
