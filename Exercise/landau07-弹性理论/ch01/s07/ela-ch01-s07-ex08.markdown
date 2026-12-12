## 题面

> [中文第 7 卷 · §7 · 第 8 题 · 原书 PDF 第 36 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 8 题 · 原书 PDF 第 32 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

无限大的均匀各向同性弹性介质具有给定的温度分布 $T(x,y,z)$。温度在无限远处趋于常数 $T_0$，应变在无限远处趋于零。求介质的形变。以介质处于均匀温度 $T_0$ 时的状态为参考。

## 解答

### 解题思路

温度在平衡方程中以梯度出现，可以令位移等于一个标量势的梯度。这样，热弹性方程就化为以局部温差为源的泊松方程，可用全空间的格林函数求解。

### 位移势与温差积分

记 $\mathbf x=(x,y,z)$，$f(\mathbf x)=T(\mathbf x)-T_0$。设 $\alpha$ 为体膨胀系数，$\lambda,\mu$ 为拉梅常数，$K=\lambda+2\mu/3$，$M=\lambda+2\mu$，$\nu$ 为泊松比。无体力的热弹性平衡方程为

$$
\mu\Delta\mathbf u+(\lambda+\mu)\nabla(\nabla\cdot\mathbf u)
=K\alpha\nabla f.
$$

取 $\mathbf u=\nabla\phi$，则 $\nabla(M\Delta\phi-K\alpha f)=0$。远处 $f$ 和体积应变 $\Delta\phi$ 均趋于零，故积分常数为零，即

$$
\Delta\phi=\beta f,\qquad
\beta=\frac{K\alpha}{M}=\frac{\alpha(1+\nu)}{3(1-\nu)}.
$$

对局域温差分布，或温差衰减足以使下式成立时，利用 $\Delta(1/|\mathbf x|)=-4\pi\delta^{(3)}(\mathbf x)$，得到

$$
\mathbf u(\mathbf x)
=-\frac{\alpha(1+\nu)}{12\pi(1-\nu)}
\nabla_{\mathbf x}\int_{\mathbb R^3}
\frac{T(\mathbf x')-T_0}{|\mathbf x-\mathbf x'|}\,\mathrm d^3x'.
$$

当可在积分内求梯度时，它等价于

$$
\mathbf u(\mathbf x)
=\frac{\beta}{4\pi}\int_{\mathbb R^3}
f(\mathbf x')\frac{\mathbf x-\mathbf x'}{|\mathbf x-\mathbf x'|^3}\,
\mathrm d^3x'.
$$

由此求得的应变是 $\varepsilon_{ij}=\partial_i\partial_j\phi$。只要它满足远处零应变条件，形变就是唯一的。事实上，两个解的位移差 $\mathbf w$ 满足无源平衡方程。取散度可得 $\Delta(\nabla\cdot\mathbf w)=0$，而 $\nabla\cdot\mathbf w$ 在远处趋于零，所以它在全空间恒为零。代回得 $\Delta\mathbf w=0$，于是差应变的每个分量也是在远处趋于零的调和函数，因而恒为零。位移本身可相差刚体运动。

### 温差缓慢衰减时的积分条件

题设的 $f\to 0$ 单独不足以保证全空间积分收敛。对光滑温差，更一般的做法是用光滑截断函数 $\chi_L$，使它在 $|\mathbf x|\le L$ 内为 $1$、在 $|\mathbf x|\ge 2L$ 时为 $0$，先以 $\chi_L f$ 为源求势 $\phi_L$。若原问题存在远处应变趋零的解，其应变必为

$$
\varepsilon_{ij}(\mathbf x)=\lim_{L\to\infty}\partial_i\partial_j\phi_L(\mathbf x).
$$

这是因为对平衡方程取散度，有 $\Delta(\nabla\cdot\mathbf u-\beta f)=0$。括号内的量在远处趋零，故 $\nabla\cdot\mathbf u=\beta f$，进而 $\Delta\varepsilon_{ij}=\beta\partial_i\partial_j f$。将这条方程乘上截断函数，用格林函数表示 $\chi_L\varepsilon_{ij}$，再分部积分，把截断带来的导数移到格林函数和 $\chi_L$ 上。对固定的 $\mathbf x$，这些附加项只来自 $L<|\mathbf x'|<2L$，其大小由该区域内 $|f|$ 和 $|\varepsilon_{ij}|$ 的上界控制，并随 $L\to\infty$ 趋于零。因此，截断极限若发散，或所得应变在无穷远不趋于零，给定温差就与题设的远场条件不相容。

### 点状热量产生的位移

若热量 $q$ 集中于原点附近的极小区域，可将给定温差理想化为

$$
f(\mathbf x)=\frac{q}{C}\delta^{(3)}(\mathbf x),
$$

其中 $C$ 为单位体积热容。若采用单位质量比热 $c$，则 $C=\rho c$，$\rho$ 为介质密度。此时温差积分为 $q/(Cr)$，其中 $r=|\mathbf x|$。利用 $\nabla(1/r)=-\mathbf x/r^3$，得到原点以外的位移

$$
\mathbf u(\mathbf x)=
\frac{\alpha(1+\nu)q}{12\pi(1-\nu)C}
\frac{\mathbf x}{r^3},\qquad r>0.
$$

当 $\alpha q>0$ 时，位移沿径向向外。其大小随 $r^{-2}$ 衰减，对应的应变随 $r^{-3}$ 衰减。原点处的奇异性来自把有限大小的加热区域缩为一点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Equation (7.8) has an obvious solution for which curl u = 0 and

$$
\operatorname{div} \mathbf {u} = \alpha (1 + \sigma) [ T (x, y, z) - T _ {0} ] / 3 (1 - \sigma).
$$

The vector u, whose divergence is a given function defined in all space and vanishing at infinity, and whose curl is zero identically, can be written, as we know from vector analysis, in the form

$$
\mathbf {u} (x, y, z) = - \frac {1}{4 \pi} \operatorname{grad} \int \frac {\operatorname{div} ^ {\prime} \mathbf {u} (x ^ {\prime} , y ^ {\prime} , z ^ {\prime})}{r} \mathrm{d} V ^ {\prime},
$$

where

$$
r = \sqrt {\{(x - x ^ {\prime}) ^ {2} + (y - y ^ {\prime}) ^ {2} + (z - z ^ {\prime}) ^ {2} \}}.
$$

We therefore obtain the general solution of the problem in the form

$$
\mathbf {u} = - \frac {\alpha (1 + \sigma)}{1 2 \pi (1 - \sigma)} \operatorname{grad} \int \frac {T ^ {\prime} - T _ {0}}{r} \mathrm{d} V ^ {\prime},\tag{1}
$$

where $T' \equiv T(x', y', z')$ .

If a finite quantity of heat $q$ is evolved in a very small volume at the origin, the temperature distribution can be written $T - T_0 = (q / C)\delta (x)\delta (y)\delta (z)$ , where $C$ is the specific heat of the medium. The integral in (1) is then $q / Cr$ , and the deformation is given by

$$
\mathbf {u} = \frac {\alpha (1 + \sigma) q}{1 2 \pi (1 - \sigma) C}. \frac {\mathbf {r}}{r ^ {3}}.
$$

---
