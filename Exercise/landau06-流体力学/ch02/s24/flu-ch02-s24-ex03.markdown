## 题面

> [中文第 6 卷 · §24 · 第 3 题 · 原书 PDF 第 113 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex) / [英文第 6 卷 · §24 · 第 3 题 · 原书 PDF 第 100 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex)

一个半径为 $R$ 的薄圆盘浸在黏性流体中，绕自身轴线作小振幅扭转振动。转角为 $\theta(t)=\theta_0\cos\omega t$，其中 $\theta_0\ll1$。圆盘很大，满足 $R\gg\delta$。求流体作用于圆盘的摩擦力矩。$\delta$ 沿用式（24.4）的定义。

## 解答

### 解题思路

距轴 $r$ 处的盘面速度为 $r\dot\theta$。当 $R\gg\delta$ 时，可在求盘面大部分区域的剪应力时忽略边缘，并把各处的切向流动视为沿盘面法向扩散的振动流。求出壁面剪应力后，对两面的同心圆环积分。

### 流体的角速度

中文材料将 $R$ 写作直径，英文题面和力矩积分的上限都表明 $R$ 是半径。若用直径 $D$ 表示，结果中应取 $R=D/2$。

取柱坐标 $(r,\varphi,z)$，让 $z=0$ 为盘面，先考虑 $z>0$ 的一侧。切向速度的典型幅值为 $r\omega\theta_0$，其产生的径向对流加速度尺度为 $v_\varphi^2/r$，比线性非定常加速度的尺度 $\omega v_\varphi$ 小一个 $\theta_0$ 量级。因此在线性近似下可取 $v_r=v_z=0$，并令 $v_\varphi=r\Omega(z,t)$。轴对称切向黏性算符的径向部分为

$$
\frac{\partial^2v_\varphi}{\partial r^2}
+\frac{1}{r}\frac{\partial v_\varphi}{\partial r}
-\frac{v_\varphi}{r^2}=0.
$$

于是角速度满足

$$
\frac{\partial\Omega}{\partial t}
=\nu\frac{\partial^2\Omega}{\partial z^2},\qquad
\Omega(0,t)=\dot\theta(t)=-\omega\theta_0\sin\omega t,\qquad
\Omega(\infty,t)=0.
$$

在 $e^{-i\omega t}$ 约定下，沿 $z$ 衰减的空间因子为 $e^{ikz}$。代入壁面角速度并取实部，得到

$$
\Omega(z,t)
=\operatorname{Re}\!\left[-i\omega\theta_0e^{ikz-i\omega t}\right]
=-\omega\theta_0e^{-z/\delta}\sin\!\left(\omega t-\frac{z}{\delta}\right).
$$

### 两个盘面的力矩

在上盘面，流体对圆盘的切向剪应力为 $\eta r\,\partial_z\Omega|_{z=0}$，其中

$$
\left.\frac{\partial\Omega}{\partial z}\right|_{z=0}
=\frac{\omega\theta_0}{\delta}\bigl(\sin\omega t+\cos\omega t\bigr).
$$

下盘面用从盘面向下量出的距离作为法向坐标，得到同样的切向剪应力。单面半径为 $r$ 的圆环面积为 $2\pi r\,dr$，力臂为 $r$。沿转角正方向计的总力矩为

$$
\begin{aligned}
M
&=2\int_0^R r\,(2\pi r\,dr)\,\eta r
  \left.\frac{\partial\Omega}{\partial z}\right|_{z=0}\\
&=\pi\eta R^4\frac{\omega\theta_0}{\delta}
  \bigl(\sin\omega t+\cos\omega t\bigr)\\
&=\pi R^4\omega\theta_0\sqrt{\omega\rho\eta}\,
  \cos\!\left(\omega t-\frac{\pi}{4}\right).
\end{aligned}
$$

力矩中与 $\sin\omega t$ 成正比的分量和盘的角速度反向，因此流体力矩对圆盘所做的周期平均功为负。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For oscillations with small amplitude the term $(\mathbf{v} \cdot \mathbf{grad})\mathbf{v}$ in the equation of motion is always small compared with $\partial v/\partial t$ , whatever the frequency $\omega$ . If $R \gg \delta$ , the disk may be regarded as infinite in determining the velocity distribution. We take cylindrical polar coordinates, with the z-axis along the axis of rotation, and seek a solution such that $v_{r} = v_{z} = 0$ , $v_{\phi} = v = r\Omega(z, t)$ . For the angular velocity $\Omega(z, t)$ of the fluid we obtain the equation

$$
\partial \Omega / \partial t = v \partial^ {2} \Omega / \partial z ^ {2}.
$$

The solution of this equation which is $-\omega\theta_{0}\sin\omega t$ for z=0 and zero for $z=\infty$ is

$$
\Omega = - \omega \theta_ {0} e ^ {- z / \delta} \sin (\omega t - z / \delta).
$$

<!-- Source PDF p. 101 -->

The moment of the frictional forces on both sides of the disk is

$$
M = 2 \int_ {0} ^ {R} r \cdot 2 \pi r \eta (\partial v / \partial z) _ {z = 0} d r = \omega \theta_ {0} \pi \sqrt {(\omega \rho \eta)} R ^ {4} \cos (\omega t - \frac {1}{4} \pi).
$$

<!-- Source footnote, PDF p. 100 -->
† In all the Problems to this section k and δ are defined as in (24.4).

---
