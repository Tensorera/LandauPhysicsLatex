## 题面

> [中文第 8 卷 · §124 · 第 3 题 · 原书 PDF 第 561 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch16-ex-s124-problems.tex) / [英文第 8 卷 · §124 · 第 3 题 · 原书 PDF 第 458 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch16-ex-s124-problems.tex)

求入射方向稍偏离布拉格条件时，副极大周围衍射斑的总强度。图 65 所示的几何关系中，入射波矢 $\mathbf k$ 的端点略微偏离所选倒格矢 $\mathbf b$ 对应的布拉格平面，散射仍为弹性散射。

## 解答

### 解题思路

先求布拉格失配在出射方向上留下的纵向波矢差，再把衍射斑内的角积分写成对横向波矢的积分。用帕塞瓦尔恒等式消去横向积分后，只需计算沿每条穿过晶体的直线累积的相位。

### 布拉格失配与出射方向

设 $k=|\mathbf k|=|\mathbf k'|$，$b=|\mathbf b|$。布拉格平面的方程为 $2\mathbf k_0\cdot\mathbf b+b^2=0$，写成 $\mathbf k=\mathbf k_0+\eta\mathbf b$，其中 $\eta$ 是小的带符号参数。令 $\mathbf p=\mathbf k+\mathbf b$，以 $\mathbf p$ 的方向为 $z$ 轴。在半径为 $k$ 的弹性散射球面上，离 $\mathbf p$ 最近的点是 $k\hat{\mathbf z}$，相应的带符号纵向失配为

$$
k-|\mathbf p|
=\frac{k^2-|\mathbf p|^2}{k+|\mathbf p|}
=\frac{-2\eta b^2}{k+|\mathbf p|}
\simeq-\frac{\eta b^2}{k}.
$$

这里用了 $2\mathbf k\cdot\mathbf b+b^2=2\eta b^2$ 和 $|\mathbf p|\simeq k$。原解把带符号差值写成了最小距离。最小距离应取绝对值，约为 $|\eta|b^2/k$。这个几何构造给出衍射斑的参考方向，任意形状晶体的实际峰位还取决于形状因子。

记 $\delta=\eta b^2/k$，$\boldsymbol{\varkappa}_{\perp}=(\varkappa_x,\varkappa_y)$ 为相对于参考方向的横向波矢。在窄斑的切平面近似下，

$$
\mathbf k'-\mathbf k-\mathbf b
\simeq\boldsymbol{\varkappa}_{\perp}-\delta\hat{\mathbf z},
\qquad
d\Omega'\simeq\frac{d\varkappa_x\,d\varkappa_y}{k^2}.
$$

该近似将球面的纵向曲率项略去，要求它在衍射斑的有效角宽内引起的晶体内相位变化很小。

### 对衍射斑积分

以 $\mathbf r_\perp=(x,y)$ 表示横向位置，$df=dx\,dy$。设沿 $z$ 方向穿过晶体的一段弦长度为 $Z(\mathbf r_\perp)$，中点为 $z_c(\mathbf r_\perp)$。衍射斑的形状因子为

$$
\begin{aligned}
F(\boldsymbol{\varkappa}_\perp)
&=\int e^{-i\boldsymbol{\varkappa}_\perp\cdot\mathbf r_\perp}
 A(\mathbf r_\perp)\,df,\\
A(\mathbf r_\perp)
&=\int_{z_c-Z/2}^{z_c+Z/2}e^{i\delta z}\,dz
=e^{i\delta z_c}\frac{\sin(\delta Z/2)}{\delta/2}.
\end{aligned}
$$

弦的中点相位会影响斑内分布，但在总强度中，由二维帕塞瓦尔恒等式，

$$
\int |F|^2\,d\varkappa_x\,d\varkappa_y
=(2\pi)^2\int |A|^2\,df,
$$

该相位在 $|A|^2$ 中消去。取偏振因子在窄斑内近似不变，并把孤立斑的横向积分延伸到全平面，得到积分截面

$$
\boxed{
\sigma=
\frac{2\pi^2}{k^2}
\left(\frac{e^2}{mc^2}\right)^2
(1+\cos^2\vartheta)|n_{\mathbf b}|^2
\int
\frac{\sin^2(\eta b^2 Z/2k)}
     {(\eta b^2/2k)^2}\,df
}.
$$

这里 $\vartheta$ 是参考出射方向的散射角，$n_{\mathbf b}$ 是电子数密度的傅里叶系数。上式以每条投影线与晶体相交成单段为条件。若某条线穿过多段，应先将各段的 $\int e^{i\delta z}\,dz$ 相加，再取模平方。

### 两个失配极限

当 $\eta\to0$ 时，$\sin(\delta Z/2)/(\delta/2)\to Z$，所以主极大的积分截面正比于 $\int Z^2\,df$。

