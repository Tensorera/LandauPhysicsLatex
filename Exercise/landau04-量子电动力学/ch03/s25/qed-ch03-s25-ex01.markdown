## 题面

> [中文第 4 卷 · §25 · 第 1 题 · 原书 PDF 第 114 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s25-problems.tex) / [英文第 4 卷 · §25 · 第 1 题 · 原书 PDF 第 108 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s25-problems.tex)

求自由旋量场的拉格朗日密度算符。采用自然单位 $c=\hbar=1$。

## 解答

### 解题思路

从狄拉克方程读出质量项和一阶导数项。先把它们组成一个厄米的洛伦兹标量，再分别对 $\bar\psi$ 和 $\psi$ 变分，核对是否得到狄拉克方程及其伴随方程。

### 构造密度并作变分

定义狄拉克伴随 $\bar\psi=\psi^\dagger\gamma^0$。量 $\bar\psi\psi$ 是洛伦兹标量，$\bar\psi\gamma^\mu\partial_\mu\psi$ 的四维指标已完全缩并。利用 $(\gamma^\mu)^\dagger=\gamma^0\gamma^\mu\gamma^0$，可得

$$
\bigl(\mathrm i\bar\psi\gamma^\mu\partial_\mu\psi\bigr)^\dagger
=-\mathrm i(\partial_\mu\bar\psi)\gamma^\mu\psi.
$$

因此取导数项与其厄米共轭的平均，得到

$$
\mathcal L=
\frac{\mathrm i}{2}\left[
\bar\psi\gamma^\mu\partial_\mu\psi
-(\partial_\mu\bar\psi)\gamma^\mu\psi\right]
-m\bar\psi\psi.
$$

在作用量 $S=\int\mathrm d^4x\,\mathcal L$ 中将 $\psi,\bar\psi$ 独立变分，取边界处的变分为零。分部积分把 $\partial_\mu\delta\bar\psi$ 和 $\partial_\mu\delta\psi$ 上的导数移到相邻场上，给出

$$
\delta S=\int\mathrm d^4x\,
\left\{
\delta\bar\psi\,(\mathrm i\gamma^\mu\partial_\mu\psi-m\psi)
+\bigl[-\mathrm i(\partial_\mu\bar\psi)\gamma^\mu-m\bar\psi\bigr]\delta\psi
\right\}.
$$

两个变分的系数分别为零，正好得到狄拉克方程和伴随方程。$\delta S=0$ 是驻值条件。所给中文材料中的“稳定点”在这里应理解为“驻点”。此外，作用量乘以一个非零常数会给出相同的场方程，此处采用通常的归一化。

### 量子场的拉格朗日密度与流

将场换成算符，保持各因子的次序，得到

$$
\boxed{
\widehat{\mathcal L}=
\frac{\mathrm i}{2}\left[
\widehat{\bar\psi}\gamma^\mu\partial_\mu\widehat\psi
-(\partial_\mu\widehat{\bar\psi})\gamma^\mu\widehat\psi\right]
-m\widehat{\bar\psi}\widehat\psi.
}
$$

也可用相位变换核对这一归一化。取 $\delta\psi=-\mathrm i\lambda(x)\psi$、$\delta\bar\psi=\mathrm i\lambda(x)\bar\psi$，两个导数项各贡献 $\tfrac12\bar\psi\gamma^\mu\psi\,\partial_\mu\lambda$，质量项的变分为零。故对应的诺特流为 $\bar\psi\gamma^\mu\psi$，量子化后得到流算符 $\widehat{\bar\psi}\gamma^\mu\widehat\psi$。若以带符号的粒子电荷 $e$ 定义电流，再乘以 $e$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The Lagrangian corresponding to Dirac's equation is given by the real scalar expression

$$
{\cal L} = \frac {1}{2} i (\bar {\psi} \gamma^ {\mu} \partial_ {\mu} \psi - \partial_ {\mu} \bar {\psi} \cdot \gamma^ {\mu} \psi) - m \bar {\psi} \psi .\tag{1}
$$

Taking the components of $\psi$ and $\bar{\psi}$ as the "generalized coordinates" $q$ , we easily see that the corresponding Lagrange's equations (10.10) are the same as Dirac's equations for $\bar{\psi}$ and $\psi$ . The overall sign of the Lagrangian (like the common factor in it) is arbitrary. Since $L$ involves the derivatives of $\psi$ and $\bar{\psi}$ linearly, the action $S = \int L d^4 x$ can in any case have no minimum or maximum. The condition $\delta S = 0$ here gives only a stationary point of the integral, not an extremum.

The Lagrangian of the spinor field is obtained by replacing $\psi$ in (1) by the operator $\hat{\psi}$ . Applying formula (12.12) to this Lagrangian, we find the current operator (25.7).

---
