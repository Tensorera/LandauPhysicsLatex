## 题面

> [中文第 8 卷 · §5 · 第 4 题 · 原书 PDF 第 59 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex) / [英文第 8 卷 · §5 · 第 4 题 · 原书 PDF 第 46 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex)

求均匀外电场中导体球的体积变化和形状变化。按高斯单位制计算，取起初不带电的均匀、各向同性弹性导体球，外场足够弱，可以采用小变形理论。

## 解答

### 解题思路

球面上的电场在两极最强，因此要把向外的电压力分成两部分。球面平均压力决定体积变化，随纬度变化的部分决定球沿外场方向伸长多少。用均匀纯剪切可以得到原解的形状估计，逐点满足球面应力条件则需要求解非均匀弹性位移。

### 球面电压力和体积变化

设球的原半径为 $R$，原体积为 $V=4\pi R^3/3$，外场大小为 $\mathcal E$，$\theta$ 为从外场方向量起的极角。未形变球外的电势为

$$
\varphi=-\mathcal E\left(r-\frac{R^3}{r^2}\right)\cos\theta.
$$

它在球面上为零，在远处趋于均匀场的电势。因此球面外侧的法向场为 $3\mathcal E\cos\theta$，向外的电压力为

$$
p_{\rm e}(\theta)
=\frac{9\mathcal E^2}{8\pi}\cos^2\theta
=p_0+p_2P_2(\cos\theta),
\qquad
p_0=\frac{3\mathcal E^2}{8\pi},
\qquad
p_2=\frac{3\mathcal E^2}{4\pi},
$$

其中 $P_2(t)=(3t^2-1)/2$。位移本身与 $\mathcal E^2$ 同阶，所以用未形变球面计算电压力，足以求出最低阶的形变。

均匀向外的牵引 $p_0$ 产生均匀的静水拉应力。设 $K$ 为体积模量，则体积应变为 $p_0/K$。$P_2$ 项的球面平均值为零，因此它产生的径向位移对一阶体积变化没有贡献。于是

$$
\boxed{\frac{\Delta V}{V}=\frac{3\mathcal E^2}{8\pi K}}.
$$

### 均匀纯剪切近似下的形状

设形变后的极半轴为 $a$，赤道半轴为 $b$，记 $\delta=(a-b)/R$。把均匀膨胀单独计入体积变化后，均匀纯剪切的主应变为 $2\delta/3,-\delta/3,-\delta/3$。设剪切模量为 $\mu$，则这部分的弹性能为

$$
U_{\rm el}=\mu V\left[\left(\frac{2\delta}{3}\right)^2
+2\left(\frac{\delta}{3}\right)^2\right]
=\frac{2}{3}\mu V\delta^2.
$$

长旋转椭球的偏心率 $\eta$ 满足 $\eta^2=1-b^2/a^2=2\delta+O(\delta^2)$。沿长轴的退极化系数为

$$
n=\frac{1-\eta^2}{2\eta^3}
\left(\ln\frac{1+\eta}{1-\eta}-2\eta\right)
=\frac13-\frac{2}{15}\eta^2+O(\eta^4)
=\frac13-\frac{4}{15}\delta+O(\delta^2).
$$

高斯制中，这个导体椭球沿外场方向的总极化率为 $V/(4\pi n)$。在给定外场下，建立诱导偶极矩所对应的能量为极化率乘以 $-\mathcal E^2/2$。固定体积，对 $\delta$ 展开得

$$
U_{\rm es}=-\frac{V\mathcal E^2}{8\pi n}
=-\frac{3V\mathcal E^2}{8\pi}
-\frac{3V\mathcal E^2}{10\pi}\delta
+O(V\mathcal E^2\delta^2).
$$

令总能量对 $\delta$ 的导数为零，得到

$$
\frac{4}{3}\mu\delta-\frac{3\mathcal E^2}{10\pi}=0,
\qquad
\boxed{\frac{a-b}{R}\simeq\frac{9\mathcal E^2}{40\pi\mu}},
\qquad
\eta^2\simeq\frac{9\mathcal E^2}{20\pi\mu}.
$$

正的 $\delta$ 表示球沿外场方向伸长。这一系数来自把位移限制在均匀纯剪切的试探形变中。

### 逐点满足自由表面条件的线弹性结果

均匀纯剪切在球面上一般会产生切向牵引，而导体所受的电压力沿法线。若要求逐点满足零切向牵引，设 $\lambda_{\rm L}=K-2\mu/3$ 为第一拉梅常数，令 $H=r^2P_2(\cos\theta)$。球内正则的二阶角向位移可写成

