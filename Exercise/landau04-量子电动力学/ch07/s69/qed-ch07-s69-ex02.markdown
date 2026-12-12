## 题面

> [中文第 4 卷 · §69 · 第 2 题 · 原书 PDF 第 290 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s69-problems.tex) / [英文第 4 卷 · §69 · 第 2 题 · 原书 PDF 第 287 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s69-problems.tex)

在非相对论近似下，系统的总角动量 $\mathbf J$ 由总自旋 $\mathbf S$ 和轨道角动量 $\mathbf L$ 相加得到。求二粒子系统的态 $|JLSM\rangle$ 与螺旋性态 $|JM\lambda_1\lambda_2\rangle$ 之间的变换关系。

## 解答

### 解题思路

先把 $LS$ 耦合态展开为两个粒子沿固定轴的自旋态与轨道角动量态，再把自旋投影转到相对动量方向。克莱布希–高登系数可以将这些旋转矩阵耦合成一个总角动量为 $J$ 的旋转矩阵，剩下的因子就是基底变换系数。

### 将两个自旋投影转到同一动量轴

在质心系中，粒子 1、2 的动量方向分别为 $\mathbf n$ 和 $-\mathbf n$。设其自旋量子数为 $s_1,s_2$，沿固定 $z$ 轴的投影为 $\sigma_1,\sigma_2$。记克莱布希–高登系数为 $C^{jm}_{j_1m_1\,j_2m_2}$。省略两种基底共同的径向动量标签，$LS$ 耦合波函数为

$$
\psi_{JLSM}=
\sum_{\sigma_1,\sigma_2,M_L,M_S}
Y_{LM_L}(\mathbf n)\,
C^{SM_S}_{s_1\sigma_1\,s_2\sigma_2}
C^{JM}_{LM_L\,SM_S}\,
\psi_{s_1\sigma_1}\psi_{s_2\sigma_2}.
$$

