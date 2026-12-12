## 题面

> [中文第 8 卷 · §44 · 第 1 题 · 原书 PDF 第 216 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s44-problems.tex) / [英文第 8 卷 · §44 · 第 1 题 · 原书 PDF 第 170 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s44-problems.tex)

一列等宽的平行平面磁畴垂直伸至铁磁体表面，磁化方向一直保持到表面，如图 23(a) 所示。相邻磁畴的磁化垂直于铁磁体表面，方向相反。求该表面附近的磁场能。采用高斯单位制。

![原书图 23](<../../../../ConvertedLatex(CN)/08Electrodynamics of Continuous Media/images/p0214-0921.jpg>)

## 解答

### 解题思路

表面上的磁化法向分量形成正负交替的条带，可用周期性的等效面磁荷表示。把面磁荷展开成傅里叶级数后，每个波数的磁势都随离开表面的距离指数衰减，利用法向场的跳跃条件即可求出各项的场能。

### 条带磁荷产生的磁势

取铁磁体表面为 $z=0$，$x$ 轴沿表面且垂直于畴壁。设每个磁畴宽为 $a$，磁化强度的大小为 $M$。等效面磁荷 $\sigma=\boldsymbol M\cdot\hat{\boldsymbol n}$ 以 $2a$ 为周期，在 $-a<x<0$ 取 $-M$，在 $0<x<a$ 取 $+M$。磁化平行于畴壁，所以畴壁上没有等效面磁荷。

$\sigma(x)$ 是奇函数。对正整数 $j$，其正弦展开系数为

$$
\frac{1}{a}\int_{-a}^{a}\sigma(x)\sin\frac{j\pi x}{a}\,\mathrm dx
=\frac{2M}{j\pi}\bigl(1-(-1)^j\bigr).
$$

因此只需保留奇数谐波。令 $k_n=(2n+1)\pi/a$，则

$$
\sigma(x)=\sum_{n=0}^{\infty}c_n\sin(k_nx),
\qquad c_n=\frac{4M}{\pi(2n+1)}.
$$

表面两侧都没有体磁荷，故 $\boldsymbol H=-\nabla\varphi$ 的磁势在两侧分别满足拉普拉斯方程。要求 $\varphi$ 在表面连续，且每项在远离表面时衰减，得到

$$
\varphi(x,z)=\sum_{n=0}^{\infty}b_n\sin(k_nx)e^{-k_n|z|}.
$$

指数中的坐标是距表面的法向距离 $|z|$。英文转录在指数中写成了 $x$，无法满足这里的衰减条件，也无法与横向正弦项一起满足拉普拉斯方程。高斯单位制下，法向场的跳跃满足

$$
-\left.\partial_z\varphi\right|_{0^+}
+\left.\partial_z\varphi\right|_{0^-}
=4\pi\sigma(x).
$$

第 $n$ 项的跳跃系数为 $2k_nb_n$，所以 $b_n=2\pi c_n/k_n=2ac_n/(2n+1)$。

### 单面附近的场能与平板畴宽

单位表面面积的能量计入了该表面内外两侧的场。将 $\tfrac12\sigma\varphi$ 在一个周期上平均，用正弦函数的正交性得到

$$
\begin{aligned}
w
&=\frac{1}{4a}\int_{-a}^{a}\sigma(x)\varphi(x,0)\,\mathrm dx
=\frac14\sum_{n=0}^{\infty}c_nb_n\\
&=\frac{8aM^2}{\pi^2}\sum_{n=0}^{\infty}\frac{1}{(2n+1)^3}
=\frac{7\zeta(3)}{\pi^2}\,aM^2
\simeq 0.853\,aM^2.
\end{aligned}
$$

最后一步用到 $\sum_{n\ge 0}(2n+1)^{-3}=(1-2^{-3})\zeta(3)$。因此中文材料末式的分母 $\pi^3$ 应为 $\pi^2$，与前一步的级数系数及所给近似值 $0.852$ 相符。

