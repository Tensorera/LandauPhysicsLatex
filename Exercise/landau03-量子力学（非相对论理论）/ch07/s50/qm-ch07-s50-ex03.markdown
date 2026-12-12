## 题面

> [中文第 3 卷 · §50 · 第 3 题 · 原书 PDF 第 182 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s50-problems.tex) / [英文第 3 卷 · §50 · 第 3 题 · 原书 PDF 第 197 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s50-problems.tex)

如图 16 所示，势场 $U(x)$ 由两个互为镜像的势阱 I 和 II 以及位于两阱之间的势垒组成。若势垒不可穿透，两个势阱中的单阱能级相同。势垒可以穿透时，每个这样的能级分裂为两个相邻能级，对应波函数分布在两阱内的两种不同状态。假定 $U(x)$ 满足准经典条件，求能级的分裂宽度。

![原书图 16](<../../../../ConvertedLatex(CN)/03Quantum Mechanics/images/p0182-0418.jpg>)

## 解答

### 解题思路

对称性决定了两条能级分别对应偶态和奇态。把两条薛定谔方程相乘再相减，可以将能量差化为势垒中点的边界项。这个边界项只需要单阱波函数泄入势垒的尾部，可用准经典连接公式求得。

### 用势垒中点的边界项求分裂

取对称中心为 $x=0$，阱 I 在右侧。设 $E_0$ 是忽略两阱贯穿时的某个单阱能级，$\psi_0$ 是对应的实波函数，在右阱中归一化，并向势垒中部衰减。设分裂后的偶态和奇态为 $\psi_+$、$\psi_-$，对应能量 $E_+$、$E_-$。在弱贯穿近似下，

$$
\psi_\pm(x)\simeq\frac{\psi_0(x)\pm\psi_0(-x)}{\sqrt{2}}.
$$

右阱对 $\int_0^\infty\psi_+\psi_-\,\mathrm{d}x$ 的贡献占主导，两态在右阱均近似为 $\psi_0/\sqrt{2}$，因此该积分近似为 $1/2$。在中点，宇称和上述叠加式给出

$$
\psi_+'(0)=0,\qquad \psi_-(0)=0,\qquad
\psi_+(0)\simeq\sqrt{2}\,\psi_0(0),\qquad
\psi_-'(0)\simeq\sqrt{2}\,\psi_0'(0).
$$

将奇态的薛定谔方程乘以 $\psi_+$，将偶态的方程乘以 $\psi_-$，相减得

$$
-\frac{\hbar^2}{2m}\frac{\mathrm{d}}{\mathrm{d}x}
\bigl(\psi_+\psi_-'-\psi_-\psi_+'\bigr)
=(E_--E_+)\psi_+\psi_-.
$$

在右半轴积分。无穷远处的边界项因波函数衰减而消失，中点只剩 $\psi_+(0)\psi_-'(0)$。于是

$$
(E_--E_+)\int_0^\infty\psi_+\psi_-\,\mathrm{d}x
=\frac{\hbar^2}{2m}\psi_+(0)\psi_-'(0),
$$

即

$$
\Delta E=E_--E_+\simeq \frac{2\hbar^2}{m}\psi_0(0)\psi_0'(0).
$$

右阱波函数的尾部从中点向右阱增大，因此 $\psi_0(0)\psi_0'(0)>0$，偶态能量较低。

### 用单阱归一化确定前因子

设右阱在能量 $E_0$ 下的内、外回点分别为 $a$、$b$，左阱的内回点为 $-a$。在右阱允许区内，定义经典速率 $v(x)=\sqrt{2(E_0-U(x))/m}$。在势垒内定义 $v_{\mathrm b}(x)=\sqrt{2(U(x)-E_0)/m}$ 和禁区动量大小 $q(x)=mv_{\mathrm b}(x)$。简单回点 $a$ 处的准经典连接公式给出

$$
\begin{aligned}
\psi_0(x)&\simeq \frac{2A}{\sqrt{v(x)}}
\cos\left(\frac{1}{\hbar}\int_a^x mv(t)\,\mathrm{d}t-\frac{\pi}{4}\right),
&&a<x<b,\\
\psi_0(x)&\simeq \frac{A}{\sqrt{v_{\mathrm b}(x)}}
\exp\left(-\frac{1}{\hbar}\int_x^a q(t)\,\mathrm{d}t\right),
&&0\le x<a .
\end{aligned}
$$

在允许区取振荡因子平方的平均值 $1/2$，归一化给出

$$
1\simeq 2A^2\int_a^b\frac{\mathrm{d}x}{v(x)}=A^2T,
\qquad
T=2\int_a^b\frac{\mathrm{d}x}{v(x)}.
$$

