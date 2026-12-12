## 题面

> [中文第 7 卷 · §15 · 第 1 题 · 原书 PDF 第 78 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s15-problems.tex) / [英文第 7 卷 · §15 · 第 1 题 · 原书 PDF 第 76 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s15-problems.tex)

导出半径为 $R$ 的球形薄壳在轴对称形变下的平衡方程。对称轴通过球心。

## 解答

### 解题思路

球壳的经向和环向张力都因曲率产生径向合力，可用壳元的径向平衡求出两个应力之和。再沿某条纬线截取上方球冠，用竖直方向的力平衡单独确定经向应力。

### 壳元的径向平衡

以球心为原点，以对称轴为 $z$ 轴。用从 $+z$ 轴起算的余纬 $\theta$ 和方位角 $\varphi$ 标记中面。设壳厚为 $h$，在薄壳的膜近似下忽略弯矩和横向剪力。取拉应力为正，定义单位长度上的经向和环向内力为

$$
N_\theta=h\sigma_{\theta\theta},
\qquad
N_\varphi=h\sigma_{\varphi\varphi}.
$$

按本题的轴对称膜解，外载荷位于各点的子午面内，取无扭转分支，故 $\sigma_{\theta\varphi}=0$。球面两个主方向的曲率均为 $1/R$。经向相对两边的切向单位矢量相差一个与壳元经向长度成正比的转角，因此经向张力对单位面积给出大小为 $N_\theta/R$ 的向内合力。沿纬线方向的法曲率也是 $1/R$，故环向张力给出大小为 $N_\varphi/R$ 的向内合力。设外载荷的径向分量 $P_r$ 以向外为正，则

$$
\frac{N_\theta+N_\varphi}{R}=P_r,
\qquad
\frac hR(\sigma_{\theta\theta}+\sigma_{\varphi\varphi})=P_r.
$$

例如，均匀向外的压强 $p$ 在完整球壳中产生 $\sigma_{\theta\theta}=\sigma_{\varphi\varphi}=pR/(2h)$，符号为拉伸。

### 球冠的轴向平衡

设 $Q_z(\theta)$ 为余纬从 $0$ 到 $\theta$ 的球冠所受总外力在 $+z$ 方向的分量。截取球冠后，截面一圈的长度为 $2\pi R\sin\theta$，其外法向沿球面上的 $\mathbf e_\theta$，而 $\mathbf e_\theta\cdot\mathbf e_z=-\sin\theta$。截面内力的轴向分量为 $-2\pi R N_\theta\sin^2\theta$，因此

$$
2\pi R N_\theta\sin^2\theta
=2\pi Rh\sigma_{\theta\theta}\sin^2\theta
=Q_z(\theta).
$$

若单位面积上的经向外载荷为 $P_\theta$，正向沿 $\mathbf e_\theta$，则对于光滑分布载荷，

$$
\frac{\mathrm d Q_z}{\mathrm d\theta}
=2\pi R^2\sin\theta\bigl(P_r\cos\theta-P_\theta\sin\theta\bigr).
$$

将球冠平衡式微分并利用径向平衡，可得到等价的局部经向平衡式，

$$
\frac{\mathrm d N_\theta}{\mathrm d\theta}
+(N_\theta-N_\varphi)\cot\theta+R P_\theta=0.
$$

给定载荷后，先由球冠平衡求 $\sigma_{\theta\theta}$，再由径向平衡求 $\sigma_{\varphi\varphi}$。若极点没有集中载荷，极点应力由 $\theta\to0$ 的正则极限确定。

### 由应力求形变的关系

设 $E$ 为杨氏模量，$\nu$ 为泊松比。平面应力的胡克定律给出

$$
\varepsilon_{\theta\theta}
=\frac{\sigma_{\theta\theta}-\nu\sigma_{\varphi\varphi}}{E},
\qquad
\varepsilon_{\varphi\varphi}
=\frac{\sigma_{\varphi\varphi}-\nu\sigma_{\theta\theta}}{E},
\qquad
\varepsilon_{\theta\varphi}=0.
$$

以 $u_r$ 表示向外的径向位移，以 $u_\theta$ 表示沿余纬增大方向的位移。经线方向的单位长度变化来自 $u_\theta$ 的梯度和半径的变化。纬线半径 $R\sin\theta$ 的一阶增量为 $u_r\sin\theta+u_\theta\cos\theta$。故

$$
\varepsilon_{\theta\theta}
=\frac{1}{R}\left(\frac{\mathrm d u_\theta}{\mathrm d\theta}+u_r\right),
\qquad
\varepsilon_{\varphi\varphi}
=\frac{1}{R}\left(u_\theta\cot\theta+u_r\right).
$$

第二式给出纬线的相对伸长，所以左端应为环向正应变 $\varepsilon_{\varphi\varphi}$。给定中英文材料在这个位置的符号或指标有误。两式相减即可消去 $u_r$，求得 $u_\theta$ 后再由环向应变恢复 $u_r$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take as two-dimensional co-ordinates on the surface of the shell the angles $\theta$ , $\phi$ in a system of spherical polar co-ordinates, whose origin is at the centre of the sphere and polar axis along the axis of symmetry of the deformed shell.

Let $P_r$ be the external radial force per unit surface area. This force must be balanced by a radial resultant of internal stresses acting tangentially on an element of the shell. The condition is

$$
h (\sigma_ {\phi \phi} + \sigma_ {\theta \theta}) / R = P _ {r}.\tag{1}
$$

This equation is exactly analogous to LAPLACE's equation for the pressure difference between two media caused by surface tension at the surface of separation.

Next, let $Q_{z}(\theta)$ be the resultant of all external forces on the part of the shell lying above the co-latitude $\theta$ ; this resultant is along the polar axis. The force $Q_{z}(\theta)$ must be balanced by the projection on the polar axis of the stresses $2\pi Rh\sigma_{\theta\theta}\sin\theta$ acting on the cross-section $2\pi Rh\sin\theta$ of the shell at that latitude. Hence

$$
2 \pi R h \sigma_ {\theta \theta} \sin^ {2} \theta = Q _ {z} (\theta).\tag{2}
$$

Equations (1) and (2) determine the stress distribution, and the strain tensor is then given by the formulae

$$
u _ {\theta \theta} = (\sigma_ {\theta \theta} - \sigma \sigma_ {\phi \phi}) / E, \quad u _ {\phi \phi} = (\sigma_ {\phi \phi} - \sigma \sigma_ {\theta \theta}) / E, \quad u _ {\theta \phi} = 0.\tag{3}
$$

Finally, the displacement vector is obtained from the equations

$$
u _ {\theta \theta} = \frac {1}{R} \left(\frac {\mathrm{d} u _ {\theta}}{\mathrm{d} \theta} + u _ {r}\right), \quad u _ {\theta \phi} = \frac {1}{R} (u _ {\theta} \cot \theta + u _ {r}).\tag{4}
$$

---
