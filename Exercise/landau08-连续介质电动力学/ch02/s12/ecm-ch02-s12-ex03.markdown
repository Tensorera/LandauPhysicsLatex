## 题面

> [中文第 8 卷 · §12 · 第 3 题 · 原书 PDF 第 87 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s12-problems.tex) / [英文第 8 卷 · §12 · 第 3 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s12-problems.tex)

均匀介电体的总体积保持不变。求施加电场时的电热效应。

## 解答

### 解题思路

总体积固定时，电致伸缩仍可能重新分配局部密度，但质量守恒使这部分变化对总熵的一阶贡献相消。计算电场二阶的电热效应时，可按无场均匀密度求局部熵变，再在物体内积分。

### 定体积下密度重分布的贡献

设物体质量为 $M$、固定总体积为 $V$，无场密度为 $\rho_0=M/V$。加场后的局部密度写成 $\rho_0+\delta\rho(\mathbf r)$。电致伸缩引起的 $\delta\rho$ 为场强的二阶量，且由质量守恒，

$$
\int_V\delta\rho\,dV=M-\rho_0V=0.
$$

记无场熵密度为 $s_0(\rho,T)$。在均匀温度 $T$ 下，将它对密度展开并积分，得到

$$
\int_V\bigl[s_0(\rho_0+\delta\rho,T)-s_0(\rho_0,T)\bigr]\,dV
=\left(\frac{\partial s_0}{\partial\rho}\right)_{\rho_0,T}
\int_V\delta\rho\,dV
+O\left(\int_V(\delta\rho)^2\,dV\right).
$$

线性项为零，剩余项从电场四阶开始。电场引起的熵密度项本身已是二阶，其中由 $\delta\rho$ 引起的系数修正也从四阶开始。因此二阶计算可采用均匀密度 $\rho_0$。

### 熵变和吸收的热量

在高斯单位制下，线性介电体以局部电场 $\mathbf E$ 为自变量的自由能密度含有电场项 $-\varepsilon(\rho,T)E^2/(8\pi)$，其中 $E=|\mathbf E|$。在固定 $\rho$ 和 $\mathbf E$ 时对温度求负导数，得到电场造成的熵密度变化

$$
\Delta s=\frac{E^2}{8\pi}
\left(\frac{\partial\varepsilon}{\partial T}\right)_\rho.
$$

对整个物体积分，等温、可逆加场时吸收的热量为

$$
\boxed{
Q=T\Delta S
=\frac{T}{8\pi}
\left(\frac{\partial\varepsilon}{\partial T}\right)_{\rho_0}
\int_V E^2(\mathbf r)\,dV.
}
$$

这里用的是物体内部的电场，它可以随位置变化。英文材料末式把偏导数的下标写成了 $p$，而熵式使用固定密度的导数。总体积和质量固定时，二阶推导给出固定密度的下标 $\rho$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Strictly speaking, when an external field is applied the density of the body changes (and ceases to be uniform), even if the total volume is kept constant. In calculating the change in the total entropy, however, we can ignore this and assume the density $\rho$ constant at every point.‡

According to (10.18) the total entropy of the body is

$$
\mathcal {S} = \mathcal {S} _ {0} (\rho , T) + \frac {1}{8 \pi} \left(\frac {\partial \varepsilon}{\partial T}\right) _ {\rho} \int E ^ {2} \mathrm{d} V,
$$

where the integration is over the volume of the body. The amount of heat absorbed is

$$
Q = \frac {T}{8 \pi} \left(\frac {\partial \varepsilon}{\partial T}\right) _ {p} \int E ^ {2} \mathrm{d} V.
$$

<!-- Source footnote, PDF p. 67 -->
$\ddagger$ The change in density $\delta\rho$ is of the second order with respect to the field ( $\propto E^{2}$ ), and the consequent change in the total entropy is of the fourth order; the term in the change of total entropy which is linear in $\delta\rho$ is $(\partial S_{0}/\partial\rho)\int\delta\rho\,dV$ , and the integral is zero because the total mass of the body is unaltered.

---
