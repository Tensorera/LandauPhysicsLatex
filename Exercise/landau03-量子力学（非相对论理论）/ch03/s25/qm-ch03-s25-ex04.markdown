## 题面

> [中文第 3 卷 · §25 · 第 4 题 · 原书 PDF 第 87 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s25-problems.tex) / [英文第 3 卷 · §25 · 第 4 题 · 原书 PDF 第 94 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s25-problems.tex)

质量为 $m$ 的粒子从左侧入射到一维势垒

$$
U(x)=\frac{U_0}{\cosh^2(\alpha x)},\qquad U_0>0,\quad \alpha>0
$$

（见图 8）。已知粒子的能量满足 $0<E<U_0$，求透射系数。

![原书图 8](<../../../../ConvertedLatex(CN)/03Quantum Mechanics/images/p0087-1515.jpg>)

## 解答

### 解题思路

先选取在右侧无穷远只含右行波的解，再将它展开成左侧的入射波和反射波。变量 $z=(1-\tanh(\alpha x))/2$ 将两端无穷远映射到 $z=0$ 和 $z=1$，可以用超几何函数的连接公式读出两束波的振幅。

### 化为超几何方程

定义入射波数 $k$ 和两个无量纲参数 $q,g$，

$$
k=\frac{\sqrt{2mE}}{\hbar},\qquad
q=\frac{k}{\alpha},\qquad
g=\frac{2mU_0}{\hbar^2\alpha^2}.
$$

薛定谔方程为

$$
\psi''(x)+\left(k^2-\frac{\alpha^2g}{\cosh^2(\alpha x)}\right)\psi(x)=0.
$$

令 $z=(1-\tanh(\alpha x))/2$，则 $dz/dx=-2\alpha z(1-z)$，且 $\cosh^{-2}(\alpha x)=4z(1-z)$。代入得

$$
z(1-z)\psi_{zz}+(1-2z)\psi_z+
\left(\frac{q^2}{4z(1-z)}-g\right)\psi=0.
$$

取 $\psi=[z(1-z)]^{-iq/2}f(z)$，并定义

$$
s=\frac{-1+\sqrt{1-4g}}{2},\qquad s(s+1)=-g.
$$

代入后，端点处的奇异项相消，得到

$$
z(1-z)f''+\bigl[c-(a+b+1)z\bigr]f'-abf=0,
$$

其中 $a=-iq-s$，$b=1+s-iq$，$c=1-iq$，且 $ab=g-q^2-iq$。因此可取

$$
\psi=[z(1-z)]^{-iq/2}\,{}_2F_1(a,b;c;z).
$$

当 $x\to+\infty$ 时，$z\sim e^{-2\alpha x}$，且 ${}_2F_1(a,b;c;0)=1$，所以 $\psi\sim e^{ikx}$。这里 $1-\tanh(\alpha x)\sim 2e^{-2\alpha x}$，指数中的 $2\alpha$ 直接来自双曲正切的渐近展开。

### 由左端渐近式计算透射系数

由于 $c-a-b=iq$，超几何函数在 $z\to1$ 时的两个分支分别以 $1$ 和 $(1-z)^{iq}$ 开头。连接公式给出

$$
{}_2F_1(a,b;c;z)
=C_-\bigl[1+O(1-z)\bigr]
+C_+(1-z)^{iq}\bigl[1+O(1-z)\bigr],
$$

其中

$$
C_-=\frac{\Gamma(1-iq)\Gamma(iq)}{\Gamma(1+s)\Gamma(-s)},
\qquad
C_+=\frac{\Gamma(1-iq)\Gamma(-iq)}
{\Gamma(-iq-s)\Gamma(1+s-iq)}.
$$

当 $x\to-\infty$ 时，$1-z\sim e^{2\alpha x}$。恢复波函数的前因子，得到 $\psi\sim C_-e^{-ikx}+C_+e^{ikx}$，故 $C_-$ 是反射振幅，$C_+$ 是入射振幅。两端势能都趋于零，三束波的速率相同，概率流守恒给出

$$
|C_+|^2-|C_-|^2=1,\qquad
D=\frac{1}{|C_+|^2}=\frac{1}{1+|C_-|^2}.
$$

用 $\Gamma(w)\Gamma(1-w)=\pi/\sin(\pi w)$ 化简 $C_-$，

$$
C_-=\frac{-\sin(\pi s)}{i\sinh(\pi q)},\qquad
D=\frac{\sinh^2(\pi q)}{\sinh^2(\pi q)+|\sin(\pi s)|^2}.
$$

