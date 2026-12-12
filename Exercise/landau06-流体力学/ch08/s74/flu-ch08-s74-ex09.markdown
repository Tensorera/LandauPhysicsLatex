## 题面

> [中文第 6 卷 · §74 · 第 9 题 · 原书 PDF 第 341 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex) / [英文第 6 卷 · §74 · 第 9 题 · 原书 PDF 第 300 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex)

一块静止平板的表面温度以角频率 $\omega$ 作小幅周期性变化。设 $\omega\ll c^2/\chi$，其中 $c$ 为流体中的声速，$\chi$ 为流体的热扩散率。求该平板每单位表面积向相邻流体辐射的平均声功率。

## 解答

### 解题思路

温度扰动只深入一层远薄于声波波长的流体，其中的周期性热膨胀会把流体推向外侧。把连续性方程从静止板面积分到热层外缘，就能得到向外 propagating 的平面声波所需的速度振幅。

### 热扩散层产生的速度

令 $x$ 从板面沿流体一侧的法线量起，板面温度扰动为 $T_0'\mathrm e^{-\mathrm i\omega t}$，其中 $T_0'$ 为复振幅。热扩散方程 $\partial_tT'=\chi\partial_x^2T'$ 的衰减解为
$$
T'(x,t)=T_0'\mathrm e^{-\mathrm i\omega t}\mathrm e^{-qx},
\qquad
q=(1-\mathrm i)\sqrt{\frac{\omega}{2\chi}}.
$$
$\chi$ 的量纲为长度平方除以时间，因此这里的“热导率”应理解为热扩散率。指数中的 $x$ 乘在 $q$ 上，由此 $qx$ 无量纲。

热层厚度的量级为 $\delta\sim\sqrt{\chi/\omega}$。题设给出 $\omega\delta/c\ll1$，热层在声学尺度上很薄。计算该层额外产生的体积膨胀时，取定压密度变化 $\rho'_{\mathrm{th}}=-\rho\beta T'$，其中 $\beta=-\rho^{-1}(\partial\rho/\partial T)_p$ 为定压体膨胀系数。线性连续性方程在热层内给出主阶速度梯度
$$
\frac{\partial v}{\partial x}
=-\frac{1}{\rho}\frac{\partial\rho'_{\mathrm{th}}}{\partial t}
=-\mathrm i\omega\beta T'.
$$
在板面 $v(0,t)=0$。积分至 $\delta\ll x\ll c/\omega$ 的区域，温度扰动已指数衰减，可把积分上限延至无穷大，得到
$$
v_{\mathrm{out}}(t)
=-\frac{\mathrm i\omega\beta}{q}T_0'\mathrm e^{-\mathrm i\omega t}
=\frac{1-\mathrm i}{\sqrt{2}}\,
\beta\sqrt{\omega\chi}\,T_0'\mathrm e^{-\mathrm i\omega t}.
$$

### 平面声波的功率

这个速度为外部出射平面波提供边界振幅。以 $\rho$ 表示流体的平衡密度，周期平均声功率除以板面面积为
$$
I=\frac{\rho c}{2}|V_{\mathrm{out}}|^2
=\frac12\rho c\,\beta^2\omega\chi|T_0'|^2.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the variable part of the temperature of the surface be $T'_{0}e^{-i\omega t}$ . These temperature oscillations cause a damped thermal wave (52.15) in the fluid:

$$
T ^ {\prime} = T _ {0} ^ {\prime} e ^ {- i \omega t} e ^ {- (1 - i) \sqrt {(\omega / 2 \chi) x}},
$$

and the fluid density therefore oscillates also: $\rho' = (\partial \rho / \partial T)_p T' = -\rho \beta T'$ , where $\beta$ is the coefficient of thermal expansion. This, in turn, results in the occurrence of a motion determined by the equation of continuity: $\rho \partial v / \partial x = -\partial \rho' / \partial t = -i\omega \rho \beta T'$ . At the solid surface the velocity $v_x = v = 0$ , and far from the surface it tends to the limit

$$
v = - i \omega \beta \int_ {0} ^ {\infty} T ^ {\prime} d x = \frac {1 - i}{\sqrt {2}} \beta \sqrt {(\omega \chi)} T _ {0} ^ {\prime} e ^ {- i \omega t}.
$$

This value is reached at distances $\sim\sqrt{(\chi/\omega)}$ , which are small compared with $c/\omega$ , and we thus have a boundary condition on the resulting sound wave. Hence we find the intensity per unit area of the surface to be $I=\frac{1}{2}c\rho\beta^{2}\omega\chi|T^{\prime}_{0}|^{2}$ .

---
