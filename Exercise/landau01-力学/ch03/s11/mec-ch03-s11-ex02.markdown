## 题面

> [中文第 1 卷 · §11 · 第 2 题 · 原书 PDF 第 40 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch03-ex-s11-problems.tex) / [英文第 1 卷 · §11 · 第 2 题 · 原书 PDF 第 54 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch03-ex-s11-problems.tex)

质量为 $m$ 的质点在一维势场中振动。对下列各势能函数，求振动周期随总能量 $E$ 的变化关系。

a. $U(x)=A|x|^n$。
b. $U(x)=-U_0/\cosh^2(\alpha x)$，其中 $-U_0<E<0$。
c. $U(x)=U_0\tan^2(\alpha x)$。

## 解答

### 解题思路

在偶对称势阱中，从势阱中心到正转折点的用时是周期的四分之一。由能量守恒写出这段时间的积分，再选择变量把根号内的能量差化为易于积分的形式。

### 周期积分

以包含 $x=0$ 的势阱为例，设正转折点为 $x_*$，则 $U(x_*)=E$。质点从 $0$ 向 $x_*$ 运动时，$\dot x=\sqrt{2(E-U(x))/m}$。由对称性可得

$$
T=2\sqrt{2m}\int_0^{x_*}\frac{\mathrm dx}{\sqrt{E-U(x)}}.
$$

以下取形成相应势阱的参数，a 中 $A>0,\ n>0$，b、c 中 $U_0>0,\ \alpha>0$。若 $\alpha<0$，势能函数不变，周期公式中的 $\alpha$ 应换成 $|\alpha|$。

### a. 幂律势阱

非零振幅时 $E>0$，转折点为 $x_*=(E/A)^{1/n}$。令 $y=x/x_*$，则 $Ax^n=Ey^n$，所以

$$
T=\frac{2\sqrt{2m}}{A^{1/n}}E^{1/n-1/2}
\int_0^1\frac{\mathrm dy}{\sqrt{1-y^n}}.
$$

再令 $u=y^n$，积分化为贝塔函数，

$$
\int_0^1\frac{\mathrm dy}{\sqrt{1-y^n}}
=\frac{1}{n}\int_0^1 u^{1/n-1}(1-u)^{-1/2}\,\mathrm du
=\frac{\sqrt{\pi}\,\Gamma(1/n)}{n\,\Gamma(1/n+1/2)}.
$$

因此

$$
T(E)=\frac{2\sqrt{2\pi m}\,\Gamma(1/n)}
{n A^{1/n}\Gamma(1/n+1/2)}E^{1/n-1/2}.
$$

当 $n=2$ 时，能量的幂指数为零，周期为 $2\pi\sqrt{m/(2A)}$，与劲度系数为 $2A$ 的谐振子一致。

### b. 双曲余弦势阱

令 $\varepsilon=|E|=-E$，再取 $y=\sinh(\alpha x)$，于是

$$
E-U(x)=\frac{U_0-\varepsilon-\varepsilon y^2}{1+y^2},
\qquad
\mathrm dx=\frac{\mathrm dy}{\alpha\sqrt{1+y^2}}.
$$

两个 $\sqrt{1+y^2}$ 因子相消。转折点对应 $y_*= \sqrt{(U_0-\varepsilon)/\varepsilon}$，取 $y=y_*\sin\xi$ 即得

$$
T=\frac{2\sqrt{2m}}{\alpha}
\int_0^{y_*}\frac{\mathrm dy}{\sqrt{U_0-\varepsilon-\varepsilon y^2}}
=\frac{2\sqrt{2m}}{\alpha\sqrt{\varepsilon}}
\int_0^{\pi/2}\mathrm d\xi.
$$

所以

$$
T(E)=\frac{\pi\sqrt{2m}}{\alpha\sqrt{|E|}},
\qquad -U_0<E<0.
$$

当 $E$ 从下方趋近 $0$ 时，转折点趋于无穷远，周期也趋于无穷大。

### c. 正切平方势阱

取中央势阱 $|\alpha x|<\pi/2$，其中非零振幅对应 $E>0$；其他势阱可由平移得到。令 $y=\sin(\alpha x)$，则

$$
E-U(x)=\frac{E-(E+U_0)y^2}{1-y^2},
\qquad
\mathrm dx=\frac{\mathrm dy}{\alpha\sqrt{1-y^2}}.
$$

约去公共根式后，积分上限为 $y_*=\sqrt{E/(E+U_0)}$。取 $y=y_*\sin\xi$，便有

$$
T=\frac{2\sqrt{2m}}{\alpha}
\int_0^{y_*}\frac{\mathrm dy}{\sqrt{E-(E+U_0)y^2}}
=\frac{2\sqrt{2m}}{\alpha\sqrt{E+U_0}}
\int_0^{\pi/2}\mathrm d\xi.
$$

所以

$$
T(E)=\frac{\pi\sqrt{2m}}{\alpha\sqrt{E+U_0}},
\qquad E>0.
$$

当 $E\to0^+$ 时，周期趋于 $\pi\sqrt{2m}/(\alpha\sqrt{U_0})$，与势阱底部 $U(x)\simeq U_0\alpha^2x^2$ 的简谐近似一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. (a):

$$
T = 2 \sqrt {(2 m)} \int_ {0} ^ {(E / A) ^ {1 / n}} \frac {\mathrm{d} x}{\sqrt {(E - A x ^ {n})}}
$$

$$
= 2 \sqrt {\frac {2 m}{E}} \cdot \left(\frac {E}{A}\right) ^ {1 / n} \int_ {0} ^ {1} \frac {\mathrm{d} y}{\sqrt {(1 - y ^ {n})}}.
$$

By the substitution $y^n = u$ the integral is reduced to a beta function, which can be expressed in terms of gamma functions:

$$
T = \frac {2}{n} \sqrt {\frac {2 \pi m}{E}} \cdot \left(\frac {E}{A}\right) ^ {1 / n} \frac {\Gamma (1 / n)}{\Gamma (\frac {1}{2} + 1 / n)}.
$$

The dependence of $T$ on $E$ is in accordance with the law of mechanical similarity (10.2), (10.3).

(b) $T = (\pi/\alpha)\sqrt{(2m/|E|)}$ .

(c) $T = (\pi/\alpha)\sqrt{[2m/(E+U_{0})]}$ .

[Source: Mechanics, §11, Problem 2, English PDF p. 54.]

---
