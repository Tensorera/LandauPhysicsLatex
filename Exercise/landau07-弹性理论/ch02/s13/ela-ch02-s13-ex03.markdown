## 题面

> [中文第 7 卷 · §13 · 第 3 题 · 原书 PDF 第 68 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s13-problems.tex) / [英文第 7 卷 · §13 · 第 3 题 · 原书 PDF 第 66 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s13-problems.tex)

一块顶角为 $2\alpha$ 的无限楔形薄板，两条直边除顶点外均为自由边。在顶点施加一个位于板平面内的集中力，求板的形变。图 7 中，$F_1$ 沿楔形板的角平分线，$F_2$ 垂直于角平分线。

## 解答

### 解题思路

沿用直边半无限薄板的纯径向应力形式，它在楔形板的两条径向边上也自动满足自由边界条件。把圆弧上的应力合力分别投影到角平分线和垂直方向，利用楔形角区间的对称性求出两个载荷分量各自的系数。

### 沿角平分线和垂直方向的应力

以顶点为极点，以向楔形板内部延伸的角平分线为 $x$ 轴，令极角为 $\theta$，则 $-\alpha\leq\theta\leq\alpha$。取 $y$ 轴沿 $F_2$ 的正方向。以下 $F_1,F_2$ 是总载荷除以板厚后的有符号分量。取艾里应力函数 $\chi=rf(\theta)$，双调和方程给出 $(\mathrm d^2/\mathrm d\theta^2+1)^2f=0$，因此有

$$
\sigma_{rr}=-\frac{K_1\cos\theta+K_2\sin\theta}{r},
\qquad
\sigma_{r\theta}=\sigma_{\theta\theta}=0.
$$

在以顶点为圆心的圆弧上，外法向为 $\mathbf e_r$。圆弧合力的 $x$、$y$ 分量须分别抵消 $F_1,F_2$。由于 $\sin\theta\cos\theta$ 是奇函数，两个平衡方程分别为

$$
\begin{aligned}
F_1 &=K_1\int_{-\alpha}^{\alpha}\cos^2\theta\,\mathrm d\theta
=K_1\left(\alpha+\tfrac12\sin 2\alpha\right),\\
F_2 &=K_2\int_{-\alpha}^{\alpha}\sin^2\theta\,\mathrm d\theta
=K_2\left(\alpha-\tfrac12\sin 2\alpha\right).
\end{aligned}
$$

对沿角平分线向内的载荷，令 $\varphi=\theta$。对沿 $+y$ 方向的载荷，从其方向起算得 $\varphi=\theta-\pi/2$，因而 $\cos\varphi=\sin\theta$。两种单独加载的结果为

$$
\begin{aligned}
\sigma_{rr}^{(1)}
&=-\frac{F_1\cos\varphi}{r\left(\alpha+\tfrac12\sin 2\alpha\right)},\\
\sigma_{rr}^{(2)}
&=-\frac{F_2\cos\varphi}{r\left(\alpha-\tfrac12\sin 2\alpha\right)}.
\end{aligned}
$$

当 $\alpha=\pi/2$ 时，楔形板成为直边半无限板，两个分母中的角度因子均为 $\pi/2$，恢复半无限板的归一化。任意方向的载荷可用上述两个有符号分量叠加。

### 应变和位移

对第 $i$ 个载荷分量，令 $k_i=K_i/E$，其中 $E$ 为杨氏模量，$\nu$ 为泊松比。应变为 $\varepsilon_{rr}^{(i)}=-k_i\cos\varphi/r$、$\varepsilon_{\varphi\varphi}^{(i)}=\nu k_i\cos\varphi/r$、$\varepsilon_{r\varphi}^{(i)}=0$。它们与半无限板题的应变具有相同的径向和角向形式，因而可沿用该题的位移积分。取参考长度 $a$，一组位移为

$$
\begin{aligned}
u_r^{(i)}
&=-k_i\cos\varphi\ln\frac r a
-\frac{(1-\nu)k_i}{2}\varphi\sin\varphi,\\
u_\varphi^{(i)}
&=k_i\sin\varphi\ln\frac r a+\nu k_i\sin\varphi
+\frac{(1-\nu)k_i}{2}\bigl(\sin\varphi-\varphi\cos\varphi\bigr).
\end{aligned}
$$

在同一点，两个载荷所用的极角相差常数，径向和极角方向的单位矢量相同，所以可直接叠加对应的位移分量。参考长度和平移、转动的选取只改变刚体位移。顶点附近的奇异应力对应理想化的集中加载。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The stress distribution is given by formulae which differ from those of Problem 2 only in their normalisation. If the force acts along the mid-line of the wedge ( $F_{1}$ in Fig. 7), we have $\sigma_{rr} = -(F_{1}\cos\phi)/r(\alpha+\frac{1}{2}\sin2\alpha)$ , $\sigma_{r\phi} = \sigma_{\phi\phi} = 0$ . If, on the other hand, the force acts perpendicular to this direction ( $F_{2}$ in Fig. 7), then

$$
\sigma_ {r r} = - (F _ {2} \cos \phi) / r (\alpha - \frac {1}{2} \sin 2 \alpha).
$$

In each case the angle $\phi$ is measured from the direction of the force.

---
