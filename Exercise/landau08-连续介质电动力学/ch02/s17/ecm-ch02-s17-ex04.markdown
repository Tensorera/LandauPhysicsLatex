## 题面

> [中文第 8 卷 · §17 · 第 4 题 · 原书 PDF 第 113 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s17-problems.tex) / [英文第 8 卷 · §17 · 第 4 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s17-problems.tex)

求压电介质中声波相速度所满足的方程。电学量采用高斯单位制。

## 解答

### 解题思路

声波的应变可以直接用位移表示，所以用应变和电场作为本构关系的自变量。对给定传播方向，无自由电荷条件将电势振幅与位移振幅联系起来。把电势消去，就能从三个机械振幅方程求相速度。

### 从热力学势得到本构关系

考虑均匀压电介质中的小振幅体声波，无自由体电荷，并采用准静电近似。以应变 $u_{ik}$ 和电场 $E_i$ 为自变量，相关的热力学势密度展开为

$$
\widetilde F
=F_0+\frac12\lambda_{iklm}u_{ik}u_{lm}
-\frac{1}{8\pi}\varepsilon_{ik}E_iE_k
-\frac{1}{4\pi}D_{0i}E_i
+\beta_{i,kl}E_i u_{kl}.
$$

$\lambda_{iklm}$ 是固定电场的弹性刚度张量，$\varepsilon_{ik}$ 是固定应变的介电张量，$\beta_{i,kl}=\beta_{i,lk}$ 是这一组自变量下的压电系数，$D_{0i}$ 是均匀参考态的电位移。用固定温度下的微分

$$
\mathrm d\widetilde F
=\sigma_{ik}\,\mathrm du_{ik}
-\frac{1}{4\pi}D_i\,\mathrm dE_i
$$

得到

$$
\sigma_{ik}=\lambda_{iklm}u_{lm}+\beta_{j,ik}E_j,
\qquad
D_i=D_{0i}+\varepsilon_{ij}E_j-4\pi\beta_{i,kl}u_{kl}.
$$

### 平面波的机械方程与电势方程

记 $w_i$ 为质点位移，$\rho$ 为参考态质量密度。小应变和动量方程分别为

$$
u_{ik}=\frac12(\partial_k w_i+\partial_i w_k),
\qquad
\rho\,\partial_t^2 w_i=\partial_k\sigma_{ik}.
$$

准静电近似给出 $\nabla\times\mathbf E=0$，可写 $E_i=-\partial_i\varphi$。无自由体电荷给出 $\partial_i D_i=0$，参考态的常量 $D_{0i}$ 在求散度时消失。

设位移和电势分别为 $U_i e^{\mathrm i(\mathbf k\cdot\mathbf r-\omega t)}$ 和 $\phi e^{\mathrm i(\mathbf k\cdot\mathbf r-\omega t)}$，实际波动取实部。应变振幅为 $\mathrm i(k_lU_m+k_mU_l)/2$，电场振幅为 $-\mathrm i k_j\phi$。将它们代入本构关系和运动方程，利用 $\lambda_{iklm}$ 与 $\beta_{i,lm}$ 对末两指标的对称性，得到

$$
\rho\omega^2 U_i
=\lambda_{i\ell jm}k_\ell k_m U_j
-\beta_{\ell,mi}k_\ell k_m\phi.
$$

同样，代入 $\partial_i D_i=0$ 得

$$
\varepsilon_{rs}k_r k_s\phi
+4\pi\beta_{\ell,mj}k_\ell k_m U_j=0.
$$

这条电学方程约束的是 $\mathbf k\cdot\mathbf D$。压电体中的电位移仍可有垂直于 $\mathbf k$ 的分量。

### 消去电势并求相速度

定义波数 $k=|\mathbf k|$、传播方向 $n_i=k_i/k$ 和相速度 $v=\omega/k$，并记

$$
\Gamma_{ij}(\mathbf n)=\lambda_{i\ell jm}n_\ell n_m,\qquad
g_i(\mathbf n)=\beta_{\ell,mi}n_\ell n_m,\qquad
\varepsilon_n=\varepsilon_{rs}n_r n_s.
$$

电势方程给出 $\phi=-4\pi g_j U_j/\varepsilon_n$。代回机械方程并除以 $k^2$，有

$$
\rho v^2 U_i
=\left(\Gamma_{ij}
+\frac{4\pi}{\varepsilon_n}g_i g_j\right)U_j.
$$

