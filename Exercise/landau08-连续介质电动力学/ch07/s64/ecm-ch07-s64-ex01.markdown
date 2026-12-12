## 题面

> [中文第 8 卷 · §64 · 第 1 题 · 原书 PDF 第 295 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s64-problems.tex) / [英文第 8 卷 · §64 · 第 1 题 · 原书 PDF 第 237 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s64-problems.tex)

求半径为 $a$ 的均匀导体球在非均匀转动时，由加速度激发的电流所产生的磁矩。假定转动缓慢，角速度变化的主要频率分量所对应的电磁透入深度满足 $\delta\gg a$。采用高斯单位制。

## 解答

### 解题思路

角加速度给随球转动的电子带来切向惯性力，可以把它写成驱动电流的等效电场。在 $\delta\gg a$ 的极限下，先用欧姆定律求球内电流，再对电流密度的磁矩积分。

### 角加速度激发的电流

设 $\boldsymbol\Omega(t)$ 为角速度，$\boldsymbol r$ 为从球心指向球内一点的矢径，$\sigma$ 为电导率。电子质量为 $m$，电荷为 $-e$，其中 $e>0$。在随球转动的参考系中，与角加速度对应的惯性力为 $-m\dot{\boldsymbol\Omega}\times\boldsymbol r$。除以电子的电荷，得到等效电场

$$
\boldsymbol E_{\rm eff}
=\frac{m}{e}\dot{\boldsymbol\Omega}\times\boldsymbol r.
$$

离心力对应的等效场是势场，可由电荷重新分布产生的静电场平衡。上式则沿以 $\dot{\boldsymbol\Omega}$ 为轴的圆周切向，散度为零，且在球面没有法向分量，因而可以直接驱动闭合电流。对频率为 $\omega$ 的分量，$\delta\gg a$ 意味着磁扩散时间远短于 $1/|\omega|$，球内电流自身的感应电场只给出高阶修正。在缓慢转动的最低阶近似下，

$$
\boldsymbol j=\sigma\boldsymbol E_{\rm eff}
=\frac{m\sigma}{e}\dot{\boldsymbol\Omega}\times\boldsymbol r.
$$

### 对电流密度求磁矩

高斯单位制下，球的感应磁矩为

$$
\boldsymbol{\mathcal M}
=\frac{1}{2c}\int_{r<a}\boldsymbol r\times\boldsymbol j\,\mathrm dV
=\frac{m\sigma}{2ce}\int_{r<a}
\left[r^2\dot{\boldsymbol\Omega}
-\boldsymbol r(\boldsymbol r\cdot\dot{\boldsymbol\Omega})\right]\mathrm dV.
$$

由球对称性，$\int r_i r_j\,\mathrm dV=(\delta_{ij}/3)\int r^2\,\mathrm dV$，其中 $\delta_{ij}$ 为克罗内克符号。又有 $\int_{r<a}r^2\,\mathrm dV=4\pi a^5/5$，因此

$$
\boxed{\boldsymbol{\mathcal M}(t)
=\frac{4\pi m a^5\sigma}{15ce}\,
\frac{\mathrm d\boldsymbol\Omega}{\mathrm dt}}.
$$

若取傅里叶分量的时间因子为 $\mathrm e^{-\mathrm i\omega t}$，则磁矩正比于 $-\mathrm i\omega\boldsymbol\Omega_\omega$。恒定角速度对应 $\omega=0$，所以均匀转动本身没有这项磁矩。时域公式适用于主要频率分量均满足 $\delta\gg a$ 的转动。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The magnetic moment of the sphere in the field $\mathfrak{H}(t)$ (64.8) is $\mathcal{M} = V\hat{\alpha}\mathfrak{H}$ , where $\hat{\alpha}$ is an operator whose action on the Fourier components of the function $\mathfrak{H}(t)$ is given by the formulae of S9, Problem 1. For the components with frequencies $\omega$ such that $\delta \gg a$ we have $\mathcal{M} = V(a\sigma)\mathfrak{H} \simeq -4\pi\alpha^{2}\epsilon i\omega\Omega/15\epsilon$ . This formula, when written $\mathcal{M} = (4\pi n^{\alpha}\sigma/15\epsilon)\mathrm{d}\Omega/\mathrm{d}\tau$ , does not contain $\omega$ explicitly, and is therefore valid also for the functions $\mathcal{M}(t)$ and $\Omega(t)$ themselves, as well as their individual Fourier components (on the assumption that the Fourier expansion contains chiefly terms whose frequencies satisfy the above condition).

---
