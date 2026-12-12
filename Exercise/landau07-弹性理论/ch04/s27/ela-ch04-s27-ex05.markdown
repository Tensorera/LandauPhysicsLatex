## 题面

> [中文第 7 卷 · §27 · 第 5 题 · 原书 PDF 第 144 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s27-problems.tex) / [英文第 7 卷 · §27 · 第 5 题 · 原书 PDF 第 141 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s27-problems.tex)

在各向同性介质中，无穷多条全同的平行直线刃型位错均匀排列在一个垂直于其伯格斯矢量的平面内，相邻位错相距 $h$。求这个“位错壁”在离壁距离远大于 $h$ 处产生的剪切应力。位错线的定向矢量 $\boldsymbol\tau$ 取 $z$ 轴负方向。

## 解答

### 解题思路

先叠加单条刃型位错的剪切应力，再用泊松求和把周期排列改写为傅里叶级数。连续分布所对应的零频项在剪切应力里恰好抵消，远场由最低的非零空间谐波决定。

### 将单个位错的应力叠加

取位错壁为 $yz$ 平面，位错线平行于 $z$ 轴，在横截面上位于 $(0,nh)$，其中 $n$ 遍历整数。各位错的伯格斯矢量均为 $b\boldsymbol e_x$。记 $B=\mu/[2\pi(1-\nu)]$，其中 $\mu$ 为剪切模量，$\nu$ 为泊松比。用上一题的单个位错剪切应力得

$$
\sigma_{xy}(x,y)=bBx\sum_{n=-\infty}^{\infty}
\frac{x^2-(y-nh)^2}{[x^2+(y-nh)^2]^2}.
$$

令 $\alpha=x/h$、$\beta=y/h$，引入

$$
J(\alpha,\beta)=\sum_{n=-\infty}^{\infty}
\frac{1}{\alpha^2+(\beta-n)^2}.
$$

由于

$$
\frac{\partial}{\partial\alpha}
\frac{\alpha}{\alpha^2+(\beta-n)^2}
=\frac{(\beta-n)^2-\alpha^2}{[\alpha^2+(\beta-n)^2]^2},
$$

应力可写为 $\sigma_{xy}=-(bB/h)\alpha\,\partial_\alpha(\alpha J)$。

### 提取远场的第一谐波

设 $a=|\alpha|>0$。泊松求和所需的傅里叶积分为

$$
\int_{-\infty}^{\infty}\frac{e^{-2\pi i k\xi}}{a^2+\xi^2}\,\mathrm d\xi
=\frac{\pi}{a}e^{-2\pi |k|a}.
$$

$k=0$ 时积分由反正切直接给出。$k>0$ 时在下半平面取 $\xi=-ia$ 的留数，$k<0$ 的值由共轭关系得到。将正、负 $k$ 合并，

$$
J=\frac{\pi}{a}
\left[1+2\sum_{k=1}^{\infty}e^{-2\pi k a}\cos(2\pi k\beta)\right].
$$

在壁的任一侧，$\alpha/a$ 是常数。因此 $\alpha J$ 的零频项求导后为零，其余各项给出

$$
\sigma_{xy}(x,y)=4\pi^2 bB\frac{x}{h^2}
\sum_{k=1}^{\infty}k\,e^{-2\pi k|x|/h}\cos\frac{2\pi k y}{h}.
$$

所以在 $|x|\gg h$ 时，

$$
\boxed{
\sigma_{xy}(x,y)=4\pi^2 bB\frac{x}{h^2}\,
e^{-2\pi |x|/h}\cos\frac{2\pi y}{h}
+O\!\left(\frac{|bB x|}{h^2}e^{-4\pi |x|/h}\right).
}
$$

两侧的剪切应力符号相反，衰减长度为 $h/(2\pi)$。在第一谐波的节点，须从级数中取下一项。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the dislocations be in the yz-plane and parallel to the z-axis. According to the results of Problem 4, the total stress due to all the dislocations at the point $(x, y)$ is given by the sum

$$
\sigma_ {x y} (x, y) = b D x \sum_ {n = - \infty} ^ {\infty} \frac {x ^ {2} - (y - n h) ^ {2}}{\left[ x ^ {2} + (y - n h) ^ {2} \right] ^ {2}}.
$$

This may be written in the form

$$
\sigma_ {x y} = - b D \frac {\alpha}{h} \left[ J (\alpha , \beta) + \alpha \frac {\partial J (\alpha , \beta)}{\partial \alpha} \right],
$$

where

$$
J (\alpha , \beta) = \sum_ {n = - \infty} ^ {\infty} \frac {1}{\alpha^ {2} + (\beta - n) ^ {2}}, \alpha = x / h, \beta = y / h.
$$

According to Poisson's summation formula

$$
\sum_ {n = - \infty} ^ {\infty} f (n) = \sum_ {k = - \infty} ^ {\infty} \int_ {- \infty} ^ {\infty} f (x) e ^ {2 \pi i k x} \mathrm{d} x,
$$

we find

$$
\begin{array}{r l} J (\alpha , \beta) & = \int_ {- \infty} ^ {\infty} \frac {\mathrm{d} \xi}{\alpha^ {2} + \xi^ {2}} + 2 \mathrm{re} \sum_ {k = 1} ^ {\infty} e ^ {2 \pi i k \beta} \int_ {- \infty} ^ {\infty} \frac {e ^ {2 \pi i k \xi} \mathrm{d} \xi}{\alpha^ {2} + \xi^ {2}} \\ & = \frac {\pi}{\alpha} + \frac {2 \pi}{\alpha} \sum_ {k = 1} ^ {\infty} e ^ {- 2 \pi k \alpha} \cos 2 \pi k \beta . \end{array}
$$

When $\alpha = x / h \gg 1$ only the first term need be retained in the sum over $k$ , and the result is

$$
\sigma_ {x y} = 4 \pi^ {2} D \frac {b x}{h ^ {2}} e ^ {- 2 \pi x / h} \cos (2 \pi y / h).
$$

Thus the stresses decrease exponentially away from the wall.

---
