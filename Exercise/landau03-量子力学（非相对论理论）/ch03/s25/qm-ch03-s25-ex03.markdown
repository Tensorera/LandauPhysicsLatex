## 题面

> [中文第 3 卷 · §25 · 第 3 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s25-problems.tex) / [英文第 3 卷 · §25 · 第 3 题 · 原书 PDF 第 93 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s25-problems.tex)

质量为 $m$ 的粒子从左侧射向图 5 所示的平滑势壁

$$
U(x)=\frac{U_0}{1+e^{-\alpha x}},
\qquad U_0>0,\quad \alpha>0.
$$

已知粒子的能量 $E>U_0$，求反射系数。

![原书图 5](<../../../../ConvertedLatex(CN)/03Quantum Mechanics/images/p0083-1426.jpg>)

## 解答

### 解题思路

在右端只保留向右传播的透射波。用 $\xi=-e^{-\alpha x}$ 作变量，将透射波的相位因子提出，剩下的方程可以用超几何函数求解。再将这个解展开到左端，分别读出入射波和反射波的振幅。

### 选出右端的透射解

势能在左端趋于 $0$，在右端趋于 $U_0$。记相应的波数为

$$
k_1=\frac{\sqrt{2mE}}{\hbar},
\qquad
k_2=\frac{\sqrt{2m(E-U_0)}}{\hbar}.
$$

令 $\xi=-e^{-\alpha x}$，则 $-\infty<\xi<0$，且 $\mathrm{d}/\mathrm{d}x=-\alpha\xi\,\mathrm{d}/\mathrm{d}\xi$。由于 $U(x)=U_0/(1-\xi)$，定态薛定谔方程变为

$$
\xi^2\psi''+\xi\psi'
+\frac{k_2^2-k_1^2\xi}{\alpha^2(1-\xi)}\psi=0,
$$

其中撇号表示对 $\xi$ 求导。右端 $\xi\to0^-$，所需的透射波为 $e^{\mathrm{i}k_2x}=(-\xi)^{-\mathrm{i}k_2/\alpha}$。用实对数 $\ln(-\xi)$ 定义这个复幂，令

$$
\psi=(-\xi)^q w(\xi),
\qquad q=-\frac{\mathrm{i}k_2}{\alpha}.
$$

代入后，利用 $q^2+k_2^2/\alpha^2=0$ 消去常数项，得到

$$
\xi(1-\xi)w''+(1+2q)(1-\xi)w'
+\frac{k_2^2-k_1^2}{\alpha^2}w=0.
$$

此方程的超几何参数可取为

$$
a=\frac{\mathrm{i}(k_1-k_2)}{\alpha},
\qquad
b=-\frac{\mathrm{i}(k_1+k_2)}{\alpha},
\qquad
c=1-\frac{2\mathrm{i}k_2}{\alpha}.
$$

它们满足 $a+b+1=c$、$-ab=(k_2^2-k_1^2)/\alpha^2$。取 $w={}_2F_1(a,b;c;\xi)$，则 $w\to1$，因此右端只有所要求的透射波。

### 在左端分离入射波和反射波

沿负实轴取 $\xi\to-\infty$，超几何函数的连接公式给出两支解的领先项

$$
w(\xi)\sim C_1(-\xi)^{-a}+C_2(-\xi)^{-b},
$$

其中

$$
C_1=\frac{\Gamma(c)\Gamma(b-a)}{\Gamma(b)\Gamma(c-a)},
\qquad
C_2=\frac{\Gamma(c)\Gamma(a-b)}{\Gamma(a)\Gamma(c-b)}.
$$

乘回 $(-\xi)^q$ 后，两项的幂指数分别为 $q-a=-\mathrm{i}k_1/\alpha$ 和 $q-b=\mathrm{i}k_1/\alpha$。由 $\ln(-\xi)=-\alpha x$ 可知，第一项是入射波 $C_1e^{\mathrm{i}k_1x}$，第二项是反射波 $C_2e^{-\mathrm{i}k_1x}$。由于两者波数大小相同，概率流之比为 $R=|C_2/C_1|^2$。

这里 $a-b=2\mathrm{i}k_1/\alpha$、$b-a=-2\mathrm{i}k_1/\alpha$，两项的伽马函数互为共轭，模平方相消。再用 $c-a=1+b$、$c-b=1+a$，得到

$$
R=\frac{|\Gamma(b)\Gamma(1+b)|^2}
{|\Gamma(a)\Gamma(1+a)|^2}.
$$

对非零实数 $y$，由 $\Gamma(z)\Gamma(1-z)=\pi/\sin(\pi z)$ 和复共轭关系可得

$$
|\Gamma(\mathrm{i}y)\Gamma(1+\mathrm{i}y)|^2
=\frac{\pi^2}{\sinh^2(\pi y)}.
$$

代入 $a$ 和 $b$，所求反射系数为

$$
\boxed{
R=\left[
\frac{\sinh\bigl(\pi(k_1-k_2)/\alpha\bigr)}
{\sinh\bigl(\pi(k_1+k_2)/\alpha\bigr)}
\right]^2 .
}
$$

