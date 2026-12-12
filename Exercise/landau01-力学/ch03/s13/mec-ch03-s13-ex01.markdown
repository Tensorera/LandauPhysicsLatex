## 题面

> [中文第 1 卷 · §13 · 第 1 题 · 原书 PDF 第 43 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch03-ex-s13-problems.tex) / [英文第 1 卷 · §13 · 第 1 题 · 原书 PDF 第 57 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch03-ex-s13-problems.tex)

一个质点系由一个质量为 $M$ 的质点和 $n$ 个质量均为 $m$ 的质点组成，势能仅取决于质点之间的相对位置。消去质心运动，将该质点系的运动化为一个用 $n$ 个相对位矢描述的 $n$ 体问题。

## 解答

### 解题思路

选取从质量为 $M$ 的质点指向其余各质点的 $n$ 个相对位矢。再用质心的位置关系表达质量为 $M$ 的质点的速度，把所有动能写成质心平动和相对运动两部分。

### 用质心和相对位矢表示各质点的位置

记大质点的位置为 $\mathbf R$，其余各质点的位置为 $\mathbf R_a$，其中 $a=1,\ldots,n$。定义

$$
\mathbf r_a=\mathbf R_a-\mathbf R,\qquad
\mu=M+nm,\qquad
\mathbf R_{\mathrm{cm}}
=\frac{M\mathbf R+m\sum_{a=1}^n\mathbf R_a}{\mu}.
$$

将 $\mathbf R_a=\mathbf R+\mathbf r_a$ 代入质心定义，解得

$$
\mathbf R=\mathbf R_{\mathrm{cm}}-\frac{m}{\mu}\sum_{a=1}^n\mathbf r_a,
\qquad
\mathbf R_a=\mathbf R_{\mathrm{cm}}+\mathbf r_a-\frac{m}{\mu}\sum_{b=1}^n\mathbf r_b.
$$

质量为 $M$ 的质点与第 $a$ 个小质点之间的相对位矢是 $\mathbf r_a$，小质点之间的相对位矢是 $\mathbf r_a-\mathbf r_b$。所以势能可以写成 $U(\mathbf r_1,\ldots,\mathbf r_n)$。

### 分离质心动能与相对动能

令 $\mathbf v_a=\dot{\mathbf r}_a$。由 $\dot{\mathbf R}_a=\dot{\mathbf R}+\mathbf v_a$ 展开总动能，再代入 $\dot{\mathbf R}=\dot{\mathbf R}_{\mathrm{cm}}-(m/\mu)\sum_a\mathbf v_a$，得

$$
\begin{aligned}
T
&=\frac{M}{2}|\dot{\mathbf R}|^2
+\frac{m}{2}\sum_a|\dot{\mathbf R}+\mathbf v_a|^2\\
&=\frac{\mu}{2}|\dot{\mathbf R}|^2
+m\dot{\mathbf R}\cdot\sum_a\mathbf v_a
+\frac{m}{2}\sum_a|\mathbf v_a|^2\\
&=\frac{\mu}{2}|\dot{\mathbf R}_{\mathrm{cm}}|^2
+\frac{m}{2}\sum_a|\mathbf v_a|^2
-\frac{m^2}{2\mu}\left|\sum_a\mathbf v_a\right|^2.
\end{aligned}
$$

拉格朗日函数中 $\mathbf R_{\mathrm{cm}}$ 是循环坐标，其共轭动量 $\mu\dot{\mathbf R}_{\mathrm{cm}}$ 守恒。质心作匀速运动，因而可以选取质心静止的惯性系，或直接去掉与相对坐标无关的质心动能项。约化后的拉格朗日函数为

$$
L_{\mathrm{rel}}
=\frac{m}{2}\sum_{a=1}^n|\dot{\mathbf r}_a|^2
-\frac{m^2}{2(M+nm)}
\left|\sum_{a=1}^n\dot{\mathbf r}_a\right|^2
-U(\mathbf r_1,\ldots,\mathbf r_n).
$$

对这 $n$ 个位矢应用欧拉－拉格朗日方程，得到约化后的运动方程

$$
m\ddot{\mathbf r}_a-\frac{m^2}{\mu}\sum_{b=1}^n\ddot{\mathbf r}_b
=-\frac{\partial U}{\partial\mathbf r_a},
\qquad a=1,\ldots,n.
$$

当 $n=1$ 时，相对动能的质量系数为 $m-m^2/(M+m)=Mm/(M+m)$，恰好给出普通二体问题的约化质量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $\mathbf{R}$ be the radius vector of the particle of mass $M$ , and $\mathbf{R}_a$ ( $a = 1, 2, \ldots, n$ ) those of the particles of mass $m$ . We put $\mathbf{r}_a = \mathbf{R}_a - \mathbf{R}$ and take the origin to be at the centre of mass: $MR + m\Sigma \mathbf{R}_a = 0$ . Hence $\mathbf{R} = -(m / \mu)\Sigma \mathbf{r}_a$ , where $\mu = M + nm$ ; $\mathbf{R}_a = \mathbf{R} + \mathbf{r}_a$ . Substitution in the Lagrangian $L = \frac{1}{2} MJ\dot{R}^2 + \frac{1}{2} m\Sigma \dot{\mathbf{R}}_a^2 - U$ gives

$$
{\cal L} = \frac {1}{2} m \sum_ {a} {\bf v} _ {a} ^ {2} - \frac {1}{2} (m ^ {2} / \mu) \left(\sum_ {a} {\bf v} _ {a}\right) ^ {2} - U, \mathrm{where} {\bf v} _ {a} = \dot {\bf r} _ {a},
$$

The potential energy depends only on the distances between the particles, and so can be written as a function of the $r_{a}$ .

[Source: Mechanics, §13, Problem 1, English PDF p. 57.]

---
