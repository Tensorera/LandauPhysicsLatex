## 题面

> [中文第 8 卷 · §5 · 第 1 题 · 原书 PDF 第 58 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex) / [英文第 8 卷 · §5 · 第 1 题 · 原书 PDF 第 46 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex)

一个小导体的电容为 $C$，与其线度同量级。它离一个半径为 $a$ 的导体球的球心为 $r$，其中 $a\gg C$。小导体到球面的距离 $r-a$ 远大于 $C$，但并不远大于 $a$。两导体以细导线连接，共同电势为 $\varphi$，以无穷远为电势零点。求两导体间的相互斥力。采用高斯单位制。

## 解答

### 解题思路

先利用等势条件求小导体的净电荷。由于小导体的线度远小于它到球面的距离，可在求首阶力时取大球的未扰动电场，并把小导体视为处在该电场中的点电荷。

### 求小导体的电荷和受力

记 $d=r-a$。暂略去小导体对大球电荷分布的扰动，则半径为 $a$、电势为 $\varphi$ 的大球带电 $a\varphi$，在小导体处产生的电势为 $a\varphi/r$。由于 $d\gg C$，大球给出的电势在小导体尺度上近似为常量。设小导体的净电荷为 $e$，其自身电荷提供的电势首项为 $e/C$。等势条件给出
$$
\varphi=\frac{a\varphi}{r}+\frac eC,\qquad
e=C\varphi\left(1-\frac ar\right).
$$
这一近似在间距比球半径小时也成立。此时待补足的电势差仍为 $\varphi d/r$，大球电势在小导体尺度上的变化相对它至多为 $C/d$ 量级。小导体电荷引起的大球电势反馈在小导体处至多为 $e/d$ 量级，相对于 $e/C$ 也较小。

忽略细导线自身对电场的影响，大球的径向场首项为 $a\varphi/r^2$。故小导体所受的径向力首项为
$$
\boxed{F=\frac{aC\varphi^2}{r^2}\left(1-\frac ar\right).}
$$
对 $r>a$，两个导体的净电荷在此近似下同号，$F$ 指向离开球心的方向。小导体的有限尺寸及大球电荷的再分布贡献高阶修正。给定共同电势 $\varphi$ 时，该力随距离的变化由
$$
\frac{\mathrm dF}{\mathrm dr}
=\frac{aC\varphi^2}{r^4}(3a-2r)
$$
确定。它在 $r=3a/2$ 处达到最大值
$$
\boxed{F_{\max}=\frac{4C\varphi^2}{27a}.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since the conductor $c$ is small, we can suppose that its potential is the sum of the potential $\phi a / r$ at a distance $r$ from the centre of the large sphere and the potential $e / c$ due to the charge $e$ on the conductor itself. Hence $\phi = \phi a / r + e / c$ , or $e = c\phi (1 - a / r)$ . The required force of interaction $F$ is the Coulomb repulsion between the charge $e$ on the conductor and the charge $a\phi$ on the sphere:

$$
F = \frac {a c \phi^ {2}}{r ^ {2}} \left(1 - \frac {a}{r}\right).
$$

This expression is correct to within terms of higher order in c. The force is greatest when r = 3a/2, and its value there is $F_{max} = 4c\phi^{2}/27a$ , decreasing on either side of this distance.

---
