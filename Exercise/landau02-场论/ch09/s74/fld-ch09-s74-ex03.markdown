## 题面

> [中文第 2 卷 · §74 · 第 3 题 · 原书 PDF 第 241 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s74-problems.tex) / [英文第 2 卷 · §74 · 第 3 题 · 原书 PDF 第 214 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s74-problems.tex)

求带电粒子在均匀磁场中作圆周运动时，同步辐射（磁轫致辐射）各谐波的偏振。给出超相对论情形下偏振随观察方向的变化。图16的角度约定为，当磁场 $\mathbf H$ 与波矢 $\mathbf k$ 分处轨道平面的两侧时，观察角 $\theta>0$。采用高斯单位制。

## 解答

### 解题思路

把第 $n$ 次谐波的矢势投影到观察方向的两个横向基矢上，就能从两个复振幅的相对相位和大小判断偏振。超相对论时，主要辐射集中在轨道平面附近，可用大阶贝塞尔函数在转折点附近的近似求轴比。

### 两个横向偏振分量

取轨道平面为 $xy$ 平面、$\mathbf H$ 沿 $+z$ 方向，观察方向为 $\hat{\mathbf k}=(0,\cos\theta,-\sin\theta)$。定义

$$
\mathbf e_1=(1,0,0),\qquad
\mathbf e_2=(0,\sin\theta,\cos\theta).
$$

这组横向基矢满足 $\mathbf e_1\times\mathbf e_2=-\hat{\mathbf k}$，下文同时给出右手基底的写法。令 $\Omega>0$ 为轨道角频率、$b=v/\Omega$ 为轨道半径、$\eta=-\operatorname{sgn}(e)$ 表示绕行方向。可取轨道 $\mathbf r=b(\eta\cos u,\sin u,0)$，其中 $u=\Omega t$。采用 $e^{-in\Omega t}$ 的时间约定，远区矢势第 $n$ 次谐波正比于

$$
\frac{1}{2\pi}\int_{-\pi}^{\pi}
\mathbf v(u)\exp[i(nu-z\sin u)]\,\mathrm du,\qquad
z=n\beta\cos\theta,\qquad \beta=v/c .
$$

由 $J_n(z)=(2\pi)^{-1}\int_{-\pi}^{\pi}\exp[i(nu-z\sin u)]\,\mathrm du$，对 $z$ 微分可算出含 $\sin u$ 的积分，对 $u$ 积分分部可算出含 $\cos u$ 的积分。配合 $v_x=-\eta v\sin u$、$v_y=v\cos u$，得到

$$
A_{xn}\propto-i\eta vJ_n'(z),
\qquad
A_{yn}\propto v\,\frac{n}{z}J_n(z).
$$

辐射电场为 $\mathbf E_n=ik[\mathbf A_n-\hat{\mathbf k}(\hat{\mathbf k}\cdot\mathbf A_n)]$，其中 $k=n\Omega/c$。省略共同复因子后，

