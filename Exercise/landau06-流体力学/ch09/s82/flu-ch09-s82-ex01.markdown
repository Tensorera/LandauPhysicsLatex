## 题面

> [中文第 6 卷 · §82 · 第 1 题 · 原书 PDF 第 374 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch09-ex-s82-problems.tex) / [英文第 6 卷 · §82 · 第 1 题 · 原书 PDF 第 327 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch09-ex-s82-problems.tex)

设均匀气流受到任意小扰动，求速度微扰与各热力学量微扰之间的关系。

## 解答

### 解题思路

把欧拉方程、连续性方程和熵守恒方程在线性近似下联立，再对任意扰动作傅里叶分解。气体参考系中的频率是否为零，决定了该分量是随流输运的熵或涡量扰动，还是相对于气体传播的声波。

### 线性扰动方程

设未受扰动的均匀气流速度、密度和比熵分别为 $\boldsymbol v,\rho,s$，以 $\delta$ 表示小扰动。对无黏、无热传导的气流，定义沿背景速度的物质导数 $\mathcal D=\partial_t+\boldsymbol v\cdot\nabla$，则线性方程为

$$
\mathcal D\delta\boldsymbol v=-\frac{1}{\rho}\nabla\delta p,
\qquad
\mathcal D\delta s=0,
\qquad
\mathcal D\delta\rho+\rho\nabla\cdot\delta\boldsymbol v=0.
$$

令 $c^2=(\partial p/\partial\rho)_s$ 为绝热声速的平方。状态方程的一阶变化为

$$
\delta\rho=\frac{\delta p}{c^2}
+\left(\frac{\partial\rho}{\partial s}\right)_p\delta s.
$$

对其作用 $\mathcal D$，利用 $\mathcal D\delta s=0$，连续性方程便可写为 $\mathcal D\delta p+\rho c^2\nabla\cdot\delta\boldsymbol v=0$。对形如 $\exp[\mathrm i(\boldsymbol k\cdot\boldsymbol r-\omega t)]$ 的傅里叶分量，令 $\Omega=\omega-\boldsymbol v\cdot\boldsymbol k$，得到

$$
\Omega\,\delta s=0,\qquad
\Omega\,\delta\boldsymbol v=\frac{\boldsymbol k}{\rho}\delta p,\qquad
\Omega\,\delta p=\rho c^2\boldsymbol k\cdot\delta\boldsymbol v.
$$

### 随流输运的熵扰动和涡量扰动

对 $\boldsymbol k\ne0$，若 $\Omega=0$，动量方程给出 $\delta p=0$，连续性方程给出 $\boldsymbol k\cdot\delta\boldsymbol v=0$。因此

$$
\omega=\boldsymbol v\cdot\boldsymbol k,\qquad
\delta p=0,\qquad
\delta\rho=\left(\frac{\partial\rho}{\partial s}\right)_p\delta s,
\qquad
\boldsymbol k\cdot\delta\boldsymbol v=0.
$$

熵振幅与横向速度振幅彼此独立。纯熵扰动可取 $\delta\boldsymbol v=0$，纯涡量扰动可取 $\delta s=0$；只要横向速度振幅非零，涡量 $\mathrm i\boldsymbol k\times\delta\boldsymbol v$ 就非零。原解列出的非零熵和非零涡量描述了两者同时存在的情形。将频率代回相位，扰动成为 $\boldsymbol r-\boldsymbol v t$ 的函数，表明它随背景气流一起移动。

### 相对于气体传播的声波

若 $\Omega\ne0$，熵振幅 $\delta s=0$，并有 $\delta p=c^2\delta\rho$。由动量方程，速度振幅沿 $\boldsymbol k$，将它代入压强方程可得

$$
\Omega^2\delta p=c^2|\boldsymbol k|^2\delta p.
$$

非平凡声波因此满足

$$
\boxed{\omega=\boldsymbol v\cdot\boldsymbol k\pm c|\boldsymbol k|},
\qquad
\delta\rho=\frac{\delta p}{c^2},\qquad
\delta\boldsymbol v=\frac{\boldsymbol k}{\rho\Omega}\delta p.
$$

其中 $\boldsymbol v\cdot\boldsymbol k$ 是背景流引起的多普勒频移。给定传播分支和压强振幅后，其他热力学扰动由状态方程确定，例如 $\delta T=(\partial T/\partial p)_s\delta p$。非零波数的任意扰动可分解为两个声波分支、一个熵分量和两个横向速度分量。对于 $\boldsymbol k=0$，线性方程直接给出空间均匀的微扰随时间恒定，各热力学量仍须满足状态方程。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We denote the small changes in quantities during the perturbation by a prefixed $\delta$ (instead of a prime as in §64). In the approximation linear in these quantities, Euler's equation becomes

$$
\partial \delta \mathbf {v} / \partial t + (\mathbf {v} \cdot \mathbf {g r a d}) \delta \mathbf {v} + (1 / \rho) \mathbf {g r a d} \delta p = 0\tag{1}
$$

where v is the constant unperturbed velocity; the equation of conservation of entropy is

$$
\partial \delta s / \partial t + \mathbf {v} \cdot \mathbf {g r a d} \delta s = 0;\tag{2}
$$

the equation of continuity is

$$
\partial \delta p / \partial t + \mathbf {v} \cdot \mathbf {g r a d}   \delta p + \rho c ^ {2}   \mathrm{div}   \delta \mathbf {v} = 0.\tag{3}
$$

Here we have substituted $\delta\rho=\delta p/c^{2}+(\partial\rho/\partial s)_{p}\delta s$ ; the terms in $\delta s$ disappear in accordance with (2). For a perturbation having the form $e^{ik\cdot r-i\omega t}$ we get the algebraic equations

$$
\begin{array}{c} (\mathbf {v} \cdot \mathbf {k} - \omega) \delta s = 0, \quad (\mathbf {v} \cdot \mathbf {k} - \omega) \delta \mathbf {v} + \mathbf {k} \delta p / \rho = 0, \\ (\mathbf {v} \cdot \mathbf {k} - \omega) \delta p + \rho c ^ {2} \mathbf {k} \cdot \delta \mathbf {v} = 0. \end{array}
$$

These show that there are two possible types of perturbation.

In one type (entropy-vortex wave),

$$
\omega = \mathbf {v} \cdot \mathbf {k}, \quad \delta s \neq 0, \quad \delta p = 0, \quad \delta \rho = (\partial \rho / \partial s) _ {p} \delta s, \quad \mathbf {k} \cdot \delta \mathbf {v} = 0;
$$

the vorticity curl $\delta\mathbf{v}=i\mathbf{k}\times\delta\mathbf{v}$ is also not zero. The perturbations $\delta s$ and $\delta v$ in this wave are independent. The equation $\omega=\mathbf{v}\cdot\mathbf{k}$ signifies that the perturbation is carried along by the gas flow.

In the other type,

$$
\begin{array}{r} (\omega - \mathbf {v} \cdot \mathbf {k}) ^ {2} = c ^ {2} k ^ {2}, \quad \delta s = 0, \quad \delta p = c ^ {2} \delta \rho , \\ (\omega - \mathbf {v} \cdot \mathbf {k}) \delta p = \rho c ^ {2} \mathbf {k} \cdot \delta \mathbf {v}, \quad \mathbf {k} \times \delta \mathbf {v} = 0. \end{array}
$$

This is a sound wave whose frequency is shifted by the Doppler effect. When the perturbation of one quantity in this wave is specified, those of all others are determined.

---
