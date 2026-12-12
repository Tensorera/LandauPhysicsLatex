## 题面

> [中文第 10 卷 · §15 · 第 11 题 · 原书 PDF 第 74 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex) / [英文第 10 卷 · §15 · 第 11 题 · 原书 PDF 第 75 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex)

一个半径为 $R$ 的薄圆盘沿盘面的法线以速度 $-\boldsymbol V$ 在气体中运动。圆盘半径远小于气体分子的平均自由程 $l$，即 $R\ll l$，且圆盘速率 $V$ 远大于原子的平均热速率 $v_T$。求圆盘后方对称轴上的气体数密度。图 4 中以盘心为原点，$z$ 轴沿 $\boldsymbol V$ 指向盘后。

## 解答

### 解题思路

在圆盘静止系中，未受扰动的气体以速度 $\boldsymbol V$ 流过圆盘。要找轴上一点的密度，可以沿分子速度反向追踪，判断哪些分子本可到达该点，却被圆盘挡住。

### 盘后的直达分子

设气体温度为 $T$，取 $k_{\mathrm B}=1$，原子质量为 $m$，远处数密度为 $N_0$。以速度体积元 $\mathrm d^3v$ 归一化，未受扰动的分布为

$$
f_0(\boldsymbol v)=\frac{N_0}{(2\pi u^2)^{3/2}}
\exp\!\left[-\frac{(v_z-V)^2+v_\perp^2}{2u^2}\right],
\qquad u=\sqrt{\frac{T}{m}}.
$$

在轴上取一点 $z>0$。若 $v_z>0$，沿轨迹回溯到盘面时，交点距盘心 $zv_\perp/v_z$。因此直达该点的分子必须满足 $v_\perp>Rv_z/z$。若 $v_z<0$，分子来自观察点的下游一侧，回溯时不穿过盘面。图 4 中被挡住的速度锥半角为 $\vartheta_0$，满足 $\tan\vartheta_0=R/z$。

先对横向速度积分。二维高斯分布中，$v_\perp$ 大于 $Rv_z/z$ 的比例为 $\exp[-R^2v_z^2/(2u^2z^2)]$。记 $c_0=\cos\vartheta_0$、$s_0=\sin\vartheta_0$，则

$$
\frac{N_{\mathrm{直}}(z)}{N_0}
=
\int_{-\infty}^{0}\frac{e^{-(w-V)^2/(2u^2)}}{\sqrt{2\pi}\,u}\,\mathrm dw
+
\int_{0}^{\infty}\frac{e^{-[(w-V)^2+(Rw/z)^2]/(2u^2)}}{\sqrt{2\pi}\,u}\,\mathrm dw.
$$

利用 $(w-V)^2+(Rw/z)^2=(w-c_0^2V)^2/c_0^2+V^2s_0^2$，可将两项都写成标准正态分布函数 $\Phi_{\mathrm G}(x)=(2\pi)^{-1/2}\int_{-\infty}^x e^{-y^2/2}\,\mathrm dy$：

$$
\frac{N_{\mathrm{直}}(z)}{N_0}
=
\Phi_{\mathrm G}(-V/u)
+c_0 e^{-V^2s_0^2/(2u^2)}\Phi_{\mathrm G}(Vc_0/u).
$$

### 高速极限与适用范围

当 $Vc_0\gg u$ 时，第二项中的 $\Phi_{\mathrm G}(Vc_0/u)$ 可取为 $1$，第一项也远小于第二项。在无碰撞近似下，若同时忽略盘后表面反射的分子，轴上的数密度为

$$
\boxed{
N(z)\simeq N_0\frac{z}{\sqrt{R^2+z^2}}
\exp\!\left[-\frac{mV^2}{2T}\frac{R^2}{R^2+z^2}\right]
}.
$$

近盘处 $c_0\simeq z/R$，所以高斯积分所需的条件是 $z\gg Ru/V$。盘后表面只能接收到漂移分布中 $v_z<0$ 的分子。这股入射通量正比于 $e^{-V^2/(2u^2)}$ 乘以代数因子。对于镜面反射或壁温与气温同量级的漫反射，当 $Vc_0\gg u$ 时，反射分子相对于直达分子可以忽略。再靠近盘面，两者都可能很少，但量级可以相当，完整密度取决于题面未指定的表面反射规律。沿轴远离圆盘时，无碰撞结果趋于 $N_0$，与遮挡角趋于零一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When $V \gg v_r$ , the particles reflected from the rear surface of the disc are unimportant (except for a narrow region near that surface; see below). The problem is a matter of the "shadow" of the disc in the incident flow. In coordinates for which the disc is at rest (and the gas is moving with velocity V), in the absence of the disc the distribution function would be

$$
f _ {0} (\mathbf {v}) = \frac {N _ {0}}{(2 \pi m T) ^ {1 / 2}} \exp \left\{- \frac {m (\mathbf {v} - \mathbf {V}) ^ {2}}{2 T} \right\}.
$$

In the presence of the disc, the number density of gas particles on the z-axis (Fig. 4) is

$$
N (z) = 2 \pi \int_ {0} ^ {\infty} \int_ {a _ {0}} ^ {\pi} f _ {0} (\mathbf {v}) p ^ {2} \sin \vartheta d \vartheta d p.
$$

where $\vartheta$ is the angle between $v$ and the $z$ -axis, and $\vartheta_0$ the angle subtended by the radius of the disc at the point of observation on the $z$ -axis ( $\tan \vartheta_0 = R / z$ ; particles with $\vartheta < \vartheta_0$ are cut off by the disc). Integration, with the condition $V \gg v_r$ , gives

$$
\begin{array}{l} N (z) = \frac {N _ {0}}{V} \left(\frac {m}{2 \pi T}\right) ^ {1 2} \int_ {0} ^ {z} \exp \left\{- \frac {m}{2 T} \left[ (v - V \cos \vartheta_ {0}) ^ {2} + V ^ {2} \sin^ {2} \theta_ {0} \right] \right\} v d v \\ \approx N _ {0} \cos \vartheta_ {0} \exp \left\{- \frac {m V ^ {2}}{2 T} \sin^ {2} \vartheta_ {0} \right\} \\ = N _ {0} \frac {2}{\sqrt {(R ^ {2} + z ^ {2})}} \exp \left\{- \frac {m V ^ {2}}{2 T} \frac {R ^ {2}}{R ^ {2} + z ^ {2}} \right\}, \end{array}
$$

where $N_{0}$ is the gas density far from the disc. The integration over dp is carried out with the assumption that $\cos\vartheta_{0}\gg v_{1}/V$ ; it can be shown that this inequality is also the condition for particles reflected from the rear face to be negligible.

<!-- Source PDF p. 76 -->

<!-- Source figure: PDF p. 76, v10_0001_0160, block 1281, bbox [234, 60, 726, 168] -->
FIG. 4.

---
