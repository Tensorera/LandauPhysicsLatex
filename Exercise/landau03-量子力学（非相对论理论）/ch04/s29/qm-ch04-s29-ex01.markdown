## 题面

> [中文第 3 卷 · §29 · 第 1 题 · 原书 PDF 第 101 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch04-ex-s29-problems.tex) / [英文第 3 卷 · §29 · 第 1 题 · 原书 PDF 第 110 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch04-ex-s29-problems.tex)

设 $\boldsymbol n=\boldsymbol r/r$ 为沿粒子径矢方向的单位矢量。求对称张量

$$
T_{ik}=n_i n_k-\frac13\delta_{ik}
$$

在轨道角动量量子数 $l$ 固定、磁量子数未指定的子空间中的平均算符。

## 解答

### 解题思路

将张量投影到固定 $l$ 的子空间后，它仍按对称无迹的二阶张量变换，因此可用角动量算符构造同类张量。再利用 $\boldsymbol n$ 与轨道角动量的正交性，从左右分别乘上角动量分量并缩并指标，求出比例系数。

### 固定 $l$ 后的张量形式

记 $\hat{\boldsymbol l}=(\boldsymbol r\times\hat{\boldsymbol p})/\hbar$，令 $P_l$ 为固定 $l$ 的投影算符。在该子空间中，$\hat{\boldsymbol l}^{\,2}=L$，其中 $L=l(l+1)$。由于 $\sum_i n_i^2=1$，无迹条件要求题面减去 $\delta_{ik}/3$。英文 OCR 中出现的 $1/2$ 会使迹成为 $-1/2$。

在角动量为 $l$ 的空间中，算符在转动下按 $l\otimes l^*$ 分解，秩 $0,1,\ldots,2l$ 各出现一次。对 $l\ge1$，所以只需找出一个非零的二阶对称无迹张量，就能写出

$$
P_l T_{ik} P_l
=C_l\left(
\hat l_i\hat l_k+\hat l_k\hat l_i-\frac23\delta_{ik}L
\right),
$$

其中右边的算符限制在固定 $l$ 子空间中。

### 缩并指标求比例系数

以下对重复的笛卡尔指标求和。由 $\hat{\boldsymbol l}=\boldsymbol r\times\hat{\boldsymbol p}/\hbar$ 可得 $n_i\hat l_i=0$，取厄米共轭又得 $\hat l_i n_i=0$。由于 $\hat l_i$ 与 $P_l$ 对易，在张量式左边从左乘 $\hat l_i$、从右乘 $\hat l_k$，结果为 $-L/3$。

右边需要计算次序交错的四算符乘积。用 $[\hat l_i,\hat l_k]=i\epsilon_{ikj}\hat l_j$，得到

$$
\begin{aligned}
\hat l_i\hat l_k\hat l_i\hat l_k
&=(\hat{\boldsymbol l}^{\,2})^2-i\epsilon_{ikj}\hat l_i\hat l_j\hat l_k\\
&=(\hat{\boldsymbol l}^{\,2})^2
-\frac{i}{2}\epsilon_{ikj}\hat l_i[\hat l_j,\hat l_k]\\
&=(\hat{\boldsymbol l}^{\,2})^2-\hat{\boldsymbol l}^{\,2},
\end{aligned}
$$

其中用到了 $\epsilon_{ikj}\epsilon_{jkm}=-2\delta_{im}$。因此

$$
-\frac{L}{3}
=C_l\left[L^2+(L^2-L)-\frac23 L^2\right]
=\frac{C_l L}{3}(4L-3).
$$

由 $4L-3=(2l-1)(2l+3)$，得到

$$
\boxed{
P_l T_{ik} P_l
=-\frac{\hat l_i\hat l_k+\hat l_k\hat l_i-\frac23\delta_{ik}l(l+1)}
{(2l-1)(2l+3)}.
}
$$

当 $l=0$ 时，球对称性给出 $\langle n_i n_k\rangle=\delta_{ik}/3$，所以投影结果为零，与方框中的表达式一致。若另行指定所有磁子态等概率，再对投影后的算符取归一化迹，结果也为零，因为 $\operatorname{tr}_l(\hat l_i\hat l_k)/(2l+1)=\delta_{ik}L/3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required mean value is an operator which can be expressed in terms of the operator 1 alone. We seek it in the form

$$
\overline {{n _ {i} n _ {k}}} - \frac {1}{2} \delta_ {i k} = a [ l _ {i} l _ {k} + l _ {k} l _ {i} - \frac {3}{2} \delta_ {i k} l (l + 1) ];
$$

this is the most general symmetrical tens. of rank two with zero trace that can be formed from the components of $l_{i}$ . To determine the constant $a$ we multiply this equation on the left by $l_{i}$ and on the right by $l_{k}$ (summing over $i$ and $k$ ). Since the vector $n$ is perpendicular to the vector $h1 = 2 \times \hat{\mathbf{p}}$ , we have $n u_{i} = 0$ . The product $l_{i}^{1}u_{i}l_{k} = (l^{2})^{2}$ is replaced by its eigenvalue $l^{2}(l + 1)^{2}$ , and the product $l_{i}^{1}u_{i}l_{k}l_{k}$ is transformed by means of the commutation relations (26.7) as follows:

$$
\begin{array}{r l} {l _ {i} l _ {k} l _ {l} l _ {k}} & {= l _ {i} l _ {i} l _ {k} l _ {k} - i e _ {i k l} l _ {i} l _ {l} l _ {k}} \\ & {= (\mathbf {\hat {l}} ^ {2}) ^ {2} - \frac {1}{2} i e _ {i k l} l _ {i} (l _ {i} l _ {k} - l _ {k} l _ {l})} \\ & {= (\mathbf {\hat {l}} ^ {2}) ^ {2} + \frac {1}{2} e _ {i k l} e _ {i k m} l _ {i} l _ {m}} \\ & {= (\mathbf {\hat {l}} ^ {2}) ^ {2} - \mathbf {\hat {l}} ^ {2}} \\ & {= l ^ {2} (l + 1) ^ {2} - l (l + 1)} \end{array}
$$

(using the fact that $e_{ikl}e_{mkl} = 2\delta_{im}$ ). After a simple reduction we obtain the result

$$
a = - 1 / (2 l - 1) (2 l + 3).
$$

[Source: Quantum Mechanics, §29, Problem 1, English PDF p. 110.]

---
