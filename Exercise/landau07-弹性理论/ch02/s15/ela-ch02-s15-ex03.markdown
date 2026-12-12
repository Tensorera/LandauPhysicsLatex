## 题面

> [中文第 7 卷 · §15 · 第 3 题 · 原书 PDF 第 79 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s15-problems.tex) / [英文第 7 卷 · §15 · 第 3 题 · 原书 PDF 第 77 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s15-problems.tex)

如图 11，半径为 $R$、厚度为 $h$ 的薄半球壳开口向上，球顶朝下，圆形边缘固定。壳内装满液体，与液体的重量相比，壳的自重可以忽略。求壳的形变。

![原书图 11](<../../../../ConvertedLatex(CN)/07Theory of Elasticity/images/p0079-1369.jpg>)

## 解答

### 解题思路

液体压强随深度变化，先对从底部到任一纬圈的壳面作竖直方向的力平衡，求出经向应力，再用法向平衡求环向应力。由两项应变之差可以直接积分出切向位移。最后检验所得位移能否满足固定边缘的条件。

### 静水压力与膜应力

以竖直向下为极轴，令 $\theta$ 从底部球顶的 $0$ 增至口缘的 $\pi/2$。$u_r$ 沿外法线为正，$u_\theta$ 沿 $\theta$ 增大的方向为正。设液体密度为 $\rho_0$，重力加速度为 $g$。以液面压强为基准，壳面所受的法向载荷和切向载荷分别为

$$
p(\theta)=\rho_0gR\cos\theta,\qquad P_\theta=0.
$$

从球顶到纬圈 $\theta$ 的壳面上，液体压力的竖直向下分量为

$$
Q_z(\theta)
=2\pi R^2\int_0^\theta p(t)\cos t\sin t\,\mathrm dt
=\frac{2\pi R^3\rho_0g}{3}(1-\cos^3\theta).
$$

纬圈周长为 $2\pi R\sin\theta$。经向拉应力在该纬圈上产生的竖直向上分力等于周长乘以 $h\sigma_{\theta\theta}\sin\theta$。忽略弯曲时，球壳的两个主曲率均为 $1/R$，因此竖直平衡和局部法向平衡给出

$$
2\pi Rh\,\sigma_{\theta\theta}\sin^2\theta=Q_z,\qquad
\frac{h}{R}(\sigma_{\theta\theta}+\sigma_{\varphi\varphi})=p.
$$

记 $c=\cos\theta$，$S_0=R^2\rho_0g/(3h)$，可将应力写成在球顶也显然有限的形式

$$
\begin{aligned}
\sigma_{\theta\theta}
&=S_0\frac{1-c^3}{1-c^2}
=S_0\left(c+\frac{1}{1+c}\right),\\
\sigma_{\varphi\varphi}
&=S_0\left(2c-\frac{1}{1+c}\right).
\end{aligned}
$$

在球顶 $c=1$，两项应力相等，符合轴对称性。在口缘 $c=0$，压强为零，两项膜应力之和也为零。

### 远离固定边缘的位移

设 $E$ 为杨氏模量，$\nu$ 为泊松比。在线性膜近似下，