这里 $T$ 是粒子在单阱内的经典运动周期，故 $A^2=1/T=\omega/(2\pi)$，其中 $\omega=2\pi/T$。由于 $U$ 关于原点对称，波函数尾部的前因子在 $x=0$ 处导数为零。对指数求导可得 $\psi_0'(0)\simeq q(0)\psi_0(0)/\hbar$，因此

$$
\psi_0(0)\psi_0'(0)
\simeq \frac{m}{\hbar T}
\exp\left(-\frac{2}{\hbar}\int_0^a q(x)\,\mathrm{d}x\right).
$$

利用 $q(-x)=q(x)$，得到能级分裂宽度

$$
\boxed{
\Delta E\simeq\frac{\hbar\omega}{\pi}
\exp\left[-\frac{1}{\hbar}
\int_{-a}^{a}\sqrt{2m\bigl(U(x)-E_0\bigr)}\,\mathrm{d}x\right].
}
$$

当势垒作用量远大于 $\hbar$ 时，分裂宽度远小于单阱能级间距 $\hbar\omega$，因此可单独处理由同一个 $E_0$ 分裂出的这对能级。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. An approximate solution of Schrödinger's equation in the field $U(x)$ , neglecting the probability of passage through the barrier, can be constructed with the quasi-classical wave function $\psi_0(x)$ which describes the motion with a certain energy $E_0$ in one well, say I, i.e., which is exponentially damped on both sides of this well; the function $\psi_0(x)$ is assumed to be normed so that the integral of $\psi_0$ over well I is unity. When the small probability of tunnelling is taken into account, the level $E_0$ splits into levels $E_1$ and $E_2$ . The correct zero-approximation wave functions corresponding to these levels are the symmetric and antisymmetric combinations of $\psi_0(x)$ and $\psi_0(-x)$ :

$$
\psi_ {1} (x) = \frac {1}{\sqrt {2}} [ \psi_ {0} (x) + \psi_ {0} (- x) ],
$$

$$
\psi_ {2} (x) = \frac {1}{\sqrt {2}} [ \psi_ {0} (x) - \psi_ {0} (- x) ].\tag{1}
$$

In well I, the function $\psi_0(-x)$ is vanishingly small in comparison with $\psi_0(x)$ ; in well II the opposite is true. The product $\psi_0(x)\psi_0(-x)$ is therefore vanishingly small everywhere, and the functions (1) are normalized so that the integrals of their squares over wells I and II are unity.

Schrödinger's equations are

$$
\psi_ {0} ^ {\prime \prime} + (2 m / \hbar^ {2}) (E _ {0} - U) \psi_ {0} = 0, \quad \psi_ {1} ^ {\prime \prime} + (2 m / \hbar^ {2}) (E _ {1} - U) \psi_ {1} = 0;
$$

we multiply the former by $\psi_{1}$ and the latter by $\psi_{0}$ , subtract corresponding terms, and integrate over $x$ from 0 to $\infty$ . Bearing in mind that, for $x = 0$ , $\psi_{1} = \sqrt{2}\psi_{0}$ and $\psi_{1}' = 0$ , and that

$$
\int_ {0} ^ {\infty} \psi_ {0} \psi_ {1} \mathrm{d} x \approx \frac {1}{\sqrt {2}} \int_ {0} ^ {\infty} \psi_ {0} ^ {2} \mathrm{d} x = 1 / \sqrt {2},
$$

we find

$$
E _ {1} - E _ {0} = - (\hbar^ {2} / m) \psi_ {0} (0) \psi_ {0} ^ {\prime} (0).
$$

Similarly, we find for $E_{2}-E_{0}$ the same expression with the sign changed. Thus

$$
E _ {2} - E _ {1} = (2 \hbar^ {2} / m) \psi_ {0} (0) \psi_ {0} ^ {\prime} (0).
$$

By means of formula (47.1), with the coefficient $C$ from (48.3), we find that

$$
\psi_ {0} (0) = \sqrt {\frac {\omega}{2 \pi v _ {0}}} \exp \left[ - \frac {1}{\hbar} \int_ {0} ^ {a} | p | \mathrm{d} x \right], \quad \psi_ {0} ^ {\prime} (0) = \frac {m v _ {0}}{\hbar} \psi_ {0} (0),
$$

where $v_{0}=\sqrt{[2(U_{0}-E_{0})/m]}$ . Thus

$$
E _ {2} - E _ {1} = \frac {\omega \hbar}{\pi} \exp \left[ - \frac {1}{\hbar} \int_ {- a} ^ {a} | p | \mathrm{d} x \right].
$$

where a is the turning point corresponding to the energy $E_{0}$ ; see Fig. 16.

[Source: Quantum Mechanics, §50, Problem 3, English PDF pp. 197–198.]

---
