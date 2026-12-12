## 题面

> [中文第 4 卷 · §81 · 第 3 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex) / [英文第 4 卷 · §81 · 第 3 题 · 原书 PDF 第 341 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex)

在非相对论极限下，一个完全极化的电子被非极化电子散射。求在质心系中，沿与入射束动量成角 $\theta$ 的方向出射的电子，其自旋沿入射极化方向的反向测得的概率。另一个出射电子的自旋不作测量。

## 解答

### 解题思路

以入射束的极化方向为量子化轴。直接振幅把束流自旋送到被测方向，只有交换振幅能把靶中与束流自旋相反的分量送到该方向。将反转截面除以同角度下对两种末态自旋求和的截面，即得所求概率。

### 自旋选择截面与反转概率

设初始密度矩阵为 $\rho_1=(I+\boldsymbol\sigma\cdot\boldsymbol\zeta_1)/2$、$\rho_2=I/2$，其中 $|\boldsymbol\zeta_1|=1$。非相对论自旋振幅为 $F=aI-bP$，$P$ 为自旋交换算符，$a=1/t$，$b=1/u$。在质心系中，$t=-2p^2(1-\cos\theta)$、$u=-2p^2(1+\cos\theta)$。

展开 $F(\rho_1\otimes I/2)F^\dagger$ 并对未测电子取偏迹。直接项给出 $a^2\rho_1$，交换项给出 $b^2 I/2$，两个干涉项各给出 $-ab\rho_1/2$，故

$$
\widetilde\rho_{1'}=(a^2-ab)\rho_1+b^2\frac I2,\qquad
\operatorname{tr}\widetilde\rho_{1'}=D=a^2+b^2-ab.
$$

设 $\mathrm d\sigma_0$ 为非极化且不选末态自旋的截面。由于上式的迹同样为 $D$，它也等于本题初态在该角度对末态自旋求和的截面。沿单位矢量 $\boldsymbol\zeta_1'$ 选取末态自旋时，

$$
\mathrm d\sigma(\boldsymbol\zeta_1')
=\frac{\mathrm d\sigma_0}{2}
\left[1+\boldsymbol\zeta_1\cdot\boldsymbol\zeta_1'
\frac{a^2-ab}{D}\right],
\qquad
\frac{a^2-ab}{D}
=\frac{2\cos\theta(1+\cos\theta)}{1+3\cos^2\theta}.
$$

取 $\boldsymbol\zeta_1'=-\boldsymbol\zeta_1$，得到

$$
\boxed{
P_{\rm flip}(\theta)=
\frac{b^2}{2D}
=\frac{t^2}{2(t^2+u^2-tu)}
=\frac{(1-\cos\theta)^2}{2(1+3\cos^2\theta)}.
}
$$

分子中的 $b^2/2$ 对应交换散射和靶电子取反向自旋的初始概率 $1/2$。当 $\theta\to 0$ 时，反转概率趋于零。当 $\theta\to\pi$ 时，被测方向由交换振幅主导，反转概率趋于 $1/2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We similarly find the cross-section for given polarizations $\zeta_{1}$ and $\zeta_{1}^{\prime}$ :

$$
d \sigma = \frac {1}{2} d \sigma_ {0} \left[ 1 + \zeta_ {1} \cdot \zeta_ {1} ^ {\prime} \frac {2 \cos \theta (1 + \cos \theta)}{1 + 3 \cos^ {2} \theta} \right].
$$

Putting $\zeta_{1} \cdot \zeta_{1}' = -1$ , we then find the probability of reversal of the spin direction:

$$
\frac {d \sigma}{d \sigma_ {0}} = \frac {(1 - \cos \theta) ^ {2}}{2 (1 + 3 \cos^ {2} \theta)}.
$$

---
