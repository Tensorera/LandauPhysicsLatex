## 题面

> [中文第 6 卷 · §63 · 第 2 题 · 原书 PDF 第 294 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch07-ex-s63-problems.tex) / [英文第 6 卷 · §63 · 第 2 题 · 原书 PDF 第 262 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch07-ex-s63-problems.tex)

液体的自由面被一层吸附膜覆盖。求该液面上表面张力波的黏性阻尼系数。取深水，考虑表面张力起主要回复作用的波。

## 解答

### 解题思路

若吸附膜可视为面内不可压缩，它会限制波在液面上的切向速度。先求黏性边界层为满足这一约束产生的剪切耗散，再用波能把耗散功率换算为振幅的衰减率。

### 吸附膜引起的边界层耗散

设液体密度为 $\rho$，动力黏度为 $\eta$，平衡表面张力系数为 $\alpha$。令 $z$ 从平衡液面竖直向下量取，液体占据 $z>0$。考虑波数 $k>0$、角频率 $\omega$ 的小振幅行波，物理量取复表达式的实部。在黏度较小、吸附膜的面内弹性足以使其面积变化可忽略的极限下，膜可视为面内不可压缩。在线性近似中，一维行波满足 $\partial_x v_x|_{z=0}=0$，所以这个非零波数模态在液面上的切向速度为零。

边界层以外的运动近似为势流，

$$
\varphi=\varphi_0e^{-kz}e^{i(kx-\omega t)},
\qquad
\omega^2=\frac{\alpha k^3}{\rho}.
$$

记势流外推到液面的切向速度复振幅为 $u_0=ik\varphi_0$。为了使液面处的总切向速度为零，需要叠加一个边界层速度修正。设其复振幅为 $\widehat u_b(z)$。边界层内速度的法向变化远快于沿波向的变化，故

$$
-i\omega\widehat u_b=\frac{\eta}{\rho}\widehat u_b'',
\qquad
\widehat u_b(0)=-u_0,
\qquad
\widehat u_b(\infty)=0.
$$

解为

$$
\widehat u_b=-u_0e^{-(1-i)z/\delta},
\qquad
\delta=\sqrt{\frac{2\eta}{\rho\omega}}.
$$

当 $k\delta\ll1$ 时，主导耗散来自这层内的切向剪切。速度梯度平方的周期平均为其复振幅模平方的一半，所以单位面积的平均耗散功率为

$$
D=\frac{\eta}{2}\int_0^\infty\left|\widehat u_b'(z)\right|^2\,\mathrm dz
=\frac{\eta}{2\delta}|u_0|^2
=\sqrt{\frac{\rho\eta\omega}{8}}\,|k\varphi_0|^2.
$$

这个耗散发生在自由面下方的液体内。计算可以采用振荡固壁的边界层公式，是因为吸附膜对这一波动施加了相同的切向速度条件。

### 阻尼系数与洁净液面的比较

在 $k\delta\ll1$ 的条件下，波能的主项由边界层之外的势流给出。平均动能与平均表面张力势能相等，故单位面积的总波能为

$$
\overline E=\rho\int_0^\infty k^2|\varphi_0|^2e^{-2kz}\,\mathrm dz
=\frac{\rho}{2k}|k\varphi_0|^2.
$$

定义振幅按 $e^{-\gamma t}$ 衰减，则 $D=2\gamma\overline E$，得到

$$
\gamma=k\sqrt{\frac{\eta\omega}{8\rho}}.
$$

用 $\omega^2=\alpha k^3/\rho$ 分别消去 $k$ 或 $\omega$，得

$$
\boxed{
\gamma=
\frac{\omega^{7/6}\eta^{1/2}}{2\sqrt 2\,\alpha^{1/3}\rho^{1/6}}
=\frac{k^{7/4}\eta^{1/2}\alpha^{1/4}}{2\sqrt 2\,\rho^{3/4}}
}.
$$

频率形式中的密度和表面张力幂次来自 $k=(\rho\omega^2/\alpha)^{1/3}$。英文对照的第一式把这些因子误置于根号内，与波数形式不一致。

洁净液面的振幅阻尼系数为 $\gamma_{\mathrm{clean}}=2\eta k^2/\rho$，所以

$$
\frac{\gamma}{\gamma_{\mathrm{clean}}}
=\frac{1}{4\sqrt 2}\left(\frac{\alpha\rho}{k\eta^2}\right)^{1/4}
=\frac{1}{4k\delta}.
$$

在表面张力波近似仍适用且 $k\delta$ 足够小的范围内，吸附膜可显著增大阻尼。原因是表面约束使切向速度在很薄的边界层内就改变了约一个势流速度的大小，因而产生较强的剪切。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If the viscosity of the liquid is not too great, the stretching (tangential) forces exerted on the film by the liquid are small, and the film may therefore be regarded as incompressible. Accordingly, we can calculate the energy dissipation as if it took place at a solid wall, i.e. from formula (24.14). Writing the velocity potential in the form

$$
\phi = \phi_ {0} e ^ {i k x - i \omega t} e ^ {- k z},
$$

we obtain for the dissipation per unit area of the surface

$$
\dot {\bar {E}} _ {\mathrm{kin}} = - \sqrt {(\frac {1}{8} \rho \eta \omega)} | k \phi_ {0} | ^ {2}.
$$

The total energy (also per unit area) is

$$
\overline {{{E}}} = \rho \int \overline {{{v ^ {2}}}} d z = \frac {1}{2} \rho | k \phi_ {0} | ^ {2} / k.
$$

The damping coefficient is (using (62.3))

$$
\gamma = \frac {\omega^ {7 / 6} \eta^ {1 / 2}}{2 \sqrt {2 \alpha^ {1 / 3} \rho^ {1 / 6}}} = \frac {k ^ {7 / 4} \eta^ {1 / 2} \alpha^ {1 / 4}}{2 \sqrt {2 \rho^ {3 / 4}}}.
$$

The ratio of this quantity to the damping coefficient for capillary waves on a clean surface (§62, Problem 2) is $(\alpha \rho / k\eta^2)^{1/4} / 4\sqrt{2}$ , and is large compared with unity unless the wavelength is extremely short. Thus the presence of an adsorbed film on the surface of a liquid leads to a marked increase in the damping coefficient.

---