$$
\begin{aligned}
\varepsilon_{\theta\theta}
&=\frac{u_\theta'+u_r}{R}
=\frac{\sigma_{\theta\theta}-\nu\sigma_{\varphi\varphi}}{E},\\
\varepsilon_{\varphi\varphi}
&=\frac{u_\theta\cot\theta+u_r}{R}
=\frac{\sigma_{\varphi\varphi}-\nu\sigma_{\theta\theta}}{E},
\end{aligned}
$$

其中撇号表示对 $\theta$ 求导。两式相减可消去 $u_r$。令 $v=u_\theta/\sin\theta$，$K=RS_0(1+\nu)/E$，则

$$
\sin\theta\,\frac{\mathrm dv}{\mathrm d\theta}
=K\left(-c+\frac{2}{1+c}\right),\qquad
\frac{\mathrm dv}{\mathrm dc}=-K\frac{c+2}{(1+c)^2}.
$$

积分常数乘上 $\sin\theta$ 后给出一次沿竖直轴的刚体平移。以膜解的 $u_\theta(\pi/2)=0$ 选定这一常数，即 $v(0)=0$，得到

$$
u_\theta=-K\sin\theta
\left[\ln(1+\cos\theta)+\frac{\cos\theta}{1+\cos\theta}\right].
$$

再由 $u_r=R\varepsilon_{\varphi\varphi}-c\,v$ 得

$$
u_r=K\left[
\cos\theta\ln(1+\cos\theta)-1+\frac{3\cos\theta}{1+\nu}
\right].
$$

这个膜解在口缘给出 $u_r(\pi/2)=-K$，即指向球心的水平位移。固定口缘要求这里的径向位移为零，夹紧还约束壳面的转角。仅靠膜应力无法满足这些条件。

### 固定边缘附近的弯曲

在线性薄壳近似下，令 $x=R(\pi/2-\theta)$ 为从口缘向壳内量取的距离，$w(x)$ 为叠加在膜解上的法向位移修正。边缘附近的环向应变修正以 $w/R$ 为主，经向膜力的修正比环向膜力小。因而环向膜力的修正约为 $Eh\,w/R$，通过球面的曲率产生 $Eh\,w/R^2$ 的法向恢复力。它与弯曲项平衡，给出

$$
D\,\frac{\mathrm d^4w}{\mathrm dx^4}+\frac{Eh}{R^2}w=0,\qquad
D=\frac{Eh^3}{12(1-\nu^2)}.
$$

令 $\kappa=[3(1-\nu^2)/(h^2R^2)]^{1/4}$，则衰减解为 $e^{-\kappa x}(A\cos\kappa x+B\sin\kappa x)$。在 $h/R\ll1$ 时，边缘弯曲集中在宽约 $\kappa^{-1}\sim\sqrt{Rh}$ 的区域。跨过这一区域，外部膜解的斜率量级为 $K/R$，而弯曲修正的斜率量级为 $\kappa K$。因此首阶边缘条件是 $w(0)=K$、$w'(0)=0$，后一条件中的撇号表示对 $x$ 求导。由此得到首阶修正

$$
w(x)=K e^{-\kappa x}(\cos\kappa x+\sin\kappa x).
$$

总径向位移在这一近似下为上述膜解的 $u_r$ 加上 $w$。切向边缘修正的量级为 $K/(\kappa R)$。若继续求更高阶形变，还须计入膜解在口缘的斜率与切向修正。边缘处显著增大的是弯曲曲率，线性结果仍以小应变和小转角为前提。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We have

$$
P _ {r} = \rho_ {0} g R \cos \theta , \quad P _ {\theta} = 0,
$$

$$
Q _ {z} = 2 \pi R ^ {2} \int_ {0} ^ {\theta} P _ {r} \cos \theta \sin \theta d \theta = \frac {2}{3} \pi R ^ {3} \rho_ {0} g (1 - \cos^ {3} \theta),
$$

where $\rho_{0}$ is the density of the liquid. We find from (1) and (2) of Problem 1

$$
\sigma_ {\theta \theta} = \frac {R ^ {2} \rho_ {0} g}{3 h} \cdot \frac {1 - \cos^ {3} \theta}{\sin^ {2} \theta}, \quad \sigma_ {\phi \phi} = \frac {R ^ {2} \rho_ {0} g}{3 h} \cdot \frac {- 1 + 3 \cos \theta - 2 \cos^ {3} \theta}{\sin^ {2} \theta}.
$$

The displacements are

$$
u _ {\theta} = - \frac {R ^ {3} \rho_ {0} g (1 + \sigma)}{3 E h} \sin \theta \left[ \frac {\cos \theta}{1 + \cos \theta} + \log (1 + \cos \theta) \right],
$$

$$
u _ {r} = \frac {R ^ {3} \rho_ {0} g (1 + \sigma)}{3 E h} \bigg [ \cos \theta \log (1 + \cos \theta) - 1 + \frac {3 \cos \theta}{1 + \sigma} \bigg ].
$$

For $\theta = \frac{1}{2}\pi$ , $u_{r}$ is not zero as it should be. This means that the shell is actually so severely bent near the clamped edge that the above solution is invalid.

---