### 阈值、高能和经典极限

当 $E\downarrow U_0$ 时，$k_2\to0$，故 $R\to1$。固定 $U_0$ 与 $\alpha$，令 $E\to\infty$，则

$$
k_1-k_2
=\frac{2mU_0}{\hbar^2(k_1+k_2)}
\sim\frac{U_0}{2E}\frac{\sqrt{2mE}}{\hbar},
\qquad
k_1+k_2=2k_1+O(E^{-1/2}).
$$

分子中的双曲正弦可取小自变量近似，分母可取大自变量近似。由此得到

$$
R\sim
\left(\frac{\pi U_0}{\alpha\hbar}\right)^2
\frac{2m}{E}
\exp\left(-\frac{4\pi\sqrt{2mE}}{\alpha\hbar}\right).
$$

指数中的无量纲比值是 $k_1/\alpha=\sqrt{2mE}/(\alpha\hbar)$，因此 $\alpha\hbar$ 应在根号外。取经典极限时固定 $E>U_0$、$U_0$ 和 $\alpha$，令 $\hbar\to0$。此时精确式中分子、分母的双曲正弦自变量都趋于无穷大，故 $R\sim e^{-4\pi k_2/\alpha}\to0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Schrödinger's equation is

$$
\frac {\mathrm{d} ^ {2} \psi}{\mathrm{d} x ^ {2}} + \frac {2 m}{\hbar^ {2}} \bigg (E - \frac {U _ {0}}{1 + \varepsilon^ {- a c}} \bigg) \psi = 0.
$$

We have to find a solution which, as $x \rightarrow +\infty$ , has the form

$$
\psi = \text { constant } \times e ^ {i k _ {s} x}
$$

We introduce a new variable

$$
\xi = - e ^ {- x \bar {x}}
$$

(which takes values from $-\infty$ to 0), and seek a solution of the form

$$
\psi = \xi^ {- i k, / a} w (\xi),
$$

where $w(\xi)$ tends to a constant as $\xi \to 0$ (i.e. as $x \to \infty$ ). For $w(\xi)$ we find an equation of hypergeometric type:

$$
\xi (1 - \xi) w ^ {\prime \prime} + (1 - 2 i k _ {2} ^ {\prime} x) (1 - \xi) w ^ {\prime} + (k _ {2} ^ {2} - k _ {1} ^ {2}) w x ^ {2} = 0,
$$

which has as its solution the hypergeometric function

$$
w = F (i [ k _ {1} - k _ {2} ] / \alpha , - i [ k _ {1} + k _ {2} ] / \alpha , - 2 i k _ {2} / \alpha + 1, \xi)
$$

(we omit a constant factor). As $\xi \to 0$ , this function tends to 1, i.e. it satisfies the condition imposed.

The asymptotic form of the function $\psi$ as $\xi \to -\infty$ (i.e. $x \to -\infty$ ) is $\uparrow$

$$
\psi \approx \xi^ {- i k _ {s} / a} [ C _ {1} (- \xi) ^ {i (k _ {s} - k _ {v}) / a} + C _ {2} (- \xi) ^ {i (k _ {s} + k _ {v}) / a} ] = (- 1) ^ {- i k _ {s} / c} [ C _ {1} e ^ {i k _ {s} x} + C _ {2} e ^ {- i k _ {s} x} ],
$$

where

$$
\begin{array}{l} C _ {1} = \frac {\Gamma (- 2 i k _ {1} / \alpha) \Gamma (- 2 i k _ {2} / \alpha + 1)}{\Gamma (- i (k _ {1} + k _ {2}) / \alpha) \Gamma (- i (k _ {1} + k _ {2}) / \alpha + 1)}, \\ C _ {2} = \frac {\Gamma (2 i k _ {1} / \alpha) \Gamma (- 2 i k _ {2} / \alpha + 1)}{\Gamma (i (k _ {1} - k _ {2}) / \alpha) \Gamma (i (k _ {1} - k _ {2}) / \alpha + 1)}. \end{array}
$$

The required reflection coefficient is $R = |C_{2}/C_{1}|^{2}$ ; on calculating it by means of the well known formula

$$
\Gamma (x) \Gamma (1 - x) = \pi / \sin \pi x,
$$

we have

$$
R = \left(\frac {\sinh [ \pi (k _ {1} - k _ {2}) / \alpha ]}{\sinh [ \pi (k _ {1} + k _ {2}) / \alpha ]}\right) ^ {2}.
$$

For $E = U_0 (k_t = 0)$ , $R$ becomes unity, while for $E \to \infty$ it tends to zero as

$$
\left(\frac {\pi U _ {0}}{\alpha \hbar}\right) ^ {2} \frac {2 m}{E} e ^ {- 4 \pi \sqrt {(2 m E) / a \hbar}}.
$$

In the limiting case of classical mechanics, R becomes zero, as it should.

[Source: Quantum Mechanics, §25, Problem 3, English PDF pp. 93–94.]

---
