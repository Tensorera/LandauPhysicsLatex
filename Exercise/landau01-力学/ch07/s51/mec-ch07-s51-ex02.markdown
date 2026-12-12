## 题面

> [中文第 1 卷 · §51 · 第 2 题 · 原书 PDF 第 181 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s51-problems.tex) / [英文第 1 卷 · §51 · 第 2 题 · 原书 PDF 第 189 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s51-problems.tex)

质量为 $m$ 的质点在一维势阱中振动，受到摩擦力 $f_{\mathrm{fr}}=-\alpha\dot x$，其中 $x$ 为笛卡儿坐标，$\alpha>0$ 很小。求质点能量随时间的变化规律。

## 解答

### 解题思路

摩擦功率给出瞬时能量损失。弱阻尼时可沿同一能量下的无阻尼轨道计算一周期的损失，再用作用变量同时表示周期积分和振动周期。

### 周期平均与能量演化

设 $U(x)$ 为势能，$E=m\dot x^2/2+U(x)$。由运动方程，

$$
\frac{\mathrm dE}{\mathrm dt}=(m\ddot x+U'(x))\dot x=-\alpha\dot x^2.
$$

在一个振动周期内用缓慢变化的平均能量 $\overline E$ 近似实际能量。记 $T(E)$ 为无阻尼振动周期，$I(E)=\oint p\,\mathrm dx/(2\pi)$ 为相应的作用变量。利用 $\dot x^2\,\mathrm dt=\dot x\,\mathrm dx$ 和 $p=m\dot x$，一阶周期平均给出

$$
\frac{\mathrm d\overline E}{\mathrm dt}
=-\frac{\alpha}{T(\overline E)}\oint\dot x\,\mathrm dx
=-\frac{2\pi\alpha}{mT(\overline E)}I(\overline E).
$$

设 $x_-(E),x_+(E)$ 为无阻尼运动的两个转向点。对作用积分求导时，端点处动量为零，故端点项消失，得到

$$
\begin{aligned}
I(E)&=\frac{1}{\pi}\int_{x_-}^{x_+}\sqrt{2m(E-U(x))}\,\mathrm dx,\\
\frac{\mathrm dI}{\mathrm dE}
&=\frac{1}{\pi}\int_{x_-}^{x_+}\frac{m\,\mathrm dx}{\sqrt{2m(E-U(x))}}
=\frac{T(E)}{2\pi}.
\end{aligned}
$$

最后一步用到了 $m\,\mathrm dx/p=\mathrm dt$，从一个转向点到另一个转向点所需的时间为半个周期。于是

$$
\frac{\mathrm d}{\mathrm dt}I(\overline E(t))
=-\frac{\alpha}{m}I(\overline E(t)).
$$

若 $\overline E(0)=E_0$，所求能量规律由下式隐式确定

$$
I(\overline E(t))=I(E_0)\,\mathrm e^{-\alpha t/m}.
$$

对于简谐势阱，若从势阱底计量能量，则 $I(E)=E/\omega$，因而 $\overline E(t)=E_0\mathrm e^{-\alpha t/m}$。周期平均近似要求在所考虑的能量范围内满足 $\alpha T(\overline E)/m\ll1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We average (25.13) over the oscillation period, neglecting damping in the first approximation. Then

$$
\frac {\mathrm{d} \overline {{E}}}{\mathrm{d} t} = - \alpha \overline {\dot {x} ^ {2}} = - \frac {\alpha}{T} \int_ {0} ^ {T} \dot {x} ^ {2} \mathrm{d} t = - \frac {\alpha}{T} \oint \dot {x} \mathrm{d} x = - \frac {2 \pi \alpha}{m T} I (\overline {{E}}),
$$

where $I(E)$ is the adiabatic invariant and $m$ the mass of the particle. Expressing the oscillation period $T$ in terms of $I$ by (49.8) gives

$$
\frac{\mathrm{d}I}{\mathrm{d}\overline E}\frac{\mathrm{d}\overline E}{\mathrm{d}t}=-\alpha I/m.
$$

Integrating, we have

$$
I (\overline {{E}}) = I (E _ {0}) \exp (- \alpha t / m).\tag{1}
$$

This formula implicitly determines $\overline{E}(t)$ . For a harmonic oscillator, it becomes (25.5). The solution is valid if $\alpha T / m \ll 1$ .

[Source: Mechanics, §51, Problem 2, English PDF p. 189.]

---
