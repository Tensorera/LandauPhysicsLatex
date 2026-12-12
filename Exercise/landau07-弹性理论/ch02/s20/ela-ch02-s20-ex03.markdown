## 题面

> [中文第 7 卷 · §20 · 第 3 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex) / [英文第 7 卷 · §20 · 第 3 题 · 原书 PDF 第 104 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex)

一根长度为 $l$ 的等截面直杆在 $z=0$ 端固支，$z=l$ 端自由。在自由端施加横向集中力 $f$。求小挠度下的杆形和自由端挠度。

## 解答

### 解题思路

任一截面的弯矩由端力乘以它到自由端的距离给出。用弯矩求出曲率，再用固支端的零位移和零斜率完成两次积分。

### 弯矩与挠度

取挠度 $\zeta(z)$ 沿端力方向为正，$EI$ 为弯曲刚度。截取从 $z$ 到 $l$ 的一段，端力的力臂为 $l-z$。按 $M=EI\zeta''$ 的符号约定，

$$
EI\zeta''(z)=f(l-z).
$$

这满足自由端弯矩为零，且剪力 $-EI\zeta'''$ 在整根杆上等于 $f$。用固支端的 $\zeta'(0)=0$、$\zeta(0)=0$ 逐次积分，得到

$$
\zeta'(z)=\frac{f}{EI}\left(lz-\frac{z^2}{2}\right),\qquad
\zeta(z)=\frac{f}{6EI}z^2(3l-z).
$$

当 $f>0$ 时，斜率在 $0<z\leq l$ 内为正，故最大挠度在自由端，

$$
\zeta(l)=\frac{fl^3}{3EI}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. At all points of the rod $F = \text{constant} = f$ , so that $\zeta''' = -f / EI$ . Using the conditions $\zeta = 0$ , $\zeta' = 0$ for $z = 0$ , $\zeta'' = 0$ for $z = l$ , we obtain

$$
\zeta = f z ^ {2} (3 l - z) / 6 E I, \quad \zeta (l) = f l ^ {3} / 3 E I.
$$

---
