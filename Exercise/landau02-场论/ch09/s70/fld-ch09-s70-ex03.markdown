## 题面

> [中文第 2 卷 · §70 · 第 3 题 · 原书 PDF 第 222 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s70-problems.tex) / [英文第 2 卷 · §70 · 第 3 题 · 原书 PDF 第 199 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s70-problems.tex)

求一束带电粒子在相斥库仑场中散射时的总有效辐射 $\varkappa$，即把一次碰撞的总辐射能量按碰撞参数的入射面积元 $2\pi\rho\,\mathrm d\rho$ 积分。沿用前两题的相对运动描述，在质心系内采用高斯单位制和非相对论电偶极近似。若散射中心固定，可取其质量趋于无穷大的极限。

## 解答

### 解题思路

把每条轨道上的时间积分改写成径向积分。交换积分次序后，固定半径 $r$ 时能到达该处的碰撞参数有一个简单的上限，先对碰撞参数积分即可消去径向速度带来的根式。

### 积分区域

设相对运动的约化质量为 $\mu$，无穷远处相对速率为 $v_0$，相斥势为 $U=\alpha/r$，其中 $\alpha=e_1e_2>0$。记 $q=e_1/m_1-e_2/m_2$，则瞬时辐射功率为 $I=2\alpha^2q^2/(3c^3r^4)$。定义

$$
b=\frac{2\alpha}{\mu v_0^2},\qquad
A(r)=v_0^2\left(1-\frac b r\right).
$$

由能量守恒和 $M=\mu v_0\rho$，径向速度 $\dot r$ 满足

$$
\dot r^{\,2}=A(r)-\frac{v_0^2\rho^2}{r^2}.
$$

一条轨道先从无穷远到达最近距离 $r_0(\rho)$，再返回无穷远。$r_0$ 由 $\dot r=0$ 决定，两段的时间积分相同。因此

$$
\varkappa
=\frac{8\pi\alpha^2q^2}{3c^3}
\int_0^\infty \rho\,\mathrm d\rho
\int_{r_0(\rho)}^\infty
\frac{\mathrm dr}{r^4\sqrt{A(r)-v_0^2\rho^2/r^2}}.
$$

固定 $r$ 后，允许的 $\rho$ 由 $\dot r^{\,2}\ge0$ 给出，所以积分区域也可写为 $r\ge b$、$0\le\rho\le r\sqrt{A(r)}/v_0$。

### 交换次序并求值

固定 $r$，令 $u=v_0\rho/r$，有

$$
\int_0^{r\sqrt A/v_0}\frac{\rho\,\mathrm d\rho}{\sqrt{A-v_0^2\rho^2/r^2}}
=\frac{r^2}{v_0^2}\int_0^{\sqrt A}\frac{u\,\mathrm du}{\sqrt{A-u^2}}
=\frac{r^2\sqrt A}{v_0^2}.
$$

剩下的径向积分用 $z=1-b/r$ 计算，$\mathrm dz=b\,\mathrm dr/r^2$。于是

$$
\varkappa
=\frac{8\pi\alpha^2q^2}{3c^3v_0 b}\int_0^1\sqrt z\,\mathrm dz
=\boxed{\frac{8\pi}{9}\frac{\alpha\mu v_0}{c^3}
\left(\frac{e_1}{m_1}-\frac{e_2}{m_2}\right)^2.}
$$

$\varkappa$ 的量纲为能量乘面积，与按入射面积元加权的定义一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The required quantity is

$$
x = \int_ {0} ^ {\infty} \int_ {- \infty} ^ {+ \infty} I d t 2 \pi \varrho d \varrho = \frac {2 \alpha^ {2}}{3 c ^ {3}} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2} 2 \pi \int_ {0} ^ {\infty} \int_ {- \infty} ^ {+ \infty} \frac {1}{r ^ {4}} d t \varrho d \varrho .
$$

We replace the time integration by integration over r along the trajectory of the charge, writing $dt = dr/v_{r}$ , where the radial velocity $v_{r} \equiv r$ is expressed in terms of r by the formula

$$
v _ {r} = \sqrt {\frac {2}{\mu} \left[ \mathcal {E} - \frac {M ^ {2}}{2 \mu r ^ {2}} - U (r) \right]} = \sqrt {v _ {0} ^ {2} - \frac {\varrho^ {2} v _ {0} ^ {2}}{r ^ {2}} - \frac {2 \alpha}{\mu r}}.
$$

The integration over r goes between the limits from $\infty$ to the distance of closest approach $r_{0}=r_{0}(\varrho)$ (the point at which $v_{r}=0$ ), and then from $r_{0}$ once again to infinity; this reduces to twice the integral from $r_{0}$ to $\infty$ . The calculation of the double integral is conveniently done by changing the order of integration—integrating first over $\varrho$ and then over r. The result of the calculation is:

$$
\varkappa = \frac {8 \pi}{9 c ^ {3}} \alpha \mu v _ {0} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2}.
$$

[Source: The Classical Theory of Fields, §70, Problem 3, English PDF p. 199.]

---