若典型弦满足 $|\delta|Z/2\gg1$，并且相位随投影位置变化足以经过许多周期，或实验对失配做了相应的平均，则可将 $\sin^2(\delta Z/2)$ 换为 $1/2$。设投影面积为 $S$，此时

$$
\boxed{
\sigma\simeq
4\pi^2\left(\frac{e^2}{mc^2}\right)^2
\frac{(1+\cos^2\vartheta)|n_{\mathbf b}|^2}{\eta^2 b^4}\,S
}.
$$

$|\eta|\ll1$ 时，宏观晶体仍可积累很大的纵向相位。若投影内弦长恒定且失配固定，正弦平方在整个投影上取同一值，即使相位很大也应保留其振荡。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case the wave vector k of the incident wave does not satisfy the condition (124.15). As shown above, (124.15) is the equation of a plane perpendicular to the vector b. Let the small displacement of the end-point of the vector k from this plane be $\eta b$ , where $\eta \ll 1$ . That is, we put $k = k_{0} + \eta b$ , where $k_{0}$ satisfies equation (124.15) (Fig. 65).

<!-- Source figure: PDF p. 458, v08_0321_0474, block 2653, bbox [375, 324, 651, 488] -->
FIG. 65

The maximum intensity in the spot occurs for a direction of $\mathbf{k}'$ for which the difference $\mathbf{k}' - (\mathbf{k} + \mathbf{b})$ has its least magnitude (so that the integral in (124.13) has its maximum value). The magnitude of the difference of two vectors, one of which is arbitrary in direction, has its least value when they are parallel. Hence, since $k' = k$ , we have

$$
\begin{array}{r l} | \mathbf {k} ^ {\prime} - \mathbf {k} - \mathbf {b} | _ {\min} & = k - | \mathbf {k} + \mathbf {b} | \\ & = \frac {k ^ {2} - (\mathbf {k} + \mathbf {b}) ^ {2}}{k + | \mathbf {k} + \mathbf {b} |}. \end{array}
$$

Since k is close to $k_{0}$ and we are considering the region near the maximum, $k' \cong k + b$ and the denominator can be replaced by 2k. In the numerator, we expand the squared parenthesis and obtain

$$
- 2 \mathbf {k} \cdot \mathbf {b} - \mathbf {b} ^ {2} = [ - 2 \mathbf {k} _ {0} \cdot \mathbf {b} - \mathbf {b} ^ {2} ] - 2 \eta \mathbf {b} ^ {2} = - 2 \eta b ^ {2}.
$$

Thus $|\mathbf{k}' - \mathbf{k} - \mathbf{b}|_{\min} \cong -\eta b^2 / k$ .

Next, we put

$$
\mathbf {k} ^ {\prime} = (\mathbf {k} + \mathbf {b}) \left(1 - \frac {\eta b ^ {2}}{k ^ {2}}\right) + \varkappa ,
$$

and take the $z$ -axis in the direction of $\mathbf{k} + \mathbf{b}$ . This reduces the problem to the calculation of the integral (cf. the derivation of formula (124.19))

$$
\begin{array}{r l} & \int \int \mathrm{d} \kappa_ {x} \mathrm{d} \kappa_ {y} | \int \exp \left\{i \eta b ^ {2} z / k - i x \cdot r \right\} \mathrm{d} V | ^ {2}. \\ & = \iint \mathrm{d} \kappa_ {x} \mathrm{d} \kappa_ {y} \left| \int \exp (- i x \cdot r) \frac {\sin (\frac {1}{2} \eta b ^ {2} Z / k)}{\frac {1}{2} \eta b ^ {2} / k} \mathrm{d} f \right| ^ {2}. \end{array}
$$

<!-- Source PDF p. 459 -->

Finally, using formula (124.18), we obtain

$$
\sigma = \frac {2 \pi^ {2}}{k ^ {2}} \left(\frac {e ^ {2}}{m c ^ {2}}\right) ^ {2} (1 + \cos^ {2} \vartheta) | n _ {\mathrm{b}} | ^ {2} \int \frac {\sin^ {2} (\frac {1}{2} \eta b ^ {2} Z / k)}{(\frac {1}{2} \eta b ^ {2} / k) ^ {2}} \mathrm{d} f
$$

As $\eta \to 0$ this formula becomes (124.19). If $\frac{1}{2}\eta b^2 Z / k \gg 1$ (which is compatible with $\eta \ll 1$ ), the squared sine can be replaced by its mean value $\frac{1}{2}$ , and we have

$$
\sigma = 4 \pi^ {2} \bigg (\frac {e ^ {2}}{m c ^ {2}} \bigg) ^ {2} \frac {1 + \cos^ {2} \vartheta}{\eta^ {2} b ^ {4}} | n _ {\parallel} | ^ {2} S,
$$

where S is the area of the “shadow”, i.e. the projection of the body on the xy-plane.

---
