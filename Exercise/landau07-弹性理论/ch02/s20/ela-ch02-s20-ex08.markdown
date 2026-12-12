## 题面

> [中文第 7 卷 · §20 · 第 8 题 · 原书 PDF 第 107 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex) / [英文第 7 卷 · §20 · 第 8 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex)

一根圆截面细杆在自然状态下呈圆弧形，在径向外力作用下于原平面内弯曲。按忽略杆的总伸长的小挠度近似，推导平衡方程。

## 解答

### 解题思路

杆本来就有曲率，因此弯曲能取决于变形前后的曲率差。先把曲率差写成径向挠度的函数，再在总长不变的约束下对弯曲能和径向外力做功取变分。

### 曲率变化与总长约束

以圆弧中心为极坐标原点，设自然半径为 $a$，中心角为 $\varphi_0$。变形后的杆轴写成 $r=a+\zeta(\varphi)$，$\zeta$ 以径向向外为正，撇号表示对 $\varphi$ 求导。平面曲线的曲率为

$$
\frac1R=\frac{r^2-rr''+2(r')^2}{[r^2+(r')^2]^{3/2}}.
$$

分子到一阶为 $a^2+2a\zeta-a\zeta''$，分母到一阶为 $a^3+3a^2\zeta$，因此

$$
\frac1R-\frac1a=-\frac{\zeta+\zeta''}{a^2}.
$$

设 $E$ 为杨氏模量，$I$ 为截面面积惯性矩。弯曲能已是曲率变化的二次量，其积分中的弧长元可取自然状态的 $a\,\mathrm d\varphi$。于是

$$
U_{\mathrm b}=\frac{EI}{2a^3}
\int_0^{\varphi_0}(\zeta+\zeta'')^2\,\mathrm d\varphi.
$$

