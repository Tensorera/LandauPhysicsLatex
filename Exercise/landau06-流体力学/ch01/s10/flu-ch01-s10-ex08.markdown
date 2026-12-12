## 题面

> [中文第 6 卷 · §10 · 第 8 题 · 原书 PDF 第 42 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex) / [英文第 6 卷 · §10 · 第 8 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex)

一个浸没在不可压缩理想流体中的球体按给定规律 $R=R(t)$ 膨胀。沿用上一题的球对称外流条件，流体密度为 $\rho$，无穷远处流体静止，压强为 $p_0$。求球面上的流体压强。

## 解答

### 解题思路

球面推动流体的速度是 $\dot R$。先用不可压缩条件把这个速度延拓到整个球外，再由径向欧拉方程求表面相对于远处的压强差。

### 从径向速度场求球面压强

设球外距离球心 $r$ 处的径向速度为 $v(r,t)$。由 $\partial_r(r^2v)=0$ 和球面的不穿透条件 $v(R,t)=\dot R$，有

$$
v(r,t)=\frac{F(t)}{r^2},
\qquad F(t)=R^2\dot R.
$$

记球面压强为 $P(t)$。在固定时刻积分径向欧拉方程，得到

$$
\begin{aligned}
\frac{p_0-P}{\rho}
&=\int_\infty^R\left(\frac{\dot F}{r^2}
+v\frac{\partial v}{\partial r}\right)\mathrm dr\\
&=-\frac{\dot F}{R}+\frac{\dot R^2}{2}.
\end{aligned}
$$

由 $\dot F=2R\dot R^2+R^2\ddot R$，得到

$$
P(t)=p_0+\rho\left(R\ddot R+\frac32\dot R^2\right)
=p_0+\frac{\rho}{2}\left(
\frac{\mathrm d^2(R^2)}{\mathrm dt^2}+\dot R^2\right).
$$

这个形式直接适用于给定的 $R(t)$，也适用于 $\dot R=0$ 的瞬间。例如，球从静止开始向外加速时，球面压强比远处高 $\rho R\ddot R$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the required pressure be $P(t)$ . Calculations exactly similar to those of Problem 7, except that the pressure at r = R is $P(t)$ and not zero, give instead of (3) the equation

$$
- \frac {F ^ {\prime} (t)}{R (t)} + \frac {1}{2} V ^ {2} = \frac {p _ {0}}{\rho} - \frac {P (t)}{\rho}
$$

and accordingly instead of (4) the equation

$$
\frac {p _ {0} - P (t)}{\rho} = - \frac {3 V ^ {2}}{2} - R V \frac {\mathrm{d} V}{\mathrm{d} R}.
$$

Bearing in mind the fact that $V = dR/dt$ , we can write the expression for $P(t)$ in the form

$$
P (t) = p _ {0} + \frac {1}{2} \rho \left[ \frac {\mathrm{d} ^ {2} (R ^ {2})}{\mathrm{d} t ^ {2}} + \left(\frac {\mathrm{d} R}{\mathrm{d} t}\right) ^ {2} \right].
$$

---
