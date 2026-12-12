## 题面

> [英文第 2 卷 · §92 · 第 3 题 · 原书 PDF 第 276 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s92-problems.tex)

讨论四维时空中里奇张量满足 $R_{ik}=0$ 时，曲率张量可能具有哪些标准型。

## 解答

### 解题思路

在所考察的点选取局部正交标架，把曲率的两对反对称指标看成两个双向量指标。真空条件使全部曲率分量可由一个复对称无迹三阶矩阵表示，因此只需研究这个矩阵在复正交变换下的特征值、特征向量和若尔当块。

### 将曲率写成复对称矩阵

取 $g_{ik}=\operatorname{diag}(1,-1,-1,-1)$，空间指标取 $1,2,3$，令 $e_{123}=1$。定义

$$
A_{\alpha\beta}=R_{0\alpha0\beta},\qquad
B_{\alpha\beta}=\frac12 e_{\alpha\gamma\delta}R_{0\beta\gamma\delta},\qquad
C_{\alpha\beta}=\frac14e_{\alpha\gamma\delta}e_{\beta\lambda\mu}
R_{\gamma\delta\lambda\mu}.
$$

由曲率张量交换两对指标的对称性，$A,C$ 都是对称矩阵。第一比安基恒等式给出

$$
\operatorname{tr}B=R_{0123}+R_{0231}+R_{0312}=0.
$$

按上述定义，$B_{12}=R_{0223}$、$B_{13}=R_{0323}$。英文材料举例中的 $R_{0131}$ 和 $R_{0112}$ 分别对应 $B_{21}$ 和 $B_{31}$。

反解空间曲率分量，得到

$$
R_{0\beta\gamma\delta}=e_{\rho\gamma\delta}B_{\rho\beta},
\qquad
R_{\alpha\beta\gamma\delta}
=e_{\rho\alpha\beta}e_{\sigma\gamma\delta}C_{\rho\sigma}.
$$

代入 $R_{km}=g^{il}R_{iklm}$，可得

$$
R_{00}=-\operatorname{tr}A,\qquad
R_{0\beta}=\sum_{\rho,\alpha}e_{\rho\alpha\beta}B_{\rho\alpha},\qquad
R_{\alpha\beta}
=A_{\alpha\beta}+C_{\alpha\beta}
-\delta_{\alpha\beta}\operatorname{tr}C.
$$

因此 $R_{00}=0$ 要求 $\operatorname{tr}A=0$，$R_{0\beta}=0$ 要求 $B$ 对称。对 $R_{\alpha\beta}=0$ 取迹，得到 $\operatorname{tr}C=0$，于是 $C=-A$。全部曲率分量由下式确定

$$
D=A+iB,\qquad D^T=D,\qquad \operatorname{tr}D=0.
$$

洛伦兹变换作用在双向量上。将双向量的时间—空间分量和经 $e_{\alpha\beta\gamma}$ 对偶化的纯空间分量合并成复三维向量后，空间转动由实反对称生成元表示，推动由纯虚反对称生成元表示。两者生成复正交群 $SO(3,\mathbb C)$，相应地 $D$ 按 $D\mapsto QDQ^T$ 变换，其中 $Q^TQ=1$。这里保存的是复双线性内积 $u\cdot v=u^Tv$，因此非零向量可以满足 $u\cdot u=0$。

### 各种标准型

设 $Du=\lambda u$、$Dv=\nu v$。由 $D^T=D$ 可知

$$
(\lambda-\nu)u\cdot v=0.
$$

不同特征值的特征空间彼此正交。三个特征值按代数重数计，满足 $\lambda_1+\lambda_2+\lambda_3=0$。

**I 型、D 型和 O 型。** 若有三个线性无关的特征向量，整个空间是各特征空间的正交直和。每个特征空间上的内积均非退化，否则其中与本空间正交的向量也会与整个空间正交。因此可以在每个特征空间内选取复正交归一基，使

$$
D=\operatorname{diag}(\lambda_1,\lambda_2,-\lambda_1-\lambda_2).
$$

$A$ 和 $B$ 分别是这个对角矩阵的实部和虚部。三个特征值互异时是 I 型，一般有四个独立的实参数。两个特征值相等且矩阵仍可对角化时是 D 型。若三个特征值都相等，则由无迹性可知 $D=0$，为 O 型。重根的特征空间中可以有零模向量，上述结论只要求能在其中选出正交归一基。

**II 型和 N 型。** 若只有两个线性无关的特征向量，若尔当块的大小为 $2$ 和 $1$。设二阶块的特征值为 $\lambda$，则另一特征值为 $-2\lambda$。若 $u=(D-\lambda)v$ 是二阶块的特征向量，由 $(D-\lambda)u=0$ 得