当两端的角位置差保持不变时，弧长元在一阶近似下为 $\sqrt{r^2+(r')^2}\,\mathrm d\varphi\simeq(a+\zeta)\,\mathrm d\varphi$，所以总长不变给出

$$
\int_0^{\varphi_0}\zeta\,\mathrm d\varphi=0.
$$

这个约束对闭环也成立。对开弧，若端点可以发生相对切向位移，总长约束还要计入两端切向位移之差。设切向位移为 $v$，一阶长度变化为 $\int_0^{\varphi_0}\zeta\,\mathrm d\varphi+v(\varphi_0)-v(0)$。下文采用两端切向位移之差为零的情形。

### 平衡方程与端部内力

设 $K_r(\varphi)$ 为单位长度上的径向外力，以向外为正。用常数 $a\alpha$ 作为总长约束的拉格朗日乘子，虚功方程为

$$
\delta U_{\mathrm b}
-a\int_0^{\varphi_0}K_r\,\delta\zeta\,\mathrm d\varphi
+a\alpha\int_0^{\varphi_0}\delta\zeta\,\mathrm d\varphi=0.
$$

令 $g=\zeta+\zeta''$。将弯曲能变分中含有 $\delta\zeta''$ 的项分部积分两次，得

$$
\begin{aligned}
0={}&\int_0^{\varphi_0}
\left[\frac{EI}{a^3}(g+g'')-a K_r+a\alpha\right]
\delta\zeta\,\mathrm d\varphi\\
&+\frac{EI}{a^3}
\left[g\,\delta\zeta'-g'\,\delta\zeta\right]_0^{\varphi_0}.
\end{aligned}
$$

弧内的 $\delta\zeta$ 可以任意选取，因而平衡方程为

$$
\boxed{
\frac{EI}{a^4}\bigl(\zeta^{(4)}+2\zeta''+\zeta\bigr)-K_r+\alpha=0.
}
\tag{1}
$$

常数 $\alpha$ 与 $K_r$ 同量纲，由总长约束连同端部条件确定。按端部虚功写成 $[M\,\delta\zeta'/a+F\,\delta\zeta]_0^{\varphi_0}$ 的符号约定，弯矩和剪力为

$$
\boxed{
M=\frac{EI}{a^2}(\zeta+\zeta''),\qquad
F=-\frac{EI}{a^3}(\zeta'+\zeta''').
}
$$

角导数 $\delta\zeta'$ 除以 $a$ 才是对应的小转角，因此英文弯矩式中的分母 $a^3$ 应为 $a^2$。这样也有 $F=-\mathrm dM/\mathrm ds$，其中 $\mathrm ds=a\,\mathrm d\varphi$。对于无载且端部也无力、无力偶的自由杆，刚体平移和转动不改变曲率。平移的径向分量具有 $\cos\varphi$、$\sin\varphi$ 的形式，绕圆心的刚体转动体现为切向位移。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Taking the origin of polar co-ordinates r, $\phi$ at the centre of the circle, we write the equation of the deformed rod as $r = a + \zeta(\phi)$ , where a is the radius of the arc and $\zeta$ a small radial displacement. Using the expression for the radius of curvature in polar co-ordinates, we find as far as the first order in $\zeta$

$$
\frac {1}{R} = \frac {r ^ {2} - r r ^ {\prime \prime} + 2 r ^ {\prime 2}}{(r ^ {2} + r ^ {\prime 2}) ^ {3 / 2}} \approx \frac {1}{a} - \frac {\zeta + \zeta^ {\prime \prime}}{a ^ {2}},
$$

where the prime denotes differentiation with respect to $\phi$ . According to (18.11), the elastic bending energy is

$$
F _ {\mathrm{rod}} = \frac {1}{2} E I \int_ {0} ^ {\phi_ {0}} \left(\frac {1}{R} - \frac {1}{a}\right) ^ {2} a \mathrm{d} \phi = \frac {E I}{2 a ^ {3}} \int_ {0} ^ {\phi_ {0}} (\zeta + \zeta^ {\prime \prime}) ^ {2} \mathrm{d} \phi ,
$$

$\phi_{0}$ being the angle subtended by the arc at its centre. The equation of equilibrium is obtained from the variational principle

$$
\delta F _ {\mathrm{rod}} - \int_ {0} ^ {\phi_ {0}} \delta \zeta K _ {r} a \mathrm{d} \phi = 0,
$$

where $K_{r}$ is the external radial force per unit length, with the auxiliary condition

$$
\int_ {0} ^ {\phi_ {0}} \zeta d \phi = 0,
$$

which is, in this approximation, the statement of the fact that the total length of the rod is unchanged, i.e. it undergoes no general extension. Using LAGRANGE's method, we put

$$
\delta F _ {\mathrm{rod}} - \int_ {0} ^ {\phi_ {0}} a K _ {r} \delta \zeta \mathrm{d} \phi + a \alpha \int_ {0} ^ {\phi_ {0}} \delta \zeta \mathrm{d} \phi = 0,
$$

where $\alpha$ is a constant. Varying the integrand in $F_{rod}$ and integrating the $\delta\zeta''$ term twice by parts, we obtain

$$
\int \left\{\frac {E I}{a ^ {3}} \left(\zeta + 2 \zeta^ {\prime \prime} + \zeta^ {(1 v)}\right) - a K _ {r} + \alpha a \right\} \delta \zeta d \phi +
$$

$$
+ \frac {E I}{a ^ {3}} [ (\zeta + \zeta^ {\prime \prime}) \delta \zeta^ {\prime} ] - \frac {E I}{a ^ {3}} [ (\zeta^ {\prime} + \zeta^ {\prime \prime \prime}) \delta \zeta ] = 0.
$$

Hence we find the equation of equilibrium†

$$
E I (\zeta^ {(\mathrm{iv})} + 2 \zeta^ {\prime \prime} + \zeta) / a ^ {4} - K _ {r} + \alpha = 0,\tag{1}
$$

the shearing force $F = -EI(\zeta' + \zeta''') / a^3$ , and the bending moment $M = EI(\zeta + \zeta'') / a^3$ ; cf. the end of §20. The constant $\alpha$ is determined from the condition that the rod as a whole is not stretched.

† In the absence of external forces, $K_{r}=0$ and $\alpha=0$ ; the non-zero solutions of the resulting homogeneous equation correspond to a simple rotation or translation of the whole rod.

---
