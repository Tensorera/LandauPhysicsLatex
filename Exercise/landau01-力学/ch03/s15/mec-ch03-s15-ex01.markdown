## 题面

> [中文第 1 卷 · §15 · 第 1 题 · 原书 PDF 第 52 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch03-ex-s15-problems.tex) / [英文第 1 卷 · §15 · 第 1 题 · 原书 PDF 第 66 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch03-ex-s15-problems.tex)

质量为 $m$ 的质点在势能为 $U=-\alpha/r$ 的有心力场中沿抛物线运动，其能量为 $E=0$。试求质点坐标随时间的变化。

## 解答

### 解题思路

零能量把径向速度化成一个关于 $r$ 的简单根式。用带符号的参数表示质点到近心点的接近与远离两段，同一个时间公式就能覆盖整条抛物线。

### 用近心点参数积分

取力心为原点，$x$ 轴指向近心点，取 $y$ 轴方向使极角 $\varphi$ 随时间增加。设角动量大小为 $M>0$，并置 $p=M^2/(m\alpha)$。零能量条件给出

$$
\frac m2\dot r^2+\frac{M^2}{2mr^2}-\frac{\alpha}{r}=0,
\qquad
r^2\dot r^2=\frac{2\alpha}{m}r-\frac{M^2}{m^2}.
$$

近心距离为 $p/2$。令 $r=p(1+\eta^2)/2$，接近近心点时取 $\eta<0$，离开时取 $\eta>0$。这样 $\mathrm dr=p\eta\,\mathrm d\eta$，且在两段上都有 $r\dot r=M\eta/m$，因而

$$
\mathrm dt=\frac{mp}{M}\,r\,\mathrm d\eta
=\frac12\sqrt{\frac{mp^3}{\alpha}}\,(1+\eta^2)\,\mathrm d\eta.
$$

以经过近心点的时刻为 $t=0$。再用 $mr^2\dot\varphi=M$，有

$$
\frac{\mathrm d\varphi}{\mathrm d\eta}=\frac{p}{r}=\frac{2}{1+\eta^2},
\qquad
\varphi=2\arctan\eta.
$$

将半角关系代入 $x=r\cos\varphi$、$y=r\sin\varphi$，得到所求参数方程

$$
\begin{aligned}
t&=\frac12\sqrt{\frac{mp^3}{\alpha}}\,
\eta\left(1+\frac{\eta^2}{3}\right),&
r&=\frac p2(1+\eta^2),\\
x&=\frac p2(1-\eta^2),&
y&=p\eta,\qquad -\infty<\eta<\infty.
\end{aligned}
$$

$t$ 对 $\eta$ 严格递增，所以每个时刻都确定唯一的位置。时间的量纲来自 $\sqrt{mp^3/\alpha}$，而含 $\eta$ 的因子在根号外，保证近心点前后的时间异号。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the integral

$$
\cdot = \int \frac {r \mathrm{d} r}{\sqrt {[ (2 \alpha / m) r - (M ^ {2} / m ^ {2}) ]}}
$$

we substitute $r = M^2 (1 + \eta^2) / 2m\alpha = \frac{1}{2} p(1 + \eta^2)$ , obtaining the following parametric form of the required dependence:

$$
\begin{array}{r l r} {r = \frac {1}{2} p (1 + \eta^ {2}),} & & {t = \sqrt {(m p ^ {3} / \alpha) \cdot \frac {1}{2} \eta (1 + \frac {1}{3} \eta^ {2})},} \\ {x = \frac {1}{2} p (1 - \eta^ {2}),} & & {y = p \eta .} \end{array}
$$

The parameter $\eta$ varies from $-\infty$ to $+\infty$ .

[Source: Mechanics, §15, Problem 1, English PDF pp. 66–67.]

---
