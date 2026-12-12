## 题面

> [中文第 3 卷 · §50 · 第 2 题 · 原书 PDF 第 181 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s50-problems.tex) / [英文第 3 卷 · §50 · 第 2 题 · 原书 PDF 第 196 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s50-problems.tex)

求角动量为零的粒子逸出球对称势阱的概率。势能如图 15 所示，在 $r<r_0$ 时为 $U(r)=-U_0$，在 $r>r_0$ 时为 $U(r)=\alpha/r$，其中 $U_0>0$、$\alpha>0$。

这个问题最早由 G. Gamow（1928）以及 R. W. Gurney 和 E. U. Condon（1929）在研究放射性 $\alpha$ 衰变时讨论。

![原书图 15](<../../../../ConvertedLatex(CN)/03Quantum Mechanics/images/p0181-0404.jpg>)

## 解答

### 解题思路

角动量为零时，约化径向波函数满足一维薛定谔方程。从阱口 $r_0$ 到库仑回点 $\alpha/E$ 积分禁区动量，即可求出每次到达势垒时的贯穿概率的指数因子。

### 确定禁区并计算作用量

设粒子质量为 $m$，总能量为 $E$，能量零点在无穷远。能逸出到无穷远、且在阱口外遇到禁区的能量范围为 $0<E<\alpha/r_0$。令径向波函数为 $R(r)$，约化径向波函数为 $\chi(r)=rR(r)$。角动量为零时，$\chi$ 的有效势就是 $U(r)$，所以

$$
w\sim e^{-2S/\hbar},
\qquad
S=\int_{r_0}^{\alpha/E}
\sqrt{2m\left(\frac{\alpha}{r}-E\right)}\,\mathrm{d}r .
$$

阱深 $U_0$ 关系到阱内运动和能量的选取。在给定 $E$ 时，禁区作用量由外侧的库仑势决定。

令 $\eta=Er_0/\alpha$，并作代换 $r=(\alpha/E)\sin^2\theta$。积分下限为 $\theta_0=\arcsin\sqrt{\eta}$，上限为 $\pi/2$。由于 $\alpha/r-E=E\cot^2\theta$，有

$$
\begin{aligned}
S
&=2\alpha\sqrt{\frac{2m}{E}}
\int_{\theta_0}^{\pi/2}\cos^2\theta\,\mathrm{d}\theta\\
&=\alpha\sqrt{\frac{2m}{E}}
\left(\frac{\pi}{2}-\theta_0-\sin\theta_0\cos\theta_0\right)\\
&=\alpha\sqrt{\frac{2m}{E}}
\left(\arccos\sqrt{\eta}-\sqrt{\eta(1-\eta)}\right).
\end{aligned}
$$

因此

$$
w\sim
\exp\left\{
-\frac{2\alpha}{\hbar}\sqrt{\frac{2m}{E}}
\left(\arccos\sqrt{\eta}-\sqrt{\eta(1-\eta)}\right)
\right\}.
$$

### 小阱口极限与适用条件

在固定 $E>0$ 下令 $r_0\to0$，有 $\eta\to0$，括号趋于 $\pi/2$。以 $v=\sqrt{2E/m}$ 表示粒子在无穷远的速度，得

$$
w\sim
\exp\left(-\frac{\pi\alpha}{\hbar}\sqrt{\frac{2m}{E}}\right)
=\exp\left(-\frac{2\pi\alpha}{\hbar v}\right).
$$

此极限下，$\alpha/(\hbar v)\gg1$ 保证贯穿指数很大，与式 (49.11) 的库仑场准经典条件一致。对于有限 $r_0$，应直接检验 $2S/\hbar\gg1$。当 $\eta\to1$ 时阱口接近外回点，作用量趋于零。这里求得的是单次贯穿概率的指数因子，衰变率还涉及粒子撞击势垒的频率。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The centrally symmetric problem reduces to a one-dimensional one, so that the formulae obtained above can be applied. We have

$$
w \sim \exp \left\{- \frac {2}{\hbar} \int_ {r _ {1}} ^ {a / E} \sqrt {\left[ 2 m \left(\frac {a}{r} - E\right) \right]} d r \right\}.
$$

Evaluating the integral, we finally obtain

$$
w \sim \exp \left\{- \frac {2 \alpha}{\hbar} \sqrt {\frac {2 m}{E}} \left[ \cos^ {- 1} \sqrt {\frac {E r _ {0}}{\alpha}} - \sqrt {\left\{\frac {E r _ {0}}{\alpha} \left(1 - \frac {E r _ {0}}{\alpha}\right) \right\}} \right] \right\}
$$

In the limiting case $r_{0} \rightarrow 0$ , this formula becomes

$$
w \sim e ^ {- (n s / \hbar) \sqrt {(2 m / E)}} = e ^ {- 2 n s / \hbar r}.
$$

These formulae are applicable when the exponent is large, i.e. when $\alpha/\hbar\nu\gg1$ . This condition agrees, as it should, with the condition (49.11) for quasi-classical motion in a Coulomb field.

Original footnotes

† This problem was first discussed by G. Gamow (1928) and by R. W. Gurney and E. U. Condon (1929) in connection with the theory of radioactive α-decay.

[Source: Quantum Mechanics, §50, Problem 2, English PDF pp. 196–197.]

---
