## 题面

> [中文第 7 卷 · §25 · 第 8 题 · 原书 PDF 第 131 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex) / [英文第 7 卷 · §25 · 第 8 题 · 原书 PDF 第 127 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex)

求边长为 $a$ 和 $b$、四边固定的矩形膜的横向振动固有频率。

## 解答

### 解题思路

均匀张紧的膜满足二维波动方程。把时间依赖取成简谐振动，再用四边位移为零的条件，分别确定沿两条边方向允许的波数。

### 推导

设膜位于 $0\le x\le a$、$0\le y\le b$ 的区域，厚度为 $h$，材料的体密度为 $\rho$，所以面密度为 $\rho h$。令 $T$ 为各方向相同的膜张力，即单位长度上的拉力，$\zeta(x,y,t)$ 为横向位移。小振幅下，膜元的横向合力来自张力在膜元两侧的斜率差，因而运动方程为

$$
\rho h\,\frac{\partial^2\zeta}{\partial t^2}
=T\left(\frac{\partial^2\zeta}{\partial x^2}
+\frac{\partial^2\zeta}{\partial y^2}\right).
$$

英文材料中的惯性项漏了时间二阶导数。单位面积上的惯性力是面密度乘横向加速度，即 $\rho h\,\ddot\zeta$。

取 $\zeta=X(x)Y(y)\cos(\omega t+\alpha)$，代入运动方程得

$$
\frac{X''}{X}+\frac{Y''}{Y}=-\frac{\rho h}{T}\omega^2.
$$

两项分别只依赖 $x$ 和 $y$，所以可各设为常数 $-k_x^2$ 和 $-k_y^2$。固定边要求 $X(0)=X(a)=0$、$Y(0)=Y(b)=0$。相应的一维方程有非零解时，

$$
X(x)\propto\sin\frac{m\pi x}{a},\qquad
Y(y)\propto\sin\frac{n\pi y}{b},\qquad
m,n=1,2,\ldots.
$$

由 $k_x^2+k_y^2=\rho h\,\omega^2/T$ 得到全部固有角频率

$$
\boxed{\omega_{mn}^2
=\frac{T\pi^2}{\rho h}
\left(\frac{m^2}{a^2}+\frac{n^2}{b^2}\right),
\qquad m,n=1,2,\ldots.}
$$

基本模态对应 $m=n=1$。其中 $T/(\rho h)$ 的量纲是速度平方。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The equation for the vibration of a membrane is $T\Delta\zeta = \rho h\zeta$ ; cf. the equilibrium equation (14.9). The edges of the membrane must be fixed, so that $\zeta = 0$ . The corresponding solution for a rectangular membrane is

$$
\zeta = A \sin (m \pi x / a) \sin (n \pi y / b) \cos \omega t,
$$

where the characteristic frequencies are given by

$$
\omega^ {2} = \frac {T \pi^ {2}}{\rho h} \left(\frac {m ^ {2}}{a ^ {2}} + \frac {n ^ {2}}{b ^ {2}}\right),
$$

m and n being integers.

---
