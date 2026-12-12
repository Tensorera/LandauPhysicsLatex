## 题面

> [中文第 2 卷 · §67 · 第 2 题 · 原书 PDF 第 211 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s67-problems.tex) / [英文第 2 卷 · §67 · 第 2 题 · 原书 PDF 第 188 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s67-problems.tex)

一个电荷体系以速度 $\mathbf V$ 作匀速整体运动。已知它在整体静止参考系中的辐射角分布，求实验室参考系中的辐射角分布，并给出偶极子沿自身轴运动时的结果。辐射功率按相应参考系中源的发射时间计。

## 解答

### 解题思路

取极轴沿体系的运动方向，追踪同一束辐射在两系中的能量和立体角。最后用时间膨胀换算发射时段，便可得到实验室系内每单位立体角的功率。

### 变换能量、方向与时间

用 $K'$ 表示体系整体静止系，用 $K$ 表示实验室系。记 $\beta=V/c$、$\gamma=(1-\beta^2)^{-1/2}$，其中 $V=|\mathbf V|$，$c$ 为光速。两系的极角分别为 $\theta'$ 和 $\theta$，令 $u'=\cos\theta'$、$u=\cos\theta$，并写出已知角分布

$$
\mathrm d I'=f(u',\varphi')\,\mathrm d\Omega'.
$$

设同一窄束辐射在两系中的能量分别为 $\delta E$ 和 $\delta E'$。在 $K$ 系中，该束辐射的动量为 $\delta E\,\mathbf n/c$，因此能量和沿极轴的动量分别变换为

$$
\delta E'=\gamma(1-\beta u)\,\delta E,\qquad
\delta p_z'=\gamma\frac{\delta E}{c}(u-\beta).
$$

两式相除，即得光行差关系。沿极轴的洛伦兹变换保持方位角，故

$$
u'=\frac{u-\beta}{1-\beta u},\qquad
\varphi'=\varphi,\qquad
\mathrm d\Omega'=\frac{1-\beta^2}{(1-\beta u)^2}\,\mathrm d\Omega.
$$

最后一式来自对 $u'$ 求导，并在两系中使用正的立体角测度 $\mathrm d\Omega=|\mathrm du|\,\mathrm d\varphi$。对应的两次发射时刻在源的整体静止系中相距 $\mathrm dt'$，在实验室系中相距 $\mathrm dt=\gamma\,\mathrm dt'$。

### 实验室系的角分布

由 $\delta E'=f(u',\varphi')\,\mathrm d\Omega'\,\mathrm dt'$，得到

$$
\begin{aligned}
\mathrm d I
=\frac{\delta E}{\mathrm dt}
&=\frac{f(u',\varphi')\,\mathrm d\Omega'}{\gamma^2(1-\beta u)}\\
&=\boxed{\frac{(1-\beta^2)^2}{(1-\beta\cos\theta)^3}
 f\!\left(\frac{\cos\theta-\beta}{1-\beta\cos\theta},\varphi\right)
 \mathrm d\Omega.}
\end{aligned}
$$

这里 $\delta E$ 已是射入所选立体角元的能量，因此 $\mathrm d I=\delta E/\mathrm dt$。中文材料在这个比值后又写了一个立体角元，会重复计入角度微元。取 $\beta=0$ 时，上式即还原为静止系角分布。

### 沿自身轴运动的偶极子

若偶极轴沿运动方向，静止系中的角分布为 $f(u',\varphi')=C(1-u'^2)$，其中 $C$ 与方向无关。由光行差关系，

$$
1-u'^2
=\frac{(1-\beta u)^2-(u-\beta)^2}{(1-\beta u)^2}
=\frac{(1-\beta^2)\sin^2\theta}{(1-\beta\cos\theta)^2}.
$$

因此实验室系中的角分布为

$$
\boxed{\mathrm d I
=C\frac{(1-\beta^2)^3\sin^2\theta}{(1-\beta\cos\theta)^5}\,
\mathrm d\Omega.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Let

$$
d I ^ {\prime} = f (\cos \theta^ {\prime}, \phi^ {\prime}) d o ^ {\prime}, \quad d o ^ {\prime} = d (\cos \theta^ {\prime}) d \phi^ {\prime}
$$

be the intensity of the radiation in the $K^{\prime}$ frame which is attached to the moving charge system ( $\theta^{\prime}, \phi^{\prime}$ are the polar coordinates; the polar axis is along the direction of motion of the system). The energy $d\mathcal{E}$ radiated during a time interval dt in the fixed (laboratory) reference frame K, is related to the energy $d\mathcal{E}^{\prime}$ radiated in the $K^{\prime}$ system by the transformation formula

$$
d \mathcal {E} ^ {\prime} = \frac {d \mathcal {E} - \mathbf {V} \cdot d \mathbf {P}}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}} = d \mathcal {E} \frac {1 - \frac {V}{c} \cos \theta}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}}
$$

(the momentum of radiation propagating in a given direction is related to its energy by the equation $|dP| = d\mathcal{E}/c$ ). The polar angles, $\theta$ , $\theta'$ of the direction of the radiation in the K and $K'$ frames are related by formulas (5.6), and the azimuths $\phi$ and $\phi'$ are equal. Finally, the time interval $dt'$ in the $K'$ system corresponds to the time

$$
d t = \frac {d t ^ {\prime}}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}}
$$

in the $K$ system.

As a result, we find for the intensity $dI = d\mathcal{E}/dt$ in the K system:

$$
d I = \frac {\left(1 - \frac {V ^ {2}}{c ^ {2}}\right) ^ {2}}{\left(1 - \frac {V}{c} \cos \theta\right) ^ {3}} f \left(\frac {\cos \theta - \frac {V}{c}}{1 - \frac {V}{c} \cos \theta}, \phi\right) d o.
$$

Thus, for a dipole moving along the direction of its own axis, $f = \text{const} \cdot \sin^2 \theta'$ , and by using the

formula just obtained, we find:

$$
d I = \text { const } \cdot \frac {\left(1 - \frac {V ^ {2}}{c ^ {2}}\right) ^ {3} \sin^ {2} \theta}{\left(1 - \frac {V}{c} \cos \theta\right) ^ {5}} d o.
$$

[Source: The Classical Theory of Fields, §67, Problem 2, English PDF pp. 188–189.]

---