若平板厚度为 $l$，且两面的场可各自按上述单面结果计算，则单位板面面积上的两面场能为 $2w$。每隔一个畴宽 $a$ 有一道贯穿厚度的畴壁，单位板面面积对应的畴壁面积为 $l/a$。记单位畴壁面积的能量为 $M^2\Delta$，则

$$
w_{\mathrm{板}}(a)=M^2\left(\frac{14\zeta(3)}{\pi^2}a+\frac{\Delta l}{a}\right).
$$

对 $a$ 求导并令其为零，得平衡畴宽

$$
a=\sqrt{\frac{\pi^2}{14\zeta(3)}}\sqrt{\Delta l}
\simeq 0.77\sqrt{\Delta l}.
$$

取一位有效数字即为 $0.8\sqrt{\Delta l}$。两面可独立计算的条件是最低波数的场在穿过板厚时已经充分衰减，即 $e^{-\pi l/a}\ll1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The problem of determining the magnetic field near such a surface is equivalent to the electrostatic problem of the field due to a plane divided into strips charged alternately positively and negatively with surface charge density $\sigma = \pm M$ .

Let the surface of the body be the plane $z = 0$ , and let the $x$ -axis be perpendicular to the plane of the domains. The "surface charge density" $\sigma(x)$ is a periodic function with period $2a$ ( $a$ being the width of the domains), and its value in a typical period is $\sigma = -M$ for $-a < x < 0$ , $\sigma = +M$ for $0 < x < a$ . Its expansion in Fourier series is

<!-- Source PDF p. 171 -->

$$
\sigma (x) = \sum_ {n = 0} ^ {\infty} c _ {n} \sin \frac {(2 n + 1) \pi x}{a}, \quad c _ {n} = 4 M / (2 n + 1) \pi .
$$

The field potential satisfies Laplace's equation

$$
\frac {\partial^ {2} \phi}{\partial x ^ {2}} + \frac {\partial^ {2} \phi}{\partial z ^ {2}} = 0;
$$

we seek $\phi$ as a series

$$
\phi (x, z) = \sum_ {n = 0} ^ {\infty} b _ {n} \sin \frac {(2 n + 1) \pi x}{a} e ^ {- \bar {+} (2 n + 1) \pi x / a},
$$

where the two signs in the exponent relate to the half-spaces $z > 0$ and $z < 0$ . The coefficients $b_{n}$ are given by the boundary condition

$$
- [ \partial \phi / \partial z ] _ {z = 0 +} + [ \partial \phi / \partial z ] _ {z = 0 -} = 4 \pi \sigma .
$$

whence $b_{n} = 2ac_{n} / (2n + 1)$ .

The required field energy can be calculated as the integral $\frac{1}{2}\int \sigma \phi \mathrm{d}f$ over the "charged surface". The energy per unit area is

$$
\begin{array}{r l} \frac {1}{2} \frac {1}{2 a} \int_ {- a} ^ {a} [ \sigma \phi ] _ {z = 0} \mathrm{d} x & = \frac {1}{4} \sum_ {n = 0} ^ {\infty} c _ {n} b _ {n} \\ & = \frac {8 a M ^ {2}}{\pi^ {2}} \sum_ {n = 0} ^ {\infty} \frac {1}{(2 n + 1) ^ {3}} = \frac {7 a M ^ {2}}{\pi^ {2}} \zeta (3). \end{array}
$$

With the zeta function $\zeta(3) = 1.202$ , the result is equal to $0.852aM^2$ . The width of the domains in the plate is found by minimizing the sum $1.7aM^2 + M^2\Delta l / a$ , the first term being the energy of emergence of domains on both sides of the plate, and the second term the surface energy. Hence $a = 0.8\sqrt{(\Delta l)}$ (C. Kittel, 1946).

---
