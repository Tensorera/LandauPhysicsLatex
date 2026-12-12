## 题面

> [中文第 1 卷 · §22 · 第 3 题 · 原书 PDF 第 80 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s22-problems.tex) / [英文第 1 卷 · §22 · 第 3 题 · 原书 PDF 第 91 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s22-problems.tex)

沿用上题的无阻尼线性振动系统，其质量参数为 $m$，固有角频率为 $\omega$。系统在 $t=0$ 前静止在平衡位置。恒力 $F_0$ 仅在 $0<t<T$ 内作用，作用前后外力均为零（图25）。试求恒力撤去后系统的振幅。

![原书图 25](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0080-1095.jpg>)

## 解答

### 解题思路

撤力后的振幅由位移和速度共同决定。将两者组合成复变量 $\xi=\dot x+\mathrm i\omega x$，就可以用受力时段内的一次积分求出撤力后的振幅。

### 求撤力后的自由振动振幅

由 $\ddot x+\omega^2x=F(t)/m$ 可得

$$
\dot\xi-\mathrm i\omega\xi=\frac{F(t)}{m},
\qquad
\frac{\mathrm d}{\mathrm dt}\bigl(\mathrm e^{-\mathrm i\omega t}\xi\bigr)
=\frac{F(t)}{m}\mathrm e^{-\mathrm i\omega t}.
$$

初始时 $\xi(0)=0$。当 $t>T$ 时，只有 $0<\tau<T$ 的外力对积分有贡献，因此

$$
\xi(t)=\frac{F_0}{m}\mathrm e^{\mathrm i\omega t}
\int_0^T \mathrm e^{-\mathrm i\omega\tau}\,\mathrm d\tau
=\frac{F_0}{\mathrm i m\omega}\,
\mathrm e^{\mathrm i\omega t}(1-\mathrm e^{-\mathrm i\omega T}).
$$

此时系统绕 $x=0$ 做自由振动。若其振幅为 $a$，则 $\dot x^2+\omega^2x^2=\omega^2a^2$，所以 $|\xi|=\omega a$。利用 $|1-\mathrm e^{-\mathrm i\omega T}|=2|\sin(\omega T/2)|$，得到

$$
\boxed{a=\frac{2|F_0|}{m\omega^2}\left|\sin\frac{\omega T}{2}\right|}.
$$

绝对值保证公式对任意作用时长都给出非负振幅。短脉冲极限 $\omega T\ll1$ 下，$a\simeq |F_0|T/(m\omega)$，对应外力冲量造成的速度变化 $F_0T/m$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As in Problem 2, or more simply by using formula (22.10). For $t > T$ we have free oscillations about $x = 0$ , and

Fig. 25 [English PDF p. 92]

The squared modulus of $\xi$ gives the amplitude from the relation $|\xi|^2 = a^2\omega^2$ . The result is

$$
a = (2 F _ {0} / m \omega^ {2}) \sin \frac {1}{2} \omega T.
$$

[Source: Mechanics, §22, Problem 3, English PDF pp. 91–92.]

---
