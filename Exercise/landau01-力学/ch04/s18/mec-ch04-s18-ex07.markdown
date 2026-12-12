## 题面

> [中文第 1 卷 · §18 · 第 7 题 · 原书 PDF 第 66 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex) / [英文第 1 卷 · §18 · 第 7 题 · 原书 PDF 第 79 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex)

给定入射能量 $E$，已知有效截面随散射角的变化，求散射势场 $U(r)$。假设 $U(r)$ 随 $r$ 单调递减，为排斥势场，且 $U(0)>E$、$U(\infty)=0$。（奥·鲍·飞尔萨夫，1953 年。）

## 解答

### 解题思路

若散射角随瞄准距离单调减小，偏转角大于某一阈值的轨道就在瞄准平面上占据一个圆盘，由截面的积分可恢复圆盘半径。得到偏转函数后，把转向点条件中的 $r\sqrt{1-U(r)/E}$ 用作径向变量，再用一次积分消去散射角公式中的平方根核。

### 由角分布恢复偏转函数

设 $\rho$ 为瞄准距离，$\chi$ 为散射角。在 $\chi(\rho)$ 从 $\pi$ 单调降至零且可反演的情形下，所有偏转至少为 $\chi$ 的轨道对应瞄准圆盘 $0\leq\rho'\leq\rho(\chi)$，因此

$$
\pi\rho(\chi)^2
=\int_\chi^\pi\frac{\mathrm d\sigma}{\mathrm d\eta}\,\mathrm d\eta.
$$

若已知的是单位立体角截面，则先用 $\mathrm d\sigma/\mathrm d\eta=2\pi\sin\eta\,\mathrm d\sigma/\mathrm d\Omega$ 转换。由上式得到 $\rho(\chi)$ 后，即可反解出 $\chi(\rho)$。

### 把散射角写成可反演的积分

设质点质量为 $m$，$E=mv_\infty^2/2$，角动量大小为 $L=m\rho v_\infty$。在给定能量可以到达的区域内，定义

$$
w(r)=\sqrt{1-\frac{U(r)}{E}},\qquad q(r)=r w(r).
$$

对连续的单调排斥势，$w$ 在 $U<E$ 的区域为正且随 $r$ 增大，因此 $q(r)$ 严格递增。给定 $\rho$ 的转向半径 $r_0$ 由 $q(r_0)=\rho$ 确定。由径向速度 $|\dot r|=v_\infty\sqrt{w^2-\rho^2/r^2}$ 和角速度 $L/(mr^2)$，得到从转向点到无穷远的方位角增量

$$
\frac{\pi-\chi(\rho)}{2}
=\int_{r_0}^\infty
\frac{\rho\,\mathrm dr}{r\sqrt{q(r)^2-\rho^2}}
=\int_\rho^\infty
\frac{\rho}{\sqrt{q^2-\rho^2}}\frac{\mathrm d\ln r}{\mathrm dq}\,\mathrm dq.
$$

令 $F(q)=\ln(r/q)=-\ln w(r)$，其中 $r$ 是 $q$ 的反函数。由于 $\mathrm d\ln r/\mathrm dq=1/q+F'(q)$，而自由运动对应的积分为

$$
\int_\rho^\infty\frac{\rho\,\mathrm dq}{q\sqrt{q^2-\rho^2}}
=\frac{\pi}{2},
$$

相减即可把方程化为

