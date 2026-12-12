## 题面

> [中文第 3 卷 · §34 · 第 1 题 · 原书 PDF 第 118 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch05-ex-s34-problems.tex) / [英文第 3 卷 · §34 · 第 1 题 · 原书 PDF 第 128 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch05-ex-s34-problems.tex)

将一个平面波展开为一组波函数。这组波函数所对应的态具有确定的角动量 $y$ 分量 $m\hbar$ 和动量 $y$ 分量 $p_y$，其中 $m$ 为整数。

## 解答

### 解题思路

绕 $y$ 轴的转动由方位角 $\varphi$ 描述，因此求 $L_y$ 的各个分量，就是对平面波做关于 $\varphi$ 的傅里叶展开。沿 $y$ 方向的平面波因子可以先提出来，它已经有确定的 $p_y$。

### 柱坐标中的共同本征态

取以 $y$ 轴为轴的柱坐标 $(y,\rho,\varphi)$，令 $z=\rho\cos\varphi$、$x=\rho\sin\varphi$。此时

$$
\hat L_y=-i\hbar\frac{\partial}{\partial\varphi},
\qquad
\hat p_y=-i\hbar\frac{\partial}{\partial y}.
$$

共同本征函数具有形式 $Q_m(\rho)e^{im\varphi}e^{ip_y y/\hbar}$。方位角增加 $2\pi$ 后波函数必须回到原值，所以 $m\in\mathbb Z$。

### 傅里叶展开与贝塞尔函数

设平面波为 $e^{i\mathbf k\cdot\mathbf r}$，波矢在 $xz$ 平面上的投影大小为 $k_\perp$，方位角为 $\varphi_k$。于是

$$
\mathbf k\cdot\mathbf r
=k_y y+k_\perp\rho\cos(\varphi-\varphi_k),
\qquad p_y=\hbar k_y.
$$

令 $q=k_\perp\rho$。将横向因子对 $e^{im\varphi}$ 投影，再用 $\theta=\varphi-\varphi_k$ 平移积分变量，可得

$$
Q_m(\rho)
=\frac{1}{2\pi}\int_0^{2\pi}
 e^{iq\cos(\varphi-\varphi_k)-im\varphi}\,d\varphi
=e^{-im\varphi_k}\frac{1}{2\pi}\int_0^{2\pi}
 e^{iq\cos\theta-im\theta}\,d\theta.
$$

利用整数阶第一类贝塞尔函数的积分表示

$$
J_m(q)=\frac{1}{2\pi}\int_0^{2\pi}e^{i(q\sin t-mt)}\,dt,
$$

在上一积分中令 $t=\theta+\pi/2$，便得到

$$
e^{i\mathbf k\cdot\mathbf r}
=e^{ik_y y}\sum_{m=-\infty}^{\infty}
i^m J_m(k_\perp\rho)e^{im(\varphi-\varphi_k)}.
$$

对于沿 $z$ 轴传播的平面波 $e^{ikz}$，有 $p_y=0$、$k_\perp=k$、$\varphi_k=0$，故 $Q_m(\rho)=i^mJ_m(k\rho)$。固定 $m$ 并令 $k\rho\to\infty$，由贝塞尔函数的大宗量渐近式得

$$
Q_m(\rho)\sim
i^m\sqrt{\frac{2}{\pi k\rho}}
\cos\left(k\rho-\frac{m\pi}{2}-\frac{\pi}{4}\right)
=
i^m\sqrt{\frac{2}{\pi k\rho}}
\sin\left(k\rho-\frac{\pi}{2}\left(m-\frac12\right)\right).
$$

若波矢沿 $y$ 轴，则平面波与 $\varphi$ 无关，展开中只剩 $m=0$ 项。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take cylindrical polar coordinates $y, \rho, \phi$ with the axis in the $y$ -direction. The wave functions of the states in question have the form $Q_{n}(\rho)e^{im\phi}e^{i\theta_{s}\theta}$ . If the angle $\phi$ is measured from the $z$ -axis, the expansion can be written as

$$
\epsilon^ {i k z} = \epsilon^ {i k \rho \cos \phi} = \sum_ {m = - \infty} ^ {\infty} Q _ {m} (\rho) \epsilon^ {i m \phi}
$$

(in this case $p_{s} = 0$ ), whence

$$
Q _ {m} (\rho) = \frac {1}{2 \pi} \int_ {0} ^ {2 \pi} e ^ {i k \rho \cos \phi - m \phi)} d \phi = i ^ {m} J _ {m} (k \rho),
$$

where $J_{m}(x)$ is a Bessel function. When $k\rho \gg 1$ , we have the asymptotic expression

$$
Q _ {m} (\rho) \approx i ^ {m} \sqrt {\frac {2}{\pi k \rho}} \sin [ k \rho - \frac {1}{2} \pi (m - \frac {1}{2}) ].
$$

[Source: Quantum Mechanics, §34, Problem 1, English PDF p. 128.]

---
