## 题面

> [中文第 3 卷 · §52 · 第 3 题 · 原书 PDF 第 192 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s52-problems.tex) / [英文第 3 卷 · §52 · 第 3 题 · 原书 PDF 第 209 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s52-problems.tex)

粒子能量高于一个准经典势垒的垒顶。势能 $U(x)$ 连续，但在 $x=x_0$ 处斜率有间断。求反射系数。

## 解答

### 解题思路

垒顶以上没有实转向点。准经典反射振幅是一个快速振荡的积分，光滑区间内的贡献经过振荡相消，斜率跳变却在分部积分时留下边界项，因此只需知道间断点处的动量和两侧斜率。

### 提取间断点产生的反射

设
$$
p(x)=\sqrt{2m[E-U(x)]},\qquad
\theta(x)=\frac1\hbar\int_{x_0}^x p(y)\,\mathrm dy,\qquad p_0=p(x_0).
$$
在斜率连续的各段，准经典条件为 $\hbar|p'|/p^2\ll1$。将波函数分解为向右与向左的波，
$$
\psi=\frac{a(x)e^{i\theta(x)}+b(x)e^{-i\theta(x)}}{\sqrt{p(x)}},
\qquad
\psi'=\frac{i\sqrt{p(x)}}{\hbar}
\left[a(x)e^{i\theta(x)}-b(x)e^{-i\theta(x)}\right].
$$
第二式与第一式共同定义两个振幅。对两式微分并用 $\psi''=-p^2\psi/\hbar^2$，得到
$$
a'=\frac{p'}{2p}b\,e^{-2i\theta},\qquad
b'=\frac{p'}{2p}a\,e^{2i\theta}.
$$
取左侧入射振幅为 $1$，右侧没有入射波。在反射很小的最低阶中，取 $a\simeq1$，由 $b(+\infty)=0$ 得
$$
r=b(-\infty)\simeq-\int_{-\infty}^{\infty}g(x)e^{2i\theta(x)}\,\mathrm dx,
\qquad
g(x)=\frac{p'(x)}{2p(x)}=-\frac{mU'(x)}{2p(x)^2}.
$$
在 $x_0$ 两侧分别分部积分，利用 $(e^{2i\theta})'=(2ip/\hbar)e^{2i\theta}$。渐近区的边界项消失，间断处两项相减，留下
$$
r\simeq\frac{\hbar}{2ip_0}\,[g(x_0+0)-g(x_0-0)].
$$
余下的积分在光滑区间还可继续分部积分，因而给出更高阶的修正。此处假设势垒的其余部分足够光滑，没有产生同阶反射的其他间断。

### 写成两侧力的差

设间断点右侧 $U'(x_0+0)=-F_1$，左侧 $U'(x_0-0)=-F_2$。由于势能连续，两侧的 $p_0$ 相同，于是
$$
g(x_0+0)-g(x_0-0)=\frac{m(F_1-F_2)}{2p_0^2}.
$$
所用准经典行波具有相同的单位振幅流量，因此
$$
\boxed{
R\simeq |r|^2
=\frac{m^2\hbar^2}{16p_0^6}(F_2-F_1)^2,
\qquad
p_0=\sqrt{2m[E-U(x_0)]}
}.
$$
反射来自力的跳变，斜率连续时这一项消失。$m\hbar(F_2-F_1)/p_0^3$ 无量纲，也据此可判定英文 OCR 中分母的 $p_0^8$ 应为 $p_0^6$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If the function $U(x)$ has a singularity for real $x$ , the reflection coefficient is determined mainly by the field near that point, and perturbation theory can be formally applied to calculate it, without having to be valid for all $x$ ; the fulfilment of the quasi-classical condition is sufficient. We then have formula (1) of Problem 2, the only difference being that the momentum of the incident particle must be replaced by the value of $p(x)$ at the singular point.

In this case we take the point of discontinuous slope as x = 0, and thus have near this point

$$
U = - F _ {1} x \quad \text { for } \quad x > 0, \quad U = - F _ {2} x \quad \text { for } \quad x <   0,
$$

with different $F_{1}$ and $F_{2}$ . The integration with respect to $x$ is effected by including in the integrand a damping factor $e^{\pm \lambda x}$ and then letting $\lambda \to 0$ . The result is

$$
R = \frac {m ^ {2} \hbar^ {2}}{1 6 p _ {0} {} ^ {8}} (F _ {2} - F _ {1}) ^ {2},
$$

where $p_{0} = p(0)$ .

[Source: Quantum Mechanics, §52, Problem 3, English PDF p. 209.]

---
