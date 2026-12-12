## 题面

> [中文第 6 卷 · §10 · 第 7 题 · 原书 PDF 第 41 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex) / [英文第 6 卷 · §10 · 第 7 题 · 原书 PDF 第 35 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex)

密度为 $\rho$ 的不可压缩理想流体原先静止，无穷远处压强为 $p_0>0$。设其中半径为 $a$ 的球形区域内的流体突然消失，形成真空空穴。忽略表面张力，求流体填满空穴所需的时间。（W. H. 贝赞特，1859 年；瑞利，1917 年。）

## 解答

### 解题思路

球对称性使各同心球面上的体积流率相同，所以整个速度场可用空穴半径 $R(t)$ 和界面速度 $\dot R(t)$ 表示。沿半径积分欧拉方程，把远处与界面上的压强差变成关于 $R(t)$ 的方程。

### 由压强差求收缩速度

取径向向外为正，设空穴的瞬时半径为 $R(t)$，界面速度为 $V(t)=\dot R(t)$，流体径向速度为 $v(r,t)$。在 $r\ge R(t)$ 处，不可压缩条件给出

$$
\frac{\partial}{\partial r}(r^2v)=0,
\qquad
v(r,t)=\frac{F(t)}{r^2}.
$$

空穴界面随流体运动，故 $v(R,t)=V$，即 $F=R^2V$。径向欧拉方程为

$$
\frac{\dot F}{r^2}+v\frac{\partial v}{\partial r}
=-\frac{1}{\rho}\frac{\partial p}{\partial r}.
$$

在同一时刻从 $r=\infty$ 积分到 $r=R$，用 $v(\infty,t)=0$、$p(\infty,t)=p_0$ 和 $p(R,t)=0$，得到

$$
-\frac{\dot F}{R}+\frac{V^2}{2}=\frac{p_0}{\rho}.
$$

代入 $\dot F=2RV^2+R^2\dot V$，可写成

$$
R\dot V+\frac{3}{2}V^2=-\frac{p_0}{\rho}.
$$

初始时 $R=a$、$V=0$，所以 $\dot V(0)=-p_0/(\rho a)<0$。在收缩阶段令 $Y(R)=V^2$，则 $\dot V=\tfrac12\,\mathrm dY/\mathrm dR$，从而

$$
R\frac{\mathrm dY}{\mathrm dR}+3Y=-\frac{2p_0}{\rho},
\qquad
\frac{\mathrm d}{\mathrm dR}(R^3Y)=-\frac{2p_0}{\rho}R^2.
$$

从 $a$ 积分到 $R$，并使用 $Y(a)=0$，取收缩对应的负平方根，得到

$$
\dot R=-\sqrt{\frac{2p_0}{3\rho}
\left(\frac{a^3}{R^3}-1\right)}.
$$

### 计算填充时间

把 $\mathrm dt=\mathrm dR/\dot R$ 从 $R=a$ 积分到 $R=0$，得

$$
\tau=\sqrt{\frac{3\rho}{2p_0}}
\int_0^a\frac{\mathrm dR}{\sqrt{(a/R)^3-1}}.
$$

令 $s=(R/a)^3$。此时 $\mathrm dR=(a/3)s^{-2/3}\mathrm ds$，被积式化为 $(a/3)s^{-1/6}(1-s)^{-1/2}\mathrm ds$，故

$$
\begin{aligned}
\tau
&=\frac{a}{3}\sqrt{\frac{3\rho}{2p_0}}\,
B\left(\frac56,\frac12\right)\\
&=a\sqrt{\frac{3\pi\rho}{2p_0}}\,
\frac{\Gamma(5/6)}{\Gamma(1/3)}
\approx 0.915\,a\sqrt{\frac{\rho}{p_0}}.
\end{aligned}
$$

这里用了 $\Gamma(4/3)=\tfrac13\Gamma(1/3)$。英文材料的时间积分漏掉了下限 $0$，末式也误将伽马函数的比值放入平方根。上述换元确定了下限和比值的位置。虽然模型中 $|\dot R|$ 在 $R\to 0$ 时发散，时间积分的被积函数却按 $R^{3/2}$ 趋零，因而塌缩时间有限。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The flow after the formation of the hole will be spherically symmetrical, the velocity at every point being directed to the centre of the hole. For the radial velocity $v_{r} \equiv v < 0$ we have Euler's equation in spherical polar coordinates:

$$
\frac {\partial v}{\partial t} + v \frac {\partial v}{\partial r} = - \frac {1}{\rho} \frac {\partial p}{\partial r}.\tag{1}
$$

The equation of continuity gives

$$
r ^ {2} v = F (t),\tag{2}
$$

where $F(t)$ is an arbitrary function of time; this equation expresses the fact that, since the fluid is incompressible, the volume flowing through any spherical surface is independent of the radius of that surface.

Substituting $v$ from (2) in (1), we have

$$
\frac {F ^ {\prime} (t)}{r ^ {2}} + v \frac {\partial v}{\partial r} = - \frac {1}{\rho} \frac {\partial p}{\partial r}.
$$

Integrating this equation over $r$ from the instantaneous radius $R = R(t) \leqslant a$ of the hole to infinity, we obtain

$$
- \frac {F ^ {\prime} (t)}{R} + \frac {1}{2} V ^ {2} = \frac {p _ {0}}{\rho}\tag{3}
$$

where $V = \mathrm{d}R(t)/\mathrm{d}t$ is the rate of change of the radius of the hole, and $p_{0}$ is the pressure at infinity; the fluid velocity at infinity is zero, and so is the pressure at the surface of the hole. From equation (2) for points on the surface of the hole we find

$$
F (t) = R ^ {2} (t) V (t),
$$

and, substituting this expression for $F(t)$ in (3), we obtain the equation

$$
- \frac {3 V ^ {2}}{2} - \frac {1}{2} R \frac {\mathrm{d} V ^ {2}}{\mathrm{d} R} = \frac {p _ {0}}{\rho}.\tag{4}
$$

<!-- Source PDF p. 37 -->

The variables are separable; integrating with the boundary condition $V = 0$ for $R = a$ (the fluid being initially at rest), we have

$$
V \equiv \frac {\mathrm{d} R}{\mathrm{d} t} = - \sqrt {\left[ \frac {2 p _ {0}}{3 \rho} \left(\frac {a ^ {3}}{R ^ {3}} - 1\right) \right]}.
$$

Hence we have for the required total time for the hole to be filled

$$
\tau = \sqrt {\frac {3 \rho}{2 p _ {0}}} \int^ {a} \frac {\mathrm{d} R}{\sqrt {[ (a / R) ^ {3} - 1 ]}}.
$$

This integral reduces to a beta function, and we have finally

$$
\tau = \sqrt {\frac {3 a ^ {2} \rho \pi \Gamma (5 / 6)}{2 p _ {0} \Gamma (1 / 3)}} = 0. 9 1 5 a \sqrt {\frac {\rho}{p _ {0}}}.
$$

---
