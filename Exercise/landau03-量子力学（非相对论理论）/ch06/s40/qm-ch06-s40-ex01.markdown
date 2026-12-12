## 题面

> [中文第 3 卷 · §40 · 第 1 题 · 原书 PDF 第 146 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s40-problems.tex) / [英文第 3 卷 · §40 · 第 1 题 · 原书 PDF 第 159 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s40-problems.tex)

设有一周期性微扰，其形式为（40.6）式 $V(t)=F e^{-i\omega t}+F^\dagger e^{i\omega t}$。它的频率 $\omega$ 满足

$$
E_m^{(0)}-E_n^{(0)}=\hbar(\omega+\varepsilon),
$$

其中 $\varepsilon$ 是一个小量。求这种微扰作用下，薛定谔方程第 $n$ 个和第 $m$ 个解的变化。

## 解答

### 解题思路

在无微扰态的基底中，$n$ 与 $m$ 之间的耦合带有慢变因子 $e^{\pm i\varepsilon t}$。近共振时，这一耦合可以积累到使两个态的振幅都显著改变，因此先保留这两项，再通过改变振幅的相位把耦合方程化为常系数方程。

### 近共振的两态方程

以 $\phi_j$ 表示能量为 $E_j^{(0)}$ 的归一化无微扰本征态，记 $\Psi_j^{(0)}(t)=\phi_j e^{-iE_j^{(0)}t/\hbar}$。把波函数展开为 $\Psi(t)=\sum_j a_j(t)\Psi_j^{(0)}(t)$，代入薛定谔方程，得

$$
i\hbar\dot a_j
=\sum_k \langle\phi_j|V(t)|\phi_k\rangle
 e^{i(E_j^{(0)}-E_k^{(0)})t/\hbar}a_k.
$$

记 $F_{mn}=\langle\phi_m|F|\phi_n\rangle$，$\eta=F_{mn}/\hbar$。在 $m$ 方程中，$F_{mn}$ 项的相位频率为 $(E_m^{(0)}-E_n^{(0)})/\hbar-\omega=\varepsilon$。在 $n$ 方程中，厄米共轭项给出逆向耦合。假定微扰较弱，且其余耦合都远离共振，略去快速振荡项后得到

$$
i\dot a_m=\eta e^{i\varepsilon t}a_n,
\qquad
i\dot a_n=\eta^*e^{-i\varepsilon t}a_m.
$$

逆向耦合的右端含 $a_m$。这个下标由厄米性确定，也保证两式给出 $\mathrm{d}(|a_m|^2+|a_n|^2)/\mathrm{d}t=0$。

### 两个独立解与初始条件

令 $\delta=\varepsilon/2$、$a_m=e^{i\delta t}c_m$、$a_n=e^{-i\delta t}c_n$，则

$$
i\frac{\mathrm{d}}{\mathrm{d}t}
\begin{pmatrix}c_m\\c_n\end{pmatrix}
=M\begin{pmatrix}c_m\\c_n\end{pmatrix},
\qquad
M=\begin{pmatrix}\delta&\eta\\\eta^*&-\delta\end{pmatrix}.
$$

矩阵满足 $M^2=\Omega^2 I$，其中

$$
\Omega=\sqrt{\frac{\varepsilon^2}{4}+|\eta|^2}.
$$

所以 $M$ 的两个本征值为 $\pm\Omega$。设 $\eta\ne 0$，由第二行得到本征向量的分量关系 $c_m=(\lambda+\delta)c_n/\eta^*$，其中 $\lambda=\pm\Omega$。令 $\alpha_1=\Omega-\delta$、$\alpha_2=\Omega+\delta$，恢复 $a_m,a_n$ 的相位，得到两组独立解

$$
\begin{aligned}
a_n&=A e^{i\alpha_1t},&
a_m&=-A\frac{\alpha_1}{\eta^*}e^{i\alpha_2t},\\
a_n&=B e^{-i\alpha_2t},&
a_m&=B\frac{\alpha_2}{\eta^*}e^{-i\alpha_1t}.
\end{aligned}
$$

将任一组代入 $\Psi=a_m\Psi_m^{(0)}+a_n\Psi_n^{(0)}$，即得相应的受扰解。单独使用其中一组时，可由归一化确定 $A$ 或 $B$ 的模。若要使系统从指定的无微扰态出发，则由初始条件确定两组解的线性组合。第二组 $a_n$ 的指数是 $-i\alpha_2t$，这样 $a_n$ 与 $a_m$ 的相位才能相差 $e^{i\varepsilon t}$。

为了直接求两个初态各自的演化，由 $M^2=\Omega^2 I$ 将矩阵指数的偶次幂和奇次幂分别求和，得到 $e^{-iMt}=I\cos\Omega t-i(M/\Omega)\sin\Omega t$。恢复相位后，从 $m$ 态和 $n$ 态出发的波函数分别为

$$
\begin{aligned}
\Psi_{m\text{ 初}}(t)
={}&e^{i\delta t}
 \left(\cos\Omega t-i\frac{\delta}{\Omega}\sin\Omega t\right)
 \Psi_m^{(0)}(t)
