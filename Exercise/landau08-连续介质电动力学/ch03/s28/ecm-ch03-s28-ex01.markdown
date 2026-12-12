## 题面

> [中文第 8 卷 · §28 · 第 1 题 · 原书 PDF 第 151 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch03-ex-s28-problems.tex) / [英文第 8 卷 · §28 · 第 1 题 · 原书 PDF 第 117 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch03-ex-s28-problems.tex)

两块由同一种金属 $A$ 制成的平行平板浸在电解质 $AX$ 的溶液中。求稳恒电流密度与两板间所加电势差的关系。设板间输运可视为沿板面法线的一维过程，并在等温近似下忽略液体运动所引起的高阶压强变化。

## 解答

### 解题思路

每通过一个离子的电荷，就有相应质量的金属从一块板输往另一块板，所以稳恒电流也规定了金属质量流。先从质量通量求浓度梯度，再用单位面积的电功率等于板间耗散功率求电压。

### 用质量守恒确定浓度梯度

取 $x$ 轴从电极 1 指向电极 2，板间距为 $l$，$j$ 为沿 $x$ 的有符号电流密度，$\mathcal E$ 为电极 1 相对电极 2 的电势差。记 $c$ 为溶液中金属组分的质量分数，$\rho$ 为溶液质量密度，$D$ 为扩散系数，$\beta$ 为电流对金属扩散通量的耦合系数。离子 $A^+$ 的质量和电荷分别记为 $m$ 和 $e>0$。

在题设的稳恒输运模型中，金属在一极溶解、在另一极沉积，溶剂相对于电极静止。金属的总质量通量为 $(m/e)j$。质量平均速度 $v$ 由总质量通量 $\rho v$ 定义，所以这里有 $\rho v=(m/e)j$。相对于质量平均运动的金属扩散通量记为 $i$。在等温、等压近似下，

$$
i=-\rho D\frac{\mathrm dc}{\mathrm dx}+\beta j,\qquad
i+\rho vc=\frac{m}{e}j.
$$

将两式相接，得到

$$
\rho D\frac{\mathrm dc}{\mathrm dx}=g(c)j,\qquad
g(c)=\beta-\frac{m}{e}(1-c).
$$

$\beta$ 与 $m/e$ 具有相同的量纲，即质量除以电荷。稳恒电荷守恒使 $j$ 在溶液中为常数。设 $c_1=c(0)$、$c_2=c(l)$，当浓度沿程变化且可用作积分变量时，分离变量给出

$$
\boxed{jl=\int_{c_1}^{c_2}\frac{\rho D}{g(c)}\,\mathrm dc}.
$$

### 用能量耗散求电势差

记 $\sigma$ 为溶液电导率，$\zeta$ 为与组分质量分数 $c$ 共轭的比化学势变量，$\zeta_c=(\partial\zeta/\partial c)_{T,p}$。在本题采用的扩散电输运关系中，体积耗散率为

$$
\frac{j^2}{\sigma}+\rho D\zeta_c\left(\frac{\mathrm dc}{\mathrm dx}\right)^2.
$$

对于题设所用的理想电极模型，板间单位面积的输入电功率 $j\mathcal E$ 等于溶液内的耗散功率。用 $\rho D\,\mathrm dc/\mathrm dx=g(c)j$，对于 $j\ne0$ 可得

$$
\begin{aligned}
j\mathcal E
&=\int_0^l
\left[\frac{j^2}{\sigma}+\rho D\zeta_c\left(\frac{\mathrm dc}{\mathrm dx}\right)^2\right]\mathrm dx,\\
\mathcal E
&=\int_0^l\frac{j}{\sigma}\,\mathrm dx
+\int_{c_1}^{c_2}\zeta_c\,g(c)\,\mathrm dc.
\end{aligned}
$$

第一项是欧姆电势降。第二项是浓度差对应的电动势贡献，在给定温度和压强下只依赖端点浓度，有浓差电池电动势的形式。再把第一项也改用浓度积分，得到

$$
\boxed{
\mathcal E=
\int_{c_1}^{c_2}\frac{\rho D}{\sigma\,g(c)}\,\mathrm dc
+\int_{c_1}^{c_2}\zeta_c\,g(c)\,\mathrm dc}.
$$

这与板间距积分一起给出 $j$ 和 $\mathcal E$ 的隐式关系。具体求值还需结合溶液的浓度条件。例如，若板间溶液封闭且稳态下两极溶解和沉积的金属质量相等，则初始金属含量给定 $\int_0^l\rho c\,\mathrm dx$。当浓度均匀且 $g(c)=0$ 时，含 $1/g(c)$ 的浓度积分应改用原来的空间积分，此时扩散耗散为零。

