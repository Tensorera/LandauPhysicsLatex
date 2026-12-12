## 题面

> [中文第 8 卷 · §3 · 第 9 题 · 原书 PDF 第 39 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex) / [英文第 8 卷 · §3 · 第 9 题 · 原书 PDF 第 31 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex)

一根长度为 $2l$、半径为 $a$ 的导电细圆柱杆置于沿杆轴方向的均匀外电场 $\mathbf E_0$ 中，其中 $a\ll l$。求外场感生的电偶极矩。取杆的中点为坐标原点，采用高斯静电单位制。所求为外场引起的感生部分，可按总感生电荷为零处理。

## 解答

### 解题思路

偶极矩是轴向线电荷密度 $\tau(z)$ 的一阶矩，而 $\tau(z)$ 由杆表面等势的条件决定。计算表面库仑积分时，先将 $\tau(z')$ 拆成局部值 $\tau(z)$ 和差值 $\tau(z')-\tau(z)$，便能找出由细杆半径截断的大对数。

### 从等势条件求线电荷密度

取正 $z$ 轴沿外场，记 $E_0=|\mathbf E_0|$。由轴对称性，圆柱侧面上宽度为 $\mathrm dz$ 的窄环电荷为 $\tau(z)\,\mathrm dz$，且沿圆周均匀分布。感生电荷关于中截面反对称，因此取中截面电势为零时，杆的电势也为零。距两端均远于 $a$ 的侧面上，细杆近似给出

