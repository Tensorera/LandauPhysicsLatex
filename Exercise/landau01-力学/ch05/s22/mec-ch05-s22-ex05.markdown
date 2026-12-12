## 题面

> [中文第 1 卷 · §22 · 第 5 题 · 原书 PDF 第 81 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s22-problems.tex) / [英文第 1 卷 · §22 · 第 5 题 · 原书 PDF 第 92 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s22-problems.tex)

质量为 $m$、固有角频率为 $\omega$ 的无阻尼振子，在 $t=0$ 前静止于平衡位置。外力只在 $0<t<T$ 内作用，满足 $F(t)=F_0\sin\omega t$，其中 $T=2\pi/\omega$，其余时刻外力为零（图 27）。求外力停止后的自由振动振幅。

## 解答

### 解题思路

外力以振子的固有角频率作用整整一周。把正弦写成复指数后，计算自由振幅所需的积分会分成一个常数项和一个在整周期内积分为零的振荡项。

### 求外力停止时的振动状态

令 $\xi=\dot x+i\omega x$。由 $\ddot x+\omega^2x=F(t)/m$ 和零初始条件，有
$$
\xi(T)=\frac{e^{i\omega T}}{m}\int_0^T F(\tau)e^{-i\omega\tau}\,d\tau.
$$
利用 $F(\tau)=F_0(e^{i\omega\tau}-e^{-i\omega\tau})/(2i)$，得
$$
\int_0^T F(\tau)e^{-i\omega\tau}\,d\tau
=\frac{F_0}{2i}\int_0^T(1-e^{-2i\omega\tau})\,d\tau
=\frac{F_0T}{2i}.
$$
这里 $e^{-2i\omega T}=1$，所以第二项的积分为零。又因 $e^{i\omega T}=1$，故 $\dot x(T)=0$，而 $x(T)=-F_0T/(2m\omega)$。外力停止时，振子已位于自由振动的一个转折点。因此
$$
a=|x(T)|=\frac{|F_0|T}{2m\omega}=\frac{\pi|F_0|}{m\omega^2}.
$$
英文材料末式的分式有缺损。由积分结果可知，$m\omega^2$ 在分母，所得振幅具有长度量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Substituting in (22.10) $F(t) = F_0 \sin \omega t = F_0[\exp(i\omega t) - \exp(-i\omega t)] / 2i$ and integrating from 0 to $T$ , we obtain $a = F_{0}\pi^{\prime}m\omega^{2}$ .

[Source: Mechanics, §22, Problem 5, English PDF p. 92.]

---
