## 题面

> [中文第 4 卷 · §50 · 第 2 题 · 原书 PDF 第 207 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s50-problems.tex) / [英文第 4 卷 · §50 · 第 2 题 · 原书 PDF 第 202 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s50-problems.tex)

求同一原子能级的塞曼分量之间发生磁偶极（$M1$）跃迁的概率。

## 解答

### 解题思路

在弱磁场中，塞曼分量的 $n,J$ 不变，只是磁量子数 $M$ 不同。由相邻分量的能量差得到光子频率，再用磁矩的球分量和角动量降算符求跃迁矩阵元。

### 能级间隔与磁偶极矩阵元

采用高斯单位制，取磁场 $\mathbf H=H\mathbf e_z$，$H>0$。角动量算符以 $\hbar$ 为单位。设磁场足够弱，可以忽略不同原子能级间的混合。在固定的 $n,J$ 子空间中，电子磁矩为 $\widehat{\boldsymbol{\mu}}=-g\mu_0\widehat{\mathbf J}$，其中 $g$ 为朗德因子，$\mu_0$ 为玻尔磁子。因此塞曼能量为

$$
E_M-E_{nJ}=-H\langle\mu_z\rangle=g\mu_0HM.
$$

对 $g>0$，向下的跃迁为 $M\to M-1$，有 $\hbar\omega=g\mu_0H$。在球分量约定 $J_{-1}=J_-/\sqrt2$ 下，

$$
J_-|JM\rangle=\sqrt{(J+M)(J-M+1)}\,|J,M-1\rangle.
$$

所以

$$
|\langle nJ,M-1|\mu_{-1}|nJM\rangle|^2
=\frac{g^2\mu_0^2}{2}(J+M)(J-M+1).
$$

材料在写矩阵元的绝对值时保留了来自电子磁矩的负号。若写的是绝对值，系数应为 $|g|\mu_0$。

### 自发跃迁概率

给定初始磁子能级 $M$，$M1$ 自发辐射率为

$$
\begin{aligned}
w(M\to M-1)
&=\frac{4\omega^3}{3\hbar c^3}
|\langle nJ,M-1|\mu_{-1}|nJM\rangle|^2\\
&=\boxed{\frac{2g^5\mu_0^5 H^3}{3\hbar^4c^3}
(J-M+1)(J+M)},\qquad g>0.
\end{aligned}
$$

材料的末式漏了 $g^5$，其中 $g^3$ 来自 $\omega^3$，$g^2$ 来自矩阵元的平方。若 $g<0$，向下的跃迁为 $M\to M+1$，将上式中的 $g^5$ 换为 $|g|^5$，角动量因子换为 $(J-M)(J+M+1)$。在线性塞曼近似下，$g=0$ 时没有这一分裂。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. This is a transition $M \to M - 1$ with the values of $n$ and $J$ unchanged; the transition frequency is (see (51.3) below) $\hbar \omega = \mu_0 gH$ , where $g$ is the Landé factor. The matrix element of the spherical component $\mu_{-1}$ of the vector $\pmb{\mu}$ is

$$
\begin{array}{r l} \left| \langle n J, M - 1 | \mu_ {- 1} | n J M \rangle \right| & = \sqrt {\frac {(J - M + 1) (J + M)}{2 J (J + 1) (2 J + 1)}} \left| \langle n J \| \mu \| n J \rangle \right| \\ & = - \mu_ {0} g \sqrt {[ \frac {1}{2} (J - M + 1) (J + M) ]} \end{array}
$$

(see QM, (27.12), and Problem 1). The transition probability is

$$
\begin{array}{r l} w & = \frac {4 \omega^ {3}}{3 \hbar c ^ {3}} | \langle n J, M - 1 | \mu_ {- 1} | n J M \rangle | ^ {2} \\ & = \frac {2 \mu_ {0} ^ {5} H ^ {3}}{3 \hbar^ {4} c ^ {3}} (J - M + 1) (J + M). \end{array}
$$

---
