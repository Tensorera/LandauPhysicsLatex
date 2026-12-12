## 题面

> [中文第 3 卷 · §24 · 第 1 题 · 原书 PDF 第 82 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s24-problems.tex) / [英文第 3 卷 · §24 · 第 1 题 · 原书 PDF 第 90 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s24-problems.tex)

求质量为 $m$ 的粒子在一维均匀力场中的动量表象定态波函数。取 $x$ 轴沿力的方向，力的大小为 $F>0$，以 $x=0$ 为势能零点，即 $U(x)=-Fx$。

## 解答

### 解题思路

均匀力场的势能与坐标成正比，而在动量表象中坐标算符是一阶微分算符。直接积分一阶方程即可求出波函数的相位，再利用不同能量的波函数之间的傅里叶积分确定归一化系数。

### 求解动量表象的定态方程

取动量表象的积分测度为 $\mathrm{d}p$。此时 $\hat p$ 为乘法算符，$\hat x=\mathrm{i}\hbar\,\mathrm{d}/\mathrm{d}p$，所以

$$
\hat H=\frac{p^2}{2m}-\mathrm{i}\hbar F\frac{\mathrm{d}}{\mathrm{d}p}.
$$

能量为 $E$ 的定态波函数 $a_E(p)$ 满足

$$
-\mathrm{i}\hbar F\frac{\mathrm{d}a_E}{\mathrm{d}p}
+\left(\frac{p^2}{2m}-E\right)a_E=0.
$$

也就是

$$
\frac{\mathrm{d}a_E}{\mathrm{d}p}
=\frac{\mathrm{i}}{\hbar F}
\left(E-\frac{p^2}{2m}\right)a_E.
$$

积分得到

$$
a_E(p)=C_E\exp\left[\frac{\mathrm{i}}{\hbar F}
\left(Ep-\frac{p^3}{6m}\right)\right].
$$

动能正比于 $p^2$，积分后相位中出现 $p^3/(6m)$，由此可校正英文 OCR 中的幂次和分母。$E$ 可取任意实数。

### 按能量作狄拉克归一化

计算两个波函数的内积时，三次相位相消。利用傅里叶积分的分布恒等式，

$$
\int_{-\infty}^{\infty}
e^{\mathrm{i}(E'-E)p/(\hbar F)}\,\mathrm{d}p
=2\pi\hbar F\,\delta(E'-E).
$$

选取实正的归一化系数，便有

$$
\boxed{
a_E(p)=\frac{1}{\sqrt{2\pi\hbar F}}
\exp\left[\frac{\mathrm{i}}{\hbar F}
\left(Ep-\frac{p^3}{6m}\right)\right],
\qquad
\int_{-\infty}^{\infty}a_E^*(p)a_{E'}(p)\,\mathrm{d}p
=\delta(E'-E).
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The Hamiltonian in the momentum representation is

$$
I I = p ^ {2} 2 m - i \hbar F d d p,
$$

so that Schrödinger's equation for the wave function $a(p)$ has the form

$$
- i \hbar F \frac {\mathrm{d} a}{\mathrm{d} p} + \left(\frac {p ^ {2}}{2 m} - E\right) a = 0
$$

Solving this equation, we find the required functions

$$
a \varepsilon (p) = (2 \pi \hbar F) ^ {- 1 / 2} e ^ {i (\tau / \hbar F) (E p - p ^ {2} / c m)}
$$

These functions are normalized by the condition

$$
\int_ {x} ^ {z} a _ {E ^ {*}} (p) a _ {E ^ {-}} (p) \mathrm{d} p = \delta (E ^ {\prime} - E).
$$

[Source: Quantum Mechanics, §24, Problem 1, English PDF p. 90.]

---
