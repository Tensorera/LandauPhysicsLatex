## 题面

> [中文第 1 卷 · §27 · 第 1 题 · 原书 PDF 第 99 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s27-problems.tex) / [英文第 1 卷 · §27 · 第 1 题 · 原书 PDF 第 110 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s27-problems.tex)

对无阻尼的参变振子
$$
\ddot x+\omega_0^2(1+h\cos\gamma t)x=0,
$$
其中 $\omega_0$ 是未调制时的固有角频率，$|h|\ll1$，求 $\gamma=2\omega_0$ 附近的共振不稳定区间边界，保留到 $h^2$ 项。

## 解答

### 解题思路

主共振边界上的振动以 $\gamma/2$ 为基频，振幅没有指数增长。调制项把基频分量耦合到三次谐波，再把三次谐波耦合回基频，这条路径决定了边界的二阶修正。

### 边界解的谐波展开

令
$$
\gamma=2\omega_0+\varepsilon,\qquad
\Omega=\frac{\gamma}{2}=\omega_0+\frac{\varepsilon}{2}.
$$
调制周期为 $T=2\pi/\gamma$。在 $h=0$、$\gamma=2\omega_0$ 时，经过一个调制周期，自由振动的位移和速度都变号。无阻尼方程在一个周期内的演化矩阵行列式为 1，因此从这个简并点分出的主不稳定区间，其边界上有一个乘子为 $-1$，即存在满足 $x(t+T)=-x(t)$ 的解。可将它展开为 $\Omega$ 的奇次谐波，系数取为常数。

保留基频和三次谐波，写成
$$
x=a_0\cos\Omega t+b_0\sin\Omega t
  +a_1\cos3\Omega t+b_1\sin3\Omega t+\cdots.
$$
调制项乘上基频时，有
$$
\begin{aligned}
\cos2\Omega t\cos\Omega t&=\tfrac12(\cos3\Omega t+\cos\Omega t),\\
\cos2\Omega t\sin\Omega t&=\tfrac12(\sin3\Omega t-\sin\Omega t).
\end{aligned}
$$
因此余弦和正弦的基频系数在一阶就出现相反的频率修正，边界上 $\varepsilon/\omega_0=O(h)$。三次谐波的失谐因子为 $\omega_0^2-9\Omega^2=-8\omega_0^2+O(h\omega_0^2)$。只须把三次谐波算到一阶，便得到
$$
-8\omega_0^2 a_1+\frac{h\omega_0^2}{2}a_0=0,\qquad
-8\omega_0^2 b_1+\frac{h\omega_0^2}{2}b_0=0.
$$
故 $a_1=ha_0/16$、$b_1=hb_0/16$，精确到一阶。五次谐波的振幅从 $h^2$ 阶起，经调制产生的第一项修正作用在三次谐波上，因而它不影响所求的二阶边界。

### 求两条边界

令 $Q=\Omega^2-\omega_0^2=\omega_0\varepsilon+\varepsilon^2/4$。调制项乘上三次谐波产生的基频分量，在余弦和正弦方程中均取正号。代入 $a_1,b_1$，保留到二阶，有
$$
\begin{aligned}
\left(-Q+\frac{h\omega_0^2}{2}+\frac{h^2\omega_0^2}{32}\right)a_0&=0,\\
\left(-Q-\frac{h\omega_0^2}{2}+\frac{h^2\omega_0^2}{32}\right)b_0&=0.
\end{aligned}
$$
要有非零边界解，相应的括号须为零。因此
$$
\omega_0\varepsilon+\frac{\varepsilon^2}{4}
=\pm\frac{h\omega_0^2}{2}+\frac{h^2\omega_0^2}{32}
+O(|h|^3\omega_0^2).
$$
一阶结果给出 $\varepsilon^2/4=h^2\omega_0^2/16+O(|h|^3\omega_0^2)$。代回并按频率从低到高排列，得到
$$
\boxed{\gamma_\pm
=2\omega_0\pm\frac{|h|\omega_0}{2}
-\frac{h^2\omega_0}{32}
+O(|h|^3\omega_0).}
$$
主共振在这两条边界之间不稳定。$h$ 变号等价于把调制平移半个周期，所以边界的次序只取决于 $|h|$。二阶项使两条边界同时向低频移动。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek the solution of equation (27.8) in the form

$$
x = a _ {0} \cos (\omega_ {0} + \frac {1}{2} \epsilon) t + b _ {0} \sin (\omega_ {0} + \frac {1}{2} \epsilon) t + a _ {1} \cos 3 (\omega_ {0} + \frac {1}{2} \epsilon) t + b _ {1} \sin 3 (\omega_ {0} + \frac {1}{2} \epsilon) t,
$$

which includes terms of one higher order in h than (27.9). Since only the limits of the region of instability are required, we treat the coefficients $a_{0}, b_{0}, a_{1}, b_{1}$ as constants in accordance with the last footnote. Substituting in (27.8), we convert the products of trigonometrical functions into sums and omit the terms of frequency $S(\omega_{0}+\frac{1}{2}c)$ in this approximation. The result is

$$
\begin{array}{r l} & {[ - a _ {0} (\omega_ {0} \epsilon + \frac {1}{4} \epsilon^ {2}) + \frac {1}{2} h \omega_ {0} ^ {2} a _ {0} + \frac {1}{2} h \omega_ {0} ^ {2} a _ {1} ] \cos (\omega_ {0} + \frac {1}{2} \epsilon) t +} \\ & {\quad + [ - b _ {0} (\omega_ {0} \epsilon + \frac {1}{4} \epsilon^ {2}) - \frac {1}{2} h \omega_ {0} ^ {2} b _ {0} + \frac {1}{2} h \omega_ {0} ^ {2} b _ {1} ] \sin (\omega_ {0} + \frac {1}{2} \epsilon) t +} \\ & {\quad + [ \frac {1}{2} h \omega_ {0} ^ {2} a _ {0} - 8 \omega_ {0} ^ {2} a _ {1} ] \cos 3 (\omega_ {0} + \frac {1}{2} \epsilon) t +} \\ & {\quad + [ \frac {1}{2} h \omega_ {0} ^ {2} b _ {0} - 8 \omega_ {0} ^ {2} b _ {1} ] \sin 3 (\omega_ {0} + \frac {1}{2} \epsilon) t = 0.} \end{array}
$$

In the terms of frequency $\omega_0 + \frac{1}{2}\epsilon$ we retain terms of the second order of smallness, but in those of frequency $3(\omega_0 + \frac{1}{2}\epsilon)$ only the first-order terms. Each of the expressions in brackets must separately vanish. The last two give $a_1 = ha_0 / 16$ , $b_1 = hb_0 / 16$ , and then the first two give $\omega_0\epsilon \pm \frac{1}{2} h\omega_0^2 + \frac{1}{4}\epsilon^2 - h^2\omega_0^2 / 32 = 0$ .

Solving this as far as terms of order $h^2$ , we obtain the required limits of $\epsilon$ :

$$
\epsilon = \pm \frac {1}{2} h \omega_ {0} - h ^ {2} \omega_ {0} / 3 2.
$$

[Source: Mechanics, §27, Problem 1, English PDF p. 110.]

---