$$
\boxed{\displaystyle
\mathbf E_n\propto
\beta J_n'(z)\mathbf e_1+i\eta\tan\theta\,J_n(z)\mathbf e_2.}
$$

给定材料所列的 $\mathbf e_2=(0,\sin\theta,-\cos\theta)$ 对应另一种 $z$ 轴选取。在固定 $\mathbf H$ 沿 $+z$ 的上述约定中，如需右手基底，可取 $\tilde{\mathbf e}_2=-\mathbf e_2$ 并将第二项的系数变号。可观测的轴比与该符号选取无关。两分量相差四分之一周期，偏振一般为椭圆偏振；改变观察角的符号或反转轨道绕行方向，都会反转电场的转动方向。

### 超相对论近似与偏振极限

记 $\gamma=\mathcal E/(mc^2)$，其中 $\mathcal E$ 是粒子总能量。对于 $\gamma\gg1$、$n\gg1$ 和 $|\theta|\ll1$，令

$$
\psi=\sqrt{\gamma^{-2}+\theta^2},\qquad
1-\beta^2\cos^2\theta\simeq\psi^2,\qquad
\xi=\frac{n\psi^3}{3}.
$$

将傅里叶积分相位 $nu-z\sin u$ 在 $u=0$ 附近保留到三次项，有 $nu-z\sin u\simeq n(\psi^2u/2+u^3/6)$。这个三次相位积分给出艾里函数，其正自变量形式可写成第二类修正贝塞尔函数。对相位参数微分则给出 $J_n'$，首项为

$$
J_n(z)\simeq\frac{\psi}{\pi\sqrt3}K_{1/3}(\xi),
\qquad
J_n'(z)\simeq\frac{\psi^2}{\pi\sqrt3}K_{2/3}(\xi).
$$

代入横向分量并约去共同因子，可得

$$
\mathbf E_n\propto
\psi K_{2/3}(\xi)\mathbf e_1
+i\eta\,\theta K_{1/3}(\xi)\mathbf e_2.
$$

- 当 $\theta=0$ 时，第二分量消失，辐射沿 $\mathbf e_1$ 线偏振。
- 在中间角度，短轴沿 $\mathbf e_2$，长轴沿 $\mathbf e_1$。轴比为 $|\theta|K_{1/3}(\xi)/[\psi K_{2/3}(\xi)]<1$，因为 $|\theta|<\psi$ 且对同一正自变量有 $K_{1/3}<K_{2/3}$。
- 在小角近似内，若 $|\theta|\gg\gamma^{-1}$ 且 $n|\theta|^3\gg1$，则 $\psi\simeq|\theta|$，两个 $K$ 函数都有首项 $\sqrt{\pi/(2\xi)}e^{-\xi}$。这时偏振趋近圆偏振，旋向由 $\eta\,\operatorname{sgn}\theta$ 决定，而强度含有指数衰减因子 $e^{-2\xi}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The electric field $E_{n}$ is calculated from the vector potential $A_{n}$ (74.6–7) according to the formula

$$
\mathbf {E} _ {n} = \frac {i}{k} (\mathbf {k} \times \mathbf {A} _ {n}) \times \mathbf {k} = - \frac {i}{k} \mathbf {k} (\mathbf {k} \cdot \mathbf {A} _ {n}) + i k \mathbf {A} _ {n}.
$$

Let $e_{1}$ , $e_{2}$ be unit vectors in the plane perpendicular to k, where $e_{1}$ is parallel to the x axis and $e_{2}$ lies in the yz plane (their components are $\mathbf{e}_{1} = (1, 0, 0)$ , $\mathbf{e}_{2} = (0, \sin \theta, -\cos \theta)$ ; the vectors $e_{1}$ , $e_{2}$ and k form a right-hand system. Then the electric field will be:

$$
\mathbf {E} _ {n} = i k A _ {x n} \mathbf {e} _ {1} + i k \sin \theta A _ {y n} \mathbf {e} _ {2},
$$

or, dropping the unimportant common factors:

$$
\mathbf {E} _ {n} \sim \frac {v}{c} J _ {n} ^ {\prime} \left(\frac {n v}{c} \cos \theta\right) \mathbf {e} _ {1} + \tan \theta J _ {n} \left(\frac {n v}{c} \cos \theta\right) i \mathbf {e} _ {2}.
$$

The wave is elliptically polarized (see § 48).

In the ultrarelativistic case, for large $n$ and small angles $\theta$ , the functions $J_{n}$ and $J_{n}^{\prime}$ are expressed in terms of $K_{1/3}$ and $K_{2/3}$ , where we set

$$
1 - \frac {v ^ {2}}{c ^ {2}} \cos^ {2} \theta \approx 1 - \frac {v ^ {2}}{c ^ {2}} + \theta^ {2} = \left(\frac {m c ^ {2}}{\mathcal {E}}\right) ^ {2} + \theta^ {2}
$$

in the arguments. As a result we get:

$$
\mathbf {E} _ {n} = \mathbf {e} _ {1} \psi K _ {2 / 3} \left(\frac {n}{3} \psi^ {3}\right) + i \mathbf {e} _ {2} \theta K _ {1 / 3} \left(\frac {n}{3} \psi^ {3}\right), \quad \psi = \sqrt {\left(\frac {m c ^ {2}}{\mathcal {E}}\right) ^ {2} + \theta^ {2}}.
$$

For $\theta = 0$ the elliptical polarization degenerates into linear polarization along $\mathbf{e}_1$ . For large $\theta (|\theta | \gg mc^2 / \mathcal{E}, n\theta^3 \gg 1)$ , we have $K_{1/3}(x) \approx K_{2/3}(x) \approx \sqrt{\pi/2x} e^{-x}$ , and the polarization tends to become circular: $\mathbf{E}_n v\mathbf{e}_1 + i\mathbf{e}_2$ ; the intensity of the radiation, however, also becomes exponentially small. In the intermediate range of angles the minor axis of the ellipse lies along $\mathbf{e}_2$ and the major axis along $\mathbf{e}_1$ . The direction of rotation depends on the sign of the angle $\theta$ ( $\theta > 0$ if the directions of $\mathbf{H}$ and $\mathbf{k}$ lie on opposite sides of the orbit plane, as shown in Fig. 16).

[Source: The Classical Theory of Fields, §74, Problem 3, English PDF p. 214.]

---
