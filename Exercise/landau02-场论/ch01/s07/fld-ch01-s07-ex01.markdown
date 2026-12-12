## 题面

> [中文第 2 卷 · §7 · 第 1 题 · 原书 PDF 第 38 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch01-ex-s07-problems.tex) / [英文第 2 卷 · §7 · 第 1 题 · 原书 PDF 第 34 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch01-ex-s07-problems.tex)

确定相对论的匀加速直线运动，即粒子在每一时刻的瞬时静止系中，沿直线的加速度 $w$ 保持不变的运动。求粒子在惯性观察系中的速度和位置随时间的变化，以及粒子的固有时。

## 解答

### 解题思路

瞬时静止系在变，先用四维加速度的平方把恒定的固有加速度写成任一惯性系中都成立的条件。对直线运动，这个条件给出 $\gamma v$ 的时间导数，随后可依次求出速度、位置和固有时。

### 从固有加速度求速度

取度规为 $\operatorname{diag}(1,-1,-1,-1)$，令 $s=c\tau$，其中 $\tau$ 是固有时。定义四维速度 $u^i=\mathrm{d}x^i/\mathrm{d}s$ 和四维加速度 $w^i=\mathrm{d}u^i/\mathrm{d}s$。选取 $x$ 轴正向为加速方向，设 $w>0$。在粒子的瞬时静止系中，$w^i=(0,w/c^2,0,0)$，所以

$$
w^i w_i=-\frac{w^2}{c^4}.
$$

在固定的惯性观察系中，令 $v=\mathrm{d}x/\mathrm{d}t$、$\gamma=(1-v^2/c^2)^{-1/2}$。用 $\mathrm{d}/\mathrm{d}s=(\gamma/c)\mathrm{d}/\mathrm{d}t$ 对 $u^i=(\gamma,\gamma v/c,0,0)$ 求导。由 $\mathrm{d}\gamma/\mathrm{d}t=(v/c^2)\mathrm{d}(\gamma v)/\mathrm{d}t$ 得

$$
w^i=\frac{\gamma}{c^2}\frac{\mathrm{d}(\gamma v)}{\mathrm{d}t}
\left(\frac{v}{c},1,0,0\right),
\qquad
w^i w_i=-\frac{1}{c^4}
\left(\frac{\mathrm{d}(\gamma v)}{\mathrm{d}t}\right)^2.
$$

取与加速方向相符的正号，得到 $\mathrm{d}(\gamma v)/\mathrm{d}t=w$。选初始静止系作为观察系，并令 $t=0$ 时 $x=0$，于是 $\gamma v=wt$。解出 $v$ 并积分得

$$
v(t)=\frac{wt}{\sqrt{1+w^2t^2/c^2}},
\qquad
x(t)=\int_0^t v(t')\,\mathrm{d}t'
=\frac{c^2}{w}\left(\sqrt{1+\frac{w^2t^2}{c^2}}-1\right).
$$

此时观察系中的坐标加速度为 $w(1+w^2t^2/c^2)^{-3/2}$。当 $|wt|\ll c$ 时，$v\simeq wt$、$x\simeq wt^2/2$。当 $t\to+\infty$ 时，$v$ 从下方趋于 $c$。

### 固有时

取 $\tau(0)=0$。将速度代入 $\mathrm{d}\tau=\sqrt{1-v^2/c^2}\,\mathrm{d}t$，得到

$$
\tau(t)=\int_0^t\frac{\mathrm{d}t'}{\sqrt{1+w^2t'^2/c^2}}
=\frac{c}{w}\operatorname{arsinh}\frac{wt}{c}.
$$

当 $wt/c\gg 1$ 时，$\operatorname{arsinh}(wt/c)\simeq\ln(2wt/c)$，所以固有时以 $\tau\simeq(c/w)\ln(2wt/c)$ 的规律增长。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: In the reference frame in which the particle velocity is v=0, the components of the four-acceleration $w^{4}=(0,w/c^{2},0,0)$ (where w is the ordinary three-dimensional acceleration, which is directed along the x axis). The relativistically invariant condition for uniform acceleration must be expressed by the constancy of the four-scalar which coincides with $w^{2}$ in the proper reference frame:

$$
w ^ {i} w _ {i} = \text { const } \equiv - \frac {w ^ {2}}{c ^ {4}}.
$$

In the “fixed” frame, with respect to which the motion is observed, writing out the expression for $w^{t}w_{t}$ gives the equation

$$
\frac {d}{d t} \frac {v}{\sqrt {1 - \frac {v ^ {2}}{c ^ {2}}}} = w, \quad \text { or } \quad \frac {v}{\sqrt {1 - \frac {v ^ {2}}{c ^ {2}}}} = w t + \text { const. }
$$

Setting $v = 0$ for $t = 0$ , we find that const $= 0$ , so that

$$
v = \frac {w t}{\sqrt {1 + \frac {w ^ {2} t ^ {2}}{c ^ {2}}}}.
$$

Integrating once more and setting x = 0 for t = 0, we find:

$$
x = \frac {c ^ {2}}{w} \left(\sqrt {1 + \frac {w ^ {2} t ^ {2}}{c ^ {2}} - 1}\right).
$$

For $wt \ll c$ , these formulas go over the classical expressions $v = wt$ , $x = wt^2 / 2$ . For $wt \to \infty$ , the velocity tends toward the constant value $c$ .

The proper time of a uniformly accelerated particle is given by the integral

$$
\int_ {0} ^ {t} \sqrt {1 - \frac {v ^ {2}}{c ^ {2}}} d t = \frac {c}{w} \sinh^ {- 1} \left(\frac {w t}{c}\right).
$$

As $t \to \infty$ , it increases much more slowly than $t$ , according to the law $c / w \ln (2wt / c)$ .

[Source: The Classical Theory of Fields, §7, Problem 1, English PDF pp. 34–35.]

---
