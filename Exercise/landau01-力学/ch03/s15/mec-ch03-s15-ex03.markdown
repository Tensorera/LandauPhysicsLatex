## 题面

> [中文第 1 卷 · §15 · 第 3 题 · 原书 PDF 第 53 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch03-ex-s15-problems.tex) / [英文第 1 卷 · §15 · 第 3 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch03-ex-s15-problems.tex)

在吸引势 $U=-\alpha/r$ 上加一个小修正 $\delta U(r)$。有限运动的轨道一般会发生进动，每经过一次从近心点到远心点再回到近心点的径向周期，近心点方向改变一个小角度 $\delta\varphi$。求下列两种修正造成的一阶角位移。

a) $\delta U=\beta/r^2$。

b) $\delta U=\gamma/r^3$。

## 解答

### 解题思路

先将一周期的方位角写成径向作用积分对角动量的导数。作用积分的被积函数在转折点为零，因此求一阶修正时，转折点的移动不会额外贡献端点项。

### 建立一阶进动公式

设质点质量为 $m$，取角动量大小 $M>0$，沿运动方向量取方位角。固定能量 $E$，考虑具有两个不同转折半径的非圆束缚轨道。外行段的径向动量是

$$
p_r=\sqrt{2m(E-U)-M^2/r^2}.
$$

由于 $\mathrm d\varphi/\mathrm dr=M/(r^2p_r)$，一整个径向周期的方位角增量为

$$
\Delta\varphi
=2\int_{r_{\min}}^{r_{\max}}\frac{M}{r^2p_r}\,\mathrm dr
=-2\frac{\partial}{\partial M}
\int_{r_{\min}}^{r_{\max}}p_r\,\mathrm dr.
$$

这里偏导保持 $E$ 与势能参数不变。给 $\delta U$ 乘上参数 $\lambda$ 后，$p_r^2=p_{r0}^2-2m\lambda\delta U$，其中 $p_{r0}$ 为未扰动的径向动量。所以在 $\lambda=0$ 处，$\partial p_r/\partial\lambda=-m\delta U/p_{r0}$。转折点处 $p_r=0$，端点项为零，一阶积分的 $1/p_{r0}$ 奇性可积。未扰动的角增量为 $2\pi$，于是

$$
\delta\varphi=
\frac{\partial}{\partial M}
\int_{r_{\min}^{(0)}}^{r_{\max}^{(0)}}
\frac{2m\,\delta U}{p_{r0}}\,\mathrm dr
=\frac{\partial}{\partial M}
\left(\frac{2m}{M}\int_0^\pi r^2\delta U\,\mathrm d\varphi\right).
$$

最后一步沿未扰动椭圆积分。以近心点为角度原点，其方程为 $1/r=(1+e\cos\varphi)/p$，其中 $e$ 是偏心率，$p=M^2/(m\alpha)$，$2p$ 为正焦弦长。

### a) 平方反比修正

此时 $r^2\delta U=\beta$，角积分等于 $\pi\beta$。因此

$$
\delta\varphi
=\frac{\partial}{\partial M}\frac{2\pi m\beta}{M}
=-\frac{2\pi m\beta}{M^2}
=-\frac{2\pi\beta}{\alpha p}.
$$

### b) 立方反比修正

此时 $r^2\delta U=\gamma/r$。由于 $\int_0^\pi\cos\varphi\,\mathrm d\varphi=0$，

$$
\int_0^\pi\frac{\gamma}{r}\,\mathrm d\varphi=\frac{\pi\gamma}{p},
\qquad
\delta\varphi
=\frac{\partial}{\partial M}\frac{2\pi\alpha\gamma m^2}{M^3}
=-\frac{6\pi\alpha\gamma m^2}{M^4}
=-\frac{6\pi\gamma}{\alpha p^2}.
$$

在两种情形中，修正系数为正时，径向周期内扫过的角度小于 $2\pi$，近心点逆运动方向进动。系数为负时，进动沿运动方向。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When $r$ varies from $r_{\mathrm{min}}$ to $r_{\mathrm{max}}$ and back, the angle $\phi$ varies by an amount (14.10), which we write as

$$
\Delta \phi = - 2 \frac {\partial}{\partial M} \int_ {r _ {\mathrm{min}}} ^ {r _ {\mathrm{max}}} \sqrt {\left[ 2 m (E - U) - \frac {M ^ {2}}{r ^ {2}} \right]} \mathrm{d} r,
$$

in order to avoid the occurrence of spurious divergences. We put $U = -\alpha/r + \delta U$ , and expand the integrand in powers of $\delta U$ ; the zero-order term in the expansion gives $2\pi$ , and the first-order term gives the required change $\delta\phi$ :

$$
\delta \phi = \frac {\partial}{\partial M} \int_ {r _ {\min}} ^ {r _ {\max}} \frac {2 m \delta U \mathrm{d} r}{\sqrt {\left[ 2 m \left(E + \frac {\alpha}{r}\right) - \frac {M ^ {2}}{r ^ {2}} \right]}} = \frac {\partial}{\partial M} \Big (\frac {2 m}{M} \int_ {0} ^ {\pi} r ^ {2} \delta U \mathrm{d} \phi \Big),\tag{1}
$$

where we have changed from the integration over r to one over $\phi$ , along the path of the “unperturbed” motion.

In case (a), the integration in (1) is trivial: $\delta \phi = -2\pi \beta m / M^2 = -2\pi \beta /\alpha p$ , where $2p$ (15.4) is the latus rectum of the unperturbed ellipse. In case (b) $r^2\delta U = \gamma /r$ and, with $1 / r_{\parallel}^{\mathrm{v}}$ given by (15.5), we have $\delta \phi = -6\pi \alpha \gamma m^2 /M^4 = -6\pi \gamma /\alpha p^2$ .

[Source: Mechanics, §15, Problem 3, English PDF p. 67.]

---