-i\frac{\eta^*}{\Omega}e^{-i\delta t}\sin\Omega t\,\Psi_n^{(0)}(t),\\
\Psi_{n\text{ 初}}(t)
={}&e^{-i\delta t}
 \left(\cos\Omega t+i\frac{\delta}{\Omega}\sin\Omega t\right)
 \Psi_n^{(0)}(t)
-i\frac{\eta}{\Omega}e^{i\delta t}\sin\Omega t\,\Psi_m^{(0)}(t).
\end{aligned}
$$

### 跃迁概率

两个方向的跃迁概率相同。取对应振幅的模平方，得

$$
P_{m\to n}(t)=P_{n\to m}(t)
=\frac{|\eta|^2}{\Omega^2}\sin^2\Omega t
=\frac{|\eta|^2}{2\Omega^2}(1-\cos 2\Omega t).
$$

概率振荡的角频率为 $2\Omega$，最大概率为 $|\eta|^2/\Omega^2$。严格共振 $\varepsilon=0$ 且 $\eta\ne0$ 时，概率化为 $\sin^2(|\eta|t)$，在 $0$ 与 $1$ 之间周期性变化，系统可完全转移到另一态。若 $\eta=0$，两态方程直接给出振幅不变，跃迁概率为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The method developed in the text is here inapplicable, since the coefficient $a_{mn}^{(1)}$ in (40.9) becomes large. We start afresh from the exact equations (40.3), with $V_{mn}(t)$ given by (40.8). It is evident that the most important effect is due to those terms, in the sums on the right-hand side of equations (40.3), in which the time dependence is determined by the small frequency $\omega_{mn} - \omega$ . Omitting all other terms, we obtain a system of two equations:

$$
\begin{array}{r l} & i \hbar \mathrm{d} a _ {m ^ {\prime}} \mathrm{d} t = F _ {m n} e ^ {i (\omega_ {m n} - \omega) t} a _ {n} = F _ {m n} e ^ {i \epsilon t} a _ {n}, \\ & i \hbar \mathrm{d} a _ {n ^ {\prime}} \mathrm{d} t = F _ {m n} * e ^ {- i \epsilon t} a _ {n}. \end{array}
$$

We make the substitution

$$
a _ {n} e ^ {i n t} = b _ {n}
$$

and obtain the equations

$$
i \hbar \dot {a} _ {m} = F _ {m n} b _ {n}, i \hbar (\dot {b} _ {n} - i e b _ {n}) = F _ {m n} ^ {*} a _ {m}
$$

Eliminating $a_{m}$ , we have

$$
b _ {n} - i \epsilon b _ {n} + | F _ {m n} | ^ {2} b _ {n} ^ {\prime} \hbar^ {2} = 0.
$$

We can take as two independent solutions of these equations

$$
a _ {n} = A e ^ {i a _ {1} t}, \quad a _ {m} = - A h x _ {1} e ^ {i a _ {2} t}; F _ {m n} *\tag{1}
$$

and

$$
a _ {n} = B e ^ {- i a _ {1} t}, \quad a _ {m} = B h x _ {2} e ^ {- i a _ {1} t} F _ {m n}.\tag{2}
$$

where A and B are constants (which have to be determined from the normalization condition), and we have used the notation

$$
\begin{array}{l} \alpha_ {1} = - \frac {1}{2} \epsilon + \Omega , \quad \alpha_ {2} = \frac {1}{2} \epsilon + \Omega , \\ \Omega = \sqrt {\left(\frac {1}{4} \epsilon^ {2} + | \eta | ^ {2}\right)}, \quad \eta = F _ {m n} / \hbar . \end{array}
$$

Thus, under the action of the perturbation, the functions $\Psi_{n}^{(0)},\Psi_{m}^{(0)}$ become $a_{n}\Psi_{n}^{(0)} + a_{m}\Psi_{m}^{(0)}$ , with $a_{n}$ and $a_{m}$ given by (1) and (2).

Let the system be in the state $\Psi_{m}^{(0)}$ at the initial instant $(t = 0)$ . The state of the system at subsequent instants is given by a linear combination of the two functions which we have obtained, which becomes $\Psi_{m}^{(0)}$ for $t = 0$ :

$$
\Psi^ {*} = e ^ {i \epsilon t / 2} \bigg (\cos \Omega t - \frac {i \epsilon}{2 \pi} \sin \Omega t \bigg) \Psi_ {m} ^ {(0)} - (i \eta^ {*} / \Omega) e ^ {- i \epsilon t / 2} \sin \Omega t, \Psi_ {n} ^ {(0)},\tag{3}
$$

The squared modulus of the coefficient of $\Psi_{n}^{(0)}$ is

$$
\frac {| \eta | ^ {2}}{2 \Omega^ {2}} (1 - \cos 2 \Omega t)\tag{4}
$$

This gives the probability of finding the system in the state $\Psi_{n}^{(0)}$ at time $t$ . We see that it is a periodic function with frequency $2\Omega$ , and varies from 0 to $|\eta|^2/\Omega^2$ .

For $\epsilon = 0$ (exact resonance) the probability (4) becomes

$$
\frac {1}{2} (1 - \cos 2 | \eta | t).
$$

It varies periodically between 0 and 1; in other words, the system makes periodic transitions from the state $\Psi_{m}^{(0)}$ to the state $\Psi_{n}^{(0)}$ .

[Source: Quantum Mechanics, §40, Problem 1, English PDF pp. 159–160.]

---