$$
u\cdot u=v\cdot(D-\lambda)u=0.
$$

当 $\lambda\ne0$ 时，单根的特征向量可归一并取作第三轴，$u$ 在前两轴张成的平面内可取为 $(1,i,0)^T$。在这个平面内代入 $Du=\lambda u$，得到

$$
D=
\begin{pmatrix}
\lambda-i\mu & \mu & 0\\
\mu & \lambda+i\mu & 0\\
0&0&-2\lambda
\end{pmatrix},
\qquad \mu\ne0.
$$

平面内的非对角部分正比于 $uu^T$。复正交变换可以把 $u$ 乘以任意非零复数，同时将与 $u$ 配对的零模基向量乘以其倒数。因此可把 $\mu$ 归一为任意指定的非零实数，剩下的连续参数是 $\operatorname{Re}\lambda$ 和 $\operatorname{Im}\lambda$。这是 II 型。当 $\lambda=0$ 时，$D$ 是秩一对称矩阵，满足 $D^2=0$，因而也是某个零模向量的外积的倍数。它可写成同一个矩阵的 $\lambda=0$ 情形，称为 N 型。

**III 型。** 若只有一个线性无关的特征向量，矩阵有一个三阶若尔当块。三个特征值相等，故全为零，且 $D^3=0$、$D^2\ne0$。取零模特征向量 $u$，补成基 $u,v,w$，使 $u\cdot v=1$、$w\cdot w=1$，其余内积为零。由 $Du=0$、对称性及无迹性可得

$$
Dw=a u,\qquad Dv=b u+a w.
$$

这里 $a\ne0$，因为 $D^2v=a^2u$。在保持内积不变的基变换

$$
w'=w+s u,\qquad v'=v-s w-\frac{s^2}{2}u
$$

下，$Dv'=(b-2sa)u+a w'$，故取 $s=b/(2a)$ 即可去掉 $b$ 项。再取 $u=(1,i,0)^T$、$w'=(0,0,1)^T$，并调节零模基向量的尺度，得到

$$
D=
\begin{pmatrix}
0&0&\mu\\
0&0&i\mu\\
\mu&i\mu&0
\end{pmatrix},
\qquad \mu\ \text{可取为任意指定的非零实数}.
$$

矩阵的实部和虚部分别给出 $A$ 和 $B$。III 型和 N 型的曲率均可非零，但仅用该点曲率构成的正次数标量多项式全部为零。可直接用上述标准型看出这一点。复正交变换可连续缩小零模向量，使这些标准型趋于零，而标量多项式在变换中保持原值。两型仍可用 $D^2\ne0$ 和 $D^2=0$ 区分。

### 特征值与曲率标量

取与标准型直接对应的两个复标量

$$
J_1=\frac13\operatorname{tr}D^2,\qquad
J_2=-\frac16\operatorname{tr}D^3.
$$

利用三个特征值之和为零，得到

$$
J_1=\frac{\lambda_1^2+\lambda_2^2+\lambda_3^2}{3},
\qquad
J_2=-\frac12\lambda_1\lambda_2\lambda_3
=\frac12\lambda_1\lambda_2(\lambda_1+\lambda_2).
$$

所以特征值可由三次方程求出

$$
z^3-\frac32J_1z+2J_2=0.
$$

对于 II 型，代入 $(\lambda,\lambda,-2\lambda)$ 得 $J_1=2\lambda^2$、$J_2=\lambda^3$，因此 $J_1^3=8J_2^2$。英文材料先给出了带 $1/3$ 的平方和，随后在 II 型中写成 $I_1=\lambda^2$，漏掉了因子 $2$。D 型也有重根，区分 D 型和 II 型还需判断矩阵能否对角化。

英文材料中含对偶的两个缩并式也要统一符号。以 $E_{0123}=-1$ 及 ${}^\star R_{iklm}=\tfrac12 E_{ikpr}R^{pr}{}_{lm}$ 为约定，在独立指标对 $(01,02,03,23,31,12)$ 上，曲率矩阵乘上指标对的度规后为

$$
K=\begin{pmatrix}-A&B\\-B&-A\end{pmatrix}.
$$

把实六维列向量写成复三维向量后，$K$ 表示 $-D$，左对偶表示乘以 $i$。二次和三次全缩并分别是相应六维矩阵迹的 $4$ 倍和 $8$ 倍，因为每对反对称指标都有两种排列。由此得到

$$
\begin{aligned}
J_1&=\frac1{48}\left(R_{iklm}R^{iklm}
-iR_{iklm}{}^\star R^{iklm}\right),\\
J_2&=\frac1{96}\left(R_{iklm}R^{lmpr}R_{pr}{}^{ik}
-iR_{iklm}R^{lmpr}{}^\star R_{pr}{}^{ik}\right).
\end{aligned}
$$

