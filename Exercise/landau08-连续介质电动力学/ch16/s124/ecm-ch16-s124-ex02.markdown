## 题面

> [中文第 8 卷 · §124 · 第 2 题 · 原书 PDF 第 560 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch16-ex-s124-problems.tex) / [英文第 8 卷 · §124 · 第 2 题 · 原书 PDF 第 457 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch16-ex-s124-problems.tex)

求半径为 $a$ 的球形晶体产生 X 射线衍射时，主极大周围衍射斑内的强度分布。与上一题一样，考察满足布拉格条件的某个倒格矢所对应的孤立衍射斑。

## 解答

### 解题思路

球的形状因子只依赖于出射波矢偏离主极大波矢的大小。把积分轴沿这个偏差矢量选取，就可以用球的横截面积把三维积分化成一维积分。

### 球的形状因子

设主极大波矢为 $\mathbf k'_0=\mathbf k+\mathbf b$，实际出射波矢为 $\mathbf k'$，并记 $\varkappa=|\mathbf k'-\mathbf k'_0|$。以球心为原点，沿 $\mathbf k'-\mathbf k'_0$ 取 $z$ 轴，高度 $z$ 处的截面积为 $\pi(a^2-z^2)$，所以

$$
F(\varkappa)
=\pi\int_{-a}^{a}(a^2-z^2)e^{-i\varkappa z}\,dz
=2\pi\int_0^a(a^2-z^2)\cos(\varkappa z)\,dz.
$$

分部积分时，$(a^2-z^2)\sin(\varkappa z)$ 在两端均为零。因此

$$
F(\varkappa)
=\frac{4\pi}{\varkappa}\int_0^a z\sin(\varkappa z)\,dz
=\frac{4\pi}{\varkappa^3}
\bigl[\sin(\varkappa a)-\varkappa a\cos(\varkappa a)\bigr].
$$

### 微分截面与角分布

记 $n_{\mathbf b}$ 为电子数密度的傅里叶系数，$\vartheta$ 为散射角，$r_e=e^2/(mc^2)$ 为高斯单位制下的经典电子半径。用非偏振 X 射线的汤姆孙散射因子乘以 $|n_{\mathbf b}F|^2$，得到

$$
\boxed{
\frac{d\sigma}{d\Omega'}
=8\pi^2r_e^2(1+\cos^2\vartheta)|n_{\mathbf b}|^2
\frac{\bigl[\sin(\varkappa a)-\varkappa a\cos(\varkappa a)\bigr]^2}
{\varkappa^6}
}.
$$

若实际出射方向与主极大方向夹角为 $\psi$，由两条出射波矢的模均为 $k$ 可知 $\varkappa=2k\sin(\psi/2)\simeq k\psi$。在窄斑内将偏振因子取为斑心处的值，归一化角分布就是

$$
\left[\frac{3(\sin x-x\cos x)}{x^3}\right]^2,
\qquad x=2ka\sin\frac{\psi}{2}.
$$

由于 $\sin x-x\cos x=x^3/3+O(x^5)$，斑心处 $F(0)=4\pi a^3/3$，恰等于球的体积。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We again put $\mathbf{x} = \mathbf{k}' - \mathbf{k}_0'$ , and take the $z$ -axis in the direction of $\mathbf{x}$ , with the origin at the centre of the sphere. Then

$$
\begin{array}{c} \int \exp (- i \kappa z) \mathrm{d} V = \int_ {- a} ^ {a} \pi (a ^ {2} - z ^ {2}) \exp (- i \kappa z) \mathrm{d} z \\ = \frac {4 \pi}{\kappa^ {3}} (\sin \kappa a - \kappa a \cos \kappa a). \end{array}
$$

Thus

$$
\mathrm{d} \sigma = 8 \pi^ {2} \left(\frac {e ^ {2}}{m c ^ {2}}\right) ^ {2} (1 + \cos^ {2} \vartheta) | n _ {\mathbf {b}} | ^ {2} \frac {1}{\kappa^ {6}} (\sin \kappa a - \kappa a \cos \kappa a) ^ {2} \mathrm{d} o ^ {\prime}.
$$

---
