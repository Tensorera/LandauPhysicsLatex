## 题面

> [中文第 4 卷 · §39 · 第 1 题 · 原书 PDF 第 166 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s39-problems.tex) / [英文第 4 卷 · §39 · 第 1 题 · 原书 PDF 第 161 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s39-problems.tex)

对于 $Z\alpha\ll1$ 的吸引库仑场，求非相对论离散谱波函数的首个相对论修正，保留相对阶次为 $Z\alpha$ 的项。这里 $\alpha$ 为精细结构常数。

## 解答

### 解题思路

把狄拉克方程拆成上下两个二分量方程。束缚态的典型动量为 $mZ\alpha$，而下分量方程中出现的能量分母约为 $2m$，因此可以直接用上分量的一阶空间导数求出所需修正。

### 从狄拉克方程消去下分量

取 $\hbar=c=1$，记 $U=-Z\alpha/r$、$\mathbf p=-\mathrm{i}\nabla$。设总能量为 $\varepsilon=m+\mathcal E$，其中束缚能 $\mathcal E<0$。在狄拉克表象中写 $\psi=\binom{\varphi}{\chi}$，则

$$
\begin{aligned}
(\mathcal E-U)\varphi&=\boldsymbol{\sigma}\cdot\mathbf p\,\chi,\\
(2m+\mathcal E-U)\chi&=\boldsymbol{\sigma}\cdot\mathbf p\,\varphi.
\end{aligned}
$$

在定阶所用的玻尔半径尺度 $r\sim(mZ\alpha)^{-1}$，有 $|\mathcal E|,|U|\sim m(Z\alpha)^2$。因此，所需阶次的下分量为

$$
\chi^{(1)}=\frac{\boldsymbol{\sigma}\cdot\mathbf p}{2m}\,\varphi^{(0)}.
$$

代回上分量方程，并用 $(\boldsymbol{\sigma}\cdot\mathbf p)^2=\mathbf p^2$，得到零阶方程

$$
\left(\frac{\mathbf p^2}{2m}+U\right)\varphi^{(0)}
=\mathcal E_n\varphi^{(0)}.
$$

在给定束缚态量子数并固定归一化后，能量分母中的修正给上分量方程带来的相对阶次为 $(Z\alpha)^2$。下分量对归一化的贡献也从这一阶开始。因此，令 $\varphi^{(0)}=w\psi_{\mathrm{nr}}$，其中 $\psi_{\mathrm{nr}}$ 是薛定谔束缚态波函数，$w$ 是与位置无关的二分量自旋态。在需要确定总角动量的情形，可对这些轨道与自旋的乘积取相应线性组合。

### 一阶波函数

设 $u=\binom{w}{0}$，以 $\boldsymbol{\alpha}_{\mathrm D}$ 表示狄拉克矩阵，区别于精细结构常数 $\alpha$。保留到相对阶次 $Z\alpha$，有

$$
\boxed{
\psi=
\begin{pmatrix}
w\psi_{\mathrm{nr}}\\
-\dfrac{\mathrm{i}}{2m}\boldsymbol{\sigma}\cdot\nabla(w\psi_{\mathrm{nr}})
\end{pmatrix}
=
\left(1-\frac{\mathrm{i}}{2m}\boldsymbol{\alpha}_{\mathrm D}\cdot\nabla\right)
(u\psi_{\mathrm{nr}}).
}
$$

梯度带来的典型因子是 $mZ\alpha$，所以下分量相对于零阶上分量确为 $Z\alpha$ 阶。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The electron velocity in a bound state is $v \sim Za$ , and therefore, for $Za \ll 1$ , the wave function is non-relativistic in the zero-order approximation, i.e.

$$
\psi = u \psi_ {\text { non - r }},
$$

where $\psi_{non-r}$ is the Schrödinger function and u a bispinor of the form

$$
u = \binom{w}{0},
$$

with $w$ a spinor describing the polarization state of the electron. In the next approximation, we write $\psi = u\psi_{\mathrm{non - r}} + \psi^{(1)}$ and, substituting this in (39.4), obtain for $\psi^{(1)}$ the equation

$$
\left(\frac {1}{2 m} \triangle - | \varepsilon_ {n} | + \frac {Z \alpha}{r}\right) \psi^ {(1)} = i \frac {Z \alpha}{2 m} \left(\nabla \frac {1}{r}\right) \cdot (\alpha u) \psi_ {\text { non   -   r }},
$$

where $\varepsilon_{n}$ is the non-relativistic discrete energy level. Here we have omitted terms of relative order $\sim(Z\alpha)^{2}$ ; in the non-relativistic case, the important distances are of the order of the Bohr radius, $r\sim1/mZ\alpha$ . The solution of this equation is $\psi^{(1)}=-(i/2m)\alpha u\cdot\nabla\psi_{\mathrm{non-r}}$ , and therefore

$$
\psi = \left(1 - \frac {i}{2 m} \boldsymbol {\alpha} \cdot \nabla\right) u \psi_ {\text { non - r }}.
$$

---