在这个取向下，英文材料三次缩并中的加号给出 $\overline{J_2}$。若反转取向，两个对偶项同时变号。因此要用同一个 $D=A+iB$ 的特征值表示两式，必须一致地处理两个对偶项。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We shall assume that the metric at the given point in four-dimensional space has been brought to galilean form. We write the set of twenty independent components of the tensor $R_{iklm}$ as a collection of three three-dimensional tensors defined as follows:

$$
A _ {\alpha \beta} = R _ {0 \alpha 0 \beta}, \quad C _ {\alpha \beta} = \frac {1}{4} e _ {\alpha \gamma \delta} e _ {\beta \lambda \mu} R _ {\gamma \delta \lambda \mu}, \quad B _ {\alpha \beta} = \frac {1}{2} e _ {\alpha \gamma \delta} R _ {0 \beta \gamma \delta}\tag{1}
$$

$(e_{\alpha\beta\gamma}$ is the unit antisymmetric tensor; since the three-dimensional metric is cartesian, there is no need to deal with the difference between upper and lower indices in the summation). The tensors $A_{\alpha\beta}$ and $C_{\alpha\beta}$ are symmetric by definition; the tensor $B_{\alpha\beta}$ is asymmetric, while its trace is zero because of (92.16). According to the definitions (1) we have, for example,

$$
B _ {1 1} = R _ {0 1 2 3}, \quad B _ {1 2} = R _ {0 1 3 1}, \quad B _ {1 3} = R _ {0 1 1 2}, \quad C _ {1 1} = R _ {2 3 2 3}, \dots
$$

It is easy to see that the conditions $R_{km} = g^{ll}R_{tklm} = 0$ are equivalent to the following relations between the components of the tensors (1):

$$
A _ {\alpha \alpha} = 0, \quad B _ {\alpha \beta} = B _ {\beta \alpha}, \quad A _ {\alpha \beta} = - C _ {\alpha \beta}.\tag{2}
$$

We also introduce the symmetric complex tensor

$$
D _ {\alpha \beta} = \frac {1}{2} (A _ {\alpha \beta} + 2 i B _ {\alpha \beta} - C _ {\alpha \beta}) = A _ {\alpha \beta} + i B _ {\alpha \beta}.\tag{3}
$$

This combining of the two real three-dimensional tensors $A_{\alpha \beta}$ and $B_{\alpha \beta}$ into one complex tensor corresponds precisely to the combination (in § 25) of the two vectors $\mathbf{E}$ and $\mathbf{H}$ into the complex vector $\mathbf{F}$ , while the resulting relation between $D_{\alpha \beta}$ and the four-tensor $R_{iklm}$ corresponds to the relation between $\mathbf{F}$ and the four-tensor $F_{ik}$ . It then follows that four-dimensional transformations of the tensor $R_{iklm}$ are equivalent to three-dimensional complex rotations carried out on the tensor $D_{\alpha \beta}$ .

With respect to these rotations one can define eigenvalues $\lambda = \lambda' + i\lambda''$ and eigenvectors $n_{\alpha}$ (complex, in general) as solutions of the system of equations

$$
D _ {\alpha \beta} n _ {\beta} = \lambda n _ {\alpha}.\tag{4}
$$

The quantities $\lambda$ are the invariants of the curvature tensor. Since the trace $D_{\alpha \alpha} = 0$ , the sum of the roots of equation (4) is zero:

$$
\lambda^ {(1)} + \lambda^ {(2)} + \lambda^ {(3)} = 0.
$$

Depending on the number of independent eigenvectors $n_{\alpha}$ , we arrive at the following classification of possible cases of reduction of the curvature tensor to the canonical Petrov types I-III.

(I) There are three independent eigenvectors. Then their squares $n_{\alpha}n^{\alpha}$ are different from zero and by a suitable rotation we can bring the tensor $D_{\alpha \beta}$ , and with it $A_{\alpha \beta}$ and $B_{\alpha \beta}$ , to diagonal form:

$$
A _ {\alpha \beta} = \left( \begin{array}{c c c} \lambda^ {(1) ^ {\prime}} & 0 & 0 \\ 0 & \lambda^ {(2) ^ {\prime}} & 0 \\ 0 & 0 & - \lambda^ {(1) ^ {\prime}} - \lambda^ {(2) ^ {\prime}} \end{array} \right), \quad B _ {\alpha \beta} = \left( \begin{array}{c c c} \lambda^ {(1) ^ {\prime \prime}} & 0 & 0 \\ 0 & \lambda^ {(2) ^ {\prime \prime}} & 0 \\ 0 & 0 & - \lambda^ {(1) ^ {\prime \prime}} - \lambda^ {(2) ^ {\prime \prime}} \end{array} \right) \quad .\tag{I}
$$

