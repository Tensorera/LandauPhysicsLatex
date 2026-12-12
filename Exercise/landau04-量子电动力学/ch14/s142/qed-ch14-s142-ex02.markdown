## 题面

> [中文第 4 卷 · §142 · 第 2 题 · 原书 PDF 第 636 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch14-ex-s142-problems.tex) / [英文第 4 卷 · §142 · 第 2 题 · 原书 PDF 第 656 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch14-ex-s142-problems.tex)

对电 $l$ 极核跃迁（$El$，$l\geq1$），求核激发能 $\omega$ 引起 $K$ 壳层内转换的概率及其与同一跃迁的单光子发射概率之比。沿用第 1 题的近似，忽略核反冲、电子束缚能及核库仑场对出射电子波函数的影响。核电荷较小，激发能足以采用这些近似，同时 $1/\omega$ 远大于核尺寸。对转换过程也取出射电子动量满足长波条件 $kR\ll1$。采用 $\hbar=c=1$ 的高斯单位制。

## 解答

### 解题思路

电多极跃迁的电荷密度分量也能通过虚光子引起内转换。先用电流守恒把电荷分量和横向电流写成同一个电多极矩的函数，再与只含横向电流的辐射率相除。

### 求长波极限的电多极跃迁流

令 $\mathbf k=k\hat{\mathbf k}$ 为传给电子的动量，其中 $k=\sqrt{\omega(\omega+2m)}$。考虑电 $l$ 极中磁量子数为 $\mu$ 的一个分量。其电荷密度傅里叶分量的首项可写成

$$
\rho(\mathbf k)=C k^l Y_{l\mu}(\hat{\mathbf k}),\qquad
\int |Y_{l\mu}|^2\,\mathrm d\Omega=1,
$$

其中 $C$ 含有核电多极矩。空间流的领先项具有轨道阶数 $l-1$，因为空间流本身是矢量，耦合到总角动量 $l$ 的电型分量允许的轨道阶数为 $l-1$ 和 $l+1$。领先项因此正比于 $\nabla_{\mathbf k}(k^lY_{l\mu})$。以 $\mathbf k\cdot\mathbf J=\omega\rho$ 固定其系数，有

$$
\mathbf J(\mathbf k)=\frac{\omega C}{l}\nabla_{\mathbf k}
\left(k^lY_{l\mu}(\hat{\mathbf k})\right).
$$

将梯度拆成径向与角向两部分，得到

$$
J_L=\omega C k^{l-1}Y_{l\mu},\qquad
\mathbf J_T=\frac{\omega C}{l}k^{l-1}\nabla_\Omega Y_{l\mu}.
$$

球谐函数满足 $\int|\nabla_\Omega Y_{l\mu}|^2\,\mathrm d\Omega=l(l+1)$，所以

$$
\int|\rho|^2\,\mathrm d\Omega=|C|^2 k^{2l},\qquad
\int|\mathbf J_T|^2\,\mathrm d\Omega
=|C|^2\omega^2 k^{2l-2}\frac{l+1}{l}.
$$

### 计算内转换系数

第 1 题的虚光子交换结果表明，转换率中的角积分为

$$
\int\left(|\mathbf J_T|^2+\frac{4m^2}{k^2}|\rho|^2\right)\mathrm d\Omega
=|C|^2\omega^2 k^{2l-2}\frac{l+1}{l}
\left(1+\frac{4l}{l+1}\frac{m^2}{\omega^2}\right).
$$

实光子发射率只取横向电流，并在 $k=\omega$ 处计算。两率相除时，$C$ 消去。代入 $K$ 电子的核处密度 $|\psi_K(0)|^2=(Z\alpha m)^3/\pi$，包括满壳层的两个电子，得到

$$
\begin{aligned}
\frac{w_{\mathrm{conv}}}{w_\gamma}
&=\frac{2\pi\alpha|\psi_K(0)|^2 k}{m^2\omega^2}
\left(\frac{k}{\omega}\right)^{2l-2}
\left(1+\frac{4l}{l+1}\frac{m^2}{\omega^2}\right)\\
&=\boxed{2\alpha(Z\alpha)^3\frac{m}{\omega}
\left(1+\frac{4l}{l+1}\frac{m^2}{\omega^2}\right)
\left(1+\frac{2m}{\omega}\right)^{l-1/2}.}
\end{aligned}
$$

所给中文式把 $l-1/2$ 次幂加在了含 $m^2/\omega^2$ 的括号上，所给英文式则少了 $m/\omega$，并将该括号中 $m^2/\omega^2$ 的系数写成 $l/(l+1)$。推导中，$l-1/2$ 次幂来自电子相空间的一个 $k$ 和电多极横向流平方中的 $k^{2l-2}$。含 $m^2/\omega^2$ 的括号来自电荷分量对自旋求和结果的贡献。按上式求得转换系数后，乘以 $w_\gamma$ 即为转换率。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. By the same method, with the transition current given by (142.7) and (142.8), we obtain

$$
\frac {w _ {\text { conv }}}{w _ {\gamma}} = 2 \alpha (Z \alpha) ^ {3} \left(1 + \frac {l}{l + 1} \frac {m ^ {2}}{\omega^ {2}}\right) \left(1 + \frac {2 m}{\omega}\right) ^ {l - \frac {1}{2}}.
$$

---
