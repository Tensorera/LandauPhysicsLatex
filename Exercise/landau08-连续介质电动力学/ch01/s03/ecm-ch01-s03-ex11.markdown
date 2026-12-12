## 题面

> [中文第 8 卷 · §3 · 第 11 题 · 原书 PDF 第 41 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex) / [英文第 8 卷 · §3 · 第 11 题 · 原书 PDF 第 32 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex)

平板电容器的两块薄极板形状相同、正对放置，每块面积为 $S$，板间距为 $d$，且 $d\ll\sqrt S$。求自由边缘使平板近似值 $C_0=S/(4\pi d)$ 产生的首项修正。图 7a 表示极板与中间等势面，图 7b 表示在距边缘远于 $d$ 的尺度上所用的局部模型。采用高斯静电单位制。

原提示给出图 7b 中的角域开角 $\alpha=\pi$，两侧边界的电势差为 $\varphi_{ab}=\varphi_0/2$，其中 $\varphi_0$ 是两板之间的电势差。

## 解答

### 解题思路

在距边缘 $x$ 满足 $d\ll x\ll\sqrt S$ 的位置，可把上极板和中间等势面压到同一平面，从而把外侧场化为半平面中的电势阶跃问题。电势随极角线性变化，给出与 $1/x$ 成正比的额外面电荷密度，沿极板积分即得到对数修正。

### 边缘修正的对数首项

令两板电势为 $\pm V/2$，其中 $V=\varphi_0$。由反对称性，中间平面的电势为零。先考虑一个在所研究尺度上可视为直线的边缘。在垂直于边缘的截面内，取极角 $\alpha$ 从极板覆盖的一侧起算。对 $x\gg d$ 的上方场，图 7b 的边界条件是 $\phi(0)=V/2$、$\phi(\pi)=0$。局部解为

$$
\phi=\frac V2\left(1-\frac{\alpha}{\pi}\right).
$$

沿极角方向的场强为 $V/(2\pi x)$。在上板外表面，该方向是外法向，于是额外面电荷密度为

$$
\Delta\sigma(x)=\frac{V}{8\pi^2x}.
$$

内表面远离边缘时仍给出平板近似的电荷 $VS/(4\pi d)$。记一块极板的周长为 $L$，在边缘条带内取面积元 $\mathrm ds\,\mathrm dx$。积分的下限由板间距定标，上限由极板的横向尺寸定标。对于形状固定、没有其他相差悬殊的横向尺度的板，可用 $\sqrt S$ 表示后一尺度。于是首项修正为

$$
\boxed{\displaystyle
\Delta C_{\log}=\frac{L}{8\pi^2}\ln\frac{\sqrt S}{d},
\qquad
C=\frac{S}{4\pi d}+\Delta C_{\log}+O(L).
}
$$

对数内的长度比必须无量纲，故上限尺度取 $\sqrt S$。改变上下限的常数倍只会改变 $O(L)$ 项，不能由局部的 $1/x$ 场确定其系数。

### 圆形极板的常数项

设两板半径均为 $R$，记 $h=d/2$，选取匹配距离 $X$，满足 $d\ll X\ll R$。近区用平直板边模型，远区用零间距极限下的圆形电势阶跃模型。两区结果中的 $X$ 应相消。

在近区，取横截面复坐标 $w=x+iy$，极板位于 $y=h$、$x\le0$，地平面为 $y=0$。用复变量 $\zeta=u+iv$ 把带形区域 $0<v<\pi$ 映到该截面，

$$
w=\frac h\pi\bigl(\zeta+e^\zeta+1\bigr),
\qquad
\phi=\frac{Vv}{2\pi}.
$$

下边 $v=0$ 映到地平面，上边 $v=\pi$ 映到极板的两个表面，$u=0$ 对应板边。沿极板的弧长伸缩因子与法向电场的伸缩因子相消，因此每单位边长、每段 $\mathrm du$ 对应的电荷为 $V\,\mathrm du/(8\pi^2)$。在 $x=-X$ 的两个表面上，$u_\pm$ 满足 $u-e^u+1=-\pi X/h$，故

$$
u_-=-\frac{\pi X}{h}-1+o(1),\qquad
u_+=\ln\frac{\pi X}{h}+o(1).
$$

从近区电荷中扣除宽度 $X$ 对应的平板电荷，得到每单位边长的电容增量

$$
\frac{1}{8\pi^2}\left(1+\ln\frac{\pi X}{h}\right)+o(1).
$$

