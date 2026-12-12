## 题面

> [中文第 4 卷 · §84 · 第 2 题 · 原书 PDF 第 361 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s84-problems.tex) / [英文第 4 卷 · §84 · 第 2 题 · 原书 PDF 第 361 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s84-problems.tex)

求正态电子偶素与仲态电子偶素的基态能级之差。两者均有 $n=1$、$l=0$，正态为自旋三重态 $^{3}S_1$，仲态为自旋单态 $^{1}S_0$。对自旋张量项取期望值时，先作角度平均，再作径向积分。

## 解答

### 解题思路

两种基态的未微扰空间波函数相同，取能量差时只需保留依赖总自旋的修正。球对称性使磁相互作用的张量部分角平均为零，剩下磁接触项和只作用于三重态的单光子虚湮没项。

### 自旋依赖的接触相互作用

取长度单位 $a_0=\hbar^2/(me^2)$，能量单位 $E_{\rm H}=me^4/\hbar^2$，并记 $\alpha=e^2/(\hbar c)$。自旋算符 $\mathbf S_e,\mathbf S_p$ 以 $\hbar$ 为单位。对 $S$ 波，先使用
$$
\frac1{4\pi}\int \hat r_i\hat r_j\,\mathrm d\Omega=\frac{\delta_{ij}}3.
$$
因此 $3(\mathbf S_e\cdot\hat{\mathbf r})(\mathbf S_p\cdot\hat{\mathbf r})-\mathbf S_e\cdot\mathbf S_p$ 的角平均为零。张量项含 $1/r^3$，先完成角平均可以在保留已单独写出的原点接触项的同时，直接消去该张量部分。

在上述原子单位下，需要比较的两项为
$$
V_{\rm mag}=\frac{8\pi\alpha^2}{3}(\mathbf S_e\cdot\mathbf S_p)\delta^3(\mathbf r),
\qquad
V_{\rm ann}=2\pi\alpha^2 P_{S=1}\delta^3(\mathbf r),
$$
其中 $P_{S=1}=\mathbf S_e\cdot\mathbf S_p+3/4$ 是自旋三重态的投影算符。第一项是两粒子磁矩相互作用的接触部分。第二项来自电子和正电子湮没成一个虚光子再返回电子偶素。在阈值处，这个图的空间矢量电流选出自旋三重态。以 $\hbar=c=1$ 写匹配系数，虚光子的分母为 $4m^2$，归一化后的两个泡利自旋电流收缩给出 $2P_{S=1}$，故接触强度为 $2(4\pi e^2)/(4m^2)$。换成原子单位即得上式的 $2\pi\alpha^2$。

### 基态能量差

由
$$
\mathbf S_e\cdot\mathbf S_p
=\frac12\left[S(S+1)-\frac32\right]
$$
可知，三重态和单态中的本征值分别为 $1/4$ 和 $-3/4$，差为 $1$。两种基态共用玻尔半径为 $2a_0$ 的库仑波函数，在原子单位下 $|\psi_{100}(0)|^2=1/(8\pi)$。因此磁接触项和虚湮没项分别贡献
$$
\frac{\Delta E_{\rm mag}}{E_{\rm H}}
=\frac{8\pi\alpha^2}{3}\frac1{8\pi}=\frac{\alpha^2}{3},
\qquad
\frac{\Delta E_{\rm ann}}{E_{\rm H}}
=2\pi\alpha^2\frac1{8\pi}=\frac{\alpha^2}{4}.
$$
所以正态基态高于仲态基态，能量差的最低阶结果为
$$
\boxed{
E(^{3}S_1)-E(^{1}S_0)
=\frac7{12}\alpha^2\frac{me^4}{\hbar^2}
\simeq 8.45\times10^{-4}\,\mathrm{eV}.}
$$
按 $\alpha^{-1}\simeq137.036$ 和 $E_{\rm H}\simeq27.2114\,\mathrm{eV}$ 代入，得到上面的数值。题给的 $8.2\times10^{-4}\,\mathrm{eV}$ 与同一解析式的数值略有出入。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The dependence of the energy on the total spin S when l = 0 arises only from the mean value of the second term in $\hat{V}_{3}$ ; the first term gives zero on averaging over angles in the spherically symmetric S state. $^{\dagger}$ The ground level of orthopositronium ( $^{3}S_{1}$ ) lies above that of parapositronium ( $^{1}S_{0}$ ) by an amount

$$
E (^ {3} S _ {1}) - E (^ {1} S _ {0}) = \frac {7}{1 2} \alpha^ {2} \frac {m e ^ {4}}{\hbar^ {2}} = 8. 2 \times 1 0 ^ {- 4} \mathrm{eV}.
$$

$\dagger$ The averaging over angles must precede the integration over $r$ , as is evident from the manner of calculation of the integral (83.14) which leads to the first term in $\hat{V}_3$ .

---
