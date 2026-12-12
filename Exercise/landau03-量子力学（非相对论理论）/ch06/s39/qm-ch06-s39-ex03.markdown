## 题面

> [中文第 3 卷 · §39 · 第 3 题 · 原书 PDF 第 143 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s39-problems.tex) / [英文第 3 卷 · §39 · 第 3 题 · 原书 PDF 第 155 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s39-problems.tex)

一个系统在 $t=0$ 时处于两重简并能级的正交归一基态 $\psi_1^{(0)}$。在恒定微扰的作用下，求时刻 $t$ 测得系统处于同一未扰动能级的另一基态 $\psi_2^{(0)}$ 的概率。

## 解答

### 解题思路

在两重简并空间内，初态一般是两个受扰定态的叠加。两个分量随时间积累不同的相位，投影到 $\psi_2^{(0)}$ 后便产生跃迁振幅。可直接对两维哈密顿量取指数，同时看出振荡频率和短时间行为。

### 求两维空间中的时间演化

设两态的共同未扰动能量为 $E_0$，记 $V_{ij}=\langle\psi_i^{(0)}|\hat V|\psi_j^{(0)}\rangle$。在这个两维空间内，对受扰哈密顿量保留一级矩阵元，并把它写成

$$
H_{\mathrm{eff}}=(E_0+\bar V)I+K,\qquad
\bar V=\frac{V_{11}+V_{22}}2,\qquad
K=\begin{pmatrix}
d/2 & V_{12}\\
V_{21} & -d/2
\end{pmatrix},
\qquad d=V_{11}-V_{22}.
$$

这里假定其余能级与 $E_0$ 的间隔足够大，微扰引起的空间外混合及高阶能移可在所取近似中略去。如果这两态所张成的空间在完整哈密顿量下封闭，以下演化就是精确的。

利用 $V_{21}=V_{12}^*$，直接相乘得

$$
K^2=\frac{D^2}{4}I,\qquad
D=\sqrt{d^2+4|V_{12}|^2}=\hbar\omega^{(1)}.
$$

$D$ 是两支一级能量之差。将 $\exp(-\mathrm iKt/\hbar)$ 的幂级数按偶次和奇次拆开，得到 $D>0$ 时的演化矩阵

$$
U(t)=\mathrm e^{-\mathrm i(E_0+\bar V)t/\hbar}
\left[
I\cos\frac{Dt}{2\hbar}
-\frac{2\mathrm iK}{D}\sin\frac{Dt}{2\hbar}
\right].
$$

两支受扰态的相位分别为 $\exp[-\mathrm i(E_0+\bar V\pm D/2)t/\hbar]$。这也确定了英文材料中时间指数的正确形式。跃迁来自两支的相对相位，公共因子 $\exp[-\mathrm i(E_0+\bar V)t/\hbar]$ 在概率中消去。

### 求跃迁概率及短时间极限

初态对应列向量 $(1,0)^{\mathsf T}$，所以目标态的振幅是演化矩阵的 $21$ 元，

$$
\langle\psi_2^{(0)}|U(t)|\psi_1^{(0)}\rangle
=-\mathrm e^{-\mathrm i(E_0+\bar V)t/\hbar}
\frac{2\mathrm iV_{21}}{D}\sin\frac{Dt}{2\hbar}.
$$

取模平方，得到

$$
\boxed{
w_{21}(t)=\frac{4|V_{12}|^2}{D^2}\sin^2\frac{Dt}{2\hbar}
=\frac{2|V_{12}|^2}{(\hbar\omega^{(1)})^2}
\left[1-\cos\bigl(\omega^{(1)}t\bigr)\right].
}
$$

当 $V_{12}\ne0$ 时，概率以角频率 $\omega^{(1)}=D/\hbar$ 振荡，周期为 $2\pi/\omega^{(1)}$。若 $V_{12}=0$，两维近似中没有跃迁。特别地，$D=0$ 时哈密顿量在该空间内正比于单位矩阵，故 $w_{21}(t)=0$。

当 $Dt/\hbar\ll1$ 时，展开正弦可得

$$
w_{21}(t)=\frac{|V_{12}|^2}{\hbar^2}t^2+O(t^4).
$$

也可直接把时间演化展开到振幅的一次项。由于两态正交，$\langle\psi_2^{(0)}|\hat H_0|\psi_1^{(0)}\rangle=0$，故短时间跃迁振幅的首项就是 $-\mathrm iV_{21}t/\hbar$，其模平方给出同一个 $t^2$ 项。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We form the correct functions in the zeroth approximation,

$$
\psi = c _ {1} \psi_ {1} + c _ {2} \psi_ {2}, \quad \psi^ {\prime} = c _ {1} ^ {\prime} \psi_ {1} + c _ {2} ^ {\prime} \psi_ {2},
$$

where $c_1, c_2; c_1', c_2'$ are two pairs of coefficients determined by formulae (2) of Problem 1 (for brevity, we omit the index (0) on all quantities).

Conversely,

$$
\psi_ {1} = \frac {c _ {2} ^ {\prime} \psi - c _ {2} \psi^ {\prime}}{c _ {1} c _ {2} ^ {\prime} - c _ {1} ^ {\prime} c _ {2}}.
$$

The functions $\psi$ and $\psi'$ belong to states with perturbed energies $E + E^{(1)}$ and $E + E^{(1)'}$ , where $E^{(1)}$ and $E^{(1)'}$ are the two values of the correction (1) in Problem 1. On introducing the time factors we pass to the time-dependent wave functions:

$$
\Psi_ {1} = \frac {e ^ {- (1 / n) E t}}{c _ {1} c _ {2} ^ {\prime} - c _ {1} ^ {\prime} c _ {2}} [ c _ {2} ^ {\prime} \psi e ^ {- (1 / n) E ^ {(n)}} t - c _ {2} \psi^ {\prime} e ^ {- (1 / n) E ^ {(n)} t} ]
$$

(at time $t = 0$ , $\Psi_1 = \psi_1$ ). Finally, again expressing $\psi, \psi'$ in terms of $\psi_1, \psi_2$ , we obtain $\Psi_1$ as a linear combination of $\psi_1$ and $\psi_2$ , with coefficients depending on time. The squared modulus of the coefficient of $\psi_2$ determines the required transition probability $w_{21}$ . Calculation with (1) and (2) from Problem 1 gives

$$
w _ {2 1} = \frac {2 | V _ {1 2} | ^ {2}}{(\hbar \omega^ {(1)}) ^ {2}} \left\{1 - \cos \omega^ {(1)} t \right\}
$$

We see that the probability varies periodically with time, with frequency $\omega^{(1)}$ .

For times $t$ which are small compared with the period in question, the expression in the braces, and therefore $w_{21}$ , is proportional to $t^2$ ; $w_{21} = |V_{12}|^2 t^2 / h^2$ . This formula can be very simply obtained by the method given in the next section (using equation (40.4)).

Original footnotes

† Note that the condition for the quantities (1) and (2) to be small (and therefore the condition for this method of perturbation theory to be applicable) again requires the conditions (38.9) to be satisfied only for transitions between states belonging to different energy levels. Transitions between states belonging to the same degenerate level are taken into account exactly (in a certain sense) by the secular equation.

[Source: Quantum Mechanics, §39, Problem 3, English PDF pp. 155–156.]

---