$$
\mathbf u=A\nabla H+B r^2\nabla H+C\mathbf r H.
$$

其径向和切向分量分别为 $U(r)P_2$ 和 $W(r)\partial_\theta P_2$，其中

$$
U(r)=2Ar+(2B+C)r^3,\qquad W(r)=Ar+Br^3.
$$

代入静力平衡方程 $\mu\nabla^2\mathbf u+(\lambda_{\rm L}+\mu)\nabla(\nabla\cdot\mathbf u)=0$。利用 $\nabla\cdot\mathbf u=(4B+5C)H$，得到

$$
(14\mu+4\lambda_{\rm L})B+(7\mu+5\lambda_{\rm L})C=0.
$$

球面切向应力的系数为 $\mu[W'+(U-W)/R]_{r=R}$，故零切向牵引给出 $2A+(4B+C)R^2=0$。法向应力的 $P_2$ 系数为 $2\mu U'(R)+\lambda_{\rm L}(4B+5C)R^2$，令它等于 $p_2$，有

$$
p_2=R^2\big[(4\mu+4\lambda_{\rm L})B+(4\mu+5\lambda_{\rm L})C\big].
$$

消去系数，得到 $U(R)/R=-2BR^2=p_2(7\mu+5\lambda_{\rm L})/[\mu(14\mu+19\lambda_{\rm L})]$。由于 $P_2(1)=1$、$P_2(0)=-1/2$，极点和赤道的径向位移相差 $3U(R)/2$。因此自由表面线弹性解为

$$
\boxed{\frac{a-b}{R}
=\frac{9\mathcal E^2}{8\pi\mu}
\frac{15K+11\mu}{57K+4\mu}}.
$$

在所保留的一阶形变精度下，表面仍是长旋转椭球，且 $\eta^2\simeq 2(a-b)/R$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The change in volume $\Delta V / V = \Delta P / K$ , where $K$ is the modulus of volume expansion of the material, and $\Delta P$ is given by formula (5.13). For a sphere, $\alpha_{ik} = \delta_{ik}\alpha = 3\delta_{ik} / 4\pi$ (§3, Problem 1), so that $\Delta V / V = 3\mathbb{E}^2 /8\pi K$ .

As a result of the deformation, the sphere is changed into a prolate spheroid. To determine the eccentricity, we may regard the deformation as a uniform pure shear in the volume of the body, just as, to determine the change in the total volume, we regarded it as a uniform volume expansion.

The total volume, we regarded it as a uniform volume expansion. The condition of equilibrium for a deformed body may be formulated as requiring that the sum of the electrostatic and elastic energies should be a minimum. The former is, by (2.12) and (4.26),

$$
\mathcal {W} _ {\mathrm{es}} = - \frac {V}{8 \pi n} \mathfrak {E} ^ {2} \cong - \frac {3 V \mathfrak {E} ^ {2}}{8 \pi} - \frac {3 V a - b}{1 0 \pi R} \mathfrak {E} ^ {2},
$$

where $R$ is the original radius of the sphere, $a$ and $b$ the semiaxes of the spheroid, and $n \cong \frac{1}{3} - 4(a - b) / 15R$ is the depolarizing factor (see (4.33).)

Depolarizing factor (see (4.33).)

Since the deformation is axially symmetrical about the direction of the field (the x-axis), only the components $u_{xx}$ and $u_{yy} = u_{zz}$ of the strain tensor are non-zero. Since we are considering equilibrium with respect to a change in shape, we can regard the volume as unchanged, i.e. $u_{tt} = 0$ . Hence the elastic energy may be written

$$
\mathcal {U} _ {\mathrm{cl}} = \frac {1}{2} u _ {i k} \sigma_ {i k} V = \frac {1}{3} (\sigma_ {x x} - \sigma_ {y y}) (u _ {x x} - u _ {y y}) V,
$$

<!-- Source PDF p. 47 -->

where $\sigma_{ik}$ is the elastic stress tensor (TE, §4). We have $\sigma_{xx} - \sigma_{yy} = 2(u_{xx} - u_{yy})$ , where $\mu$ is the modulus of rigidity of the material, and $u_{xx} - u_{yy} = (a - b)/R$ . Hence

$$
\mathcal {U} _ {\mathrm{el}} = \frac {2}{3} \mu (a - b) ^ {2} V / R ^ {2}.
$$

Making the sum $\mathcal{U}_{\mathrm{es}} + \mathcal{U}_{\mathrm{el}}$ a minimum, we have $(a - b) / R = 9\mathbb{C}^2 /40\pi \mu$

---
