## 题面

> [中文第 3 卷 · §82 · 第 1 题 · 原书 PDF 第 309 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s82-problems.tex) / [英文第 3 卷 · §82 · 第 1 题 · 原书 PDF 第 334 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s82-problems.tex)

把双原子分子中的电子运动和核运动分离开来。试估计这种近似的准确程度。

## 解答

### 解题思路

把总波函数展开在固定核位置的电子本征态上。核动能会对电子波函数中的核坐标求导，因此会把不同电子态耦合起来。比较这些耦合矩阵元与相应能级的间距，就能估计分离波函数中漏掉的成分。

### 核动能产生的耦合

设 $\mathbf r$ 为连接两核的矢量，$r=|\mathbf r|$，$M$ 为两核的折合质量，$m_{\mathrm e}$ 为电子质量，$q$ 代表全体电子坐标。分离分子整体平动后，按题中采用的哈密顿量写成
$$
\hat H=\frac{\hat{\mathbf p}^{\,2}}{2M}+\hat H_{\mathrm{el}}(\mathbf r),
\qquad
\hat{\mathbf p}=-i\hbar\nabla_{\mathbf r}.
$$
$\hat H_{\mathrm{el}}$ 包含电子动能以及电子之间、电子与核之间、两核之间的库仑势能。对每个固定的 $\mathbf r$，取正交归一的电子本征态 $\varphi_a(q;\mathbf r)$，满足
$$
\hat H_{\mathrm{el}}(\mathbf r)\varphi_a=U_a(r)\varphi_a,
\qquad
\Psi(q,\mathbf r)=\sum_b\chi_b(\mathbf r)\varphi_b(q;\mathbf r).
$$

由乘积求导，
$$
\hat{\mathbf p}^{\,2}(\chi_b\varphi_b)
=\varphi_b\hat{\mathbf p}^{\,2}\chi_b
+2(\hat{\mathbf p}\varphi_b)\cdot(\hat{\mathbf p}\chi_b)
+\chi_b\hat{\mathbf p}^{\,2}\varphi_b.
$$
把薛定谔方程投影到 $\varphi_a$，得到
$$
\left(\frac{\hat{\mathbf p}^{\,2}}{2M}+U_a-E\right)\chi_a
+\sum_b\left(
\frac{\mathbf p_{ab}\cdot\hat{\mathbf p}}{M}
+\frac{Q_{ab}}{2M}
\right)\chi_b=0,
$$
其中
$$
\mathbf p_{ab}=\langle\varphi_a|\hat{\mathbf p}|\varphi_b\rangle_q,
\qquad
Q_{ab}=\langle\varphi_a|\hat{\mathbf p}^{\,2}|\varphi_b\rangle_q.
$$
下标 $q$ 表示只对电子坐标积分。耦合项中的 $\hat{\mathbf p}$ 继续作用在右侧的核波函数上。对于可在所考察区域内选成实函数的非简并电子态，由归一化条件有 $\langle\varphi_a|\nabla_{\mathbf r}\varphi_a\rangle_q=0$，因而 $\mathbf p_{aa}=0$。略去导数耦合后，零级核波函数满足
$$
\left(\frac{\hat{\mathbf p}^{\,2}}{2M}+U_a(r)\right)\chi_{av}
=E_{av}^{(0)}\chi_{av},
$$
这里用 $v$ 概括核运动的量子数。

### 小振动下的误差量级

取典型电子长度 $\ell$ 和电子能量 $E_{\mathrm{el}}\sim\hbar^2/(m_{\mathrm e}\ell^2)$，并记 $\eta=m_{\mathrm e}/M$。若电子波函数随核位置在尺度 $\ell$ 上平滑变化，则 $\mathbf p_{ab}$ 的量级为 $\hbar/\ell$，$Q_{ab}$ 的量级为 $\hbar^2/\ell^2$。因此对角修正 $Q_{aa}/(2M)$ 与非对角项 $Q_{ab}/(2M)$ 都是 $E_{\mathrm{el}}\eta$ 量级。

