## 题面

> [中文第 7 卷 · §21 · 第 3 题 · 原书 PDF 第 109 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex) / [英文第 7 卷 · §21 · 第 3 题 · 原书 PDF 第 108 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex)

一根长为 $l$ 的直杆，一端固支，另一端自由，如图 19(c) 所示。自由端受到方向沿原杆轴的压力，求临界压缩力。

![原书图 19](<../../../../ConvertedLatex(CN)/07Theory of Elasticity/images/p0110-1989.jpg>)

## 解答

### 解题思路

自由端允许横向移动和转动，因此要从端部的力与力矩平衡确定边界条件。压力保持原轴向，杆端一旦倾斜，压力就有垂直于局部切线的分量，必须把这一项计入横向平衡。

### 自由端条件与临界压力

取固支端为 $z=0$。设 $P>0$ 为压力大小，$X(z)$ 为某一主弯曲平面内的横向位移，$EI$ 为该平面的弯曲刚度。对方向固定的轴向压力，位移扰动的二次势能为

$$
\Pi_2=\frac12\int_0^l\bigl[EI(X'')^2-P(X')^2\bigr]\,\mathrm dz.
$$

第一项是弯曲能，第二项来自压力对轴向缩短所做的功。对 $\Pi_2$ 取变分并分部积分，得到

$$
\delta\Pi_2
=\int_0^l(EI X^{(4)}+P X'')\delta X\,\mathrm dz
+\bigl[EI X''\delta X'-(EI X'''+P X')\delta X\bigr]_0^l.
$$

固支端满足 $X(0)=X'(0)=0$。在自由端，$\delta X(l)$ 和 $\delta X'(l)$ 可以独立变化，因而

$$
X''(l)=0,\qquad EI X'''(l)+P X'(l)=0.
$$

杆内方程可写成 $(EI X'''+P X')'=0$，故由自由端条件得 $EI X'''+P X'=0$ 在全杆成立。令 $k=\sqrt{P/(EI)}$、$\theta=X'$，则 $\theta''+k^2\theta=0$。由固支端 $\theta(0)=0$ 得 $\theta=A\sin kz$，由自由端 $\theta'(l)=0$ 得非零解的条件 $\cos kl=0$。最小正根为 $kl=\pi/2$。取较小主面积惯性矩 $I_{\min}$，得

$$
\boxed{T_{\mathrm c}=\frac{\pi^2 E I_{\min}}{4l^2}.}
$$

积分斜率并用 $X(0)=0$ 得最低模态 $X\propto 1-\cos(\pi z/2l)$。这个临界值对应方向固定的端压力。若力随自由端切线转动，自由端的横向力平衡条件会改变。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. $T_{cr} = \pi^{2}EI_{2}/4l^{2}$

![Fig. 19](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/images/p0108-1828.jpg)

---
