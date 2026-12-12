## 题面

> [中文第 3 卷 · §38 · 第 3 题 · 原书 PDF 第 138 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s38-problems.tex) / [英文第 3 卷 · §38 · 第 3 题 · 原书 PDF 第 150 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s38-problems.tex)

求一维非谐振子的能级，其哈密顿量为

$$
\hat H=\frac{\hat p^2}{2m}+\frac12m\omega^2x^2+\alpha x^3+\beta x^4.
$$

## 解答

### 解题思路

以谐振子的数态为基底。由于 $x^3$ 在空间反射下变号，它的一级能量修正为零，因此要计算三次项的二级修正和四次项的一级修正。

### 三次项和四次项的矩阵元

未扰动能量为 $E_n^{(0)}=\hbar\omega(n+\tfrac12)$，$n=0,1,2,\ldots$。令 $d=\sqrt{\hbar/(2m\omega)}$，则 $x=d(\hat a+\hat a^\dagger)$，其中 $\hat a$ 和 $\hat a^\dagger$ 分别为降、升算符。因此

$$
x|n\rangle=d\left(\sqrt n\,|n-1\rangle+\sqrt{n+1}\,|n+1\rangle\right).
$$

再次作用 $x$，得到

$$
x^2|n\rangle=d^2\left[
\sqrt{n(n-1)}\,|n-2\rangle
+(2n+1)|n\rangle
+\sqrt{(n+1)(n+2)}\,|n+2\rangle
\right].
$$

不存在的负指标态及其项均省去。在这个式子上再作用一次 $x$，有

$$
\begin{aligned}
x^3|n\rangle=d^3\big[&
\sqrt{n(n-1)(n-2)}\,|n-3\rangle
+3n\sqrt n\,|n-1\rangle\\
&+3(n+1)\sqrt{n+1}\,|n+1\rangle
+\sqrt{(n+1)(n+2)(n+3)}\,|n+3\rangle
\big].
\end{aligned}
$$

三次项的对角元为零。四次项的对角元可直接由 $x^2|n\rangle$ 的范数平方求得：

$$
\begin{aligned}
\langle n|x^4|n\rangle
&=d^4\left[n(n-1)+(2n+1)^2+(n+1)(n+2)\right]\\
&=3d^4(2n^2+2n+1).
\end{aligned}
$$

所以 $\beta x^4$ 的一级能量修正为 $3\beta d^4(2n^2+2n+1)$。中文材料中“这两个矩阵的对角元等于零”应理解为三次项矩阵的对角元全为零，四次项的对角元由上式给出。

### 三次项的二级能量修正

$\alpha x^3$ 只把 $|n\rangle$ 连到 $|n\pm1\rangle$ 和 $|n\pm3\rangle$。向下跃迁对应正能量差 $E_n^{(0)}-E_{n-j}^{(0)}=j\hbar\omega$，向上跃迁对应负能量差 $-j\hbar\omega$。因此

$$
\begin{aligned}
\Delta E_{n,\alpha}^{(2)}
&=\alpha^2\sum_{k\ne n}
\frac{|\langle k|x^3|n\rangle|^2}{E_n^{(0)}-E_k^{(0)}}\\
&=\frac{\alpha^2d^6}{\hbar\omega}
\left[
9n^3-9(n+1)^3
+\frac{n(n-1)(n-2)-(n+1)(n+2)(n+3)}{3}
\right]\\
&=-\frac{\alpha^2d^6}{\hbar\omega}(30n^2+30n+11).
\end{aligned}
$$

在同时对 $\alpha$、$\beta$ 展开时，二级的 $\alpha\beta$ 交叉项也为零，因为 $x^3$ 和 $x^4$ 分别连接与 $n$ 宇称相反、相同的态，两者没有共同的中间态。

### 合并能级修正

在弱非谐近似下，保留 $\alpha^2$ 和 $\beta$ 的首个非零贡献，得到

$$
\begin{aligned}
E_n\simeq{}&
\hbar\omega\left(n+\frac12\right)
-\frac{15}{4}\frac{\alpha^2}{\hbar\omega}
\left(\frac{\hbar}{m\omega}\right)^3
\left(n^2+n+\frac{11}{30}\right)\\
&+\frac32\beta
\left(\frac{\hbar}{m\omega}\right)^2
\left(n^2+n+\frac12\right).
\end{aligned}
$$

三次项的二级修正含有两个 $x^3$ 矩阵元，故长度因子为 $d^6$。英文材料末式把 $(\hbar/m\omega)$ 的幂次写成了 $2$，而矩阵元计算及能量量纲都要求幂次为 $3$。四次项的一级修正则含有 $d^4$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The matrix elements of $x^{3}$ and $x^{4}$ can be obtained directly according to the rule of matrix multiplication, using the expression (23.4) for the matrix elements of x. We find for the matrix elements of $x^{3}$ that are not zero

$$
\begin{array}{r l} & {(x ^ {3}) _ {n - 3, n} = (x ^ {3}) _ {n, n - 3} = (\hbar / m \omega) ^ {3 / 2} \sqrt {[ \frac {1}{2} n (n - 1) (n - 2) ]},} \\ & {(x ^ {3}) _ {n - 1, n} = (x ^ {3}) _ {n, n - 1} = (\hbar / m \omega) ^ {3 / 2} \sqrt {(9 n ^ {3} / 8)}.} \end{array}
$$

The diagonal elements in this matrix vanish, so that the correction in the first approximation due to the term $\alpha x^4$ in the Hamiltonian (regarded as a perturbation of the harmonic oscillator) is zero. The correction in the second approximation due to this term is of the same order as that in the first approximation due to the term $\beta x^4$ . The diagonal matrix elements of $x^4$ are

$$
(x ^ {4}) _ {n, n} = (\hbar^ {\prime} m \omega) ^ {2}. \frac {1}{4} (2 n ^ {2} + 2 n + 1).
$$

Using the general formulae (38.6) and (38.10), we find the following approximate expression for the energy levels of the anharmonic oscillator:

$$
E _ {n} = \hbar \omega (n + \frac {1}{2}) - \frac {1 5}{4} \frac {\alpha^ {2}}{\hbar \omega} \left(\frac {\hbar}{m \omega}\right) ^ {2} \left(n ^ {2} + n + \frac {1 1}{3 0}\right) + \frac {3}{2} \beta \left(\frac {\hbar}{m \omega}\right) ^ {2} (n ^ {2} + n + \frac {1}{2}).
$$

[Source: Quantum Mechanics, §38, Problem 3, English PDF p. 150.]

---