### 小电流下的有效电阻率

把浓度梯度直接代入空间形式，可写成

$$
\frac{\mathcal E}{lj}
=\frac1l\int_0^l
\left[\frac{1}{\sigma}+\frac{\zeta_c\,g(c)^2}{\rho D}\right]\mathrm dx.
$$

小电流下，板间浓度仅在零电流时的均匀浓度 $c_0$ 附近微小变化，因而线性响应的有效电阻率为

$$
\boxed{
\lim_{j\to0}\frac{\mathcal E}{lj}
=\left.
\left[
\frac{1}{\sigma}
+\frac{1}{\rho D}\frac{\partial\zeta}{\partial c}
\left(\beta-\frac{m}{e}(1-c)\right)^2
\right]\right|_{c=c_0}}.
$$

在热力学稳定的溶液中 $\zeta_c>0$，所以维持稳恒浓度梯度所需的扩散耗散使有效电阻率增加。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When the current passes, metal is dissolved from one plate and deposited on the other. The solvent (water) remains at rest, and a mass flux of metal of density $\dagger$ $\rho v = jm/e$ occurs in the solution, where j is the electric current density, and m and e are the mass and charge of an ion $A^{+}$ . This flux is also given by $i + \rho rc$ , where i is as shown in (28.3); assuming the pressure constant throughout the liquid, we have

$$
\rho D \frac {\mathrm{d} c}{\mathrm{d} x} = \left[ \beta - \frac {m}{e} (1 - c) \right] j,\tag{1}
$$

where $x$ is the coordinate in the direction of a line joining the electrodes. Since $j =$ constant in the solution, this gives

$$
j l = \int_ {c _ {1}} ^ {c _ {2}} \frac {\rho D \mathrm{d} c}{\beta - m (1 - c) / e},\tag{2}
$$

where $c_{1}, c_{2}$ are the concentrations at the surfaces of the plates, and $l$ is the distance between them.

where $c_{1}, c_{2}$ are the concentrations in the solution of the plate. The potential difference $\mathcal{E}$ between the plates is most simply found from the total amount of energy $Q$ dissipated per unit time and unit area of the plates, which must equal $j\mathcal{E}$ . By (28.1), (28.2) we have

$$
Q = T \frac {\mathrm{d} \mathcal {S}}{\mathrm{d} t} = \int \left\{\frac {j ^ {2}}{\sigma} + \rho D \frac {\partial \zeta}{\partial c} \left(\frac {\mathrm{d} c}{\mathrm{d} x}\right) ^ {2} \right\} \mathrm{d} x = j \mathcal {E},
$$

and therefore, using (1),

$$
\mathcal {E} = \int_ {c _ {1}} ^ {c _ {2}} \frac {\rho D \mathrm{d} c}{\sigma (\beta - m (1 - c) / e)} + \int_ {c _ {1}} ^ {c _ {2}} \frac {\partial \zeta}{\partial c} \left[ \beta - \frac {m}{e} (1 - c) \right] \mathrm{d} c.\tag{3}
$$

Formulae (2) and (3) implicitly solve the problem.

If the current $j$ is small, the concentration difference $c_{2} - c_{1}$ is also small. Replacing the integrals by $c_{2} - c_{1}$ times the integrands, we find the effective specific resistance of the solution:

$$
\frac {\mathcal {E}}{l j} = \frac {1}{\sigma} + \frac {1}{\rho D} \frac {\partial \zeta}{\partial c} \left[ \beta - \frac {m}{e} (1 - c) \right] ^ {2}.
$$

The first term in (3) gives the potential drop $\left(\int(j/\sigma)\,\mathrm{d}x\right)$ due to the passage of the current. The second term is the e.m.f. due to the concentration gradient in the solution (in a certain sense analogous to the thermo-e.m.f.). This latter expression is independent of the conditions of the particular one-dimensional problem considered, and is the general expression for the e.m.f. of a “concentration cell”.

<!-- Source footnote, PDF p. 118 -->
† It may be recalled that the hydrodynamic velocity v in a solution is defined so that $\rho v$ is the momentum of unit volume of the liquid; see FM, §57. Hence the fact that in this case only the dissolved metal is moving (relative to the electrodes) does not affect the calculation of $\rho v$ .

<!-- Source footnote, PDF p. 118 -->
‡ The change in pressure due to the motion of the liquid gives only terms of a higher order of smallness.

---
