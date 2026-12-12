## 题面

> [中文第 1 卷 · §22 · 第 4 题 · 原书 PDF 第 80 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s22-problems.tex) / [英文第 1 卷 · §22 · 第 4 题 · 原书 PDF 第 92 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s22-problems.tex)

质量为 $m$、固有角频率为 $\omega$ 的无阻尼振子，在 $t=0$ 前静止于平衡位置。外力只在 $0<t<T$ 内作用，按 $F(t)=F_0t/T$ 增长，其余时刻外力为零（图 26）。求撤去外力后振子的自由振动振幅。

![原书图 26](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0080-1096.jpg>)

## 解答

### 解题思路

撤力后的振幅由 $t=T$ 时的位移和速度共同决定。把这两个量合成 $\dot x+i\omega x$，就能通过一次积分求出它们，并直接用复数的模得到振幅。

### 计算有限时间外力留下的振幅

运动方程及初始条件为
$$
\ddot x+\omega^2x=\frac{F(t)}{m},
\qquad x(0)=\dot x(0)=0.
$$
令 $\xi=\dot x+i\omega x$，则 $\dot\xi-i\omega\xi=F(t)/m$。乘以积分因子 $e^{-i\omega t}$ 并积分，得
$$
\xi(t)=\frac{e^{i\omega t}}{m}\int_0^t F(\tau)e^{-i\omega\tau}\,d\tau.
$$
外力在 $T$ 处发生有限跳变，位移和速度仍连续。对 $t\ge T$，积分只取到 $T$，且 $|\xi|^2=\dot x^2+\omega^2x^2=\omega^2a^2$，其中 $a$ 是自由振动振幅。

记 $\theta=\omega T$。分部积分给出
$$
\begin{aligned}
\int_0^T F(\tau)e^{-i\omega\tau}\,d\tau
&=\frac{F_0}{T}
\left[e^{-i\omega\tau}
\left(\frac{i\tau}{\omega}+\frac{1}{\omega^2}\right)\right]_0^T\\
&=\frac{F_0}{T\omega^2}\bigl[e^{-i\theta}(1+i\theta)-1\bigr].
\end{aligned}
$$
括号内的复数乘以 $e^{i\theta}$ 后，实部和虚部分别为 $1-\cos\theta$ 和 $\theta-\sin\theta$。因此
$$
\begin{aligned}
a
&=\frac{|F_0|}{mT\omega^3}
\sqrt{(1-\cos\theta)^2+(\theta-\sin\theta)^2}\\
&=\frac{|F_0|}{mT\omega^3}
\sqrt{\omega^2T^2-2\omega T\sin(\omega T)+2[1-\cos(\omega T)]}.
\end{aligned}
$$
英文材料中的四次方根应为平方根，这一步来自对复数的模平方开方。当 $\omega T\ll1$ 时，$a\simeq |F_0|T/(2m\omega)$，与短时外力的冲量 $F_0T/2$ 所产生的速度相符。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. By the same method we obtain

$$
a = (F _ {0} / T m \omega^ {3}) \sqrt [ 4 ]{[ \omega^ {2} T ^ {2} - 2 \omega T \sin \omega T + 2 (1 - \cos \omega T) ]}.
$$

[Source: Mechanics, §22, Problem 4, English PDF p. 92.]

---
