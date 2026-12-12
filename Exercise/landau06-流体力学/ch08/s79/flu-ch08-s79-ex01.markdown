## 题面

> [中文第 6 卷 · §79 · 第 1 题 · 原书 PDF 第 360 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s79-problems.tex) / [英文第 6 卷 · §79 · 第 1 题 · 原书 PDF 第 315 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s79-problems.tex)

求声波在固壁上反射时被吸收的能量比例。设固壁密度很大，声波实际上不能穿透固壁。又设固壁热容很大，壁温可视为恒定。设声波以相对于壁面法线的角度 $\theta$ 入射。

## 解答

### 解题思路

先按完全反射求边界层外的切向速度和温度扰动。固壁的无滑移和恒温条件迫使这两个量在各自的薄边界层内降到零，积分速度梯度和温度梯度造成的耗散即可求出吸收比例。

### 边界层外的声场

取壁面为 $x=0$，流体位于 $x>0$，入射平面为 $xy$ 平面。记气体的平衡密度、声速和温度为 $\rho,c,T$，角频率为 $\omega$。取时间因子 $e^{-i\omega t}$，设壁面某点的入射密度扰动振幅为 $a$。

在弱吸收近似下，反射波与入射波在壁面的密度扰动同相、等幅。法向速度相消，切向速度相加，故边界层外侧的切向速度和声压振幅分别为

$$
U=\frac{2ca}{\rho}\sin\theta,\qquad P=2c^2a.
$$

设 $\beta$ 为定压体膨胀系数，$c_p,c_v$ 为单位质量的定压、定容比热。由绝热声波的温压关系，边界层外侧的温度振幅为

$$
\Theta=\frac{T\beta}{\rho c_p}P
=\frac{2ac^2T\beta}{\rho c_p}.
$$

### 黏性与热边界层的耗散

记 $\eta$ 为动力黏度，$\varkappa$ 为导热系数，$\nu=\eta/\rho$，$\chi=\varkappa/(\rho c_p)$。黏性和热扩散层的厚度尺度分别为

$$
\delta_\nu=\sqrt{\frac{2\nu}{\omega}},
\qquad
\delta_\chi=\sqrt{\frac{2\chi}{\omega}}.
$$

层厚远小于波长时，可把外部声场在层内视为局部恒定，保留边界层修正的法向二阶导数。对任一修正量 $g$，扩散方程为 $-i\omega g=Dg''$，其中 $D$ 分别取 $\nu$ 和 $\chi$。取随 $x$ 衰减的解，使实际切向速度和温度扰动在壁面为零，得到

$$
\widehat v_y(x)=U\left(1-e^{-(1-i)x/\delta_\nu}\right),
\qquad
\widehat T'(x)=\Theta\left(1-e^{-(1-i)x/\delta_\chi}\right).
$$

单位壁面积上的平均耗散功率为

$$
\begin{aligned}
\mathcal D_\nu
&=\frac{\eta}{2}\int_0^\infty
|\partial_x\widehat v_y|^2\,\mathrm dx
=\frac{\eta|U|^2}{2\delta_\nu},\\
\mathcal D_\chi
&=\frac{\varkappa}{2T}\int_0^\infty
|\partial_x\widehat T'|^2\,\mathrm dx
=\frac{\varkappa|\Theta|^2}{2T\delta_\chi}.
\end{aligned}
$$

这里的 $1/2$ 来自周期平均，热耗散密度来自导热熵产生率乘以平衡温度 $T$。积分使用了 $\int_0^\infty |s e^{-sx}|^2\,\mathrm dx=|s|^2/(2\operatorname{Re}s)$，其中 $s=(1-i)/\delta$，积分结果为 $1/\delta$。

设 $\kappa_T,\kappa_S$ 分别为等温和绝热压缩率。由 $c_p-c_v=T\beta^2/(\rho\kappa_T)$、$\kappa_T/\kappa_S=c_p/c_v$ 和 $\kappa_S=1/(\rho c^2)$，可得 $T\beta^2c^2/c_p=c_p/c_v-1$。代入两项耗散功率得

