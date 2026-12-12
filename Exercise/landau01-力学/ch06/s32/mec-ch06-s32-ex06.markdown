## 题面

> [中文第 1 卷 · §32 · 第 6 题 · 原书 PDF 第 120 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex) / [英文第 1 卷 · §32 · 第 6 题 · 原书 PDF 第 131 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex)

半径为 $a$ 的均质圆柱在半径为 $R$ 的固定圆柱形曲面内滚动。试求滚动圆柱的动能（图 41）。

![原书图 41](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0120-1961.jpg>)

## 解答

### 解题思路

内切几何决定小圆柱的轴线在截面内沿半径为 $R-a$ 的圆运动。再用接触点瞬时静止的条件，把小圆柱的自转角速度换成两轴连线的角速度。

### 内滚动约束与动能

设 $0<a<R$，在垂直于两条平行圆柱轴线的截面内，令 $\varphi$ 为从竖直方向到大圆柱中心指向小圆柱中心的连线的有向角。质量为 $\mu$ 的均质小圆柱的质心在其轴线上，速率为

$$
V=(R-a)|\dot\varphi|.
$$

设小圆柱的自转角速度 $\Omega$ 与 $\dot\varphi$ 采用相同的正向。接触点位于小圆柱中心的径向外侧，自转给它的切向速度为 $a\Omega$，质心平动给它的切向速度为 $(R-a)\dot\varphi$。无滑动要求两者相消，因此

$$
(R-a)\dot\varphi+a\Omega=0,\qquad
\Omega=-\frac{R-a}{a}\dot\varphi.
$$

这里的负号表示自转与两中心连线的转动方向相反。均质实心圆柱各截面内的单位面积质量相同，故截面半径平方的质量平均值为 $\int_0^a r^3\,\mathrm dr/\int_0^a r\,\mathrm dr=a^2/2$，从而轴向转动惯量为 $I_3=\mu a^2/2$。于是

$$
\begin{aligned}
T&=\frac{\mu}{2}(R-a)^2\dot\varphi^2
+\frac{I_3}{2}\frac{(R-a)^2}{a^2}\dot\varphi^2\\
&=\boxed{\frac34\mu(R-a)^2\dot\varphi^2}.
\end{aligned}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We use the angle $\phi$ between the vertical and the line joining the centres of the cylinders. The centre of mass of the rolling cylinder is on the axis, and its velocity is $V = \phi(R - a)$ . We can calculate the angular velocity as that of a pure rotation about an instantaneous axis which coincides with the line of contact of the cylinders; it is $\Omega = V / a = \phi(R - a) / a$ . If $I_{B}$ is the moment of inertia about the axis of the cylinder, then

$$
T = \frac {1}{2} \mu (R - a) ^ {2} \phi^ {2} + \frac {1}{2} I _ {3} (R - a) ^ {2} \phi^ {2} / a ^ {2} = \frac {3}{4} \mu (R - a) ^ {2} \phi^ {2},
$$

$I_{3}$ being given by Problem 2(c).

[Source: Mechanics, §32, Problem 6, English PDF p. 131.]

---
