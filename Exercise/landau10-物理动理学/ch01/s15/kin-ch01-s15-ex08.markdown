## 题面

> [中文第 10 卷 · §15 · 第 8 题 · 原书 PDF 第 72 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex) / [英文第 10 卷 · §15 · 第 8 题 · 原书 PDF 第 73 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex)

一根半径为 $R$ 的圆柱形管内，气体因轴向压强梯度和温度梯度而流动。气体的平均自由程 $l\gg R$，分子与管壁碰撞时完全适应，压强和温度沿管轴缓慢变化。求单位时间通过一个管道截面的净气体流量。这类流动称为自由分子流。推导所用的管壁与截面几何关系见图 3。取 $k_{\mathrm B}=1$。

## 解答

### 解题思路

按分子在穿过截面前最后一次碰壁的位置计数。完全适应给出逸出分子的余弦角分布，同一截面两侧等距处的贡献方向相反，因此净流量由壁面出射通量的轴向梯度决定。

### 壁面的出射角分布

设 $\nu(z)$ 为轴向位置 $z$ 处管壁单位面积、单位时间逸出的分子数。完全适应时，逸出速度服从按法向速度加权的半空间麦克斯韦分布。设 $\vartheta$ 为出射方向和指向管内的壁面法线之间的夹角，$\mathrm d\Omega$ 为立体角元。对速率积分后，单位面积、单位时间内沿 $\mathrm d\Omega$ 出射的分子数为

$$
\frac{\nu(z)}{\pi}\cos\vartheta\,\mathrm d\Omega.
$$

系数由归一化确定，因为 $\int_{\rm 半球}\cos\vartheta\,\mathrm d\Omega=\pi$。

### 建立带方向的截面流量积分

令所考察截面为 $z=0$，取沿 $+z$ 穿过截面的质量流率 $Q_{+z}$ 为正。在图 3 的几何关系中，$O$ 位于截面圆周上，$A$ 为与 $O$ 同一母线、高度为 $z$ 的壁面点，$A'$ 为截面内的穿越点。令 $r=|OA'|$，$\varphi$ 为 $OA'$ 与从 $O$ 指向圆心的半径方向的夹角。则

$$
\cos\vartheta=\frac{r\cos\varphi}{\sqrt{r^2+z^2}},
\qquad
\mathrm d\Omega=\frac{|z|\,r\,\mathrm dr\,\mathrm d\varphi}{(r^2+z^2)^{3/2}},
$$

其中 $-\pi/2\leq\varphi\leq\pi/2$，$0\leq r\leq2R\cos\varphi$。立体角元采用投影面积的大小，所以含 $|z|$。分子到达截面时，来自 $z>0$ 的分子沿 $-z$ 方向通过，来自 $z<0$ 的分子沿 $+z$ 方向通过。

以环带面积 $2\pi R\,\mathrm dz$ 对出射位置积分，乘上单个分子的质量 $m$，得到

$$
Q_{+z}=-2mR\int_{-\infty}^{\infty}\nu(z)
\int_{-\pi/2}^{\pi/2}\!\mathrm d\varphi
\int_0^{2R\cos\varphi}
\frac{z\,r^2\cos\varphi}{(r^2+z^2)^2}\,\mathrm dr\,\mathrm dz.
$$

这里采用长管近似，截面远离管口，轴向变化尺度也远大于 $R$。几何公式中若写作带符号的 $z$，对应的是有向投影，须同时说明流量的正方向。

### 计算积分并换成压强和温度

将 $\nu(z)$ 展开为 $\nu(0)+z\nu'(0)$。常数项因被积函数对 $z$ 为奇函数而抵消。一阶项所需的积分为

$$
\int_{-\infty}^{\infty}\frac{z^2}{(r^2+z^2)^2}\,\mathrm dz
=\frac{\pi}{2r}.
$$

因此

$$
\begin{aligned}
Q_{+z}
&=-2mR\nu'(0)\frac{\pi}{2}
\int_{-\pi/2}^{\pi/2}\cos\varphi\,\mathrm d\varphi
  \int_0^{2R\cos\varphi}r\,\mathrm dr\\
&=-2mR\nu'(0)\,\pi R^2
  \int_{-\pi/2}^{\pi/2}\cos^3\varphi\,\mathrm d\varphi
=-\frac{8\pi mR^3}{3}\nu'(0).
\end{aligned}
$$

在缓变近似的最低阶，局部分子通量为 $\nu=P/\sqrt{2\pi mT}$，其中 $T$ 为当地壁温，$P$ 为相应的局部气体压强。于是

$$
\boxed{Q_{+z}=-\frac{4R^3}{3}\sqrt{2\pi m}\,
\frac{\mathrm d}{\mathrm dz}\left(\frac{P}{\sqrt T}\right).}
$$

