## 题面

> [中文第 7 卷 · §20 · 第 9 题 · 原书 PDF 第 108 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex) / [英文第 7 卷 · §20 · 第 9 题 · 原书 PDF 第 106 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex)

一个自然半径为 $a$ 的细圆环，在图 18 所示的直径 $AB$ 两端各受一个大小为 $f$、沿直径指向圆心的集中力。求圆环的小挠度弯曲形变，并求 $A$、$B$ 两点相互靠近的距离。采用圆弧杆的弯曲模型，忽略圆环的总伸长。

![原书图 18](<../../../../ConvertedLatex(CN)/07Theory of Elasticity/images/p0108-1951.jpg>)

## 解答

### 解题思路

先把圆弧杆平衡方程沿整圈积分，用周长不变确定常数 $\alpha$。再在无载的半圆上解常系数方程，用关于两条直径的对称性和加载点处的剪力跳变确定挠度。

### 长度约束与载荷符号

以 $A$ 为 $\varphi=0$，$B$ 为 $\varphi=\pi$，与 $AB$ 垂直的直径 $CD$ 对应 $\varphi=\pi/2,3\pi/2$。沿用上一题的符号，径向挠度 $\zeta$ 和单位长度径向力 $K_r$ 都以向外为正，$EI$ 为弯曲刚度。圆环满足周期条件和一阶周长约束 $\int_0^{2\pi}\zeta\,\mathrm d\varphi=0$。

沿整圈积分式 (1)。周期导数项的积分为零，其中四阶导数按包含加载点跳变的分布导数理解。由每个集中力的有符号径向分量为 $-f$，得到

$$
2\pi a\alpha=\int_0^{2\pi}aK_r\,\mathrm d\varphi=-2f,
\qquad
\alpha=-\frac{f}{\pi a}.
$$

因此，在 $0<\varphi<\pi$ 的无载半圆上，

$$
\zeta^{(4)}+2\zeta''+\zeta=\frac{fa^3}{\pi EI}.
$$

中英文材料的积分式把两个向内的力写成了正值，随后方程的常数项也沿用了该符号。按向外为正的约定，这两处都应取上述符号，才能同时满足平衡方程和所给挠曲线的常数项。

### 半圆挠曲线与直径缩短量

设 $t=\varphi-\pi/2$，并令 $\zeta=(fa^3/EI)y$。齐次算符为 $(\mathrm d^2/\mathrm dt^2+1)^2$。关于 $CD$ 的对称性要求 $y$ 是 $t$ 的偶函数，故半圆上的解可写为

$$
y=\frac1\pi+A_0\cos t+B_0t\sin t .
$$

关于 $AB$ 的对称性与斜率连续性给出 $y'(0^+)=0$，此处撇号仍表示对 $\varphi$ 求导。在 $t=-\pi/2$ 代入得 $A_0-B_0=0$。同一条件也使 $B$ 点的斜率为零。

在 $A$ 点两侧对平衡方程积分。由于挠度、斜率和弯矩连续，集中径向力由三阶导数的跳变承担。角坐标中的单位长度载荷积分为 $-f/a$，故

$$
\frac{EI}{a^3}\bigl[\zeta'''(0^+)-\zeta'''(0^-)\bigr]=-f .
$$

由关于 $AB$ 的反射对称性，$y'''(0^-)=-y'''(0^+)$。又由半圆解得 $y'''(0^+)=-A_0+3B_0=2B_0$，故 $4B_0=-1$，即 $A_0=B_0=-1/4$。换回 $\varphi$ 得

$$
\boxed{
\zeta(\varphi)=\frac{fa^3}{EI}
\left[
\frac1\pi+\frac14\left(\varphi-\frac\pi2\right)\cos\varphi
-\frac14\sin\varphi
\right],
\qquad 0\le\varphi\le\pi.
}
$$

另一半圆由 $\zeta(\varphi)=\zeta(2\pi-\varphi)$ 给出。两加载点的挠度相同，均为 $(fa^3/EI)(1/\pi-\pi/8)<0$。两点沿相反的径向向内运动，所以它们的距离缩短量为

$$
\boxed{
-\bigl[\zeta(0)+\zeta(\pi)\bigr]
=\frac{fa^3}{EI}\left(\frac\pi4-\frac2\pi\right).
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Integrating equation (1), Problem 8, along the circumference of the ring, we have $2\pi \alpha a = \int K_r a \, \mathrm{d}\phi = 2f$ . We have equation (1) with $K_r = 0$ everywhere except at $\phi = 0$ and $\phi = \pi$ :

$$
\zeta^ {(1 \mathbf {v})} + 2 \zeta^ {\prime \prime} + \zeta + f a ^ {3} / \pi E I = 0.
$$

The required deformation of the ring is symmetrical about the diameters AB and CD, and so we must have $\zeta' = 0$ at A, B, C and D. The difference in the shearing forces for $\phi \rightarrow 0 \pm$ must be f. The solution of the equation of equilibrium which satisfies these conditions is

$$
\zeta = \frac {f a ^ {3}}{E I} \left(\frac {1}{\pi} + \frac {1}{4} \phi \cos \phi - \frac {1}{8} \pi \cos \phi - \frac {1}{4} \sin \phi\right), \quad 0 \leqslant \phi \leqslant \pi .
$$

In particular, the points A and B approach through a distance

$$
\left| \zeta (0) + \zeta (\pi) \right| = \frac {f a ^ {3}}{E I} \left(\frac {\pi}{4} - \frac {2}{\pi}\right).
$$

---