$$
\mathcal D_\nu+\mathcal D_\chi
=\frac{|a|^2c^2\sqrt{2\omega}}{\rho}
\left[\sqrt{\nu}\sin^2\theta+
\sqrt{\chi}\left(\frac{c_p}{c_v}-1\right)\right].
$$

### 吸收的能量比例

入射速度振幅的大小为 $c|a|/\rho$，故单位壁面积上的平均入射功率为

$$
I_{\perp,\mathrm{in}}
=\frac{c^3|a|^2}{2\rho}\cos\theta.
$$

吸收比例即边界层耗散功率与入射功率之比

$$
\boxed{
\mathcal A=\frac{2\sqrt{2\omega}}{c\cos\theta}
\left[
\sqrt{\nu}\sin^2\theta+
\sqrt{\chi}\left(\frac{c_p}{c_v}-1\right)
\right].
}
$$

英文 OCR 的根号范围有误。黏性耗散正比于 $|U|^2$，所以 $\sin^2\theta$ 在根号外。热力学恒等式作用于温度振幅的平方，所以 $c_p/c_v-1$ 也在根号外。正入射时切向速度为零，只剩热边界层耗散。公式要求 $\mathcal A\ll1$，接近掠入射时须重新求反射振幅。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the plane of the wall as the plane x = 0, and the plane of incidence as the xy-plane. Let the angle of incidence (which equals the angle of reflection) be $\theta$ . The change in density in the incident wave at any given point on the surface (x = y = 0, say) is $\rho_{1} = Ae^{-i\omega t}$ . The reflected wave has the same amplitude, so that $\rho_{2} = \rho_{1}^{\prime}$ at the wall. The actual change in the fluid density, since both waves (incident and reflected) are propagated simultaneously, is $\rho' = 2Ae^{-i\omega t}$ . The fluid velocity in the wave is given by $v_{1} = c\rho_{1}'B_{1}/\rho$ , $v_{2} = c\rho_{2}'B_{2}/\rho$ . The total velocity on the wall, $v = v_{1} + v_{2}$ , is therefore $v = v_{c} = 2A \sin \theta \times ce^{-i\omega t}/\rho$ (or, more precisely, this is what the velocity is found to be when the correct boundary conditions at the wall in the presence of viscosity are not applied). The actual variation of the velocity $v_{s}$ near the wall is determined by formula (24.13), and the energy dissipation due to viscosity by formula (24.14), in which the above expression for v must be substituted for $v_{0}e^{-i\omega t}$ .

<!-- Source PDF p. 316 -->

The deviation $T'$ of the temperature from its mean value (which is the temperature of the wall), if calculated without using the correct boundary conditions at the wall, would be found to be (see (64.13)) $T' = 2Ac^2T\beta e^{-i\omega t} / c_p\rho$ . In reality, however, the temperature distribution is determined by the equation of thermal conduction, with the boundary condition $T' = 0$ for $x = 0$ , and is accordingly given by a formula entirely similar to (24.13).

On calculating the energy dissipation due to thermal conduction as the first term in formula (79.1), we obtain for the total energy dissipation per unit area of the wall

$$
\overline {{{E}}} _ {\mathrm{mech}} = - \frac {A ^ {2} c ^ {2} \sqrt {(2 \omega)}}{\rho} \left[ \sqrt {\chi \left(\frac {c _ {p}}{c _ {v}} - 1\right)} + \sqrt {\nu \sin^ {2} \theta} \right].
$$

The mean energy flux density incident on unit area of the wall from the incident wave is $c\rho\overline{v_{1}^{2}}\cos\theta=(c^{3}A^{2}/2\rho)\cos\theta$ . Hence the fraction of energy absorbed on reflection is

$$
\frac {2 \sqrt {(2 \omega)}}{c \cos \theta} \left[ \sqrt {\nu} \sin^ {2} \theta + \sqrt {\chi \left(\frac {c _ {p}}{c _ {v}} - 1\right)} \right].
$$

This expression is valid only if its value is small (since in deriving it we have supposed the amplitudes of the incident and reflected waves to be the same). This condition means that the angle of incidence $\theta$ must not be too near $\frac{1}{2}\pi$ .

---
