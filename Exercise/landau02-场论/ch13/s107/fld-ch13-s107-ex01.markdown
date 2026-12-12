## 题面

> [中文第 2 卷 · §107 · 第 1 题 · 原书 PDF 第 398 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch13-ex-s107-problems.tex) / [英文第 2 卷 · §102 · 第 1 题 · 原书 PDF 第 325 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s102-problems.tex)

确定弱平面引力波的曲率张量。

## 解答

### 解题思路

取 $x^1$ 轴沿传播方向，在线性近似下用横向无迹度规扰动描述波。扰动只依赖迟滞坐标 $u=x^0-x^1$，因此先求 $R_{0A0B}$，再利用 $\partial_1=-\partial_0$ 得到所有含传播方向指标的分量。

### 线性曲率及其非零分量

用 $x^0=ct$，取背景度规 $\eta_{ik}=\operatorname{diag}(1,-1,-1,-1)$，令 $g_{ik}=\eta_{ik}+h_{ik}$。对沿 $x^1$ 正向传播的真空弱平面波，可以取横向无迹规范。仅 $h_{AB}(u)$ 可能非零，其中 $A,B=2,3$，且 $h_{22}+h_{33}=0$。以下点号表示对 $u$ 求导，也等于在固定空间坐标下对 $x^0$ 求导。

采用线性曲率公式
$$
R_{iklm}=\frac12\left(
h_{im,kl}+h_{kl,im}-h_{il,km}-h_{km,il}
\right),
$$
其中逗号表示偏导。由于所有横向偏导都为零，且 $h_{ik}$ 的两个指标必须都在横向，曲率在每对反对称指标中都必须各含一个横向指标。令 $p,q=0,1$，则
$$
R_{pAqB}=-\frac12\partial_p\partial_q h_{AB}
=C_{AB}\ell_p\ell_q,\qquad
C_{AB}=-\frac12\ddot h_{AB},\qquad
(\ell_0,\ell_1)=(1,-1).
$$
这一式与曲率的指标对称性给出完整张量。具体令
$$
\sigma=\frac12\ddot h_{22}=-\frac12\ddot h_{33},
\qquad
\mu=-\frac12\ddot h_{23}.
$$
则可能非零的分量为
$$
\begin{aligned}
-R_{0202}=R_{0303}=-R_{1212}
&=R_{0212}=R_{0331}=R_{3131}=\sigma,\\
R_{0203}=-R_{1231}
&=-R_{0312}=R_{0231}=\mu,
\end{aligned}
$$
以及由 $R_{iklm}=-R_{kilm}=-R_{ikml}=R_{lmik}$ 得出的分量。例如 $R_{0203}=\mu$，把其第三个指标 $0$ 换成 $1$ 得 $R_{0213}=-\mu$，再交换末两指标便得 $R_{0231}=\mu$。

### 三维表示与彼得罗夫型

取空间交替符号 $\epsilon_{123}=1$，定义 $A_{\alpha\beta}=R_{0\alpha0\beta}$、$B_{\alpha\beta}=\tfrac12\epsilon_{\beta\gamma\delta}R_{0\alpha\gamma\delta}$。代入上面的曲率得
$$
A=\begin{pmatrix}
0&0&0\\
0&-\sigma&\mu\\
0&\mu&\sigma
\end{pmatrix},\qquad
B=\begin{pmatrix}
0&0&0\\
0&\mu&\sigma\\
0&\sigma&-\mu
\end{pmatrix}.
$$
在给定一点，旋转横向坐标轴可以把实对称矩阵 $A$ 的横向块对角化，使 $\mu=0$。从该方向再转 $45^\circ$，便可使 $\sigma=0$。偏振随 $u$ 改变时，这个选轴一般只在给定一点成立。

由于 $\operatorname{tr}C=0$ 且 $\ell$ 为零矢量，线性里奇张量为零，故此曲率就是外尔张量。在由 $A+iB$ 表示的自对偶曲率算符中，横向块的两个对角元互为相反数，非对角元等于第一个对角元乘以 $-i$，所以 $(A+iB)^2=0$。曲率非零处，这个算符非零且二次幂为零，对应彼得罗夫 $N$ 型，亦即书中所称的简并Ⅱ型。若 $\sigma=\mu=0$，该点的线性曲率为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Calculating $R_{iklm}$ for (92.4) in the linear approximation in the $h_{ik}$ , we find the following nonzero components:

$$
\begin{array}{r l} - R _ {0 2 0 2} & = R _ {0 3 0 3} = - R _ {1 2 1 2} = R _ {0 2 1 2} = R _ {0 3 3 1} = R _ {3 1 3 1} = \sigma , \\ R _ {0 2 0 3} & = - R _ {1 2 3 1} = - R _ {0 3 1 2} = R _ {0 2 3 1} = \mu , \end{array}
$$

where we use the notation

$$
\sigma = - \frac {1}{2} \ddot {h} _ {3 3} = \frac {1}{2} \ddot {h} _ {2 2}, \quad \mu = - \frac {1}{2} \ddot {h} _ {2 3}.
$$

In terms of the three-dimensional tensors $A_{\alpha \beta}$ and $B_{\alpha \beta}$ introduced in problem 3 of § 92, we have:

$$
A _ {\alpha \beta} = \left( \begin{array}{c c c} 0 & 0 & 0 \\ 0 & - \sigma & \mu \\ 0 & \mu & \sigma \end{array} \right), \qquad B _ {\alpha \beta} = \left( \begin{array}{c c c} 0 & 0 & 0 \\ 0 & \mu & \sigma \\ 0 & \sigma & - \mu \end{array} \right).
$$

By a suitable rotation of the $x^{2}$ , $x^{3}$ axes, we can make one of the quantities $\sigma$ or $\mu$ vanish (at a given point of four-space); if we make $\sigma$ vanish in this way, we reduce the curvature tensor to the degenerate Petrov type II (type N).

[Source: The Classical Theory of Fields, §102, Problem 1, English PDF pp. 325–326.]

---
