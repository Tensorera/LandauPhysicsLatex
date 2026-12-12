## 题面

> [中文第 8 卷 · §34 · 第 1 题 · 原书 PDF 第 174 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex) / [英文第 8 卷 · §34 · 第 1 题 · 原书 PDF 第 137 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex)

求具有圆截面的闭合细导线的自感。导线横截面半径为 $a$，全长为 $l$，材料的磁导率为 $\mu_i$。本节第 1—6 题均取周围介质的磁导率 $\mu_e=1$，采用高斯单位制。

提示：可把积分分成近处和远处两部分。计算细圆环的电容时也用过类似方法（§2 习题 4）。

## 解答

### 解题思路

将自感分为导线内部和外部磁场的贡献。内部可用安培定律求场，外部则在细线近似下用轴线积分描述。轴线积分在两点靠近时出现对数，需用有限截面的局部积分确定准确的截断距离。

### 导线内部的自感

设总电流为 $J$，按稳恒电流在局部圆截面上均匀分布来计算。细线近似要求 $a$ 远小于回路的局部曲率半径，且彼此远离的弧段之间的距离也远大于 $a$。在这一近似下，每段导线内部的场可按直圆柱计算。

记距局部轴线的距离为 $\rho$。半径为 $\rho$ 的安培环路包围的电流为 $J\rho^2/a^2$，故

$$
H_\varphi(\rho)=\frac{2J\rho}{ca^2},\qquad 0\leq\rho\leq a.
$$

高斯单位制中，自感 $L$ 与总磁场能量 $\mathcal F$ 的关系为 $\mathcal F=LJ^2/(2c^2)$。内部磁场能量和相应的自感为

$$
\mathcal F_i
=\frac{\mu_i}{8\pi}\,l\int_0^a
\left(\frac{2J\rho}{ca^2}\right)^2 2\pi\rho\,\mathrm d\rho
=\frac{\mu_i lJ^2}{4c^2},
\qquad
L_i=\frac{\mu_i l}{2}.
$$

### 用有限截面确定外部积分的截断距离

在所保留的精度下，外场由各截面的总电流决定。近处的场按直导线处理，截面外的安培环路始终包围总电流 $J$。远处的场则只需取电流分布的轴线近似。因此可用均匀分布在导线表面的辅助电流来计算外场能量。此时局部直导线的内部场为零，利用式 (33.2) 的能量积分 $\mathcal F=(1/2c)\int\boldsymbol j\cdot\boldsymbol A\,\mathrm dV$，得到

$$
\mathcal F_e\simeq\frac{J}{2c}\oint
\overline{\boldsymbol A}_a(s)\cdot\mathrm d\boldsymbol l(s).
$$

这里 $s$ 为轴线弧长，$\mathrm d\boldsymbol l(s)$ 是轴线线元，$\overline{\boldsymbol A}_a$ 是该截面圆周上的矢势平均值。

选取一个中间长度 $\Delta$，使 $a\ll\Delta$，同时 $\Delta$ 远小于回路的局部曲率半径和非相邻线段间距。近处可沿切线积分。设观察点与源点在横截面内相距 $d_\perp$，近处对沿切线的矢势贡献包含积分

$$
\int_{-\Delta}^{\Delta}
\frac{\mathrm du}{\sqrt{d_\perp^2+u^2}}
=2\operatorname{arsinh}\frac{\Delta}{d_\perp}
\simeq 2\ln\frac{2\Delta}{d_\perp}.
$$

对表面电流，若源点与观察点在截面内的角差为 $\beta$，则 $d_\perp=2a|\sin(\beta/2)|$。圆周平均满足

$$
\frac1{2\pi}\int_0^{2\pi}\ln\frac{d_\perp}{a}\,\mathrm d\beta=0,
$$

这里用到了 $\int_0^\pi\ln(\sin v)\,\mathrm dv=-\pi\ln 2$，该积分可由 $\sin(2v)=2\sin v\cos v$ 和 $v\mapsto\pi/2-v$ 得到。于是平均后的近处贡献为 $2\ln(2\Delta/a)$，与把源电流集中在轴线上并在离轴 $a$ 处取矢势所得的结果相同。这个对数也恰等于

$$
2\int_{a/2}^{\Delta}\frac{\mathrm du}{u}=2\ln\frac{2\Delta}{a}.
$$

