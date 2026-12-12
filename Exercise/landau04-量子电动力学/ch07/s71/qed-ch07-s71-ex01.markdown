## 题面

> [中文第 4 卷 · §71 · 第 1 题 · 原书 PDF 第 299 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s71-problems.tex) / [英文第 4 卷 · §71 · 第 1 题 · 原书 PDF 第 296 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s71-problems.tex)

由幺正性条件，求核子光生 $\pi$ 介子反应 $\gamma+N\to\pi+N$ 的分波振幅与 $\pi N$ 弹性散射 $\pi+N\to\pi+N$ 的相移之间的关系。注意，$\pi N$ 散射由强相互作用产生，光生反应和 $\gamma N$ 散射由电磁相互作用产生。

## 解答

### 解题思路

光生振幅是一阶电磁量，因此只需展开 $SS^\dagger=I$ 的光子道与强作用道之间的非对角块。时间反演把逆反应振幅与光生振幅联系起来，弹性分波的 $S$ 矩阵元就给出了光生振幅与其复共轭之比。

### 电荷阶数与分波幺正性

固定总角动量 $J$，用 $S_{ab}$ 表示从通道 $b$ 到通道 $a$ 的分波矩阵块，其中 $\pi$ 和 $\gamma$ 分别代表 $\pi N$ 和 $\gamma N$，矩阵指标包含相应的自旋态。光生反应需要一个电磁顶点，康普顿散射需要两个，因此

$$
S_{\pi\gamma}=O(e),\qquad S_{\gamma\pi}=O(e),
\qquad S_{\gamma\gamma}=I_\gamma+O(e^2).
$$

这里与单位矩阵相差 $O(e^2)$ 的是 $S_{\gamma\gamma}$。中文材料该处重复写成了 $S_{\pi\gamma}$，这与光生反应的电荷阶数以及两个矩阵块的含义均不相符。

先取强作用处于弹性区的情形，即在所选量子数下没有其他开启的强作用末态。于是 $SS^\dagger=I$ 的 $\pi\gamma$ 块和 $\pi\pi$ 块分别给出

$$
S_{\pi\gamma}S_{\gamma\gamma}^\dagger+
S_{\pi\pi}S_{\gamma\pi}^\dagger=0,
\qquad
S_{\pi\gamma}S_{\pi\gamma}^\dagger+
S_{\pi\pi}S_{\pi\pi}^\dagger=I_\pi.
$$

第一式保留到 $O(e)$，第二式取强作用的 $O(1)$ 部分，得到

$$
S_{\pi\gamma}+S_{\pi\pi}S_{\gamma\pi}^\dagger=0,
\qquad S_{\pi\pi}S_{\pi\pi}^\dagger=I_\pi.
$$

### 弹性相移如何进入光生振幅

取满足时间反演互易关系的分波态相位约定，则 $S_{\gamma\pi}=S_{\pi\gamma}^{\mathsf T}$，所以 $S_{\gamma\pi}^\dagger=S_{\pi\gamma}^*$。对于自旋为零的 $\pi$ 介子和自旋为 $1/2$ 的核子，固定 $J$ 后的两个可能轨道角动量具有相反宇称。取确定宇称以及所需的其他守恒量子数，弹性分波的矩阵元可写成 $e^{2i\delta_a}$，其中 $\delta_a$ 是该分波的强作用弹性相移。

对任一光子初态 $b$ 和上述末态 $a$，一阶幺正性条件成为

$$
(S_{\pi\gamma})_{ab}
+e^{2i\delta_a}(S_{\pi\gamma})_{ab}^*=0.
$$

因此 $e^{-i\delta_a}(S_{\pi\gamma})_{ab}$ 是纯虚数，可写为

$$
(S_{\pi\gamma})_{ab}=i e^{i\delta_a}R_{ab},
\qquad R_{ab}\in\mathbb R.
$$

若用 $S=I+2iT$ 定义分波振幅，则 $T_{\pi\gamma,ab}=\tfrac12 e^{i\delta_a}R_{ab}$，而弹性振幅为 $T_{\pi\pi,a}=e^{i\delta_a}\sin\delta_a$。所以**非零光生分波振幅的相位等于相应的强作用弹性相移，模 $\pi$**。若直接把非对角 $S$ 矩阵元称为振幅，其相位还要加上 $\pi/2$。有其他强作用通道开启时，幺正性约束的是各道光生振幅的组合，单个 $\pi N$ 弹性矩阵元一般不足以确定光生相位。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the partial amplitudes be denoted by

$$
\langle \pi N | S | \gamma N \rangle = S _ {\pi \gamma}, \quad \langle \gamma N | S | \gamma N \rangle = S _ {\gamma \gamma}, \quad \langle \pi N | S | \pi N \rangle = S _ {\pi \pi},
$$

the suffix $J$ and the helicity suffixes being omitted. Photoproduction is a first-order process with respect to the charge $e$ , and $\gamma N$ scattering a second-order process; hence $S_{\pi \gamma} \sim e$ , $S_{\gamma \gamma} - 1 \sim e^2$ . The amplitude $S_{\pi \pi}$ is not small. The conditions (71.1) give, as far as terms in $e$ ,

$$
S _ {\pi \gamma} S _ {\gamma \gamma} ^ {*} + S _ {\pi \pi} S _ {\gamma \pi} ^ {*} \approx S _ {\pi \gamma} + S _ {\pi \pi} S _ {\gamma \pi} ^ {*} = 0,\tag{1}
$$

$$
S _ {\pi \gamma} S _ {\pi \gamma} ^ {*} + S _ {\pi \pi} S _ {\pi \pi} ^ {*} \approx S _ {\pi \pi} S _ {\pi \pi} ^ {*} = 1;\tag{2}
$$

on the right-hand side of (2), 1 denotes a unit matrix in the spin variables. Because of $T$ invariance the matrix $S_{\pi \pi}$ is symmetric, and $S_{\gamma \pi} = S_{\pi \gamma}$ . Let us take the matrix $S_{\pi \pi}$ in diagonal form, i.e. with respect to pion states having definite parities; then it follows from (2) that the diagonal elements have the form $e^{2i\delta_{\pi}}$ with various constants $\delta_{\pi}$ . Then (1) gives for each element of the matrix $S_{\pi \gamma}$

$$
S _ {\pi \gamma} / S _ {\pi \gamma} ^ {*} = - e ^ {2 i \delta_ {\pi}},
$$

whence

$$
S _ {\pi \gamma} = \pm | S _ {\pi \gamma} | i e ^ {i \delta_ {\pi}}.
$$

Thus the phase of the partial amplitude for photoproduction (in a state having a definite parity) is determined by the phase of elastic $\pi N$ scattering.

---