记 $\eta=4g=8mU_0/(\hbar^2\alpha^2)$。当 $\eta\le 1$ 时，$\sin(\pi s)=-\cos\bigl(\frac{\pi}{2}\sqrt{1-\eta}\bigr)$；当 $\eta>1$ 时，$s=-\frac12+\frac{i}{2}\sqrt{\eta-1}$。于是

$$
\boxed{
D=
\begin{cases}
\displaystyle
\frac{\sinh^2(\pi k/\alpha)}
{\sinh^2(\pi k/\alpha)+\cos^2\!\left(\frac{\pi}{2}\sqrt{1-\eta}\right)},
& \eta\le 1,\\[1.2em]
\displaystyle
\frac{\sinh^2(\pi k/\alpha)}
{\sinh^2(\pi k/\alpha)+\cosh^2\!\left(\frac{\pi}{2}\sqrt{\eta-1}\right)},
& \eta>1.
\end{cases}
}
$$

两式在 $\eta=1$ 处接合。推导只要求入射能量 $E>0$，所以第一式也适用于 $U_0<0$ 的势阱。若 $s=N$ 为正整数，即

$$
|U_0|=\frac{\hbar^2\alpha^2}{2m}N(N+1),\qquad N=1,2,\ldots,
$$

则 $C_-=0$，任意正能量的入射波都完全透射。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The Schrödinger's equation is the same as that obtained in the solution of Problem 5, §23; it is necessary merely to alter the sign of $U_{0}$ and to regard the energy $E$ now as positive. A similar calculation gives the solution

$$
\psi = (1 - \xi^ {2}) ^ {- i k / 2 \alpha} F [ - i k / \alpha - s, - i k / \alpha + s + 1, - i k / \alpha + 1, \frac {1}{2} (1 - \xi) ],
$$

where

$$
\begin{array}{l} \xi = \tanh \alpha x, \quad k = \sqrt {(2 m E) / \hbar}, \\ s = \frac {1}{2} \left(- 1 + \sqrt {\left[ 1 - \frac {8 m U _ {0}}{x ^ {2} \hbar^ {2}} \right]}\right). \end{array}
$$

This solution satisfies the condition that, as $x \to \infty$ (i.e. as $\xi \to 1$ , $(1 - \xi) \approx 2e^{-2ax}$ ), the wave function should include only the transmitted wave ( $\sim e^{ikx}$ ). The asymptotic form of the wave function as $x \to -\infty$ ( $\xi \to -1$ ) is found by transforming the hypergeometric function with the aid of formula (e.7):

$$
\psi \sim e ^ {- i k z} \frac {\Gamma (i k ; \alpha) \Gamma (1 - i k ; \alpha)}{\Gamma (- s) \Gamma (1 + s)} + e ^ {i k z} \frac {\Gamma (- i k / \alpha) \Gamma (1 - i k / \alpha)}{\Gamma (- i k / \alpha - s) \Gamma (- i k / \alpha + s + 1)}\tag{2}
$$

Taking the squared modulus of the ratio of coefficients in this function, we obtain the following expression for the transmission coefficient D = 1 - R:

$$
D = \frac {\sinh^ {2} (\pi k _ {i} \alpha)}{\sinh^ {2} (\pi k _ {i} \alpha) + \cos^ {2} [ \frac {1}{2} \pi \sqrt {(1 - 8 m U _ {0} / h ^ {2} x ^ {2})} ]}
$$

(if $8mU_0 / \hbar^2\alpha^2 < 1$ ), or

$$
D = \frac {\sinh^ {2} (\pi k / \alpha)}{\sinh^ {2} (\pi k / \alpha) + \cosh^ {2} [ \frac {1}{2} \pi \sqrt {(8 m U _ {0} / h ^ {2} \alpha^ {2} - 1)} ]}
$$

(if $8mU_0 / h^2\alpha^2 > 1$ ). The first of these formulae holds for the case $U_0 < 0$ , i.e. when the particle is passing over a potential well instead of a potential barrier. It is interesting to note that in that case $D = 1$ if $1 + 8m|U_0| / h^2\alpha^2 = (2n + 1)^2$ ; thus, for certain values of the depth $|U_0|$ of the well, particles passing over it are not reflected. This is evident from equation (2), where the term in $e^{-ikx}$ vanishes for positive integral $s$ .

Original footnotes

† See formula (e.6), in each of whose two terms we must take only the first term of the expansion, i.e. replace the hypergeometric functions of 1/z by unity.

[Source: Quantum Mechanics, §25, Problem 4, English PDF pp. 94–95.]

---