In this case the curvature tensor has four independent invariants.†

The complex invariants $\lambda^{(1)},\lambda^{(2)}$ are expressed algebraically in terms of the complex scalars

$$
\begin{array}{l} I _ {1} = \frac {1}{4 8} (R _ {i k l m} R ^ {i k l m} - i R _ {i k l m} \stackrel {*} {R} ^ {i k l m}), \\ I _ {2} = \frac {1}{9 6} (R _ {i k l m} R ^ {l m p r} R _ {p r} ^ {i k} + i R _ {i k l m} R ^ {l m p r} \stackrel {*} {R} _ {p r} ^ {i k}), \end{array}
$$

where the asterisk over a symbol denotes the dual tensor:

$$
\stackrel {*} {R} _ {i k l m} = \frac {1}{2} E _ {i k p r} R ^ {p r} _ {l m}.
$$

Calculating $I_{1}$ and $I_{2}$ using (I), we obtain:

$$
I _ {1} = \frac {1}{3} (\lambda^ {(1) 2} + \lambda^ {(2) 2} + \lambda^ {(3) 2}), \quad I _ {2} = \frac {1}{2} \lambda^ {(1)} \lambda^ {(2)} (\lambda^ {(1)} + \lambda^ {(2)}).\tag{5}
$$

These formulas enable us to calculate $\lambda^{(1)}$ , $\lambda^{(2)}$ starting from the values of $R_{iklm}$ in any reference system.

(II) There are two independent eigenvectors. The square of one of them is then equal to zero, so that it cannot be chosen as the direction of one of the coordinate axes. One can, however, take it to lie in the $x^{1}$ , $x^{2}$ plane; then $n_{2}=in_{1}$ , $n_{3}=0$ . The corresponding equations (4) give:

$$
D _ {1 1} + i D _ {1 2} = \lambda , \quad D _ {2 2} - i D _ {1 2} = \lambda ,
$$

so that

$$
D _ {1 1} = \lambda - i \mu , \quad D _ {2 2} = \lambda + i \mu , \quad D _ {1 2} = \mu .
$$

The complex quantity $\lambda = \lambda' + i\lambda''$ is a scalar and cannot be changed. But the quantity $\mu$ can be given any nonzero value by a suitable complex rotation; we can therefore, without loss of generality, assume it to be real. As a result we get the following canonical type for the real tensors $A_{\alpha \beta}$ and $B_{\alpha \beta}$ :

$$
A _ {\alpha \beta} = \left( \begin{array}{c c c} \lambda^ {\prime} & \mu & 0 \\ \mu & \lambda^ {\prime} & 0 \\ 0 & 0 & - 2 \lambda^ {\prime} \end{array} \right), \quad B _ {\alpha \beta} = \left( \begin{array}{c c c} \lambda^ {\prime \prime} - \mu & 0 & 0 \\ 0 & \lambda^ {\prime \prime} + \mu & 0 \\ 0 & 0 & - 2 \lambda^ {\prime \prime} \end{array} \right).\tag{II}
$$

In this case there are just two invariants $\lambda'$ and $\lambda''$ . Then, in accordance with (5), $I_1 = \lambda^2$ , $I_2 = \lambda^3$ , so that $I_1^3 = I_2^2$ .

(III) There is just one eigenvector, and its square is zero. All the eigenvalues $\lambda$ are then identical and consequently equal to zero. The solutions of equations (4) can be brought to the form $D_{11} = D_{22} = D_{12} = 0$ , $D_{13} = \mu$ , $D_{23} = i\mu$ , so that

$$
A _ {\alpha \beta} = \left( \begin{array}{c c c} 0 & 0 & \mu \\ 0 & 0 & 0 \\ \mu & 0 & 0 \end{array} \right), \quad B _ {\alpha \beta} = \left( \begin{array}{c c c} 0 & 0 & 0 \\ 0 & 0 & \mu \\ 0 & \mu & 0 \end{array} \right).\tag{III}
$$

In this case the curvature tensor has no invariants at all and we have a peculiar situation: the four-space is curved, but there are no invariants which could be used as a measure of its curvature. (The same situation occurs in the degenerate case (II) when $\lambda' = \lambda'' = 0$ ; this case is called type N.)

† The degenerate case when $\lambda^{(1)'} = \lambda^{(2)'}$ , $\lambda^{(1)''} = \lambda^{(2)''}$ is called Type D in the literature.

[Source: The Classical Theory of Fields, §92, Problem 3, English PDF pp. 276–277.]

---
