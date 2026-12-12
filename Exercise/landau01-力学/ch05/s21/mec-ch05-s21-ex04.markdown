## 题面

> [中文第 1 卷 · §21 · 第 4 题 · 原书 PDF 第 75 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex) / [英文第 1 卷 · §21 · 第 4 题 · 原书 PDF 第 87 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex)

沿用上题的弹簧装置，但质量为 $m$ 的质点改为沿半径为 $r$ 的圆运动（图23）。弹簧的固定端 $A$ 位于圆平面内、圆外，距圆周的最近距离为 $l$。把弹簧拉到长度 $l$ 所需的拉力为 $F$。试求质点在最靠近 $A$ 的位置附近的小振动角频率。

## 解答

### 解题思路

以最近点为起点量取圆心角，用余弦定理求弹簧长度随角位移的二次变化。把相应的势能二次项与转动形式的动能配对，即可求出频率。

### 圆周约束下的势能和动能

设圆心为 $O$，$\varphi$ 为质点相对最近点的有向圆心角。由于 $OA=r+l$，弹簧长度 $L$ 满足

$$
L^2=r^2+(r+l)^2-2r(r+l)\cos\varphi
=l^2+2r(r+l)(1-\cos\varphi).
$$

取距离的正平方根，两边利用平方差并展开 $1-\cos\varphi$，得到

$$
L-l=\frac{2r(r+l)(1-\cos\varphi)}{L+l}
=\frac{r(r+l)}{2l}\varphi^2+O(\varphi^4).
$$

弹簧势能在 $L=l$ 处对长度的导数为 $F$。质点沿圆周的速率为 $r|\dot\varphi|$，故小振动所需的二次项为

$$
U-U(l)\simeq \frac{Fr(r+l)}{2l}\varphi^2,\qquad
T=\frac12mr^2\dot\varphi^2.
$$

### 小振动角频率

角坐标的惯性系数是 $mr^2$，势能的二阶系数是 $Fr(r+l)/l$。因此

$$
mr^2\ddot\varphi+\frac{Fr(r+l)}{l}\varphi=0,\qquad
\boxed{\omega=\sqrt{\frac{F(r+l)}{mrl}}}.
$$

保持 $F$ 和 $l$ 固定并取 $r\to\infty$，圆在最近点附近趋于直线，结果回到上题的 $\sqrt{F/(ml)}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution. In this case the extension of the spring is (if $\phi \ll 1$ )

$$
\delta l = \sqrt [ 4 ]{[ r ^ {2} + (l + r) ^ {2} - 2 r (l + r) \cos \phi ] - l \approx r (l + r) \phi^ {2} / 2 l}.
$$

The kinetic energy is $T = \frac{1}{2}mr^{2}\phi^{2}$ , and the frequency is therefore $\omega = \sqrt{[F(r+l)/mrl]}$ .

[Source: Mechanics, §21, Problem 4, English PDF pp. 87–88.]

---
