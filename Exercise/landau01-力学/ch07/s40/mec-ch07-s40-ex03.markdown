## 题面

> [中文第 1 卷 · §40 · 第 3 题 · 原书 PDF 第 151 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s40-problems.tex) / [英文第 1 卷 · §40 · 第 3 题 · 原书 PDF 第 160 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s40-problems.tex)

一个系统由一个质量为 $M$ 的质点和 $n$ 个质量均为 $m$ 的质点组成。去掉系统质心的运动，以各轻质点相对于质量为 $M$ 的质点的位置作为内部坐标，求系统的哈密顿函数。参见 §13 的习题。

## 解答

### 解题思路

相对于重质点的速度和质心系中的速度有所区别。先用总动量为零的条件消去重质点速度，再从内部动能求共轭动量。对动量关系求和，可以把相互耦合的速度一次解出。

### 消去质心运动

记重质点的位置为 $\boldsymbol R_0$，轻质点 $a$ 的位置为 $\boldsymbol R_a$，其中 $a=1,\ldots,n$。定义内部坐标 $\boldsymbol r_a=\boldsymbol R_a-\boldsymbol R_0$ 和相对速度 $\boldsymbol v_a=\dot{\boldsymbol r}_a$，并记总质量为 $\mu=M+nm$。在质心静止系中，若重质点速度为 $\boldsymbol V_0$，则轻质点速度为 $\boldsymbol V_0+\boldsymbol v_a$。总动量条件给出

$$
M\boldsymbol V_0+m\sum_{a=1}^n(\boldsymbol V_0+\boldsymbol v_a)=0,
\qquad
\boldsymbol V_0=-\frac{m}{\mu}\sum_{a=1}^n\boldsymbol v_a.
$$

展开内部动能并代入 $\boldsymbol V_0$，得到

$$
\begin{aligned}
T_{\mathrm{内}}
&=\frac12 M|\boldsymbol V_0|^2
+\frac m2\sum_{a=1}^n|\boldsymbol V_0+\boldsymbol v_a|^2\\
&=\frac m2\sum_{a=1}^n|\boldsymbol v_a|^2
+m\boldsymbol V_0\cdot\sum_{a=1}^n\boldsymbol v_a
+\frac\mu2|\boldsymbol V_0|^2\\
&=\frac m2\sum_{a=1}^n|\boldsymbol v_a|^2
-\frac{m^2}{2\mu}\left|\sum_{a=1}^n\boldsymbol v_a\right|^2.
\end{aligned}
$$

设内部势能为 $U(\boldsymbol r_1,\ldots,\boldsymbol r_n)$，则内部拉格朗日函数为 $L_{\mathrm{内}}=T_{\mathrm{内}}-U$。

### 用共轭动量表示动能

对 $\boldsymbol v_a$ 求导，得

$$
\boldsymbol p_a=m\boldsymbol v_a-\frac{m^2}{\mu}\sum_{b=1}^n\boldsymbol v_b.
$$

记 $\boldsymbol P=\sum_{a=1}^n\boldsymbol p_a$。对上式求和时，共同的第二项出现 $n$ 次，所以

$$
\boldsymbol P
=\left(m-\frac{nm^2}{\mu}\right)\sum_{a=1}^n\boldsymbol v_a
=\frac{mM}{\mu}\sum_{a=1}^n\boldsymbol v_a,
\qquad
\boldsymbol v_a=\frac{\boldsymbol p_a}{m}+\frac{\boldsymbol P}{M}.
$$

英文材料求和式中的系数 $mm^2/\mu$ 应为 $nm^2/\mu$。这里的 $\boldsymbol P$ 是内部坐标共轭动量之和，质心系中重质点的动量为 $-\boldsymbol P$。

由于 $T_{\mathrm{内}}$ 对速度是二次齐次的，$\sum_a\boldsymbol p_a\cdot\boldsymbol v_a=2T_{\mathrm{内}}$。因此

$$
\begin{aligned}
H_{\mathrm{内}}
&=\frac12\sum_{a=1}^n\boldsymbol p_a\cdot\boldsymbol v_a+U\\
&=\boxed{
\frac{1}{2m}\sum_{a=1}^n|\boldsymbol p_a|^2
+\frac{1}{2M}\left|\sum_{a=1}^n\boldsymbol p_a\right|^2+U
}.
\end{aligned}
$$

当 $n=1$ 时，两项动能合为 $|\boldsymbol p_1|^2/(2m_{\mathrm{约}})$，其中 $m_{\mathrm{约}}=mM/(m+M)$，正是两体相对运动的约化质量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The energy $E$ is obtained from the Lagrangian found in §13, Problem, by changing the sign of $U$ . The generalised momenta are

$$
\begin{array}{r l} & {\mathbf {p} _ {a} = \partial L / \partial \mathbf {v} _ {a}} \\ & {\quad = m \mathbf {v} _ {a} - (m ^ {2} / \mu) \sum_ {a} \mathbf {v} _ {c}.} \end{array}
$$

Hence

$$
\begin{array}{r l} \sum \mathbf {p} _ {a} & = m \sum \mathbf {v} _ {a} - (m m ^ {2} / \mu) \sum \mathbf {v} _ {a} \\ & = (m M / \mu) \sum \mathbf {v} _ {a}, \end{array}
$$

$$
\mathbf {v} _ {a} \doteq \mathbf {p} _ {a} / m + (1 / M) \sum \mathbf {p} _ {c}.
$$

Substitution in $E$ gives

$$
H = \frac {1}{2 m} \sum_ {a} \mathbf {p} _ {a} ^ {2} + \frac {1}{2 M} \left(\sum_ {a} \mathbf {p} _ {a}\right) ^ {2} + U.
$$

[Source: Mechanics, §40, Problem 3, English PDF p. 160.]

---
