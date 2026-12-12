## 题面

> [中文第 7 卷 · §20 · 第 5 题 · 原书 PDF 第 106 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex) / [英文第 7 卷 · §20 · 第 5 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex)

一根长度为 $l$ 的等截面直杆，一端固支、另一端自由。在自由端施加使杆横向弯曲的集中力偶，力偶矩为 $m$。求小挠度下的杆形。

## 解答

### 解题思路

端部力偶在各截面产生相同的弯矩，因而曲率为常量。挠度只需对这个常曲率积分两次，积分常数由固支端确定。

### 常弯矩下的挠度

取 $z=0$ 为固支端，$z=l$ 为自由端，选取挠度 $\zeta$ 的正向，使正的 $m$ 产生正曲率。杆上没有横向力，剪力处处为零，截面弯矩等于端部施加的力偶矩。因此

$$
EI\,\zeta''(z)=m,\qquad 0<z<l,
$$

其中 $EI$ 为弯曲刚度。利用 $\zeta'(0)=0$ 与 $\zeta(0)=0$ 积分，得到

$$
\zeta'(z)=\frac{m}{EI}z,\qquad
\boxed{\zeta(z)=\frac{m}{2EI}z^2}.
$$

在小挠度近似下，中心线用这条抛物线表示。自由端的转角为 $ml/(EI)$，有向挠度为 $ml^2/(2EI)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. At all points of the rod $M = EI\zeta'' = m$ , and at $z = 0$ we have $\zeta = 0$ , $\zeta' = 0$ . The shape is given by $\zeta = mz^2 / 2EI$ .

---
