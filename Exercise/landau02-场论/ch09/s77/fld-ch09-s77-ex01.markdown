## 题面

> [中文第 2 卷 · §77 · 第 1 题 · 原书 PDF 第 253 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s77-problems.tex) / [英文第 2 卷 · §77 · 第 1 题 · 原书 PDF 第 226 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s77-problems.tex)

求满足条件（77.2）时，向一切方向发出的总辐射的频谱。这里考虑极端相对论粒子，轨迹在辐射形成区内可以用该处的密切圆近似，粒子在外力显著变化前转过的角度大于辐射的典型张角 $1/\gamma$。采用高斯单位制。

## 解答

### 解题思路

用瞬时曲率半径给每个轨道弧元配一个圆周运动的全角辐射谱。圆周运动的谐波间距为 $\omega_0$，因此可先把每条谐波的功率除以 $\omega_0$ 得到连续谱密度，再沿整个运动过程积分。

### 从圆周运动的谐波得到局部频谱

设 $\eta=1-v^2/c^2=\gamma^{-2}$，$\mathcal F_\perp$ 是作用在粒子上的横向力的大小，$R$ 是轨迹的局部曲率半径。利用横向动量变化率，有

$$
R=\frac{\gamma mv^2}{\mathcal F_\perp}
\simeq\frac{\gamma mc^2}{\mathcal F_\perp},
\qquad
\omega_0=\frac{v}{R}\simeq\frac{c}{R}.
$$

在形成区内，取 $R$ 和 $\gamma$ 为该处的瞬时值。记 $\Phi(u)=\sqrt{\pi}\operatorname{Ai}(u)$。在极端相对论近似下，圆周运动对所有方向积分后的第 $n$ 次谐波功率为

$$
I_n=-\frac{2e^2 n\omega_0^2\eta}{c\sqrt{\pi}}
\left[\frac{\Phi'(u)}{u}+\frac12\int_u^\infty\Phi(s)\,ds\right],
\qquad
u=(n\gamma^{-3})^{2/3}.
$$

将高次谐波视为连续谱，取 $\omega=n\omega_0$，则 $dn=d\omega/\omega_0$。每单位角频率的局部辐射功率因此为

$$
\frac{dP}{d\omega}
=\frac{I_n}{\omega_0}
=-\frac{2e^2\omega\eta}{c\sqrt{\pi}}
\left[\frac{\Phi'(u)}{u}+\frac12\int_u^\infty\Phi(s)\,ds\right].
$$

### 沿轨迹积分

用局部曲率代入艾里函数的自变量，得到

$$
u(t)=\left[\frac{\omega R(t)}{c\gamma(t)^3}\right]^{2/3}
\simeq\left[\frac{mc\omega\,\eta(t)}{\mathcal F_\perp(t)}\right]^{2/3}.
$$

原式分母写作 $eF$ 时，$|e|F$ 表示横向力的大小。例如纯磁场中 $F\simeq H_\perp$。若把 $F$ 本身定义为实际横向力，分母就直接写 $F$。这样 $u$ 的括号内是无量纲的。

频带 $[\omega,\omega+d\omega]$ 内的全程辐射能量为

$$
\boxed{
d\mathcal E_\omega
=-\frac{2e^2\omega\,d\omega}{c\sqrt{\pi}}
\int_{-\infty}^{\infty}\eta(t)
\left[
\frac{\Phi'(u(t))}{u(t)}
+\frac12\int_{u(t)}^\infty\Phi(s)\,ds
\right]dt.
}
$$

若粒子速率恒定，可把 $\eta$ 提到时间积分外。高斯单位制中 $e^2/c$ 具有能量乘时间的量纲，所以上式的分母应为 $c\sqrt{\pi}$。外面的负号给出正的谱能量。具体地，令 $x=2u^{3/2}/3$，利用艾里函数与第二类修正贝塞尔函数 $K_\nu$ 的关系，方括号等于 $-\tfrac{1}{2\sqrt{3\pi}}\int_x^\infty K_{5/3}(z)\,dz$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: For each element of length of the trajectory, the radiation is determined by (74.11), where we must replace H by the value of the transverse force F at the given point and, in addition, we must go over from a discrete to a continuous frequency spectrum. This transformation is accomplished by formally multiplying by dn and the replacement

$$
I _ {n} d n = I _ {n} \frac {d n}{d \omega} d \omega = I _ {n} \frac {d \omega}{\omega_ {0}}.
$$

Next, integrating over all time, we obtain the spectral distribution of the total radiation in the following form:

$$
d \mathcal {E} _ {\omega} = - d \omega \frac {2 e ^ {2} \omega}{\sqrt {\pi c}} \left(1 - \frac {v ^ {2}}{c ^ {2}}\right) \int_ {- \infty} ^ {+ \infty} \left[ \frac {1}{u} \Phi^ {\prime} (u) + \frac {1}{2} \int_ {u} ^ {\infty} \Phi (u) d u \right] d t,
$$

where $\Phi(u)$ is the Airy function of the argument

$$
u = \left[ \frac {m c \omega}{e F} \left(1 - \frac {v ^ {2}}{c ^ {2}}\right) \right] ^ {2 / 3}.
$$

The integrand depends on the integration variable $t$ implicitly through the quantity $u$ ( $F$ and with it $u$ , varies along the trajectory of the particle; for a given motion this variation can be considered as a time dependence).

[Source: The Classical Theory of Fields, §77, Problem 1, English PDF pp. 226–227.]

---
