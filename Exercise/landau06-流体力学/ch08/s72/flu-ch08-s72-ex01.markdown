## 题面

> [中文第 6 卷 · §72 · 第 1 题 · 原书 PDF 第 326 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s72-problems.tex) / [英文第 6 卷 · §72 · 第 1 题 · 原书 PDF 第 287 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s72-problems.tex)

声波的速度势只依赖于两个空间坐标 $x,y$ 和时间 $t$。导出由初始速度势及其初始时间导数确定此后速度势的公式。

## 解答

### 解题思路

把二维初始场视为沿 $z$ 方向恒定的三维初始场，就能用三维波动方程的球面平均公式。球面的上下两半都投影到同一个圆盘，关键是求出球面立体角与圆盘面积元之间的换算因子。

### 将三维球面平均化为圆盘积分

令 $O=(x,y,0)$ 为观察点，$\varphi_0$ 和 $\dot\varphi_0$ 分别为初始速度势和初始时间导数，$c$ 为声速。三维波动方程的初值公式为

$$
\varphi(O,t)=
\frac{\partial}{\partial t}
\left[\frac{t}{4\pi}\int_{S^2}\varphi_0(O+ct\,\boldsymbol n)\,\mathrm d\Omega\right]
+\frac{t}{4\pi}\int_{S^2}\dot\varphi_0(O+ct\,\boldsymbol n)\,\mathrm d\Omega,
$$

其中 $\boldsymbol n$ 是单位球面上的方向，$\mathrm d\Omega$ 是立体角元。设积分点的平面坐标为 $(\xi,\eta)$，并记

$$
s^2=(x-\xi)^2+(y-\eta)^2,\qquad
D_t=\{(\xi,\eta):s<ct\}.
$$

半径为 $ct$ 的球面上，投影到 $(\xi,\eta)$ 的两点高度分别为 $\pm\sqrt{(ct)^2-s^2}$。球面面积元 $\mathrm dS$ 满足 $\mathrm dS=(ct)^2\mathrm d\Omega$，其平面投影为 $\mathrm d\xi\,\mathrm d\eta=|n_z|\,\mathrm dS$，其中 $|n_z|=\sqrt{(ct)^2-s^2}/(ct)$。因此，每个半球贡献的立体角元是

$$
\mathrm d\Omega=
\frac{\mathrm d\xi\,\mathrm d\eta}{ct\sqrt{(ct)^2-s^2}}.
$$

初始场与 $z$ 无关，上下半球贡献相等。代入并合并系数，得到

$$
\boxed{
\begin{aligned}
\varphi(x,y,t)
={}&\frac{1}{2\pi c}\frac{\partial}{\partial t}
\iint_{D_t}\frac{\varphi_0(\xi,\eta)}{\sqrt{(ct)^2-s^2}}\,
\mathrm d\xi\,\mathrm d\eta\\
&+\frac{1}{2\pi c}
\iint_{D_t}\frac{\dot\varphi_0(\xi,\eta)}{\sqrt{(ct)^2-s^2}}\,
\mathrm d\xi\,\mathrm d\eta .
\end{aligned}}
$$

第一项的时间导数作用于整个圆盘积分。若要在积分号内求导，可先令 $(\xi,\eta)=(x,y)+ct\,\boldsymbol q$，把积分域固定为单位圆盘。以常值初始数据检验归一化时，核的圆盘积分为 $2\pi ct$，公式给出 $\varphi=\varphi_0+t\dot\varphi_0$。

### 前波阵面与波尾

若两项初始数据都只支撑在平面上的有限区域 $C$ 内，则在三维空间中，它们支撑在母线平行于 $z$ 轴的柱形区域内。设观察点 $O$ 到 $C$ 的最短距离为 $d$（图44）。当 $t<d/c$ 时，圆盘与初始扰动区域没有交集，故速度势为零。$d/c$ 是扰动最早可能到达的时刻。

圆盘越过 $C$ 的最远点以后，积分仍覆盖整个 $C$。此时核在 $C$ 上满足 $1/\sqrt{(ct)^2-s^2}=1/(ct)+O(t^{-3})$。因此，初始时间导数项通常留下 $1/t$ 量级的波尾，初始势项通常留下 $1/t^2$ 量级的波尾。特定数据可使这些系数抵消，甚至使某个观察点始终为零。二维波动方程一般有前波阵面和逐渐衰减的波尾，没有三维球面传播所具有的有限时刻后波阵面（参看 §71）。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. An element of area of a sphere with radius $ct$ can be written $\mathrm{df} = c^2 t^2$ do, where $do$ is an element of solid angle. The projection of $df$ on the $xy$ -plane is $\mathrm{dx}dy = \mathrm{df}\sqrt{[(ct)^2 - \rho^2] / ct}$ , where $\rho$ is the distance of the point $x,y$ from the centre of the sphere. Comparing the two expressions, we can write $\mathrm{do} = \mathrm{dx}dy / ct\sqrt{[(ct)^2 - \rho^2]}$ . Denoting by $x,y$ the coordinates of the point where we seek the value of $\phi$ , and by $\xi,\eta$ the coordinates of a variable point in the region of integration, we can therefore replace $do$ in the general formula (72.5) by $\mathrm{d}\xi \mathrm{d}\eta / ct\sqrt{[(ct)^2 - (x - \xi)^2 - (y - \eta)^2]}$ , doubling the resulting expression because $dx dy$ is the projection of two elements of area on opposite sides of the $xy$ -plane. Thus

$$
\begin{array}{l} \phi (x, y, z, t) = \frac {1}{2 \pi c} \frac {\partial}{\partial t} \iint \frac {\phi_ {0} (\xi , \eta) d \xi d \eta}{\sqrt {[ (c t) ^ {2} - (x - \xi) ^ {2} - (y - \eta) ^ {2} ]}} + \\ \quad + \frac {1}{2 \pi c} \iint \frac {\dot {\phi} _ {0} (\xi , \eta) d \xi d \eta}{\sqrt {[ (c t) ^ {2} - (x - \xi) ^ {2} - (y - \eta) ^ {2} ]}}, \end{array}
$$

<!-- Source PDF p. 288 -->

where the integration is over a circle centred at O, with radius ct. If $\phi_{0}$ and $\phi_{0}$ are zero except in a finite region C of the xy-plane (or, more exactly, except in a cylindrical region with its generators parallel to the z-axis), the oscillations at the point O (Fig. 44) begin at time t = d/c, where d is the least distance from O to a point in the region. After this time, however, circles with radius ct > d centred at O will always enclose part or all of the region C, and $\phi$ will tend only asymptotically to zero. Thus, unlike three-dimensional waves, the two-dimensional waves here considered have a forward front but no backward front (cf. §71).

---