在平衡核距附近，设势能曲线的曲率为 $k=U_a''(r_0)\sim E_{\mathrm{el}}/\ell^2$。低振动态的频率与典型核动量分别为
$$
\omega_{\mathrm e}=\sqrt{\frac{k}{M}},
\qquad
p_{\mathrm{vib}}\sim\sqrt{M\hbar\omega_{\mathrm e}}
\sim\frac{\hbar}{\ell}\eta^{-1/4}.
$$
于是，含一次核波函数导数的耦合矩阵元的量级为
$$
\frac{1}{M}\frac{\hbar}{\ell}\,p_{\mathrm{vib}}
\sim E_{\mathrm{el}}\eta^{3/4}.
$$
一阶混合系数等于非对角耦合矩阵元除以零级能量差 $E_{av'}^{(0)}-E_{bv}^{(0)}$。当相关能量差为电子能标、核处于小振动状态时，**分离波函数中漏掉的电子态混合振幅为 $(m_{\mathrm e}/M)^{3/4}$ 量级**。略去的对角能量修正为 $E_{\mathrm{el}}m_{\mathrm e}/M$ 量级，非对角耦合经二阶产生的能量修正为 $E_{\mathrm{el}}(m_{\mathrm e}/M)^{3/2}$ 量级。若两个待耦合的振转能级接近简并，就必须用实际能量差检验微扰条件，质量比本身不足以保证分离近似成立。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The total Hamiltonian of the molecule may be written $\hat{H} = \hat{T}_{r} + \hat{H}_{el}$ , where $\hat{T}_{r} = \hat{P}^{1}/2M$ is the operator of the kinetic energy of the relative motion of the nuclei ( $\hat{\mathbf{p}} = -i\hbar^{2}/\sigma_{r}$ ; $\mathbf{r}$ is the radius vector joining the nuclei; $M$ is the reduced mass). The Hamiltonian $\hat{H}_{el}$ includes the operators of the kinetic energy of the electrons, the potential energy of their Coulomb interaction with one another and with the nuclei, and the energy of the Coulomb interaction of the nuclei. $\dagger$ The solution of Schrödinger's equation

$$
\hat {H} \psi = (\hat {T} _ {r} + \hat {H} _ {e l}) \psi = E \psi\tag{1}
$$

is sought in the form

$$
\psi = \sum_ {m} \chi_ {m} (\mathbf {r}) \phi_ {m} (q, r),\tag{2}
$$

where the functions $\phi_{m}(q,r)$ are orthonormalized solutions of the equation

$$
\hat {H} _ {e l} \phi_ {m} (q, r) = U _ {m} (r) \phi_ {m} (q, r),\tag{3}
$$

q denoting the set of electron coordinates; $U_{m}(r)$ are the eigenvalues of the Hamiltonian $\hat{H}_{el}$ , which depend on r as a parameter. Substituting (2) in (1), multiplying by $\phi_{n}^{\bullet}(q,r)$ and integrating over q, we obtain

$$
\left[ \frac {\hat {\mathbf {P}} ^ {2}}{2 . M} + V _ {n n} ^ {\prime \prime} + U _ {n} (\boldsymbol {r}) - E \right] \chi_ {n} (\boldsymbol {r}) = - \sum_ {m} ^ {\prime} (\hat {V} _ {n m} ^ {\prime} + V _ {n m} ^ {\prime \prime}) \chi_ {m} (\boldsymbol {r}),\tag{4}
$$

where

$$
\hat {V ^ {\prime}} _ {n m} = \frac {1}{M} \mathbf {p} _ {n m} \cdot \hat {\mathbf {p}}, V ^ {\prime \prime} _ {n m} = \frac {1}{2 M} (\mathbf {p} ^ {2}) _ {n m},
$$

and $\mathbf{p}_{nm} = \int \phi_n^*\hat{\mathbf{p}}\phi_m\mathrm{d}q;(\mathbf{p}^2)_{nm}$ are the matrix elements with respect to the electron wave functions; the diagonal element $\mathbf{p}_{nn}$ is zero, by symmetry.

The electron functions $\phi_{n}$ vary appreciably only over atomic distances, and their differentiation with respect to $\mathbf{r}$ therefore does not introduce the large parameter $M / m$ (where $m$ is the electron mass). The quantity $V''_{nn}$ is consequently small in comparison with $U_{n}(r)$ , in the ratio $m / M$ , and may be omitted. If the terms on the right of (4) are regarded as a small perturbation, then in the zero-order approximation the functions $\chi_{n}(\mathbf{R})$ are given by the solutions of the equation

$$
\left[ \frac {\hat {\mathbf {p}} ^ {2}}{2 M} + U _ {n} (r) \right] \chi_ {n v} = E _ {n v} \chi_ {n v},\tag{5}
$$

which describes the motion of the nuclei in the field $U_{n}(r)$ (the v being the quantum numbers for this motion). The condition for perturbation theory to be applicable is

$$
_ {1} \langle n v ^ {\prime} | \hat {V} _ {n m} + V _ {n m} ^ {\prime \prime} | m v \rangle | \ll | E _ {n v} - E _ {m v} |.
$$

The right-hand side of this inequality is the difference of the energies of different electron terms; these quantities are of order zero with respect to the smallness parameter $m/M$ . The left-hand side contains the matrix elements with respect to the nuclear wave functions. The term in $V^{n_m}$ contains the factor $m/M$ and is certainly small. In the matrix element of $V^{n_m}$ , the operator $\hat{\mathbf{p}}$ , acting on the function $x_{nm}$ , multiplies it by a quantity of the order of the momentum of the nuclei. If the nuclei execute small oscillations, their momentum $\sim \sqrt{(M/h\omega)}$ ; since the frequency $\omega_e$ is itself inversely proportional to $\sqrt{M}$ , the matrix element $\langle m/V^{n_m}|mv$ is of the order $(m/M)^{4}$ .

[Source: Quantum Mechanics, §82, Problem 1, English PDF pp. 334–335.]

---
