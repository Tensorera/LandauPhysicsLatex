## 题面

> [中文第 10 卷 · §14 · 第 1 题 · 原书 PDF 第 62 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s14-problems.tex) / [英文第 10 卷 · §14 · 第 1 题 · 原书 PDF 第 63 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s14-problems.tex)

两个盛有同种气体的容器分别维持在温度 $T_1$ 和 $T_2$，由一根细长的圆管连通。由于热滑移，两容器之间建立起压强差，这称为热分子压强效应。求这个压强差。

## 解答

### 解题思路

热滑移推动近壁气体沿温度升高的方向流动，积累起来的压差则驱动反向的泊肃叶流。稳态时两个容器之间的净质量流率为零，用这个条件即可确定压强梯度。

### 速度分布与零净流条件

设圆管半径为 $R$，$x$ 从容器1指向容器2，$r$ 是到管轴的距离，$v(r)$ 为轴向速度。用 $\eta$ 表示剪切黏度，$\mu$ 表示热滑移系数，其定义为管壁处的切向气体速度 $v(R)=\mu\,dT/dx$。在长管、轻度稀薄和小梯度近似下，忽略端部效应，管内轴向动量方程为
$$
\eta\,\frac1r\frac{d}{dr}\left(r\frac{dv}{dr}\right)
=\frac{dP}{dx}.
$$
在轴上要求速度有限，积分得到 $dv/dr=(r/2\eta)\,dP/dx$。再用管壁条件确定积分常数，
$$
v(r)=-\frac{1}{4\eta}\frac{dP}{dx}(R^2-r^2)
+\mu\frac{dT}{dx}.
$$
设 $\rho$ 为该截面上的气体密度，则朝容器2的质量流率为
$$
Q=2\pi\rho\int_0^R v(r)r\,dr
=-\frac{\rho\pi R^4}{8\eta}\frac{dP}{dx}
+\rho\pi R^2\mu\frac{dT}{dx}.
$$
稳态下任一容器的质量保持不变，故 $Q=0$，即
$$
\frac{dP}{dx}=\frac{8\eta\mu}{R^2}\frac{dT}{dx}.
$$

### 压强差与管内回流

若管长为 $L$，沿管积分给出
$$
P_2-P_1=\frac{8}{R^2}\int_0^L\eta\mu\,\frac{dT}{dx}\,dx.
$$
当两端温差较小时，在共同的参考状态下取 $\eta$、$\mu$ 为常量，
$$
\boxed{P_2-P_1=\frac{8\eta\mu}{R^2}(T_2-T_1)}.
$$
当 $\mu>0$ 时，温度较高的一端压强较高。设 $\ell$ 为平均自由程，$v_{\rm th}$ 为典型热速率。利用 $\eta\sim\rho v_{\rm th}\ell$、$\mu\sim v_{\rm th}\ell/T$ 和 $P\sim\rho v_{\rm th}^2$，得到相对压差的量级
$$
\frac{|\delta P|}{P}\sim
\left(\frac{\ell}{R}\right)^2\frac{|\delta T|}{T}.
$$

将零净流时的压强梯度代回速度分布，
$$
v(r)=\mu\left(\frac{2r^2}{R^2}-1\right)\frac{dT}{dx}.
$$
速度在 $r=R/\sqrt2$ 处换向。靠壁的气体流向热端，靠轴的气体流向冷端，两部分的质量流率相抵。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The boundary condition at the surface of the tube for Poiseuille flow under the influence of the pressure and temperature gradients, with allowance for thermal slip, is $v = \mu \, dT/dx$ at r = R (where R is the tube radius and the x-axis is along the length of the tube). We find in the usual way (see FM, §17) the velocity distribution over the tube cross-section:

$$
e = - \frac {1}{4 \eta} \frac {d P}{d x} (R ^ {2} - r ^ {2}) + \mu \frac {d T}{d x}.
$$

The mass of gas flowing through a cross-section of the tube per unit time is

$$
Q = - \frac {\rho \pi R ^ {4}}{8 \eta} \frac {d P}{d x} + \rho \mu \pi R ^ {2} \frac {d T}{d x},\tag{1}
$$

where $\rho$ is the gas density. In mechanical equilibrium $Q = 0$ , whence

$$
\frac {d P}{d x} = \frac {8 \eta \mu}{R ^ {2}} \frac {d T}{d x}.
$$

Integration over the whole length of the tube gives the pressure difference:

$$
\mathrm{P} _ {2} - \mathrm{P} _ {1} = (8 \eta \mu / R ^ {2}) (T _ {2} - T _ {1})
$$

(if $T_{2} - T_{1}$ is fairly small, $\eta$ and $\mu$ may be taken as constants). An estimate of the order of magnitude of the effect by means of (14.13) and (8.11) gives

$$
\delta \mathrm{P} / \mathrm{P} \sim (l ^ {2} / R ^ {2}) \delta T / T.
$$

<!-- Source PDF p. 64 -->

The velocity distribution over the tube cross-section when Q = 0 is

$$
v = \mu \left(\frac {2 r ^ {2}}{R ^ {2}} - 1\right) \frac {d T}{d x}.
$$

The gas flows along the walls in the direction of the temperature gradient (v > 0), and near the axis of the tube it flows in the opposite direction (v < 0).

---
