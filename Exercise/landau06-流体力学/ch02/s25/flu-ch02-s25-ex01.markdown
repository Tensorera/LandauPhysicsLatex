## 题面

> [中文第 6 卷 · §25 · 第 1 题 · 原书 PDF 第 119 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s25-problems.tex) / [英文第 6 卷 · §25 · 第 1 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s25-problems.tex)

求在等截面渠道中传播的长重力波的阻尼系数。设波的角频率 $\omega$ 足够高，使 $\sqrt{\nu/\omega}$ 远小于液深和渠道宽度，其中 $\nu$ 为液体的运动黏度。

## 解答

### 解题思路

长波在截面内的主流速度近似均匀，而固定壁面上的速度必须降为零。先由壁旁薄层的速度梯度求单位长度渠道的平均耗散功率，再用振幅和能量衰减率相差一倍的关系求阻尼系数。

### 壁面耗散与波的平均能量

设 $S$ 为静止时液体的横截面积，$l$ 为横截面内固壁被液体浸湿的周长，包括渠底和侧壁。设主流沿渠道方向的速度复振幅为 $v_0$，时间因子为 $\mathrm e^{-\mathrm i\omega t}$。薄边界层内，取 $n$ 为从壁面向液体内部量起的距离。速度需满足壁面无滑移并与外部主流匹配，故其复振幅为

$$
\widehat v(n)=v_0\bigl(1-\mathrm e^{-(1-\mathrm i)n/\delta}\bigr),
\qquad
\delta=\sqrt{\frac{2\nu}{\omega}}.
$$

令 $\eta=\rho\nu$ 为动力黏度。对简谐实速度，剪切梯度平方的时间平均是其复振幅模平方的一半。于是单位壁面积上的平均耗散功率为

$$
\frac{\eta}{2}\int_0^\infty
\left|\frac{\mathrm d\widehat v}{\mathrm dn}\right|^2\mathrm dn
=\frac{\eta |v_0|^2}{2\delta}
=\frac{|v_0|^2}{2\sqrt 2}\sqrt{\eta\rho\omega}.
$$

单位长度渠道的平均耗散功率 $\overline P$ 等于此值乘以 $l$。自由面没有固壁无滑移引起的薄层剪切，因此 $l$ 不含自由面的宽度。

设静止液面的宽度为 $b$，液面位移的复振幅为 $\zeta_0$，沿渠波数为 $\kappa$。长波近似下，截面体积守恒和沿渠动量方程分别给出 $\omega b\zeta_0=\kappa S v_0$ 和 $\omega v_0=\kappa g\zeta_0$，其中 $g$ 是重力加速度。由此有 $gb|\zeta_0|^2=S|v_0|^2$。因此单位渠长的平均重力势能 $\rho gb|\zeta_0|^2/4$ 与平均动能 $\rho S|v_0|^2/4$ 相等，总平均能量为

$$
\overline E=\frac12\rho S|v_0|^2.
$$

### 阻尼系数

定义 $\gamma$ 使波振幅按 $\mathrm e^{-\gamma t}$ 衰减。能量正比于振幅平方，故在薄边界层近似下 $2\gamma\overline E=\overline P$，从而

$$
\boxed{\gamma=\frac{l}{2\sqrt 2\,S}\sqrt{\nu\omega}}.
$$

矩形渠道的宽度为 $a$、液深为 $h$ 时，$l=a+2h$，$S=ah$，因此

$$
\boxed{\gamma=\frac{a+2h}{2\sqrt 2\,ah}\sqrt{\nu\omega}}.
$$

这里 $\sqrt{\nu\omega}$ 的量纲为速度，必须乘以量纲为逆长度的 $l/S$。英文材料矩形结果若将 $ah$ 一并放入平方根，就会使量纲变成速度，与阻尼系数的量纲不符。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The principal dissipation of energy occurs in the surface layer of fluid, where the velocity changes from zero at the boundary to the value $v = v_{0} e^{-\omega t}$ which it has in the wave. The mean energy dissipation per unit length of the channel is by (24.14) $l|v_{0}|^{2} \sqrt{(\eta \rho \omega / 8)}$ , where l is the perimeter of the part of the channel cross-section occupied by the fluid. The mean energy of the fluid (again per unit length) is $S\rho v^{2} = \frac{1}{2} S\rho |v_{0}|^{2}$ , where S is the cross-sectional area of the fluid in the channel. The damping coefficient is $\gamma = l \sqrt{(\nu \omega / 8S^{2})}$ . For a channel with rectangular section, therefore,

$$
\gamma = \frac {2 h + a}{2 \sqrt {2 a h}} \sqrt {(v \omega)},
$$

where a is the width and h the depth of the fluid.

---
