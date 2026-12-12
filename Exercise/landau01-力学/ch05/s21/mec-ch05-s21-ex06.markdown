## 题面

> [中文第 1 卷 · §21 · 第 6 题 · 原书 PDF 第 76 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex) / [英文第 1 卷 · §21 · 第 6 题 · 原书 PDF 第 88 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex)

质点在均匀重力场中沿一条固定的光滑曲线无摩擦运动。试求一种曲线，使质点沿曲线振动的频率不依赖于振幅。

## 解答

### 解题思路

沿曲线用弧长 $s$ 作坐标，质点的动能就是 $m\dot s^2/2$。若让高度正比于 $s^2$，重力沿弧长方向便产生线性回复力，再用平面曲线的弧长关系求出曲线形状。

### 由等时振动构造高度函数

设 $s$ 是从平衡点量起的有符号弧长，$y$ 是相对平衡点向上量取的高度。令势能满足 $mgy(s)=m\omega^2s^2/2$，即

$$
y(s)=\frac{\omega^2}{2g}s^2.
$$

此时沿曲线的运动方程为 $m\ddot s=-\mathrm dU/\mathrm ds=-m\omega^2s$。只要两个转折点都落在这段曲线上，弧长就按角频率 $\omega$ 做简谐振动，周期恰为 $2\pi/\omega$。

### 积分得到倒摆线

取平衡点为 $(0,0)$，先求 $s\ge0$、$x\ge0$ 的一支。由 $\mathrm ds^2=\mathrm dx^2+\mathrm dy^2$ 及上式可得

$$
\frac{\mathrm dx}{\mathrm dy}
=\sqrt{\left(\frac{\mathrm ds}{\mathrm dy}\right)^2-1}
=\sqrt{\frac{g}{2\omega^2 y}-1}.
$$

设 $R=g/(4\omega^2)$，作代换 $y=R(1-\cos\xi)$。在 $0<\xi<\pi$ 上，

$$
\frac{\mathrm dx}{\mathrm d\xi}
=R\sin\xi\sqrt{\frac{1+\cos\xi}{1-\cos\xi}}
=R(1+\cos\xi).
$$

从 $\xi=0$ 积分，再将曲线关于 $x=0$ 对称延伸，得到

$$
\boxed{
x=R(\xi+\sin\xi),\qquad y=R(1-\cos\xi),\qquad
R=\frac{g}{4\omega^2},\quad -\pi<\xi<\pi.
}
$$

这是一段以最低点为平衡位置的倒摆线。沿这段光滑弧振动时，转折点的高度须低于尖点高度 $2R$。

### 等时条件与左右对称性

只给定周期与振幅无关时，二次势能是一种构造。若要由等时条件反推曲线，还须区分平衡点两侧是否对称。设势能 $U(s)$ 在平衡点两侧分别单调升高，取 $U(0)=0$。记势能为 $u$ 时两侧的弧长坐标为 $s_-(u)$ 和 $s_+(u)$，令 $W(u)=s_+(u)-s_-(u)$。由能量守恒 $\dot s^2=2(E-U)/m$，总能量为 $E$ 的振动周期为

$$
P(E)=\sqrt{2m}\int_0^E \frac{W'(u)}{\sqrt{E-u}}\,\mathrm du.
$$

把两边乘以 $1/\sqrt{V-E}$ 并对 $E$ 从 $0$ 积分到 $V$。交换积分顺序后，内积分 $\int_u^V \mathrm dE/\sqrt{(E-u)(V-E)}=\pi$，因而

$$
\int_0^V\frac{P(E)}{\sqrt{V-E}}\,\mathrm dE
=\pi\sqrt{2m}\,W(V).
$$

若 $P(E)=2\pi/\omega$，便有 $W(u)=2\sqrt{2u/m}/\omega$。若曲线左右对称，则 $s_+=-s_-=W/2$，反解即得 $U(s)=m\omega^2s^2/2$。一般情况下，周期只确定 $W(u)$，在满足曲线几何条件的范围内，两支仍可同时加上一个随 $u$ 变化的共同位移。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The curve satisfying the given condition is one for which the potential energy of a particle moving on it is $U = \frac{1}{2} k s^2$ , where $s$ is the length of the arc from the position of equilibrium. The kinetic energy $T = \frac{1}{2} m s^2$ , where $m$ is the mass of the particle, and the frequency is then $\omega = \sqrt{(k_i^{\prime}m)}$ whatever the initial value of $s$ .

In a gravitational field $U = mgy$ , where $y$ is the vertical co-ordinate. Hence we have $\frac{1}{2} k s^2 = mgy$ or $y = \omega^2 s^2 2g$ . But $ds^2 = dx^2 + dy^2$ , whence

$$
x = \int \sqrt [ \prime ]{[ (\mathrm{d} s / \mathrm{d} y) ^ {2} - 1 ]} \mathrm{d} y = \int \sqrt [ \prime ]{[ (g / 2 \dot {\omega} ^ {2} y) - 1 ]} \mathrm{d} y.
$$

The integration is conveniently effected by means of the substitution $y = g(1 - \cos \xi)/4\omega^{2}$ , which yields $x = g(\xi + \sin \xi)/4\omega^{2}$ . These two equations give, in parametric form, the equation of the required curve, which is a cycloid.

[Source: Mechanics, §21, Problem 6, English PDF p. 88.]

---
