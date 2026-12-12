## 题面

> [中文第 4 卷 · §60 · 第 4 题 · 原书 PDF 第 252 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s60-problems.tex) / [英文第 4 卷 · §60 · 第 4 题 · 原书 PDF 第 249 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s60-problems.tex)

计算低频光子被基态氢原子散射的总截面。

## 解答

### 解题思路

当光子能量远低于原子的激发能时，可以用静态极化率求出光场诱导的电偶极矩。基态的电极化各向同性，因此只需求一个标量极化率，再对偶极辐射的角分布积分。

### 基态氢原子的静态极化率

采用高斯单位制，忽略质子反冲、自旋相关效应以及高阶多极矩。设 $e>0$ 为元电荷，$m$ 为电子质量，$a_0=\hbar^2/(me^2)$ 为玻尔半径。氢原子基态的轨道角动量为 $L=0$，在电偶极近似下只产生标量散射。若 $\hbar\omega$ 远小于最低电子激发能，原子在散射后仍处于基态，且动态极化率的低频极限就是静态极化率。

为求静态极化率，令 $\rho=r/a_0$，以 $E_{\mathrm H}=e^2/a_0$ 为能量单位。沿 $z$ 轴加静电场 $E$ 后，微扰为 $\epsilon\rho\cos\vartheta$，其中 $\epsilon=eEa_0/E_{\mathrm H}$，$\vartheta$ 为电子位置矢量与场方向的夹角。未受扰的无量纲哈密顿量和基态能量为 $H_0=-\nabla_{\rho}^2/2-1/\rho$ 和 $E_0=-1/2$。利用基态波函数 $\psi_0\propto e^{-\rho}$，可直接验证

$$
(H_0-E_0)\bigl[g(\rho)\cos\vartheta\,\psi_0\bigr]
=
\left[g'-\frac12\left(g''+\frac{2g'}{\rho}-\frac{2g}{\rho^2}\right)\right]
\cos\vartheta\,\psi_0.
$$

取 $g=\rho+\rho^2/2$，右侧恰为 $\rho\cos\vartheta\,\psi_0$，所以一阶波函数修正为 $-\epsilon g\cos\vartheta\,\psi_0$。电子的偶极矩为 $-ez$，它的一阶期望值为

$$
d_z
=2ea_0\epsilon\left\langle
\rho\left(\rho+\frac{\rho^2}{2}\right)\cos^2\vartheta
\right\rangle_0
=\frac92 ea_0\epsilon.
$$

这里用到了 $\langle\cos^2\vartheta\rangle_0=1/3$、$\langle\rho^2\rangle_0=3$ 和 $\langle\rho^3\rangle_0=15/2$。因此 $d_z=\alpha E$ 给出 $\alpha=(9/2)a_0^3$。

### 从偶极辐射得到总截面

设入射线偏振的单位矢量为 $\mathbf e$，出射方向为 $\mathbf n'$，波数为 $k=\omega/c$。偶极辐射只取诱导偶极矩垂直于 $\mathbf n'$ 的分量。将远区辐射功率除以入射能流，得到

$$
\frac{\mathrm d\sigma}{\mathrm d\Omega}
=k^4|\alpha|^2\bigl(1-|\mathbf n'\cdot\mathbf e|^2\bigr).
$$

由于 $|\mathbf n'\cdot\mathbf e|^2$ 的球面平均为 $1/3$，总截面与入射线偏振的取向无关。代入静态极化率，得低频主项

$$
\boxed{
\sigma_{\mathrm{el}}=\frac{8\pi}{3}k^4\alpha^2
=54\pi\left(\frac{\omega}{c}\right)^4
\left(\frac{\hbar^2}{me^2}\right)^6.
}
$$

$k^4a_0^6$ 具有面积量纲，截面随频率按 $\omega^4$ 趋于零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. A low-frequency photon can undergo only elastic scattering. Since the orbital angular momentum l of the hydrogen atom in the ground state is zero, the selection rules (neglecting the spin-orbit interaction) allow only scalar scattering. The static polarizability of the atom is (in ordinary units) $\alpha = (9/2)(\hbar^{2}/me^{2})^{3}$ ; see QM, §76, Problem 4. Substitution in (60.8) gives the required cross-section:

$$
\sigma_ {t} = 5 4 \pi (\omega / c) ^ {4} \left(\hbar^ {2} / m e ^ {2}\right) ^ {6}.
$$

---
