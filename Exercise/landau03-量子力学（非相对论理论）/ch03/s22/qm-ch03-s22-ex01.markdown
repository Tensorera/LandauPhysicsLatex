## 题面

> [中文第 3 卷 · §22 · 第 1 题 · 原书 PDF 第 72 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s22-problems.tex) / [英文第 3 卷 · §22 · 第 1 题 · 原书 PDF 第 79 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s22-problems.tex)

一粒子处于一维无限深方势阱的基态。设阱宽为 $a$，阱内为 $0<x<a$。求测量粒子动量所得的概率分布。

## 解答

### 解题思路

动量落在某个区间内的概率由波函数的动量分量决定。将阱内的基态正弦波连同阱外的零值一起作傅里叶变换，再根据所用的平面波归一化取模平方。

### 推导

阱内的基态波函数在两端为零，归一化后为 $\psi_1(x)=\sqrt{2/a}\sin(\pi x/a)$，阱外为零。用未加归一化系数的平面波 $e^{ipx/\hbar}$ 展开，约定

$$
\psi_1(x)=\int_{-\infty}^{\infty}a(p)e^{ipx/\hbar}\frac{\mathrm dp}{2\pi\hbar},
\qquad
a(p)=\int_{-\infty}^{\infty}e^{-ipx/\hbar}\psi_1(x)\,\mathrm dx.
$$

在此约定下，动量落在 $p$ 到 $p+\mathrm dp$ 内的概率是 $|a(p)|^2\mathrm dp/(2\pi\hbar)$。令 $q=\pi/a$、$s=p/\hbar$，将正弦拆成两个指数项，并利用 $e^{\pm iqa}=-1$，有

$$
\begin{aligned}
a(p)
&=\sqrt{\frac2a}\int_0^a\sin(qx)e^{-isx}\,\mathrm dx\\
&=\sqrt{\frac2a}\,\frac{1+e^{-isa}}{2}
\left(\frac{1}{q-s}+\frac{1}{q+s}\right)\\
&=\sqrt{\frac2a}\,\frac{q(1+e^{-isa})}{q^2-s^2}.
\end{aligned}
$$

最后两式在 $s=\pm q$ 处取连续极限。由 $|1+e^{-isa}|^2=4\cos^2(sa/2)$ 得

$$
\boxed{
\mathrm P(p\in[p,p+\mathrm dp])=
\frac{4\pi\hbar^3a}{(p^2a^2-\pi^2\hbar^2)^2}
\cos^2\left(\frac{pa}{2\hbar}\right)\mathrm dp
}.
$$

在 $p=\pm\pi\hbar/a$ 处，分子与分母同时为零。直接在积分式中代入这两个动量，分别得到 $a(p)=\mp i\sqrt{a/2}$，因此两点的概率密度均为 $a/(4\pi\hbar)$。分布关于 $p=0$ 对称，总概率由傅里叶变换的帕塞瓦尔等式保证为 $1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The coefficients $a(p)$ in the expansion of the function $\psi_{1}$ (22.8) in terms of the eigenfunctions of the momentum are

$$
a (p) = \int \psi_ {p} ^ {*} \psi_ {1} d x = \frac {2}{\sqrt {a}} \int_ {0} ^ {\pi} \sin \left(\frac {\pi}{a} x\right) e ^ {- i (t / b) p x} d x.
$$

Calculating the integral and squaring its modulus, we obtain the required probability distribution:

$$
| a (p) | ^ {2} \frac {\mathrm{d} p}{2 \pi h} = \frac {4 \pi h ^ {3} a}{(p ^ {2} a ^ {2} - \pi^ {2} h ^ {2}) ^ {2}} \cos^ {2} \frac {p a}{2 h} \mathrm{d} p.
$$

[Source: Quantum Mechanics, §22, Problem 1, English PDF p. 79.]

---
