## 题面

> [中文第 7 卷 · §21 · 第 8 题 · 原书 PDF 第 112 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex) / [英文第 7 卷 · §21 · 第 8 题 · 原书 PDF 第 109 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex)

一根杆的一端固支，另一端自由。杆具有长条形截面，截面的主惯性矩满足 $I_2\gg I_1$。在自由端施加力 $f$，使杆在主平面 $xz$ 内弯曲，该平面的抗弯刚度为 $EI_2$。试确定临界力 $f_{\mathrm c}$，超过此值后，平面弯曲形状失稳，杆在 $yz$ 平面内发生侧向弯曲，同时产生扭转。

对宽为 $h$、高为 $b$ 的狭矩形截面，若 $b\gg h$，相应的刚度为

$$
EI_1=\frac{Ebh^3}{12},\qquad
EI_2=\frac{Eb^3h}{12},\qquad
C\simeq\frac{\mu bh^3}{3},
$$

其中 $E$ 为杨氏模量，$\mu$ 为剪切模量，$C$ 为扭转刚度。

## 解答

### 解题思路

截面略微扭转时，原有的平面弯矩会在弱弯曲轴上产生分量。侧向弯曲又会改变绕杆切线的力矩，因此可以联立侧向位移和扭转角的方程，寻找能够同时满足两端条件的最小载荷。

### 建立侧弯与扭转的耦合方程

设杆长为 $l$，固支端为 $z=0$，末端力沿固定的 $+x$ 方向。记 $X(z)$ 和 $Y(z)$ 分别为主平面内和侧向的位移，$Y_0=Y(l)$。记截面绕杆轴的转角为 $\varphi(z)$，撇号表示对 $z$ 求导。由于 $EI_2$ 远大于 $EI_1$ 和 $C$，求失稳时可采用主平面内仍为小挠度的近似，同时保留载荷 $f$ 与侧向扰动的乘积。

截面处的内力矩由末端力与力臂的叉积给出。在固定坐标系中，

$$
\boldsymbol M(z)
=\bigl(\boldsymbol r(l)-\boldsymbol r(z)\bigr)\times f\boldsymbol e_x
=\bigl(0,\ f(l-z),\ f(Y-Y_0)\bigr).
$$

所以给定中文材料中的 $M_\gamma$ 应为 $M_y$。设 $\xi,\eta$ 为随截面转动的主轴，$\zeta$ 沿杆的切线。小转角 $\varphi$ 使 $\xi$ 轴获得沿 $y$ 方向的分量 $\varphi$，而切线沿 $y$ 的分量为 $Y'$。将力矩投影到局部坐标轴上，保留所需的一阶项，得到

$$
M_\xi=f(l-z)\varphi,\qquad M_\eta=f(l-z),
\qquad
M_\zeta=f\bigl((l-z)Y'+Y-Y_0\bigr).
$$

由小挠度下的弯曲与扭转关系，

$$
\begin{aligned}
EI_2X''&=f(l-z),\\
EI_1Y''&=-f(l-z)\varphi,\\
C\varphi'&=f\bigl((l-z)Y'+Y-Y_0\bigr).
\end{aligned}
$$

第一式描述原有的平面弯曲。结合 $X'(0)=0$，其最大斜率为 $X'(l)=fl^2/(2EI_2)$。对第三式求导时，来自 $(l-z)Y'$ 的 $-Y'$ 与来自 $Y$ 的 $Y'$ 正好抵消。再代入第二式，得到

$$
C\varphi''=f(l-z)Y''
=-\frac{f^2}{EI_1}(l-z)^2\varphi,
$$

即

$$
\varphi''+k^2(l-z)^2\varphi=0,
\qquad
k=\frac{f}{\sqrt{EI_1C}}.
$$

固支端要求 $\varphi(0)=0$，自由端的扭矩为零，要求 $\varphi'(l)=0$。求得 $\varphi$ 后，可以由第二式和 $Y(0)=Y'(0)=0$ 恢复 $Y$。扭转方程在求导前后的等价性由自由端保证，因为第三式的右端在 $z=l$ 也恰为零。

### 求最小临界力

令 $s=l-z$，取 $x=ks^2/2$，并写成 $\varphi=\sqrt{s}\,v(x)$。代入得到

$$
x^2v_{xx}+xv_x+\left(x^2-\frac{1}{16}\right)v=0,
$$

所以

$$
\varphi(s)=\sqrt{s}\left[
aJ_{1/4}\left(\frac{ks^2}{2}\right)+
bJ_{-1/4}\left(\frac{ks^2}{2}\right)
\right].
$$