$$
\chi(\rho)=-2\rho\int_\rho^\infty
\frac{F'(q)}{\sqrt{q^2-\rho^2}}\,\mathrm dq.
$$

### 反演并重建势场

固定 $Q>0$，将上式除以 $\sqrt{\rho^2-Q^2}$，对 $\rho$ 从 $Q$ 积到无穷远，再交换积分次序。内层积分可以用 $y=(\rho^2-Q^2)/(q^2-Q^2)$ 直接算出，

$$
\int_Q^q
\frac{2\rho\,\mathrm d\rho}{\sqrt{(\rho^2-Q^2)(q^2-\rho^2)}}
=\int_0^1\frac{\mathrm dy}{\sqrt{y(1-y)}}=\pi.
$$

由 $U(\infty)=0$ 可知 $F(\infty)=0$，于是

$$
\int_Q^\infty \frac{\chi(\rho)\,\mathrm d\rho}{\sqrt{\rho^2-Q^2}}
=-\pi\int_Q^\infty F'(q)\,\mathrm dq=\pi F(Q).
$$

实际重建时可以用 $Q$ 作参数。先求上式给出的 $F(Q)$，再计算

$$
r(Q)=Qe^{F(Q)},\qquad
U(r(Q))=E\bigl(1-e^{-2F(Q)}\bigr).
$$

写回原变量，等价地有

$$
w(r)=\exp\left(
-\frac{1}{\pi}\int_{r w(r)}^\infty
\frac{\chi(\rho)\,\mathrm d\rho}{\sqrt{\rho^2-r^2w(r)^2}}
\right),
\qquad
U(r)=E\bigl(1-w(r)^2\bigr).
$$

若 $\chi$ 可微，且 $\chi(\rho)\ln\rho\to0$，对积分分部积分还可得到原解所列的另一形式。下限的边界项因 $\operatorname{arcosh}(1)=0$ 而消失，

$$
w(r)=\exp\left(
\frac{1}{\pi}\int_{r w(r)}^\infty
\operatorname{arcosh}\!\left(\frac{\rho}{r w(r)}\right)
\frac{\mathrm d\chi}{\mathrm d\rho}\,\mathrm d\rho
\right).
$$

重建范围为 $r>r_E$，其中 $U(r_E)=E$，$r_E$ 是正碰的转向半径。固定能量的散射轨道无法进入 $U(r)>E$ 的区域，因而该区域的势形不受这些数据约束。

### 单调性条件的适用范围

势能随 $r$ 单调递减，保证每个 $\rho$ 有唯一转向半径。原解第一步还需要偏转函数本身单调。两者是不同的条件。例如，考虑陡峭排斥台阶的极限模型，台阶内侧势能为常数 $V$，$0<V<E$，更深处还有 $U>E$ 的内核。对于穿过外台阶又避开内核的轨道，设外台阶半径为 $R$，则入射角为 $\arcsin(\rho/R)$，内侧角为 $\arcsin(\rho/(R\sqrt{1-V/E}))$。两角之差随 $\rho$ 增大，偏转角也随之增大。由外台阶反射的轨道则有 $\chi=2\arccos(\rho/R)$，随 $\rho$ 减小而增大。将台阶平滑化，远离临界入射的这些角度次序仍可保留。

若多个瞄准距离对应同一个散射角，测得的角分布是各分支截面之和。此时截面积分给出的是所有相关瞄准圆环的总面积，不能直接把它认作单个圆盘。上面的积分反演仍适用于已知的完整偏转函数；若仅给出总角分布，原解的重建步骤需要单调偏转条件或额外的分支信息。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Integration of $\mathrm{d}\sigma$ with respect to the scattering angle gives, according to the formula

$$
\int_ {\chi} ^ {\pi} (\mathrm{d} \sigma / \mathrm{d} \chi) \mathrm{d} \chi = \pi \rho^ {2},\tag{1}
$$

the square of the impact parameter, so that $\rho (\chi)$ (and therefore $\chi (\rho)$ ) is known. We put

$$
s = 1 / r, \qquad x = 1 / \rho^ {2}, \qquad v = \sqrt {[ 1 - (U / E) ]}.\tag{2}
$$

Then formulae (18.1), (18.2) become

$$
\frac {1}{2} [ \pi - \chi (x) ] = \int_ {0} ^ {s _ {0}} \frac {\mathrm{d} s}{\sqrt {(x w ^ {2} - s ^ {2})}},\tag{3}
$$

where $s_0(x)$ is the root of the equation $xxw^2(s_0) - s_0^2 = 0$ .

Equation (3) is an integral equation for the function $w(s)$ , and may be solved by a method similar to that used in §12. Dividing both sides of (3) by $\sqrt{(\alpha - x)}$ and integrating with respect to $x$ from zero to $\alpha$ , we find

$$
\begin{array}{r l} \int_ {0} ^ {\alpha} \frac {\pi - \chi (x)}{2} \cdot \frac {\mathrm{d} x}{\sqrt {(\alpha - x)}} & = \int_ {0} ^ {\alpha} \int_ {0} ^ {s _ {0} (\alpha)} \frac {\mathrm{d} s   \mathrm{d} x}{\sqrt {[ (x w ^ {2} - s ^ {2}) (\alpha - x) ]}} \\ & = \int_ {0} ^ {s _ {0} (\alpha)} \int_ {x (s _ {0})} ^ {\alpha} \frac {\mathrm{d} x   \mathrm{d} s}{\sqrt {[ (x w ^ {2} - s ^ {2}) (\alpha - x) ]}} \\ & = \pi \int_ {0} ^ {s _ {0} (\alpha)} \frac {\mathrm{d} t}{v}, \end{array}
$$

or, integrating by parts on the left-hand side,

$$
\pi \sqrt {\alpha} - \int_ {0} ^ {\alpha} \sqrt {(\alpha - x)} \frac {\mathrm{d} \chi}{\mathrm{d} x} \mathrm{d} x = \pi \int_ {0} ^ {s _ {0} (\alpha)} \frac {\mathrm{d} s}{t v}.
$$

This relation is differentiated with respect to $\alpha$ , and then $s_0(\alpha)$ is replaced by $s$ simply; accordingly $\alpha$ is replaced by $s^2 / w^2$ , and the result is, in differential form,

$$
\pi \mathrm{d} (s / v) - \frac {1}{2} \mathrm{d} (s ^ {2} / v ^ {2}) \int_ {0} ^ {s ^ {2} / v ^ {2}} \frac {\chi^ {\prime} (x) \mathrm{d} x}{\sqrt {[ (s ^ {2} / v ^ {2}) - x ]}} = (\pi / w) \mathrm{d} s
$$

or

$$
- \pi d \log w = d (s / w) \int_ {0} ^ {s ^ {2} / w ^ {2}} \frac {\chi^ {\prime} (x) d x}{\sqrt {[ (s ^ {2} / w ^ {2}) - x ]}}.
$$

This equation can be integrated immediately if the order of integration on the right-hand side is inverted. Since for $s = 0$ (i.e. $r \to \infty$ ) we must have $w = 1$ (i.e. $U = 0$ ), we have,

on returning to the original variables $r$ and $\rho$ , the following two equivalent forms of the final result:

$$
\begin{array}{r l} w & = \exp \left\{\frac {1}{\pi} \int_ {r w} ^ {\infty} \cosh^ {- 1} (\rho / r w) (\mathrm{d} \chi / \mathrm{d} \rho) \mathrm{d} \rho \right\} \\ & = \exp \left\{- \frac {1}{\pi} \int_ {r w} ^ {\infty} \frac {\chi (\rho) \mathrm{d} \rho}{\sqrt {(\rho^ {2} - r ^ {2} w ^ {2})}} \right\}. \end{array}\tag{4}
$$

This formula determines implicitly the function $v(r)$ (and therefore $U(r)$ ) for all $r > r_{min}$ , i.e. in the range of r which can be reached by a scattered particle of given energy E.

[Source: Mechanics, §18, Problem 7, English PDF pp. 79–80.]

---
