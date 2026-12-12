## 题面

> [中文第 7 卷 · §15 · 第 2 题 · 原书 PDF 第 78 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s15-problems.tex) / [英文第 7 卷 · §15 · 第 2 题 · 原书 PDF 第 76 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s15-problems.tex)

一座半径为 $R$ 的半球形薄壳，圆顶朝上放置在水平支座上。壳的圆形边缘可在支座上沿水平方向自由滑动，求薄壳在自重作用下的形变（图 10）。

![原书图 10](<../../../../ConvertedLatex(CN)/07Theory of Elasticity/images/p0078-1356.jpg>)

## 解答

### 解题思路

任取一条纬线，先用它上方球冠的重量确定经向应力，再用壳元的径向平衡求环向应力。求位移时，将经向和环向应变相减以消去径向位移，利用边缘竖直位移为零确定积分常数。

### 自重作用下的经向和环向应力

设 $z$ 轴竖直向上，余纬 $\theta$ 从圆顶起算，$0\leq\theta\leq\pi/2$。记壳厚为 $h$，体密度为 $\rho$，重力加速度大小为 $g$。以向外为径向正向，单位面积重力的径向分量为 $P_r=-\rho gh\cos\theta$。余纬不超过 $\theta$ 的球冠面积为 $2\pi R^2(1-\cos\theta)$，故其外力的轴向分量为

$$
Q_z(\theta)=-2\pi R^2\rho gh(1-\cos\theta).
$$

球冠的轴向平衡给出

$$
\sigma_{\theta\theta}
=\frac{Q_z(\theta)}{2\pi Rh\sin^2\theta}
=-R\rho g\,\frac{1-\cos\theta}{\sin^2\theta}
=-\frac{R\rho g}{1+\cos\theta}.
$$

再从 $h(\sigma_{\theta\theta}+\sigma_{\varphi\varphi})/R=P_r$ 得

$$
\sigma_{\varphi\varphi}
=R\rho g\left(\frac{1}{1+\cos\theta}-\cos\theta\right).
$$

后一式是环向应力，给定英文材料中的下标 $rr$ 应为 $\varphi\varphi$。在圆顶，两种切向应力都趋于 $-R\rho g/2$，符合极点处的对称性。在下缘，经向沿竖直方向，压缩的经向膜力由支座的竖直反力平衡，与边缘可自由水平滑动的条件相容。

### 积分求经向位移和径向位移

设 $E$ 为杨氏模量，$\nu$ 为泊松比，记 $c=\cos\theta$ 和 $L=R^2\rho g(1+\nu)/E$，其中 $L$ 具有长度量纲。平面应力的胡克定律给出

$$
\begin{aligned}
\varepsilon_{\theta\theta}-\varepsilon_{\varphi\varphi}
&=\frac{1+\nu}{E}(\sigma_{\theta\theta}-\sigma_{\varphi\varphi})
=\frac{L}{R}\left(c-\frac{2}{1+c}\right),\\
R\varepsilon_{\varphi\varphi}
&=\frac R E(\sigma_{\varphi\varphi}-\nu\sigma_{\theta\theta})
=L\left(\frac{1}{1+c}-\frac{c}{1+\nu}\right).
\end{aligned}
$$

由球壳的应变与位移关系消去 $u_r$，得

$$
\frac{\mathrm d}{\mathrm d\theta}\left(\frac{u_\theta}{\sin\theta}\right)
=\frac{R(\varepsilon_{\theta\theta}-\varepsilon_{\varphi\varphi})}{\sin\theta}.
$$

用 $\mathrm dc/\mathrm d\theta=-\sin\theta$ 换元，上式化为

$$
\frac{\mathrm d}{\mathrm dc}\left(\frac{u_\theta}{\sin\theta}\right)
=L\,\frac{2/(1+c)-c}{1-c^2}
=L\left(\frac{1}{(1+c)^2}+\frac{1}{1+c}\right).
$$

边缘在 $\theta=\pi/2$，此处 $\mathbf e_\theta$ 竖直向下，$\mathbf e_r$ 水平向外。因此水平支座要求 $u_\theta(\pi/2)=0$。从 $c=0$ 积分，并用 $u_r=R\varepsilon_{\varphi\varphi}-u_\theta\cot\theta$，得到

$$
\begin{aligned}
u_\theta
&=L\left[\frac{\cos\theta}{1+\cos\theta}
+\ln(1+\cos\theta)\right]\sin\theta,\\
u_r
&=L\left[1-\frac{2+\nu}{1+\nu}\cos\theta
-\cos\theta\ln(1+\cos\theta)\right].
\end{aligned}
$$

圆顶处 $u_\theta=0$，而 $u_r(0)=-L[1/(1+\nu)+\ln 2]$，表示圆顶下沉。边缘处 $u_r(\pi/2)=L$，表示壳的边缘沿支座水平向外滑动 $R^2\rho g(1+\nu)/E$。这里移动的是壳边缘，题设中的水平支座提供竖直约束。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We have $P_{r} = -\rho gh \cos \theta$ , $Q_{z} = -2\pi R^{2}\rho gh(1 - \cos \theta)$ ; $Q_{z}$ is the total weight of the shell above the circle of co-latitude $\theta$ . From (1) and (2) of Problem 1 we find

$$
\sigma_ {\theta \theta} = - \frac {R \rho g}{1 + \cos \theta}, \quad \sigma_ {r r} = R \rho g \left(\frac {1}{1 + \cos \theta} - \cos \theta\right).
$$

From (3) we calculate $u_{\phi \phi}$ and $u_{\theta \theta}$ , and then obtain $u_{\theta}$ and $u_r$ from (4); the constant in the integration of the first equation (4) is chosen so that for $\theta = \frac{1}{2}\pi$ we have $u_{\theta} = 0$ . The result is

$$
u _ {\theta} = \frac {R ^ {2} \rho g (1 + \sigma)}{E} \biggl \{\frac {\cos \theta}{1 + \cos \theta} + \log (1 + \cos \theta) \biggr \} \sin \theta ,
$$

$$
u _ {r} = \frac {R ^ {2} \rho g (1 + \sigma)}{E} \left\{1 - \frac {2 + \sigma}{1 + \sigma} \cos \theta - \cos \theta \log (1 + \cos \theta) \right\}.
$$

The value of $u_{r}$ for $\theta = \frac{1}{2}\pi$ gives the horizontal displacement of the support.

---
