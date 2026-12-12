## 题面

> [中文第 3 卷 · §25 · 第 2 题 · 原书 PDF 第 85 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s25-problems.tex) / [英文第 3 卷 · §25 · 第 2 题 · 原书 PDF 第 93 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s25-problems.tex)

求质量为 $m$、能量为 $E$ 的粒子从左侧穿过图 7 所示直角势垒的透射系数。势垒在 $0<x<a$ 内的高度为 $U_0>0$，两侧势能均为零，入射粒子满足 $E>0$。

![原书图 7](<../../../../ConvertedLatex(CN)/03Quantum Mechanics/images/p0085-1471.jpg>)

## 解答

### 解题思路

先在势垒右侧只保留向右的透射波，用它在 $x=a$ 处的波函数及导数确定垒内解。把垒内解推回 $x=0$，便能用入射振幅求出透射振幅，同一套匹配也能处理垒下隧穿。

### 垒上入射 $E>U_0$

垒外和垒内的波数分别为

$$
k_1=\frac{\sqrt{2mE}}{\hbar},
\qquad
k_2=\frac{\sqrt{2m(E-U_0)}}{\hbar}.
$$

左侧取 $\psi=e^{\mathrm{i}k_1x}+r e^{-\mathrm{i}k_1x}$，右侧取 $\psi=t e^{\mathrm{i}k_1(x-a)}$。这个相位约定使 $\psi(a)=t$。由于界面两侧的 $\psi$ 和 $\psi'$ 连续，垒内解满足 $\psi(a)=t$、$\psi'(a)=\mathrm{i}k_1t$。于是

$$
\psi(x)=t\left[
\cos\bigl(k_2(x-a)\bigr)
+\mathrm{i}\frac{k_1}{k_2}\sin\bigl(k_2(x-a)\bigr)
\right],
\qquad 0<x<a .
$$

在 $x=0$ 处，左侧波函数给出 $\psi(0)=1+r$ 和 $\psi'(0)=\mathrm{i}k_1(1-r)$。将两式组合以消去 $r$，再代入垒内解，得到

$$
2=\psi(0)+\frac{\psi'(0)}{\mathrm{i}k_1}
=t\left[2\cos(k_2a)-\mathrm{i}
\left(\frac{k_1}{k_2}+\frac{k_2}{k_1}\right)\sin(k_2a)\right].
$$

透射波与入射波的波数均为 $k_1$，故两股概率流分别为 $\hbar k_1|t|^2/m$ 和 $\hbar k_1/m$。英文 OCR 中透射系数分母的 $k_2$ 应为 $k_1$，因为分母取自势垒外的入射流。对振幅取模平方，并用 $\cos^2(k_2a)+\sin^2(k_2a)=1$，得

$$
\boxed{
D=|t|^2
=\left[1+\frac{(k_1^2-k_2^2)^2}{4k_1^2 k_2^2}
\sin^2(k_2a)\right]^{-1}
=\left[1+\frac{U_0^2}{4E(E-U_0)}\sin^2(k_2a)\right]^{-1}.
}
$$

当 $k_2a$ 为 $\pi$ 的正整数倍时，$D=1$。

### 垒下入射与阈值

当 $0<E<U_0$ 时，垒内波数为 $k_2=\mathrm{i}\kappa_2$，其中 $\kappa_2=\sqrt{2m(U_0-E)}/\hbar$，垒外的 $k_1$ 仍为实数。将 $k_2=\mathrm{i}\kappa_2$ 代入振幅方程，用 $\cos(\mathrm{i}z)=\cosh z$、$\sin(\mathrm{i}z)=\mathrm{i}\sinh z$，得到

$$
t^{-1}=\cosh(\kappa_2a)
+\frac{\mathrm{i}}{2}
\left(\frac{\kappa_2}{k_1}-\frac{k_1}{\kappa_2}\right)
\sinh(\kappa_2a).
$$

利用 $\cosh^2 z=1+\sinh^2 z$ 取模平方，得

$$
\boxed{
D=\left[1+\frac{(k_1^2+\kappa_2^2)^2}{4k_1^2\kappa_2^2}
\sinh^2(\kappa_2a)\right]^{-1}
=\left[1+\frac{U_0^2}{4E(U_0-E)}
\sinh^2(\kappa_2a)\right]^{-1}.
}
$$

当 $E=U_0$ 时，垒内方程给出线性波函数。从上、下两侧取极限，分别用 $\sin(k_2a)/k_2\to a$ 和 $\sinh(\kappa_2a)/\kappa_2\to a$，均得到

$$
\boxed{
D\big|_{E=U_0}=\frac{1}{1+mU_0a^2/(2\hbar^2)} .
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let E be greater than $U_{0}$ , and suppose that the incident particle is moving from left to right. Then we have for the wave function in the different regions expressions of the form

$$
\begin{array}{r l} & {\mathrm{for} x <   0, \qquad \psi = e ^ {i k _ {x}} + A e ^ {- i k _ {x}},} \\ & {\mathrm{for} 0 <   x <   a, \psi = B e ^ {i k _ {x}} + B ^ {\prime} e ^ {- i k _ {x}} x,} \\ & {\mathrm{for} x > a, \qquad \psi = C e ^ {i k _ {x}}.} \end{array}
$$

(on the side $x > a$ there can be only the transmitted wave, propagated in the positive direction of $x$ ). The constants $A, B, B'$ and $C$ are determined from the conditions of continuity of $\psi$ and $d\psi / dx$ at the points $x = 0$ and $a$ . The transmission coefficient is determined as $D = k_1 |C|^2 / k_2 = |C|^2$ . On calculating this, we obtain

$$
D = \frac {4 k _ {1} ^ {2} k _ {2} ^ {2}}{(k _ {1} ^ {2} - k _ {2} ^ {2}) ^ {2} \sin^ {2} u k _ {2} + 4 k _ {1} ^ {2} k _ {2} ^ {2}}.
$$

For $E < U_0$ , $k_1$ is a purely imaginary quantity; the corresponding expression for $D$ is obtained by replacing $k_1$ by $i\kappa_1$ , where $\hbar \kappa_1 = \sqrt{[2m(U_0 - E)]}$ :

$$
D = \frac {4 k _ {1} ^ {2} \kappa_ {2} ^ {2}}{(k _ {1} ^ {2} + \kappa_ {2} ^ {2}) ^ {2} \sinh^ {2} a \kappa_ {2} + 4 k _ {1} ^ {2} \kappa_ {2} ^ {2}}.
$$

[Source: Quantum Mechanics, §25, Problem 2, English PDF p. 93.]

---