稳态下，各截面的净质量流率相同，因此在这一近似下 $\mathrm d(P/\sqrt T)/\mathrm dz$ 为常数。若截面 1 和 2 沿 $+z$ 方向相距 $L$，则从 1 到 2 的有符号质量流率为

$$
\boxed{Q_{1\to2}=\frac{4R^3}{3L}\sqrt{2\pi m}
\left(\frac{P_1}{\sqrt{T_1}}-\frac{P_2}{\sqrt{T_2}}\right).}
$$

给定中文结果中的差值顺序对应以从 2 到 1 为正。环带面积与角分布归一化相乘给出积分前的 $2mR$，由此确定最终系数。若求每单位时间通过的净分子数，将质量流率除以 $m$。无净流时，$P/\sqrt T$ 沿管恒定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The speed distribution of the molecules reflected from the wall with complete accommodation is $v_{f}d^{1}p$ , where f is the Maxwellian distribution function and the x-axis is perpendicular to the surface. If $\vartheta$ is the angle between the velocity of a molecule and the x-axis, we find that the distribution of the reflected molecules with respect to their directions of motion (whatever their speed) is

$$
(v / \pi) \cos \vartheta d o,
$$

this function being normalized so as to give $\nu$ on integration over all solid angles on one side of the plane.

We take the z-axis along the axis of the tube, and the origin in the cross-section considered. Molecules last reflected from various parts of the tube surface pass through this cross-section. Of those scattered by an element df of the wall surface at a distance z, the ones that pass through the cross-section concerned are those reflected in directions lying in the solid angle subtended by this cross-section at the relevant point on the surface of the tube; their number is thus df. $v \in \partial$ dol/π, with integration over the angle range mentioned.

This integral is evidently the same for all points lying at the same distance from the cross-section concerned. The total number of molecules passing through this cross-section per unit time is therefore obtained by replacing $df$ by the annular surface element $2\pi R dz$ and integrating along the whole length of the tube; multiplying also by the mass $m$ of a molecule, we get the mass flow rate of the gas through a cross-section of the tube:

$$
Q = 2 m R \int v (\int \cos \vartheta d o) d z.
$$

The number $\nu$ , being a function of pressure and temperature, varies along the tube. If the lengthwise gradients of pressure and temperature are not too great, we can write

$$
\nu (z) = \nu (0) + z [ d v / d z ] _ {z = 0}.
$$

$\dagger$ Gas flow of this type is called free-molecular flow.

<!-- Source PDF p. 74 -->

The integral containing $\nu(0)$ is evidently zero, and so

$$
Q = 2 \pi R [ d v / d z ] _ {z = 0} \int \int z \cos \vartheta   d o   d z.
$$

To carry out the integration, we take coordinates $r$ and $\varphi$ in the plane of the cross-section considered, $r$ being the distance of a variable point $A'$ from a fixed point $O$ on the circumference of the cross-section, and $\varphi$ the angle between $OA'$ and the radius of the cross-section (Fig. 3). A molecule

<!-- Source figure: PDF p. 74, v10_0001_0160, block 1243, bbox [262, 172, 664, 359] -->
Fig. 3.

reflected from the wall at a point $A$ on the same generator as $O$ and then passing through $A^*$ must have a velocity at an angle $\theta$ to the normal to the tube surface at $A$ such that

$$
\cos \theta = \frac {r \cos \varphi}{\sqrt {(r ^ {2} + z ^ {2})}}.
$$

The solid-angle element may be written

$$
d o = \frac {r d r d \varphi}{r ^ {2} + z ^ {2}} \frac {z}{\sqrt {\left(r ^ {2} + z ^ {2}\right)}},
$$

the area $r \, dr \, d\varphi$ is projected on the plane perpendicular to the line $AA^*$ , and the result is divided by the square of the length of that line. The integration is carried over the region $-\frac{1}{2}\pi \leqslant \varphi \leqslant \frac{1}{2}\pi$ , $0 \leqslant r \leqslant 2R \cos \varphi$ , $-\infty \leqslant z \leqslant \infty$ , and the result is

$$
Q = (8 \pi R ^ {3} / 3) d \nu / d z.
$$

Finally, putting $\nu = P / \sqrt{(2\pi mT)}$ . we obtain

$$
Q = \frac {4 \pi R ^ {3}}{3 L} \sqrt {(2 \pi m)} \left(\frac {P _ {2}}{\sqrt {T _ {2}}} - \frac {P _ {1}}{\sqrt {T _ {1}}}\right),
$$

where the difference in parentheses is between the values of $P / \sqrt{T}$ over a length $L$ of the tube; the replacement of the derivative by the difference is allowable because $Q$ , and therefore this derivative, are constant along the tube.

---
