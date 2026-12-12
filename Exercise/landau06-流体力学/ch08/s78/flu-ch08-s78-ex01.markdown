## 题面

> [中文第 6 卷 · §78 · 第 1 题 · 原书 PDF 第 354 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s78-problems.tex) / [英文第 6 卷 · §78 · 第 1 题 · 原书 PDF 第 311 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s78-problems.tex)

平面声波被半径为 $R$ 的固体小球散射，$R$ 远小于波长。求微分散射截面和总散射截面。设小球的密度 $\rho_0$ 远大于气体密度 $\rho$，可忽略声波引起的小球运动。

## 解答

### 解题思路

长波入射到固定刚球上时，散射场主要来自两个效应。刚球占去了一部分本可压缩的气体，产生单极散射。球面又要求法向速度为零，入射气流必须绕过球面，产生偶极散射。先求这两项的带符号振幅，再相加求强度。

### 单极与偶极的振幅

记气体声速为 $c$，入射角频率为 $\omega$，波数为 $k=\omega/c$。以 $\boldsymbol e$ 表示入射方向，球心处入射速度为 $\boldsymbol v=v(t)\boldsymbol e$，入射声压为 $p_{\mathrm{in}}=\rho c v$。球体积为 $V_0=4\pi R^3/3$。

若球所占区域原来充满气体，线性连续性方程给出的向外体积流率约为 $-V_0\dot p_{\mathrm{in}}/(\rho c^2)$。刚球表面的净流率为零，因此散射场的单极体积流率 $Q$ 必须补偿这一项

$$
Q=\frac{V_0\dot p_{\mathrm{in}}}{\rho c^2}
=\frac{V_0}{c}\dot v.
$$

在球附近，入射流的均匀部分具有速度势 $\phi_{\mathrm{in}}=\boldsymbol v\cdot\boldsymbol r$，约定 $\boldsymbol v_{\mathrm{gas}}=\nabla\phi$。以 $\boldsymbol n=\boldsymbol r/r$ 表示径向单位矢量，写近场偶极势为

$$
\phi_{\mathrm{dip}}=-\frac{\boldsymbol A\cdot\boldsymbol n}{r^2}.
$$

在 $r=R$ 处，入射流与偶极流的法向速度之和应为零，故

$$
\boldsymbol v\cdot\boldsymbol n+
\frac{2\boldsymbol A\cdot\boldsymbol n}{R^3}=0,
\qquad
\boldsymbol A=-\frac{R^3}{2}\boldsymbol v.
$$

### 远场声压与截面

设 $t_r=t-r/c$。向外流率 $Q$ 的延迟速度势为 $-Q(t_r)/(4\pi r)$。偶极势可写成 $\nabla\cdot[\boldsymbol A(t_r)/r]$，对延迟时间求空间导数给出它的 $1/r$ 远场项 $-\boldsymbol n\cdot\dot{\boldsymbol A}(t_r)/(cr)$。用 $p=-\rho\,\partial_t\phi$ 得到

$$
p_{\mathrm{sc}}(r,\boldsymbol n,t)
=\frac{\rho}{r}
\left[\frac{\dot Q(t_r)}{4\pi}
+\frac{\boldsymbol n\cdot\ddot{\boldsymbol A}(t_r)}{c}\right]
=\frac{\rho R^3}{3cr}\ddot v(t_r)
\left(1-\frac32\cos\theta\right),
$$

其中 $\cos\theta=\boldsymbol e\cdot\boldsymbol n$。入射平面波和远场散射波的平均声强都等于平均声压平方除以 $\rho c$。用 $v$ 的简谐关系 $\ddot v=-\omega^2 v$，得到

$$
\boxed{
\mathrm d\sigma
=\frac{r^2\overline{p_{\mathrm{sc}}^2}}
{\overline{p_{\mathrm{in}}^2}}\,\mathrm d\Omega
=\frac{\omega^4R^6}{9c^4}
\left(1-\frac32\cos\theta\right)^2\mathrm d\Omega.
}
$$

在正前方 $\theta=0$，括号内为 $-1/2$。在正后方 $\theta=\pi$，括号内为 $5/2$，绝对值最大，所以散射在正后方最强。对全立体角积分时，$\cos\theta$ 的积分为零，$\cos^2\theta$ 的积分为 $4\pi/3$，因此

$$
\boxed{
\sigma=\frac{\omega^4R^6}{9c^4}
\left(4\pi+\frac94\frac{4\pi}{3}\right)
=\frac{7\pi}{9}\left(\frac{R^3\omega^2}{c^2}\right)^2.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The velocity at a given point in a plane wave is $v = a\cos \omega t$ . In the case of a sphere (see §11, Problem 1), the vector $\mathbf{A}$ is $-\frac{1}{2} R^3\mathbf{v}$ . For the differential cross-section we obtain

$$
\mathrm{d} \sigma = \frac {\omega^ {4} R ^ {6}}{9 c ^ {4}} (1 - \frac {3}{2} \cos \theta) ^ {2} \mathrm{d} o,
$$

where $\theta$ is the angle between the direction of the incident wave and the direction of scattering. The scattered intensity is greatest in the direction $\theta = \pi$ , which is opposite to the direction of incidence. The total cross-section is

$$
\sigma = (7 \pi / 9) (R ^ {3} \omega^ {2} / c ^ {2}) ^ {2}.\tag{1}
$$

Here (and also in Problems 3 and 4 below) it is assumed that the density $\rho_{0}$ of the sphere is large compared with the density $\rho$ of the gas; if this were not so, it would be necessary to take account of the movement of the sphere by the pressure forces exerted on it by the oscillating gas.

---
