## 题面

> [中文第 6 卷 · §67 · 第 1 题 · 原书 PDF 第 311 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s67-problems.tex) / [英文第 6 卷 · §67 · 第 1 题 · 原书 PDF 第 275 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s67-problems.tex)

声音在重力场中的等温大气里传播。求声振幅随高度的变化。

## 解答

### 解题思路

沿一束声线追踪声功率，声振幅的变化由声线管的截面积和空气密度共同决定。先用静力平衡求密度随高度的变化，再把它代入声功率守恒式。

### 等温大气的密度分布

设大气为组分固定的理想气体，温度 $T$ 和重力加速度 $g$ 均为常量，$z$ 轴竖直向上。以 $\mu$ 表示气体摩尔质量、$R$ 表示气体常量。背景压强 $p_0$ 和密度 $\rho_0$ 满足

$$
p_0=\frac{RT}{\mu}\rho_0,\qquad
\frac{\mathrm dp_0}{\mathrm dz}=-\rho_0g.
$$

积分得

$$
\rho_0(z)=\rho_0(z_*)\exp\left(-\frac{z-z_*}{H}\right),
\qquad H=\frac{RT}{\mu g}.
$$

这里 $z_*$ 是参考高度，$H$ 是密度标高。绝热声速 $c=\sqrt{\gamma RT/\mu}$ 为常量，所以在几何声学近似下，声线是直线。

### 速度振幅随高度的变化

设波长远小于 $H$，忽略耗散和反射。声线管的横截面积记为 $A$，声波的质点速度扰动记为 $v'$。沿管传播的平均声功率为 $A c\rho_0\overline{(v')^2}$，它沿管守恒。若速度振幅为 $v_{\mathrm a}$，则

$$
v_{\mathrm a}\propto \frac{1}{\sqrt{A\rho_0}}.
$$

在题解采用的点声源几何下，固定立体角内的声线管有 $A\propto r^2$，其中 $r$ 是到声源的距离。于是沿同一条声线，在参考点 $(r_*,z_*)$ 和观测点 $(r,z)$ 之间，

$$
\boxed{
\frac{v_{\mathrm a}(r,z)}{v_{\mathrm a}(r_*,z_*)}
=\frac{r_*}{r}\exp\left(\frac{\mu g(z-z_*)}{2RT}\right).
}
$$

其中 $r_*/r$ 来自几何扩散，指数因子来自空气密度下降。若为截面积恒定的平行声束，只保留指数因子。若用声压振幅表征波幅，则由 $p_{\mathrm a}=\rho_0 c\,v_{\mathrm a}$，点声源情形下有 $p_{\mathrm a}\propto r^{-1}\exp[-z/(2H)]$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In an isothermal atmosphere (regarded as a perfect gas) the velocity of sound is constant. The energy flux density evidently decreases along a ray in inverse proportion to the square of the distance r from the source: $c\rho v^{2} \propto 1/r^{2}$ . Hence it follows that the amplitude of the velocity fluctuations in the sound wave varies along a ray inversely as $r \sqrt{\rho}$ ; according to the barometric formula, $\rho \propto \exp(-\mu qz/RT)$ , where z is the altitude, $\mu$ the molecular weight of the gas and R the gas constant.

---