$$
E_0z
=\frac{1}{2\pi}\int_0^{2\pi}\!\mathrm d\phi
\int_{-l}^{l}\!\frac{\tau(z')\,\mathrm dz'}
{\sqrt{(z'-z)^2+4a^2\sin^2(\phi/2)}}.
$$

这里左边是需要由感生电荷抵消的外场电势 $-E_0z$ 的相反数。右边写出了侧面的贡献，端面电荷对所求精度的影响在下文估计。

设 $q=2a|\sin(\phi/2)|$。在与 $\tau(z)$ 成正比的一项中，先对 $z'$ 积分，

$$
\begin{aligned}
\int_{-l}^{l}\frac{\mathrm dz'}{\sqrt{(z'-z)^2+q^2}}
&=\operatorname{arsinh}\frac{l-z}{q}
 +\operatorname{arsinh}\frac{l+z}{q}\\
&\simeq \ln\frac{l^2-z^2}{a^2\sin^2(\phi/2)}.
\end{aligned}
$$

再利用 $\int_0^\pi\ln\sin t\,\mathrm dt=-\pi\ln2$ 对方位角取平均。差值 $\tau(z')-\tau(z)$ 则在 $z'=z$ 处为零，故可在该项的核中取 $a=0$。于是

$$
E_0z\simeq \tau(z)\ln\frac{4(l^2-z^2)}{a^2}
+\int_{-l}^{l}\frac{\tau(z')-\tau(z)}{|z'-z|}\,\mathrm dz'.
$$

局部项的系数含有大对数 $2\ln(2l/a)$，其首项与 $z$ 无关，所以首阶线密度与 $z$ 成正比。将 $\tau(z)=kz$ 代入差值积分，有

$$
k\int_{-l}^{l}\frac{z'-z}{|z'-z|}\,\mathrm dz'
=k\bigl((l-z)-(l+z)\bigr)=-2kz.
$$

保留大对数及其后一阶修正，用 $\tau(z)$ 的首阶值计算这一积分，得到杆身上的近似

$$
\tau(z)\simeq
\frac{E_0z}{2L+\ln(1-z^2/l^2)},\qquad
L=\ln\frac{2l}{a}-1.
$$

### 积分求偶极矩

上式只用于杆身，其分母不能外推到端点。为估计端区，取 $a\ll\delta\ll l$，并在正端外轴线上距端面 $\delta$ 处考察电势。由最大值原理，上半空间的总电势非正，故该点的感生电势不超过 $E_0(l+\delta)$。上半杆的感生电荷非负，下半杆带有反对称的电荷。把两边的电荷配对后，它们对该点的净贡献为正，而正端长 $\delta$ 的区域内，每单位电荷的净贡献至少为 $1/\delta$ 的量级。故该端区连同端面所带电荷至多为 $O(E_0l\delta)$，对偶极矩的贡献至多为 $O(E_0l^2\delta)$。例如取 $\delta=l/L^4$，这一贡献低于所求阶次，且端区之外的对数展开仍有序。

记偶极矩沿正 $z$ 轴的分量为 $p$。展开杆身线密度，再将可积的各项积分延伸到 $z=l$，得

$$
p\simeq \frac{E_0}{L}\int_0^l z^2
\left(1-\frac{1}{2L}\ln\left(1-\frac{z^2}{l^2}\right)\right)\mathrm dz.
$$

令 $u=z/l$，将 $\ln(1-u^2)$ 拆成 $\ln(1-u)+\ln(1+u)$。前一项积分为 $-11/18$，后一项分部积分得 $(2/3)\ln2-5/18$，所以

$$
\int_0^1 u^2\ln(1-u^2)\,\mathrm du
=\frac{2}{3}\ln2-\frac{8}{9}.
$$

因此，保留到 $L^{-2}$ 阶，

$$
p\simeq
\frac{E_0l^3}{3L}
\left(1+\frac{4/3-\ln2}{L}\right).
$$

将括号内的修正合并进分母，在同一精度下可写成

$$
\boxed{\displaystyle
\mathbf p\simeq
\frac{l^3}{3\bigl(\ln(4l/a)-7/3\bigr)}\,\mathbf E_0.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $\tau(z)$ be the charge per unit length induced on the surface of the rod, and $z$ the coordinate along the axis of the rod, measured from its midpoint. The condition of constant potential on the surface of the conductor is

$$
\begin{array}{r} - \mathfrak {E} z + \frac {1}{2 \pi} \int_ {0} ^ {2 \pi} \int_ {- l} ^ {l} \frac {\tau (z ^ {\prime}) \mathrm{d} z ^ {\prime} \mathrm{d} \phi}{R} = 0, \\ R ^ {2} = (z ^ {\prime} - z) ^ {2} + 4 a ^ {2} \sin^ {2} \frac {1}{2} \phi , \end{array}
$$

where $\phi$ is the angle between planes passing through the axis of the cylinder and through two points on its surface at a distance $R$ apart. We divide the integral into two parts, putting $\tau(z') \equiv \tau(z) + [\tau(z') - \tau(z)]$ . Since $l \gg a$ , we have for points not too near the ends of the rod

$$
\frac {\tau (z)}{2 \pi} \int \int \frac {\mathrm{d} z ^ {\prime} \mathrm{d} \phi}{R} \cong \frac {\tau (z)}{2 \pi} \int_ {0} ^ {2 \pi} \log \frac {l ^ {2} - z ^ {2}}{a ^ {2} \sin^ {2} \frac {1}{2} \phi} \mathrm{d} \phi = \tau (z) \log \frac {4 (l ^ {2} - z ^ {2})}{a ^ {2}},
$$

using the result that $\int_0^\pi \log \sin \phi \, \mathrm{d}\phi = -\pi \log 2$ . In the integral which contains the difference $\tau (z^{\prime}) - \tau (z)$ , we can neglect the $a^2$ term in $R$ , since it no longer causes the integral to diverge. Thus

$$
\mathfrak {E} _ {z} = \tau (z) \log 4 (l ^ {2} - z ^ {2}) / a ^ {2} + \int_ {- l} ^ {l} \frac {\tau (z ^ {\prime}) - \tau (z)}{| z ^ {\prime} - z |} d z ^ {\prime}.
$$

The quantity $\tau$ is almost proportional to $z$ , and in this approximation the integral gives $-2\tau(z)$ , the result being

$$
\tau (z) = \frac {\mathfrak {E} z}{\log [ 4 (l ^ {2} - z ^ {2}) / a ^ {2} ] - 2}.
$$

This expression is invalid near the ends of the rod, but in calculating the dipole moment that region is unimportant. In the above approximation we have

$$
\begin{array}{r l} \mathcal {P} & = \int_ {- 1} ^ {l} \tau (z) z \mathrm{d} z = \frac {\mathfrak {E}}{L} \int_ {0} ^ {l} \left\{z ^ {2} - \frac {z ^ {2}}{2 L} \log \left(1 - \frac {z ^ {2}}{l ^ {2}}\right) \right\} \mathrm{d} z \\ & = \frac {\mathfrak {E} ^ {3}}{3 L} \left\{1 + \frac {1}{L} \left(\frac {4}{3} - \log 2\right) \right\}, \end{array}
$$

where $L = \log (2l / a) - 1$ is large, or (with the same accuracy)

$$
\mathcal {P} = \frac {\mathfrak {E} l ^ {3}}{3 \log (4 l / a) - 7}.
$$

---
