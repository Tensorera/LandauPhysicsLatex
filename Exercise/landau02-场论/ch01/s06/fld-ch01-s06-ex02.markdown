## 题面

> [中文第 2 卷 · §6 · 第 2 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch01-ex-s06-problems.tex) / [英文第 2 卷 · §6 · 第 2 题 · 原书 PDF 第 33 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch01-ex-s06-problems.tex)

求反对称四维张量 $A^{ik}=-A^{ki}$ 的各分量在洛伦兹变换（6.1）下的变换法则。沿用第 1 题的约定，从有撇系变到无撇系时，$x^0=\gamma(x^{\prime 0}+\beta x^{\prime 1})$，$x^1=\gamma(x^{\prime 1}+\beta x^{\prime 0})$，而 $x^2,x^3$ 不变，其中 $\beta=V/c$、$\gamma=(1-\beta^2)^{-1/2}$。

## 解答

### 解题思路

两个指标仍各按四维矢量的法则变换。先用反对称性将对角元置零，再检查两个指标都在 $0,1$ 中时，$A^{\prime 01}$ 和 $A^{\prime 10}$ 的贡献如何合并。

### 推导

四个对角分量恒为零。两个指标都横向时，$A^{23}=A^{\prime 23}$。恰有一个横向指标时，变换只作用在另一个指标上，得到

$$
\begin{aligned}
A^{02}&=\gamma(A^{\prime 02}+\beta A^{\prime 12}),&
A^{12}&=\gamma(A^{\prime 12}+\beta A^{\prime 02}),\\
A^{03}&=\gamma(A^{\prime 03}+\beta A^{\prime 13}),&
A^{13}&=\gamma(A^{\prime 13}+\beta A^{\prime 03}).
\end{aligned}
$$

对剩下的 $A^{01}$，展开两个指标的变换并代入 $A^{\prime 10}=-A^{\prime 01}$，有

$$
\begin{aligned}
A^{01}
&=\gamma^2\left(\beta A^{\prime 00}+A^{\prime 01}
+\beta^2 A^{\prime 10}+\beta A^{\prime 11}\right)\\
&=\gamma^2(1-\beta^2)A^{\prime 01}
=A^{\prime 01}.
\end{aligned}
$$

这里的因子 $\gamma^2(1-\beta^2)$ 正是 $x^0x^1$ 平面内变换矩阵的行列式。该平面内的二阶反对称张量只有一个独立分量，在此行列式为 $1$ 的变换下保持不变。以上六个独立分量确定整个张量，交换指标时取负号。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Since the coordinates $x^{2}$ and $x^{3}$ do not change, the tensor component $A^{23}$ does not change, while the components $A^{12}, A^{13}$ and $A^{02}, A^{03}$ transform like $x^{1}$ and $x^{0}$ :

$$
A ^ {2 3} = A ^ {\prime 2 3}, \quad A ^ {1 2} = \frac {A ^ {\prime 1 2} + \frac {V}{c} A ^ {\prime 0 2}}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}}, \quad A ^ {0 2} = \frac {A ^ {\prime 0 2} + \frac {V}{c} A ^ {\prime 1 2}}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}}
$$

and similarly for $A^{13}, A^{03}$ .

With respect to rotations of the two-dimensional coordinate system in the plane $x^{0}x^{1}$ (which are the transformations we are considering) the components $A^{01} = -A^{10}$ , $A^{00} = A^{11} = 0$ , form an antisymmetric of tensor of rank two, equal to the number of dimensions of the space. Thus (see the remark on p. 18) these components are not changed by the transformations:

$$
A ^ {0 1} = A ^ {\prime 0 1}.
$$

[Source: The Classical Theory of Fields, §6, Problem 2, English PDF p. 33.]

---
