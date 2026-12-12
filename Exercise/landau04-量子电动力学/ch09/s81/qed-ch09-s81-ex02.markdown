## 题面

> [中文第 4 卷 · §81 · 第 2 题 · 原书 PDF 第 341 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex) / [英文第 4 卷 · §81 · 第 2 题 · 原书 PDF 第 341 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex)

在非相对论极限下，求非极化电子束被极化电子靶散射时，沿指定方向出射的电子的极化。只测量该方向上一个出射电子的自旋，对另一个出射电子的自旋求和。$\theta$ 为质心系中所测出射动量与入射束动量的夹角。

## 解答

### 解题思路

极化由被测电子的约化自旋密度矩阵给出。先用直接减交换的振幅作用在两电子初态上，再对未观测电子取偏迹，就能看出靶极化以怎样的权重转移到所测方向。

### 约化密度矩阵与靶极化转移

设电子束和靶的初始密度矩阵分别为 $\rho_1=I/2$ 和 $\rho_2=(I+\boldsymbol\sigma\cdot\boldsymbol\zeta_2)/2$。在非相对论最低阶，自旋振幅为 $F=aI-bP$，其中 $P$ 交换两个自旋，$a=1/t$，$b=1/u$。在质心系中 $t=-2p^2(1-\cos\theta)$、$u=-2p^2(1+\cos\theta)$，$p$ 为电子的动量模。

观测出射态 $1'$，对 $2'$ 取偏迹。利用
$\operatorname{tr}_2[(A\otimes B)P]=AB$、
$\operatorname{tr}_2[P(A\otimes B)]=BA$ 和
$P(A\otimes B)P=B\otimes A$，得到未归一化的密度矩阵

$$
\begin{aligned}
\widetilde{\rho}_{1'}
&=\operatorname{tr}_2\bigl[F(\rho_1\otimes\rho_2)F^\dagger\bigr]\\
&=a^2\rho_1+b^2\rho_2-ab(\rho_1\rho_2+\rho_2\rho_1)\\
&=(a^2-ab)\frac I2+(b^2-ab)\rho_2.
\end{aligned}
$$

其迹为 $D=a^2+b^2-ab$，等于两入射电子均不极化时的自旋权重。因此，除以 $D$ 得到归一化的末态密度矩阵，$\boldsymbol\sigma$ 项的系数给出

$$
\boldsymbol\zeta_1^{(f)}
=\frac{b^2-ab}{D}\,\boldsymbol\zeta_2
=\frac{t(t-u)}{t^2+u^2-tu}\,\boldsymbol\zeta_2
=-\frac{2\cos\theta(1-\cos\theta)}{1+3\cos^2\theta}\,
\boldsymbol\zeta_2.
$$

若探测器选取沿单位矢量 $\boldsymbol\zeta_1'$ 的自旋，本征态的投影算符为 $(I+\boldsymbol\sigma\cdot\boldsymbol\zeta_1')/2$。相应的截面是

$$
\mathrm d\sigma(\boldsymbol\zeta_1')
=\frac{\mathrm d\sigma_0}{2}
\left[1-\boldsymbol\zeta_1'\cdot\boldsymbol\zeta_2\,
\frac{2\cos\theta(1-\cos\theta)}{1+3\cos^2\theta}\right],
$$

其中 $\mathrm d\sigma_0$ 为非极化且不选末态自旋的截面。向前散射的极限由直接项主导，所测电子保持束流的零极化。向后散射的极限由交换项主导，所测电子取得靶的极化。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We can calculate the scattering cross-section for given initial polarization $\zeta_{2}$ and detected final polarization $\zeta_{1}^{\prime}$ ; only the polarization of one final electron is detected. By the same method as in Problem 1, we find

$$
d \sigma = \frac {1}{2} d \sigma_ {0} \left[ 1 - \zeta_ {1} ^ {\prime} \cdot \zeta_ {2} \frac {2 \cos \theta (1 - \cos \theta)}{1 + 3 \cos^ {2} \theta} \right].
$$

The polarization vector of the scattered electron is therefore

$$
\zeta_ {1} ^ {(f)} = - \zeta_ {2} \frac {2 \cos \theta (1 - \cos \theta)}{1 + 3 \cos^ {2} \theta}.
$$

---