记 $D^{(j)}_{m'm}(\mathbf n)$ 为将固定轴投影转写为沿 $\mathbf n$ 的投影时所用的旋转矩阵，采用题中相位约定。将两个自旋都沿 $\mathbf n$ 展开，

$$
\begin{aligned}
\psi_{s_1\sigma_1}
&=\sum_{\lambda_1}D^{(s_1)}_{\lambda_1\sigma_1}(\mathbf n)
\,\psi^{(1)}_{\mathbf n,\lambda_1},\\
\psi_{s_2\sigma_2}
&=\sum_{\lambda_2}D^{(s_2)}_{-\lambda_2,\sigma_2}(\mathbf n)
\,\psi^{(2)}_{\mathbf n,-\lambda_2}.
\end{aligned}
$$

粒子 2 的螺旋性 $\lambda_2$ 是沿其自身动量 $-\mathbf n$ 的投影，因此在共同轴 $\mathbf n$ 上的投影为 $-\lambda_2$。定义 $\Lambda=\lambda_1-\lambda_2$，对两个自旋旋转矩阵作角动量耦合，得到

$$
\sum_{\sigma_1,\sigma_2}
C^{SM_S}_{s_1\sigma_1\,s_2\sigma_2}
D^{(s_1)}_{\lambda_1\sigma_1}D^{(s_2)}_{-\lambda_2,\sigma_2}
=
C^{S\Lambda}_{s_1\lambda_1\,s_2,-\lambda_2}
D^{(S)}_{\Lambda M_S}.
$$

### 耦合轨道角动量并读出变换系数

在题中所用的轨道相位约定下，球谐函数为

$$
Y_{LM_L}(\mathbf n)=
i^L\sqrt{\frac{2L+1}{4\pi}}D^{(L)}_{0M_L}(\mathbf n).
$$

再将轨道与总自旋的旋转矩阵耦合，

$$
\sum_{M_L,M_S}C^{JM}_{LM_L\,SM_S}
D^{(L)}_{0M_L}D^{(S)}_{\Lambda M_S}
=C^{J\Lambda}_{L0\,S\Lambda}D^{(J)}_{\Lambda M}.
$$

这里两次耦合都利用了同一条角动量恒等式。先对两个未耦合的态作共同旋转、再投影到指定的耦合角动量，等价于先耦合、再用该角动量的旋转矩阵。用归一化的螺旋性角动量波函数

$$
\psi_{JM\lambda_1\lambda_2}
=\sqrt{\frac{2J+1}{4\pi}}\,
D^{(J)}_{\Lambda M}(\mathbf n)
\psi^{(1)}_{\mathbf n,\lambda_1}\psi^{(2)}_{\mathbf n,-\lambda_2},
$$

便得到展开式

$$
\boxed{
|JLSM\rangle=\sum_{\lambda_1,\lambda_2}
|JM\lambda_1\lambda_2\rangle
\langle JM\lambda_1\lambda_2|JLSM\rangle
}
$$

以及重叠系数

$$
\boxed{
\langle JM\lambda_1\lambda_2|JLSM\rangle
=i^L\sqrt{\frac{2L+1}{2J+1}}\,
C^{S\Lambda}_{s_1\lambda_1\,s_2,-\lambda_2}\,
C^{J\Lambda}_{L0\,S\Lambda}.
}
$$

系数与固定轴投影 $M$ 无关。两个克莱布希–高登系数分别保证 $|\Lambda|\le S$、$|\Lambda|\le J$，并施加各自的角动量三角条件。

将两个系数改写成 $3j$ 符号时，相位的乘积为 $i^L(-1)^{s_1-s_2+L-S+2\Lambda}$。因为 $S-\Lambda$ 为整数，该相位等于 $(-i)^L(-1)^{s_1-s_2+S}$，所以也可写成

$$
\begin{aligned}
\langle JM\lambda_1\lambda_2|JLSM\rangle
={}&(-i)^L(-1)^{s_1-s_2+S}\sqrt{(2L+1)(2S+1)}\\
&\times
\begin{pmatrix}
s_1&s_2&S\\
\lambda_1&-\lambda_2&-\Lambda
\end{pmatrix}
\begin{pmatrix}
L&S&J\\
0&\Lambda&-\Lambda
\end{pmatrix}.
\end{aligned}
$$

### 逆变换

两套态在固定 $J,M$ 的空间中都是完备的正交归一基底。逆变换取重叠矩阵的厄米共轭，

$$
|JM\lambda_1\lambda_2\rangle
=\sum_{L,S}|JLSM\rangle
\langle JM\lambda_1\lambda_2|JLSM\rangle^*.
$$

若改用省去轨道相位 $i^L$ 的球谐函数约定，正变换系数中的 $i^L$ 也随之省去，逆变换仍取相同约定下系数的复共轭。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to the rule for constructing wave functions when adding angular momenta, we have

$$
\psi_ {J L S M} = \Sigma \{\psi_ {s _ {1} \sigma_ {1}} \psi_ {s _ {2} \sigma_ {2}} \langle \sigma_ {1} \sigma_ {2} | S M _ {S} \rangle \} \psi_ {L M _ {L}} \langle M _ {L} M _ {S} | J M \rangle ,\tag{1}
$$

where $\psi_{s\sigma}$ are the eigenfunctions of the spin s with component $\sigma$ along a fixed z-axis, $\psi_{LM_{L}}$ those of the orbital angular momentum L with component $M_{L}$ ; the expression in the braces corresponds to the addition of $s_{1}$ and $s_{2}$ to give S, after which S is added to L to give J; the summation is over all m-type indices. Let all functions be expressed in the momentum representation, as functions of the direction n of the momentum $p \equiv p_{1}$ , and let the functions $\psi_{s\sigma}$ be expressed in terms of the functions $\psi_{n\lambda}$ of the helicity states by means of QM, (58.7):

$$
\psi_ {s _ {1} \sigma_ {1}} = \sum_ {\lambda_ {1}} D _ {\lambda_ {1} \sigma_ {1}} ^ {(s _ {1})} (\mathbf {n}) \psi_ {\mathbf {n} \lambda_ {1}},
$$

$$
\psi_ {s _ {2} \sigma_ {2}} = \sum_ {\lambda_ {2}} D _ {- \lambda_ {2} \sigma_ {2}} ^ {(s _ {2})} (\mathbf {n}) \psi_ {\mathbf {n}, - \lambda_ {2}}.
$$

For the function $\psi_{LM_L}$ , we have

$$
\begin{array}{l} \psi_ {L M _ {L}} = Y _ {L M _ {L}} (\mathbf {n}) \\ = i ^ {L} \sqrt {\frac {2 L + 1}{4 \pi}} D _ {0 M _ {L}} ^ {(L)} (\mathbf {n}), \end{array}
$$

using QM (58.25) and the definition (16.5). Substituting these functions in equation (1), and twice using the expansion QM, (110.1), together with the orthogonality of the Clebsch–Gordan coefficients (QM, (106.13)), we obtain the expansion

$$
\psi_ {J L S M} = \sum_ {\lambda_ {1}, \lambda_ {2}} \psi_ {J M \lambda_ {1} \lambda_ {2}} \langle J M \lambda_ {1} \lambda_ {2} | J L S M \rangle ,\tag{2}
$$

where

$$
\psi_ {J M \lambda_ {1} \lambda_ {2}} = \psi_ {\mathbf {n} \lambda_ {1}} \psi_ {\mathbf {n}, - \lambda_ {2}} D _ {\Lambda M} ^ {(J)} (\mathbf {n}) \sqrt {\frac {2 J + 1}{4 \pi}}, \quad \Lambda = \lambda_ {1} - \lambda_ {2},
$$

and the coefficients are

$$
\langle J M \lambda_ {1} \lambda_ {2} | J L S M \rangle = (- i) ^ {L} (- 1) ^ {s _ {1} - s _ {2} + S} \sqrt {[ (2 L + 1) (2 S + 1) ]} \left( \begin{array}{c c c} s _ {1} & s _ {2} & S \\ \lambda_ {1} & - \lambda_ {2} & - \Lambda \end{array} \right) \left( \begin{array}{c c c} L & S & J \\ 0 & \Lambda & - \Lambda \end{array} \right).\tag{3}
$$

Since the transformation (2) is unitary, we have

$$
\langle J L S M | J M \lambda_ {1} \lambda_ {2} \rangle = \langle J M \lambda_ {1} \lambda_ {2} | J L S M \rangle^ {*}.
$$

---
