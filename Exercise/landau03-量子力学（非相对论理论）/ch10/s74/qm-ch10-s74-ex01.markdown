## 题面

> [中文第 3 卷 · §74 · 第 1 题 · 原书 PDF 第 272 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s74-problems.tex) / [英文第 3 卷 · §74 · 第 1 题 · 原书 PDF 第 294 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s74-problems.tex)

当原子序数 $Z$ 足够大时，求 X 射线谱项的俄歇宽度随 $Z$ 变化的极限定律。

## 解答

### 解题思路

俄歇衰变由两个电子间的库仑相互作用引起，宽度可由费米黄金法则求得。用内层电子的类氢长度和能量作为单位，矩阵元和连续态积分便可在同一套无量纲变量下作尺度估计。

### 库仑单位下的矩阵元

俄歇过程中，一个电子跃迁填补内层空穴，另一个电子进入连续态。以 $\Psi_i,\Psi_f$ 表示参与跃迁的两电子初态和末态，适当地作反对称化，矩阵元为

$$
M_{fi}=\int \Psi_f^*(\mathbf r_1,\mathbf r_2)
\frac{e^2}{r_{12}}\Psi_i(\mathbf r_1,\mathbf r_2)\,
\mathrm d^3r_1\,\mathrm d^3r_2.
$$

沿用库仑势写作 $Ze^2/r$ 的单位约定，取长度和能量单位

$$
a_Z=\frac{\hbar^2}{mZe^2},\qquad
\mathcal E_Z=\frac{Z^2me^4}{\hbar^2}.
$$

令 $\mathbf r_i=a_Z\mathbf x_i$，$x_{12}=|\mathbf x_1-\mathbf x_2|$，则电子间相互作用化为

$$
\frac{e^2/r_{12}}{\mathcal E_Z}=\frac1{Zx_{12}}.
$$

在非相对论的大 $Z$ 近似中，对固定内层跃迁，忽略参与重叠区域内其余电子的屏蔽。在 $\mathbf x_i$ 坐标下，束缚轨道和逸出电子在该区域的连续态波函数首阶都由同一个无量纲类氢问题给出。对在库仑单位下归一化的态，因而有 $\widetilde M_{fi}=M_{fi}/\mathcal E_Z\propto Z^{-1}$。

### 连续态积分与物理宽度

可先在按 $a_Z$ 缩放的盒子里归一化连续态，再取连续极限。写 $E_i=\mathcal E_Z\epsilon_i$、$E_f=\mathcal E_Z\epsilon_f$，能量宽度等于衰变率乘以 $\hbar$。费米黄金法则给出

$$
\Gamma_{\mathrm A}
=2\pi\sum_f |M_{fi}|^2\delta(E_f-E_i)
=2\pi\mathcal E_Z\sum_f
|\widetilde M_{fi}|^2\,\delta(\epsilon_f-\epsilon_i).
$$

对固定的开放通道，若逸出电子在库仑单位下的能量趋于非零值，且首阶矩阵元非零，无量纲连续态积分在首阶不再带入 $Z$ 的幂次。于是

$$
\frac{\Gamma_{\mathrm A}}{\mathcal E_Z}\propto Z^{-2},
\qquad
\boxed{\Gamma_{\mathrm A}\propto Z^0.}
$$

也就是说，在这一级类氢近似中，固定谱项的俄歇宽度以通常能量单位计趋于与 $Z$ 无关的值。若通道在这一近似中恰处于阈值，或首阶矩阵元为零，则须保留决定通道能量或矩阵元的更高阶项，才能判断该通道的宽度。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The Auger transition probability is proportional to the square of a matrix element of the form

$$
M = \iint \psi_ {1} ^ {\prime} \cdot \psi_ {2} ^ {\prime} \cdot V \psi_ {1} \psi_ {2} d V _ {1} d V _ {2},
$$

where $\psi_{1},\psi_{2}$ and $\psi_{1}^{\prime},\psi_{2}^{\prime}$ are the initial and final wave functions of the two electrons involved in the transition, and $V = e^{2} / r_{12}$ is their interaction energy. When $Z$ is sufficiently large, the wave functions of the inner electrons may be regarded as hydrogen-like and the screening of the field of the nucleus by other electrons may be neglected (the wave function of the ioniza

tion electron is also hydrogen-like in the region within the atom which is of importance in the integral M). If we carry out the calculations and all quantities are expressed in Coulomb units (with the constant $\alpha = Ze^{2}$ ; see §36), then the only quantity in the integral M which depends on Z is $V = 1/Zr_{12}$ , so that $M \sim 1/Z$ . The transition probability, and therefore the Auger width $\Delta E$ of the level, are proportional to $1/Z^{2}$ . On returning to ordinary units (the Coulomb unit of energy being $Z^{2}mA^{4}h^{5}$ ), we find that $\Delta E$ is independent of Z.

[Source: Quantum Mechanics, §74, Problem 1, English PDF pp. 294–295.]

---
