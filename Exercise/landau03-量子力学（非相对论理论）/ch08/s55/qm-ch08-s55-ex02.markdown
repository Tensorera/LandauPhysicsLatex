## 题面

> [中文第 3 卷 · §55 · 第 2 题 · 原书 PDF 第 203 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch08-ex-s55-problems.tex) / [英文第 3 卷 · §55 · 第 2 题 · 原书 PDF 第 220 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch08-ex-s55-problems.tex)

两个自旋均为 $\tfrac12$ 的粒子处于总自旋量子数 $S$ 有定值的态，$S$ 可取 $0$ 或 $1$。分别求 $\hat{\mathbf s}_1\cdot\hat{\mathbf s}_2$ 的值。自旋算符以 $\hbar$ 为单位。

## 解答

### 解题思路

把总自旋算符平方，所求标积就是展开式的交叉项。在总自旋确定的态中，展开式里的三个自旋平方都有已知的本征值。

### 展开总自旋平方

令 $\hat{\mathbf S}=\hat{\mathbf s}_1+\hat{\mathbf s}_2$。两个粒子的自旋算符作用在不同的自旋空间，彼此对易，因此

$$
\hat{\mathbf s}_1\cdot\hat{\mathbf s}_2
=\frac12\bigl(\hat{\mathbf S}^2-\hat{\mathbf s}_1^2-\hat{\mathbf s}_2^2\bigr).
$$

每个粒子的自旋平方本征值为 $\tfrac12(\tfrac12+1)=\tfrac34$，故在总自旋为 $S$ 的态上，标积的本征值为

$$
\frac12\left[S(S+1)-\frac32\right]
=
\begin{cases}
\frac14,& S=1,\\[2pt]
-\frac34,& S=0.
\end{cases}
$$

英文对照把 $S=0$ 时的结果写成了 $-\tfrac32$，漏掉了展开交叉项所需的因子 $\tfrac12$。若使用有量纲的自旋算符，上述两个本征值均须乘以 $\hbar^2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From the general formula (31.3), which is valid for the addition of any two angular momenta, we find $\mathbf{s}_1\cdot \mathbf{s}_2 = \frac{1}{4}$ for $S = 1$ , $\mathbf{s}_1\cdot \mathbf{s}_2 = -\frac{3}{2}$ for $S = 0$ .

[Source: Quantum Mechanics, §55, Problem 2, English PDF p. 220.]

---
