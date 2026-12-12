## 题面

> [中文第 10 卷 · §15 · 第 6 题 · 原书 PDF 第 70 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex) / [英文第 10 卷 · §15 · 第 6 题 · 原书 PDF 第 72 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex)

沿用题 4 的完全适应条件，求单位面积上法向与切向速度所引起的力的线性系数 $\delta_0$ 和 $\theta_0$。取物体表面与远处气体的温度相同，均为 $T$，气体压强为 $P$，气体相对表面的速度远小于分子热速率。取 $k_{\mathrm B}=1$。

## 解答

### 解题思路

在壁面参考系中，力等于入射分子带来的动量流减去逸出分子带走的动量流。切向漂移给入射分子一个平均切向动量，法向漂移则还会改变撞壁分子数，进而改变逸出分子的反冲。

### 切向力系数

取 $x$ 轴垂直壁面并指向物体内部，取 $y$ 轴沿气体的切向速度，记气体漂移为 $\boldsymbol V=(V_x,V_y,0)$。按速度体积归一化的入射分布在 $v_x>0$ 上取值为

$$
f(\boldsymbol v)=n\left(\frac{m}{2\pi T}\right)^{3/2}
\exp\!\left[-\frac{m}{2T}
\big((v_x-V_x)^2+(v_y-V_y)^2+v_z^2\big)\right],
\qquad n=\frac{P}{T}.
$$

令 $V_x=0$。法向分布保持不变，分子通量为 $\nu_0=P/\sqrt{2\pi mT}$。由于 $v_y$ 的平均值为 $V_y$，入射切向动量通量为

$$
\int_{v_x>0} mv_yv_x f\,\mathrm d^3v=mV_y\nu_0.
$$

完全适应的逸出分子在壁面系中没有平均切向速度，故单位面积上 $F_y=m\nu_0V_y$，即

$$
\boxed{\theta_0=m\nu_0=P\sqrt{\frac{m}{2\pi T}}.}
$$

### 法向力系数

令 $V_y=0$，记无漂移分布为 $f_0$。保留 $V_x$ 的一阶项，入射分布为 $f=f_0+(mV_xv_x/T)f_0$。所需的两个半空间矩为

$$
\int_{v_x>0}v_x^2 f_0\,\mathrm d^3v=\frac{nT}{2m},
\qquad
\int_{v_x>0}v_x^3 f_0\,\mathrm d^3v=\frac{2T}{m}\nu_0.
$$

于是入射分子通量 $\nu$ 和入射法向动量通量 $\Pi_{\rm in}$ 分别为

$$
\nu=\nu_0+\frac{nV_x}{2},
\qquad
\Pi_{\rm in}
=\int_{v_x>0}mv_x^2 f\,\mathrm d^3v
=\frac{P}{2}+2m\nu_0V_x.
$$

逸出分子的分布须归一化到同一个粒子通量 $\nu$。它们每个平均带走的有符号法向动量为 $-\sqrt{\pi mT/2}$，故壁面受到的向内反冲为

$$
\nu\sqrt{\frac{\pi mT}{2}}
=\frac{P}{2}+\frac{\pi}{2}m\nu_0V_x.
$$

将入射动量与逸出反冲相加，再扣去平衡压强 $P$，得额外法向力 $F_x=\delta_0V_x$，其中

$$
\boxed{\delta_0
=P\sqrt{\frac{m}{2\pi T}}\left(2+\frac{\pi}{2}\right)
=\frac{4+\pi}{2}\theta_0.}
$$

英文材料末式第一种写法中的 $1/(2\pi)$ 与其同一式右端不一致。由逸出通量的修正项直接得到的因子是 $\pi/2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take coordinates in which the body is at rest and the gas moves with velocity V, the x-axis being normal to the surface and the xy-plane containing V. The distribution function in these coordinates is

$$
f = \text { constant } \times \exp \left\{- \frac {\epsilon_ {m}}{T} - \frac {m}{2 T} \left[ (v _ {x} - V _ {x}) ^ {2} + (v _ {y} - V _ {y}) ^ {2} + v _ {z} ^ {2} \right] \right\}.
$$

With complete accommodation, the reflected molecules have a distribution function with V=0: $\tau$ is assumed to be zero.

To calculate the tangential force $F_{y}$ , we put $V_{x} = 0$ . The total y-component of momentum contributed by molecules reaching the surface of the body is

$$
\int m v _ {y} v _ {x} f d \Gamma = m V _ {y} \int v _ {x} f d \Gamma = m V _ {y} v _ {x}
$$

the integration over $v_{x}$ being always from 0 to $\infty$ . The y-component of momentum carried away by these molecules is zero. Thus $F_{y} = m\nu V_{p}$ , and so

$$
\theta_ {0} = \nu m = P \vee (m / 2 \pi T).
$$

Now let $V_{x} \neq 0, V_{y} = 0$ . As far as the first order in $V_{x}$ we have

$$
f = f _ {0} + V _ {x} (m v _ {x} / T) f _ {0},
$$

<!-- Source PDF p. 73 -->

where $f_{0}$ is the distribution function with V = 0. The number of molecules colliding with unit area of the surface per unit time is

$$
\nu = \int f v _ {s} d \Gamma = \frac {P}{\sqrt {(2 \pi m T)}} + \frac {P V _ {s}}{2 T}.
$$

The x-component of momentum contributed by these molecules is

$$
\int m v _ {x} ^ {2} f d \Gamma = \frac {1}{2} P + P V _ {x} \sqrt {(2 m / \pi T)}.
$$

The molecules reflected from the bounding surface have the distribution function with $V_{\mathrm{t}} = 0$ , normalized so that the integral $f f v_{\mathrm{t}} d\Gamma$ is equal to the number $\nu$ of incident molecules determined above. The $x$ -component of momentum carried away by these molecules is

$$
- \frac {1}{2} \nu \sqrt {(2 \pi m T)} = - \frac {1}{2} P - \frac {1}{2} P V _ {x} \sqrt {(\pi m / 2 T)}.
$$

The normal force additional to the pressure is $F_{s} = \delta_{0} V_{s}$ , where

$$
\delta_ {0} = P \sqrt {\frac {m}{2 \pi T}} (2 + \frac {1}{2 \pi}) = \frac {1}{2} \theta_ {0} (4 + \pi).
$$

---