要求存在非零位移振幅，故声速满足

$$
\boxed{
\det\!\left(
\rho v^2\delta_{ij}
-\lambda_{i\ell jm}n_\ell n_m
-\frac{4\pi(\beta_{\ell,mi}n_\ell n_m)
                 (\beta_{p,qj}n_p n_q)}
       {\varepsilon_{rs}n_r n_s}
\right)=0
}.
$$

这里 $i,j$ 是行列式的两个自由指标。刚度项的缩并是 $\lambda_{i\ell jm}n_\ell n_m$，可由 $\partial_\ell\sigma_{i\ell}$ 和应变振幅直接核对。

给定 $\mathbf n$ 后，有效刚度矩阵的三个本征值各除以 $\rho$，就得到三个 $v^2$，其正平方根是三个声波分支的相速度。稳定介质中 $\varepsilon_n>0$，压电附加项对任一实极化 $\mathbf U$ 的二次型为 $4\pi(\mathbf g\cdot\mathbf U)^2/\varepsilon_n\geq 0$。它与弹性刚度同量纲，其正号来自消去电势时的两次负号。令 $\beta=0$，便恢复普通各向异性弹性介质的声速方程。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this problem it is more convenient to use $u_{ik}$ as the independent variables, instead of $\sigma_{ik}$ . We write $\tilde{F}$ in the form

$$
\tilde {F} = F _ {0} + \frac {1}{2} \lambda_ {i k, l m} u _ {i k} u _ {l m} - \frac {1}{8 \pi} \varepsilon_ {i k} E _ {i} E _ {k} - \frac {1}{4 \pi} E _ {i} D _ {0 i} + \beta_ {i, k i} E _ {i} u _ {k i},
$$

whence

$$
\sigma_ {i k} = \partial \tilde {F} / \partial u _ {i k} = \hat {\lambda} _ {i k l m} u _ {l m} + \beta_ {l, i k} E _ {l}.
$$

The equations of motion from the theory of elasticity are

$$
\rho \ddot {u} _ {i} = \frac {\partial \sigma_ {i k}}{\partial x _ {k}} = \lambda_ {v k i m} \frac {\partial u _ {l m}}{\partial x _ {k}} + \beta_ {l, i k} \frac {\partial E _ {l}}{\partial x _ {k}},\tag{4}
$$

where $\rho$ is the density of the medium, and u is the displacement vector, related to $u_{tk}$ by

$$
u _ {i k} = \frac {1}{2} \left(\frac {\partial u _ {i}}{\partial x _ {k}} + \frac {\partial u _ {k}}{\partial x _ {i}}\right).
$$

The equation div $\mathbf{D} = 0$ gives

$$
\varepsilon_ {u k} \frac {\partial E _ {k}}{\partial x _ {i}} - 4 \pi \beta_ {t, k l} \frac {\partial u _ {k l}}{\partial x _ {l}} = 0,\tag{5}
$$

<!-- Source PDF p. 87 -->

and the field can be expressed in terms of the field potential: $E_{i} = -\partial \phi /\partial x_{i}$ , which takes into account the equation curl $\mathbf{E} = 0$ .

In a plane sound wave, $u$ and $\phi$ are proportional to $\exp [i(\mathbf{k} \cdot \mathbf{r} - \omega t)]$ , and we find from the above equations that

$$
\begin{array}{r} \rho \omega^ {2} u _ {i} = \lambda_ {i k l m} k _ {k} k _ {l} u _ {m} - \beta_ {l, i k} k _ {k} k _ {l} \phi , \\ \varepsilon_ {i k} k _ {i} k _ {k} \phi + 4 \pi \beta_ {i, k l} k _ {i} k _ {k} u _ {l} = 0. \end{array}
$$

Eliminating $\phi$ , we can write the condition of compatibility of the resulting equations for $u_{i}$ as

$$
\det | \rho \omega^ {2} \delta_ {i k} - \lambda_ {i k l m} k _ {l} k _ {m} - 4 \pi (\beta_ {l, m i} k _ {l} k _ {m}) (\beta_ {p, q k} k _ {p} k _ {q}) / \varepsilon_ {r s} k _ {r} k _ {s} | = 0.
$$

For any given direction of the wave vector $k$ , this equation determines three phase velocities of sound $\omega / k$ , which are in general different. A characteristic property of a piezoelectric medium is the involved relation between the velocity and direction of the wave.

---
