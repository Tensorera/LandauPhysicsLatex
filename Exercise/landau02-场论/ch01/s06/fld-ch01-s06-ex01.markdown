## 题面

> [中文第 2 卷 · §6 · 第 1 题 · 原书 PDF 第 36 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch01-ex-s06-problems.tex) / [英文第 2 卷 · §6 · 第 1 题 · 原书 PDF 第 33 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch01-ex-s06-problems.tex)

求对称四维张量 $A^{ik}=A^{ki}$ 的各分量在洛伦兹变换（6.1）下的变换法则。取 $x^0=ct$，两参考系沿 $x^1$ 方向作相对运动。从有撇系变到无撇系时，$x^0=\gamma(x^{\prime 0}+\beta x^{\prime 1})$，$x^1=\gamma(x^{\prime 1}+\beta x^{\prime 0})$，而 $x^2=x^{\prime 2}$、$x^3=x^{\prime 3}$，其中 $\beta=V/c$、$\gamma=(1-\beta^2)^{-1/2}$。

## 解答

### 解题思路

$A^{ik}$ 的两个上指标各按一次四维矢量的变换法则变换。先展开两个指标都在 $0,1$ 中的分量，再按含有几个横向指标来处理其余分量。

### 推导

记 $\Lambda^i{}_j$ 为题设的洛伦兹变换矩阵。对一个分量乘积 $a^{\prime i}b^{\prime k}$，两个因子分别乘以各自的变换矩阵。一般张量可以在这种乘积基底上展开，因此变换律为

$$
A^{ik}=\sum_{j,l=0}^{3}\Lambda^i{}_j\Lambda^k{}_l A^{\prime jl}.
$$

例如，第一个指标为 $0$ 时，变换系数是 $\gamma(1,\beta,0,0)$，因此

$$
A^{00}
=\gamma^2\left(A^{\prime 00}+\beta A^{\prime 01}
+\beta A^{\prime 10}+\beta^2 A^{\prime 11}\right).
$$

用 $A^{\prime 10}=A^{\prime 01}$ 合并交叉项。对 $A^{01}$，第二个指标的系数换成 $\gamma(\beta,1,0,0)$，所以交叉分量 $A^{\prime 01}$ 和 $A^{\prime 10}$ 的系数分别为 $1$ 和 $\beta^2$，共同乘以 $\gamma^2$。三个分量为

$$
\begin{aligned}
A^{00}&=\gamma^2\left(A^{\prime 00}+2\beta A^{\prime 01}
+\beta^2 A^{\prime 11}\right),\\
A^{01}&=\gamma^2\left((1+\beta^2)A^{\prime 01}
+\beta(A^{\prime 00}+A^{\prime 11})\right),\\
A^{11}&=\gamma^2\left(A^{\prime 11}+2\beta A^{\prime 01}
+\beta^2 A^{\prime 00}\right).
\end{aligned}
$$

只要一个指标为 $2$ 或 $3$，该指标就直接保留。若另一个指标为 $0$ 或 $1$，只需对它作一次变换，得到

$$
\begin{aligned}
A^{02}&=\gamma(A^{\prime 02}+\beta A^{\prime 12}),&
A^{12}&=\gamma(A^{\prime 12}+\beta A^{\prime 02}),\\
A^{03}&=\gamma(A^{\prime 03}+\beta A^{\prime 13}),&
A^{13}&=\gamma(A^{\prime 13}+\beta A^{\prime 03}).
\end{aligned}
$$

两个指标都横向时，$A^{22}=A^{\prime 22}$、$A^{23}=A^{\prime 23}$、$A^{33}=A^{\prime 33}$。以上列出了全部十个独立分量，交换指标由对称性 $A^{ki}=A^{ik}$ 给出。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Considering the components of the tensor as products of components of two four-vectors, we get:

$$
A ^ {0 0} = \frac {1}{1 - \frac {V ^ {2}}{c ^ {2}}} \left(A ^ {\prime 0 0} + 2 \frac {V}{c} A ^ {\prime 0 1} + \frac {V ^ {2}}{c ^ {2}} A ^ {\prime 1 1}\right), \quad A ^ {1 1} = \frac {1}{1 - \frac {V ^ {2}}{c ^ {2}}} \left(A ^ {\prime 1 1} + 2 \frac {V}{c} A ^ {\prime 0 1} + \frac {V ^ {2}}{c ^ {2}} A ^ {\prime 0 0}\right),
$$

$$
A ^ {2 2} = A ^ {\prime 2 2}, \quad A ^ {2 3} = A ^ {\prime 2 3}, \quad A ^ {1 2} = \frac {1}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}} \left(A ^ {\prime 1 2} + \frac {V}{c} A ^ {\prime 0 2}\right),
$$

$$
A ^ {0 1} = \frac {1}{1 - \frac {V ^ {2}}{c ^ {2}}} \left[ A ^ {\prime 0 1} \left(1 + \frac {V ^ {2}}{c ^ {2}}\right) + \frac {V}{c} A ^ {\prime 0 0} + \frac {V}{c} A ^ {\prime 1 1} \right],
$$

$$
A ^ {0 2} = \frac {1}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}} \left(A ^ {\prime 0 2} + \frac {V}{c} A ^ {\prime 1 2}\right),
$$

and analogous formulas for $A^{33}$ , $A^{13}$ and $A^{03}$ .

[Source: The Classical Theory of Fields, §6, Problem 1, English PDF p. 33.]

---