远处可忽略截面半径，用两轴线点之间的距离 $R=|\boldsymbol x(s)-\boldsymbol x(s')|$。将远处积分与上述近处积分相加，$\Delta$ 消去，得到

$$
\overline{\boldsymbol A}_a(s)\simeq\frac{J}{c}
\oint_{R>a/2}\frac{\mathrm d\boldsymbol l(s')}{R}.
$$

### 合成总自感

代入 $\mathcal F_e$，再加上内部自感，得到

$$
L\simeq \frac{\mu_i l}{2}
+\iint_{R>a/2}\frac{\mathrm d\boldsymbol l\cdot\mathrm d\boldsymbol l'}{R}.
$$

双重积分遍及轴线上距离大于 $a/2$ 的所有有序点对。两项都具有长度量纲，符合高斯单位制中自感的量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The magnetic field in the wire can be taken to be the same as that inside an infinite straight cylinder: $H = 2Jr / ca^2$ , where $r$ is the distance from the axis of the wire and $a$ its radius. Hence we find the internal part of the self-inductance:

$$
L _ {i} = \frac {2 c ^ {2}}{J ^ {2}} \frac {\mu_ {i}}{8 \pi} \int H ^ {2} \mathrm{d} V = \frac {1}{2} l \mu_ {i},\tag{1}
$$

where l is the length of the wire.

To calculate $I_{e}$ , we notice that the field outside a thin wire is independent of the distribution of current over its cross-section. In particular, the energy $\mathcal{F}_e$ of the external magnetic field is unchanged if we assume that the current flows only on the surface of the wire. The field inside the wire is then zero, and $\mathcal{F}_e$ may be calculated as the total energy from formula (33.2). On account of the assumed surface distribution of the current, the integral in this formula becomes a line integral along the axis of the wire, and sothe external part of the self-inductance is

$$
L _ {e} = \frac {2 c ^ {2}}{J ^ {2}} \frac {J}{2 c} \oint [ \mathbf {A} ] _ {r = a} \cdot d \mathbf {l},
$$

where the value of A in the integrand is taken at the surface of the wire. In obtaining this formula we also use the fact that, in the approximation used here, the field is constant along the perimeter of a cross-section.

Having reduced the problem to that of calculating A for $r = a$ , we now make a different assumption concerning the current distribution, namely that the whole current $J$ flows along the axis of the wire. The field on the surface of the wire is, in the approximation considered, unchanged by this assumption (nor would it be changed for a straight wire of circular cross-section). Then, by formula (30.14), we have

$$
[ \mathrm{A} ] _ {r = a} = \frac {J}{c} \left[ \oint \frac {\mathrm{d} \mathbf {l}}{R} \right] _ {r = a},
$$

where $R$ is the distance from the element d1 of the axis to a given point on the surface of the wire. We divide the integral into two parts, one for which $R > \Delta$ and the other for which $R < \Delta$ , where $\Delta$ is a distance small compared with the dimension of the circuit but large compared with the radius $\alpha$ of the wire. In the integral where $R > \Delta$ , a may be neglected and $R$ taken simply as the distance between two points on the circuit. The vector integral where $R < \Delta$ may be assumed to be along the tangent at the point considered. Denoting by t the unit vector in that direction, we have

$$
\begin{array}{r l} & {\left[ \int_ {R <   \Delta} \frac {\mathrm{d} \mathbf {l}}{R} \right] _ {r = a} \cong \mathfrak {t} \int_ {- \Delta} ^ {\Delta} \frac {\mathrm{d} l}{\sqrt {(a ^ {2} + l ^ {2})}} = 2 \mathfrak {t} \sinh^ {- 1} (\Delta / a)} \\ & {\qquad \cong 2 \mathfrak {t} \log (2 \Delta / a),} \end{array}
$$

<!-- Source PDF p. 138 -->

This expression can be written as the integral

$$
\int_ {\Delta > R > \frac {1}{2} a} \mathrm{d} 1 / R,
$$

where $R$ is again the distance between points on the circuit. Adding the two integrals for $R > \Delta$ and $R < \Delta$ , we obtain

$$
[ \mathrm{A} ] _ {r = a} = \frac {J}{c} \int_ {R > \frac {1}{2} a} \frac {\mathrm{d} \mathbf {I}}{R},
$$

from which the arbitrary parameter $\Delta$ has disappeared, as it should.

The final result is therefore

$$
L _ {e} = \iint_ {R > \frac {1}{2} a} \frac {\mathrm{d} 1 \cdot \mathrm{d} 1 ^ {\prime}}{R}.\tag{2}
$$

The integration here extends over all pairs of points on the circuit whose distance apart exceeds $\frac{1}{2} a$ .

<!-- Source footnote, PDF p. 137 -->
$\dagger$ In Problems 1–6 we assume $\mu_{e}=1$ .

<!-- Source footnote, PDF p. 137 -->
‡ A similar procedure was used to calculate the capacitance of a thin ring in §2, Problem 4.

---
