## 题面

> [中文第 4 卷 · §81 · 第 1 题 · 原书 PDF 第 341 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex) / [英文第 4 卷 · §81 · 第 1 题 · 原书 PDF 第 340 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex)

求非相对论极限下两个极化电子的微分散射截面。末态自旋不作测量。并考察在同一近似下，正电子被电子散射的截面是否依赖入射粒子的极化。

## 解答

### 解题思路

非相对论最低阶的库仑相互作用不改变每条电子线上的自旋，但两个全同电子可以经直接和交换两种方式到达同一个末态。极化改变这两种末态自旋排列的重叠，因而只需计算交换干涉项中的自旋迹。

### 电子与电子的散射

取 $\hbar=c=1$。在质心系中，入射和出射电子的三动量模均为 $p$。设 $\theta$ 是第一条入射动量与被标为 $1'$ 的出射动量之间的夹角，记

$$
t=(p_1-p_1')^2=-2p^2(1-\cos\theta),\qquad
u=(p_1-p_2')^2=-2p^2(1+\cos\theta),
$$

其中 $p_i,p_i'$ 是四动量。非相对论最低阶只需保留电子电流的时间分量，其泡利自旋矩阵元正比于 $\chi'^\dagger\chi$。提去共同因子后，直接振幅和交换振幅在两粒子自旋空间中合成

$$
F=aI-bP,\qquad a=\frac1t,\qquad b=\frac1u,
\qquad P|\alpha,\beta\rangle=|\beta,\alpha\rangle.
$$

交换项的负号来自费米统计。设两入射电子独立制备，自旋密度矩阵为 $\rho_i=(I+\boldsymbol\sigma\cdot\boldsymbol\zeta_i)/2$，其中 $\boldsymbol\sigma$ 为泡利矩阵，$\boldsymbol\zeta_i$ 为极化矢量，$|\boldsymbol\zeta_i|\leq 1$。对两末态自旋求和，利用 $P^2=I$，得到自旋权重

$$
\begin{aligned}
W&=\operatorname{tr}\bigl[F(\rho_1\otimes\rho_2)F^\dagger\bigr]\\
&=a^2+b^2-2ab\,\operatorname{tr}\bigl[P(\rho_1\otimes\rho_2)\bigr]\\
&=a^2+b^2-ab(1+\boldsymbol\zeta_1\cdot\boldsymbol\zeta_2).
\end{aligned}
$$

最后一步使用 $\operatorname{tr}[P(A\otimes B)]=\operatorname{tr}(AB)$ 和 $\operatorname{tr}(\sigma_i\sigma_j)=2\delta_{ij}$。设 $\mathrm d\sigma_0$ 为相同末态计数约定下的非极化截面，其自旋权重是 $D=a^2+b^2-ab$。由

$$
\frac{ab}{D}=\frac{tu}{t^2+u^2-tu}
=\frac{\sin^2\theta}{1+3\cos^2\theta}
$$

得到

$$
\boxed{\mathrm d\sigma=\mathrm d\sigma_0
\left(1-\frac{\sin^2\theta}{1+3\cos^2\theta}\,
\boldsymbol\zeta_1\cdot\boldsymbol\zeta_2\right).}
$$

对完全极化的两束电子，$\boldsymbol\zeta_1\cdot\boldsymbol\zeta_2=\cos\alpha$，其中 $\alpha$ 是两极化方向的夹角。例如在 $\theta=\pi/2$ 时，$t=u$，平行自旋态满足 $P=+1$，直接和交换振幅恰好相消。

### 正电子与电子的散射

电子和正电子可以按电荷区分。最低阶库仑散射只含直接通道，电流的时间分量在各自的自旋空间中均正比于单位算符。标准表示下，静止电子和正电子旋量的大分量分别位于不同的两分量子空间，所以湮灭电流的时间分量在静止极限消失。其空间分量虽可非零，湮灭图的传播子分母却是 $s\simeq 4m^2$，而库仑图的分母 $t$ 为 $O(p^2)$。湮灭振幅相对库仑振幅至少低 $p^2/m^2$ 一阶。因此在所求的非相对论最低阶，$\mathrm d\sigma=\mathrm d\sigma_0$，与入射极化无关。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the non-relativistic case, the bispinor amplitudes in the standard representation have two components, and the density matrices are the two-rowed matrices (29.20). In the scattering amplitude (81.3), the only non-zero terms are those with $\mu = \nu = 0$ , which contain matrices $\gamma^{0}$ that are diagonal (in the standard representation). Instead of (81.4) we have

$$
\begin{array}{r l} \sum_ {\text {polar.}} | M _ {f i} | ^ {2} & = 1 6 \pi^ {2} e ^ {4} \cdot 4 m ^ {4} \left\{\left(\frac {1}{t ^ {2}} + \frac {1}{u ^ {2}}\right) \operatorname{tr} (1 + \boldsymbol {\sigma} \cdot \zeta_ {1}) \operatorname{tr} (1 + \boldsymbol {\sigma} \cdot \zeta_ {2}) - \frac {2}{t u} \operatorname{tr} (1 + \boldsymbol {\sigma} \cdot \zeta_ {1}) (1 + \boldsymbol {\sigma} \cdot \zeta_ {2}) \right\} \\ & = 1 6 \pi^ {2} e ^ {4} \cdot 4 m ^ {4} \cdot 4 \left[ \frac {1}{t ^ {2}} + \frac {1}{u ^ {2}} - \frac {1}{t u} (1 + \zeta_ {1} \cdot \zeta_ {2}) \right], \end{array}
$$

the summation being over the polarizations of the final electrons. Hence the scattering cross-section is

$$
d \sigma = d \sigma_ {0} \left(1 - \frac {\sin^ {2} \theta}{1 + 3 \cos^ {2} \theta} \zeta_ {1} \cdot \zeta_ {2}\right),
$$

where $\theta$ is the scattering angle in the centre-of-mass system and $d\sigma_{0}$ the scattering cross-section (81.9) for unpolarized particles. For completely polarized electrons, this formula is the same as the result in

QM, §137, Problem, with $|\zeta_1| = |\zeta_2| = 1$ , $\zeta_1 \cdot \zeta_2 = \cos \alpha$ , where $\alpha$ is the angle between the directions of polarization of the electrons.

For the scattering of positrons by electrons, there is no dependence on the polarization in this approximation $d\sigma = d\sigma_{0}$ ; this is easily seen by noticing that, in the non-relativistic limit, different pairs of components are non-zero in the electron and positron amplitudes $u_{p}$ and $u_{-p}$ .

---
