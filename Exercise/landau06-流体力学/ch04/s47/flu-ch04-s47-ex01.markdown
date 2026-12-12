## 题面

> [中文第 6 卷 · §47 · 第 1 题 · 原书 PDF 第 222 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch04-ex-s47-problems.tex) / [英文第 6 卷 · §47 · 第 1 题 · 原书 PDF 第 201 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch04-ex-s47-problems.tex)

在升力和翼展 $l_z=l$ 给定的条件下，求诱导阻力的最小值，并确定取得最小值时的翼展环量分布。

## 解答

### 解题思路

将沿翼展的环量展开成正弦级数。总升力只保留第一谐波，诱导阻力却含有每个谐波的非负平方项，因此固定升力后，可通过消去高次谐波使阻力最小。

### 环量展开与升力约束

采用升力线近似。设来流速度为 $U$，流体密度为 $\rho$，沿翼展坐标 $z$ 从一个翼尖量起，$0\leqslant z\leqslant l$。按题给环量的符号约定，正升力对应负环量。令 $g(z)=-\Gamma(z)$，则单位翼展的升力为 $\rho Ug$。作变换

$$
z=\frac l2(1-\cos\theta),
\qquad
g(z)=\sum_{n=1}^{\infty}g_n\sin n\theta,
\qquad
0\leqslant\theta\leqslant\pi.
$$

总升力 $L$ 为

$$
L=\rho U\int_0^l g(z)\,\mathrm dz
=\frac{\rho Ul}{2}\int_0^\pi
\sum_{n=1}^{\infty}g_n\sin n\theta\,\sin\theta\,\mathrm d\theta
=\frac{\pi\rho Ul}{4}g_1.
$$

最后一步用了正弦函数的正交性。因此给定 $L$ 和 $l$ 后，第一谐波系数 $g_1$ 固定。

### 诱导阻力的最小值

以向下为正，尾涡在升力线上产生的下洗速度为

$$
w(z)=\frac{1}{4\pi}\operatorname{PV}\int_0^l
\frac{\mathrm dg(z')/\mathrm dz'}{z-z'}\,\mathrm dz',
$$

其中 $\operatorname{PV}$ 表示柯西主值。换成角变量 $\theta'$ 后，分母为 $(l/2)(\cos\theta'-\cos\theta)$。利用主值积分

$$
\operatorname{PV}\int_0^\pi
\frac{\cos(n\theta')}{\cos\theta'-\cos\theta}\,\mathrm d\theta'
=\frac{\pi\sin n\theta}{\sin\theta},
$$

得到

$$
w(\theta)=\frac{1}{2l}\sum_{n=1}^{\infty}
n g_n\frac{\sin n\theta}{\sin\theta}.
$$

在小诱导角近似下，局部升力向后倾斜的角度为 $w/U$，故总诱导阻力为

$$
D_{\mathrm i}=\rho\int_0^l g(z)w(z)\,\mathrm dz
=\frac{\pi\rho}{8}\sum_{n=1}^{\infty}n g_n^2.
$$

正弦正交性消去了各阶之间的交叉项。既然 $g_1$ 固定，最小值在所有 $g_n=0$（$n\geqslant2$）时取得。代入第一谐波系数可得

$$
D_{\mathrm i,\min}=\frac{2L^2}{\pi\rho U^2l^2}.
$$

令 $S$ 为定义气动力系数所用的参考面积，$C_y=L/(\tfrac12\rho U^2S)$，$C_x=D_{\mathrm i}/(\tfrac12\rho U^2S)$，展弦比参数为 $\lambda=l^2/S$，则

$$
C_{x,\min}=\frac{C_y^2}{\pi\lambda}.
$$

### 最优环量与椭圆形平面轮廓

最优分布为 $g=g_1\sin\theta$。由坐标变换有 $\sin\theta=2\sqrt{z(l-z)}/l$，所以

$$
\Gamma(z)=-\frac{8L}{\pi\rho U l^2}\sqrt{z(l-z)}.
$$

按题给公式采用的参考面积 $S=l\,l_x$，上式成为

$$
\Gamma(z)=-\frac{4}{\pi l}U l_x C_y\sqrt{z(l-z)}.
$$

这一分布在两翼尖为零，在翼展中点达到最大绝对值，同时产生沿翼展均匀的下洗。若展弦比较大，并且各截面的翼型相似、有效迎角相同，局部二维截面的环量与弦长成正比。此时，在 $xz$ 平面内取半轴为 $l_x/2$ 和 $l/2$ 的椭圆轮廓，弦长 $c(z)=(2l_x/l)\sqrt{z(l-z)}$，即可得到上述椭圆环量分布。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. It is clear from formulae (47.8) and (47.10) that the least value of $C_x$ for given $C_y$ (i.e. for given $A_1$ ) is obtained if all $A_n$ for $n \neq 1$ are zero. Then

$$
C _ {x, \min} = C _ {y} ^ {2} / \pi \lambda .\tag{1}
$$

The distribution of velocity circulation over the span is given by the formula

$$
\Gamma = - \frac {4}{\pi l} U l _ {x} C _ {y} \sqrt {[ z (l - z) ]}.\tag{2}
$$

If the span is sufficiently large, then the flow round any cross-section of the wing is approximately two-dimensional flow round a wing with infinite length and the same cross-section. In this case we can say that the circulation distribution (2) is obtained for a wing whose shape in the $xz$ -plane is an ellipse with semi-axes $\frac{1}{2}l_x$ and $\frac{1}{2}l$ .

---
