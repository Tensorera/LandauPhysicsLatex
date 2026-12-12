## 题面

> [中文第 3 卷 · §68 · 第 1 题 · 原书 PDF 第 249 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s68-problems.tex) / [英文第 3 卷 · §68 · 第 1 题 · 原书 PDF 第 271 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s68-problems.tex)

求束缚电子远离原子实时，其类氢 $s$ 态波函数的渐近形式。采用原子单位，原子实的净电荷为 $+1$，故远处的势能取 $U(r)=-1/r$。

## 解答

### 解题思路

束缚能 $E<0$ 决定波函数的指数衰减率。先由径向方程中不随 $r$ 衰减的系数确定这个衰减率，再保留 $1/r$ 阶的项，由它们的平衡求出指数前的幂次。

### 逐阶确定指数与幂次

设 $E$ 以电离阈值为零点，记 $\kappa=\sqrt{2|E|}$。$s$ 态波函数的角向因子为常数，把它吸收进归一化系数，径向函数 $\psi(r)$ 满足

$$
\psi''+\frac{2}{r}\psi'-\kappa^2\psi+\frac{2}{r}\psi=0.
$$

远处的主导方程为 $\psi''-\kappa^2\psi\simeq0$，束缚态选取衰减支。令 $\psi(r)=C r^\nu e^{-\kappa r}$ 来求首项，得到

$$
\frac{\psi'}{\psi}=-\kappa+\frac{\nu}{r},
\qquad
\frac{\psi''}{\psi}=\kappa^2-\frac{2\kappa\nu}{r}
+\frac{\nu(\nu-1)}{r^2}.
$$

代入径向方程并除以 $\psi$，常数阶抵消，余下

$$
\frac{2-2\kappa(\nu+1)}{r}+\frac{\nu(\nu+1)}{r^2}.
$$

最后一项比 $1/r$ 阶衰减更快，由 $1/r$ 项的系数为零得到 $\nu=1/\kappa-1$。因此

$$
\boxed{\psi(r)\sim C\,r^{1/\kappa-1}e^{-\kappa r},
\qquad \kappa=\sqrt{2|E|},\quad r\to\infty.}
$$

这里的 $\psi$ 是实际波函数的径向部分；若用约化径向函数 $u=r\psi$，其幂次为 $1/\kappa$。对纯库仑场的 $1s$ 态，$E=-1/2$，所以 $\kappa=1$，公式给出熟悉的 $e^{-r}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. At large distances, where the field $U = -1 / r$ (in atomic units), the required function $\psi(r)$ satisfies Schrödinger's equation

$$
\psi^ {\prime \prime} + \frac {2}{r} \psi^ {\prime} - \kappa^ {2} \psi + \frac {2}{r} \psi = 0,
$$

where $\kappa = \sqrt{(2|E|)}$ . Seeking the solution in the form $\psi = \text{constant} \times r^{\gamma} e^{-\kappa r}$ and neglecting terms in the equation that decrease more rapidly than $\psi / r$ , we find

$$
\psi = \text { constant } \times r ^ {1 / \kappa - 1} e ^ {- \kappa r}.
$$

[Source: Quantum Mechanics, §68, Problem 1, English PDF p. 271.]

---