在远区，令 $r_0=R-X$。上半空间的边界电势在半径 $R$ 的圆内为 $V/2$，在圆外为零。由三维半空间的泊松核，圆内点 $\mathbf x$ 处的外法向场为

$$
E_n(\mathbf x)=\frac{V}{4\pi}
\int_{|\mathbf y|>R}\frac{\mathrm d^2y}{|\mathbf y-\mathbf x|^3}.
$$

对 $|\mathbf x|<r_0$ 积分以求外表面电荷。记相应的双重面积积分为 $J$。利用 $\nabla_{\mathbf y}\cdot((\mathbf y-\mathbf x)/|\mathbf y-\mathbf x|^3)=-|\mathbf y-\mathbf x|^{-3}$，先把外域积分化为边界积分，再用 $\nabla_{\mathbf x}|\mathbf y-\mathbf x|^{-1}=(\mathbf y-\mathbf x)/|\mathbf y-\mathbf x|^3$ 把内域积分化为边界积分。两个圆周的外法向点积为 $\cos t$，其中 $t$ 是两点的方位角差，因而

$$
J=2\pi Rr_0\int_0^{2\pi}
\frac{\cos t\,\mathrm dt}{\sqrt{X^2+4Rr_0\sin^2(t/2)}}.
$$

令 $\epsilon=X/(2\sqrt{Rr_0})$，并把 $\cos t$ 写成 $1-2\sin^2(t/2)$。积分中分别出现 $\int_0^{\pi/2}(\epsilon^2+\sin^2 u)^{-1/2}\,\mathrm du$ 和 $\int_0^{\pi/2}\sin^2u\,(\epsilon^2+\sin^2u)^{-1/2}\,\mathrm du$。第一项在小角处用 $\sin u\simeq u$、其余部分取 $\epsilon=0$，合并得到 $\ln(4/\epsilon)+o(1)$。第二项可直接取极限，得到 $1+o(1)$。所以远区的电容增量是

$$
\frac{J}{16\pi^2}
=\frac{R}{4\pi}\left(\ln\frac{8R}{X}-2\right)+o(R).
$$

将近区每单位边长的增量乘以 $2\pi R$，加上远区增量以及整个圆面的平板项，得到薄圆板的基尔霍夫公式

$$
\boxed{\displaystyle
C=\frac{R^2}{4d}+\frac{R}{4\pi}
\left(\ln\frac{16\pi R}{d}-1\right)+o(R)
\qquad (d/R\to0).
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since the plates have free edges, the distribution of charge over them is not uniform. To determine the required correction in a first approximation, we consider points which are at distances $x$ from the edge such that if $d \ll x \ll \sqrt{S}$ . For example, taking the upper layer (at potential $\phi = \frac{1}{2} \phi_0$ , Fig. 7a) and neglecting its distance $L$ from the midplane (the equipotential surface $\phi = 0$ ), we have the problem of the field near the boundary between two parts of a plane having different potentials (Fig. 7b). The solution is implemented by calculating charge density (relative to the value of $c$ for far from the edge). As $L_{\mathrm{f}} / d_{\mathrm{r}} = \phi_0 / 8 \pi^2$ so that the total excess $\Delta r_{\mathrm{f}} / \Delta r_{\mathrm{d}} \times \phi_0 / 8 \pi^2 \log (\sqrt{s} / d)$ , where $L$ is the perimeter of the plate. In calculating the logarithmically divergent integral, we have taken the limits as those of the region $d \ll x \ll \sqrt{S}$ . Hence we find the capacitance

$$
C = \frac {S}{4 \pi d} + \frac {L}{8 \pi^ {2}} \log \frac {\sqrt [ 3 ]{S}}{d}.
$$

<!-- Source figure: PDF p. 32, v08_0001_0160, block 405, bbox [336, 815, 622, 927] -->
FIG. 7

<!-- Source PDF p. 33 -->

A more exact calculation (determining the coefficient in the argument of the logarithm) demands considerably more elaborate methods, and the result depends the shape of the plates. If these are circular, with radius $R$ , we obtain Kirchhoff's formula

$$
C = \frac {R ^ {2}}{4 d} + \frac {R}{4 \pi} \left(\log \frac {1 6 \pi R}{d} - 1\right).
$$

<!-- Source footnote, PDF p. 32 -->
† See §23. In formula (23.2) for the potential we must here put $\phi_{ab} = \frac{1}{2}\phi_0, \alpha = \pi$ .

---