在自由端 $s=0$ 附近，第一支的首项正比于 $s$，第二支的首项为常数，下一项为 $O(s^4)$。因此零扭矩条件令 $a=0$。固支端 $s=l$ 的零转角条件给出

$$
J_{-1/4}\left(\frac{kl^2}{2}\right)=0.
$$

随 $f$ 增大，最先出现非零侧弯和扭转解的载荷对应 $J_{-1/4}$ 的最小正零点 $j_{-1/4,1}\simeq2.006$。因此

$$
\boxed{
f_{\mathrm c}
=\frac{2j_{-1/4,1}}{l^2}\sqrt{EI_1C}
\simeq\frac{4.01}{l^2}\sqrt{EI_1C}.
}
$$

在此载荷下，主平面内的最大斜率约为 $2.006\sqrt{EI_1C}/EI_2\ll1$，与所用近似一致。微分方程给出的贝塞尔阶数为 $\pm1/4$。给定英文材料中的 $\pm1/2$ 与该方程不符，其临界力式中的长度因子也应为根号外的 $l^{-2}$，因为 $EI_1$ 和 $C$ 的量纲均为力乘长度平方。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since the rigidity $EI_{2}$ is large compared with $EI_{1}$ (and with the torsional rigidity $C$ ), $\dagger$ the instability as regards sideways bending occurs while the deflection in the $xz$ -plane is still small. To determine the point where instability sets in, we must form the equations for slight sideways bending of the rod, retaining the terms proportional to the products of the force $f$ in the $xz$ -plane and the small displacements. Since there is a concentrated force only at the free end of the rod, we have $\mathbf{F} = \mathbf{f}$ at all points, and at the free end ( $z = l$ ) the moment $\mathbf{M} = 0$ ; from formula (19.6) we find the components of the moment relative to a fixed system of co-ordinates $x, y, z$ : $M_x = 0$ , $M_y = (l - z)f$ , $M_z = (Y - Y_0)f$ , where $Y_0 = Y(l)$ . Taking the components along co-ordinate axes $\xi, \eta, \zeta$ fixed at each point to the rod, we obtain as far as the first-order terms in the displacements $M_\xi = \phi(l - z)f$ , $M_\eta = (l - z)f$ , $M_\zeta = (l - z)f \, \mathrm{d}Y/\mathrm{d}z + f(Y - Y_0)$ , where $\phi$ is the total angle of rotation of a cross-section of the rod under torsion; the torsion angle $\tau = \mathrm{d}\phi/\mathrm{d}z$ is not constant along the rod. According to (18.6) and (18.9), however, we have for a small deflection

$$
M _ {\xi} = - E I _ {1} Y ^ {\prime \prime}, \quad M _ {\eta} = E I _ {2} X ^ {\prime \prime}, \quad M _ {\zeta} = C \phi^ {\prime};
$$

comparing, we obtain the equations of equilibrium

$$
\begin{array}{c} E I _ {2} X ^ {\prime \prime} = (l - z) f, \qquad E I _ {1} Y ^ {\prime \prime} = - \phi (l - z) f, \\ C \phi^ {\prime} = (l - z) f Y ^ {\prime} + (Y - Y _ {0}) f. \end{array}
$$

The first of these equations gives the main bending of the rod, in the $xz$ -plane; we require the value of $f$ for which non-zero solutions of the second and third equations appear. Eliminating $Y$ , we find

$$
\phi^ {\prime \prime} + k ^ {2} (l - z) ^ {2} \phi = 0, \quad k ^ {2} = f ^ {2} / E I _ {1} C.
$$

The general integral of this equation is

$$
\phi = a \sqrt {(l - z)} J _ {\frac {1}{2}} [ \frac {1}{2} k (l - z) ^ {2} ] + b \sqrt {(l - z)} J _ {- \frac {1}{2}} [ \frac {1}{2} k (l - z) ^ {2} ].
$$

At the clamped end $(z=0)$ we must have $\phi=0$ , and at the free end the twisting moment $C\phi^{\prime}=0$ . From the second condition we have a=0, and then the first gives $J_{-\frac{1}{2}}(\frac{1}{2}kl^{2})=0$ . The smallest root of this equation is $\frac{1}{2}kl^{2}=2\cdot006$ , whence $f_{cr}=4\cdot01\sqrt{(EI_{1}C)/l^{2}}$ .

† For example, for a narrow rectangular cross-section of sides $b$ and $h$ ( $b \gg h$ ), we have $EI_1 = bh^3 E / 12$ , $EI_2 = b^3 hE / 12$ , $C = bh^3 \mu / 3$ .

---
