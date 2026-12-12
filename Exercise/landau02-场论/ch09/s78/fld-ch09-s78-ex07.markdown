## 题面

> [中文第 2 卷 · §78 · 第 7 题 · 原书 PDF 第 258 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex) / [英文第 2 卷 · §78 · 第 7 题 · 原书 PDF 第 231 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex)

求自由电荷在它所散射的波施加的平均力作用下的运动。这里的运动指对波所引起的小振动按周期平均后的运动。

## 解答

### 解题思路

在电荷的瞬时平均静止系中，偶极辐射向相反方向发出的动量彼此抵消，因此平均力等于散射截面乘以入射波的能流密度，再除以光速。电荷沿波传播方向加速时，静止系中看到的波会红移，先求出能流随速度的变化，再积分求运动。

### 平均力与运动方程

取入射平面波沿 $x$ 轴正方向传播，设实验室系中的周期平均能流密度 $\overline W$ 为常数。取平均运动的初始条件为 $v(0)=0$、$x(0)=x_0$。在高斯单位制的经典小振动近似下，静止系中的总散射截面是汤姆孙截面

$$
\sigma=\frac{8\pi}{3}\left(\frac{e^2}{mc^2}\right)^2,
$$

其中 $e$ 和 $m$ 是电荷的电量和质量。在瞬时平均静止系 $K_0$ 中，单位时间散射的能量为 $\sigma\overline W_0$。由于散射辐射的净动量为零，电荷每单位时间获得的纵向动量为

$$
F_0=\frac{\sigma\overline W_0}{c}.
$$

给定解式中写作 $\sigma\overline W_0$ 的量是力，因此其中的 $\overline W_0$ 对应这里的 $\overline W_0/c$，即平面波的平均能量密度。

记 $\beta=v/c$、$\gamma=(1-\beta^2)^{-1/2}$。沿波传播方向变换到 $K_0$ 时，横向电场振幅变为原来的 $\gamma(1-\beta)$ 倍。平面波能流密度正比于振幅的平方，所以

$$
\overline W_0=\gamma^2(1-\beta)^2\overline W
=\frac{1-\beta}{1+\beta}\overline W.
$$

一维运动的瞬时静止系加速度为 $a_0=\gamma^3\,\mathrm dv/\mathrm dt$，恰好等于 $\mathrm d(\gamma v)/\mathrm dt$。由 $ma_0=F_0$ 得

$$
\frac{\mathrm d(\gamma\beta)}{\mathrm dt}
=A\frac{1-\beta}{1+\beta},
\qquad
A=\frac{\sigma\overline W}{mc^2}.
$$

这里 $A$ 的量纲为时间的倒数。若用平均能量密度表示波的强度，$A$ 就等于该能量密度乘以 $\sigma/(mc)$。

### 积分求速度和位置

引入变量

$$
q=\sqrt{\frac{1+\beta}{1-\beta}},
\qquad
\beta=\frac{q^2-1}{q^2+1},
\qquad
\gamma\beta=\frac12\left(q-\frac1q\right).
$$

代入运动方程，得到 $A\,\mathrm dt=(q^2+1)\,\mathrm dq/2$。初始静止对应 $q=1$，积分给出

$$
At=\frac{q^3+3q-4}{6}
=\frac13\sqrt{\frac{1+\beta}{1-\beta}}\,
  \frac{2-\beta}{1-\beta}-\frac23.
$$

这就确定了速度 $v=c\beta$ 随实验室时间的变化。再用 $\mathrm dx=v\,\mathrm dt$，有 $A\,\mathrm dx/c=(q^2-1)\,\mathrm dq/2$，于是轨迹可写成

$$
x(t)=x_0+\frac{c}{6A}(q^3-3q+2),
\qquad
v(t)=c\,\frac{q^2-1}{q^2+1},
\qquad
q^3+3q=4+6At.
$$

初始加速度是 $cA=\sigma\overline W/(mc)$。当 $t$ 增大时，$q$ 单调增大，电荷的平均速度逐渐趋近于 $c$，同时它在瞬时静止系中受到的平均力随红移而减小。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The force (78.8), and therefore the velocity of the motion under consideration, is along the direction of propagation of the incident wave (X axis). In the auxiliary reference system $K_{0}$ , in which the particle is at rest (we recall that we are dealing with the motion averaged over the period of the small vibrations), the force acting on it is $\sigma\overline{W}_{0}$ , and the acceleration acquired by it under the action of this force is

$$
w _ {0} = \frac {\sigma}{m} \overline {{{W}}} _ {0}
$$

(the index zero refers to the reference system $K_0$ ). The transformation to the original reference system $K$ (in which the charge moves with velocity $v$ ) is given by the formulas obtained in the problem of § 7 and by formula (47.7), and gives:

$$
\frac {d}{d t} \frac {v}{\sqrt {1 - \frac {v ^ {2}}{c ^ {2}}}} = \frac {1}{\left(1 - \frac {v ^ {2}}{c ^ {2}}\right) ^ {3 / 2}} \frac {d v}{d t} = \frac {\overline {{{W}}} \sigma}{m} \frac {1 - \frac {v}{c}}{1 + \frac {v}{c}}.
$$

Integrating this expression, we find

$$
\frac {\overline {{W}} _ {\sigma}}{m c} t = \frac {1}{3} \sqrt {\frac {1 + \frac {v}{c}}{1 - \frac {v}{c}}} \cdot \frac {2 - \frac {v}{c}}{1 - \frac {v}{c}} - \frac {2}{3},
$$

which determines the velocity $v = dx / dt$ as an implicit function of the time (the integration constant has been chosen so that $v = 0$ at $t = 0$ ).

[Source: The Classical Theory of Fields, §78, Problem 7, English PDF p. 231.]

---
