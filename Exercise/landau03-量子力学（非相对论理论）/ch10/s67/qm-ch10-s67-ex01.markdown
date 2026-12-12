## 题面

> [中文第 3 卷 · §67 · 第 1 题 · 原书 PDF 第 248 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s67-problems.tex) / [英文第 3 卷 · §67 · 第 1 题 · 原书 PDF 第 269 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s67-problems.tex)

求三个等效 $p$ 电子组成的系统中，各个可能态的轨道波函数。三个电子属于同一 $p$ 亚层，具有共同的径向波函数。

## 解答

### 解题思路

先在固定自旋投影的分量中用泡利原理限制三个电子可占据的 $m$ 值，由此找出最大 $M_L$ 的轨道函数。同一个 $M_L$ 可能同时出现在不同的谱项中，此时用 $\hat L_+\Phi=0$ 选出 $L=M_L$ 的最高投影态，再用 $\hat L_-$ 生成同一谱项的其余轨道函数。

### 轨道基底与 ${}^{4}S$ 态

记 $\psi_m(i)$ 为第 $i$ 个电子归一化的单电子 $p$ 轨道，$m=-1,0,1$。以下角动量算符用 $\hbar$ 为单位，单电子轨道的相位约定为

$$
\hat l_+\psi_{-1}=\sqrt2\,\psi_0,\qquad
\hat l_+\psi_0=\sqrt2\,\psi_1,\qquad
\hat l_+\psi_1=0.
$$

对四重态，取 $M_S=\frac32$，三个电子的自旋都向上，轨道函数须完全反对称。三个 $m$ 各占一次，唯一的归一化轨道函数为

$$
\Phi({}^{4}S,0)=\frac{1}{\sqrt6}
\begin{vmatrix}
\psi_{-1}(1)&\psi_0(1)&\psi_1(1)\\
\psi_{-1}(2)&\psi_0(2)&\psi_1(2)\\
\psi_{-1}(3)&\psi_0(3)&\psi_1(3)
\end{vmatrix}.
$$

该全反对称轨道空间只有一维，故 $L=0$。自旋降算符只改变自旋部分，四重态的各个 $M_S$ 共享这个轨道函数。

### ${}^{2}D$ 与 ${}^{2}P$ 的最高投影态

在 $M_S=\frac12$ 的子空间中，取自旋排列 $\downarrow_1\uparrow_2\uparrow_3$ 的分量来表示轨道函数。第 $2、3$ 个电子自旋相同，轨道函数对这两个电子必须反对称。定义归一化基底

$$
T_{m;a,b}=
\frac{\psi_m(1)}{\sqrt2}
\bigl[\psi_a(2)\psi_b(3)-\psi_b(2)\psi_a(3)\bigr],
\qquad a<b.
$$

基底函数的总轨道投影为 $M_L=m+a+b$。若要写出完整的反对称自旋—轨道波函数，对 $\Phi(1,2,3)\lvert\downarrow_1\uparrow_2\uparrow_3\rangle$ 同时循环置换三个电子的空间和自旋标签，将三个分量相加并乘以 $1/\sqrt3$。三个自旋排列彼此正交，所以归一化的 $\Phi$ 给出归一化的完整波函数。

最大可能投影为 $M_L=2$，唯一的基底函数是

$$
\Phi({}^{2}D,2)=T_{1;0,1}
=\frac{\psi_1(1)}{\sqrt2}
\bigl[\psi_0(2)\psi_1(3)-\psi_1(2)\psi_0(3)\bigr].
$$

由于 $M_L=3$ 的子空间为空，这个态满足 $\hat L_+\Phi=0$，所以 $L=2$。而唯一的 $S=\frac32$ 谱项有 $L=0$，故此处 $S=\frac12$。

在 $M_L=1$ 子空间，两个基底函数分别为 $T_{1;-1,1}$ 和 $T_{0;0,1}$。令 $\Phi=c\,T_{1;-1,1}+d\,T_{0;0,1}$。总升算符 $\hat L_+=\sum_i\hat l_+^{(i)}$ 给出

$$
\hat L_+T_{1;-1,1}=\sqrt2\,T_{1;0,1},
\qquad
\hat L_+T_{0;0,1}=\sqrt2\,T_{1;0,1}.
$$

第二式中，对同自旋电子的 $\psi_0$ 升阶会使反对称括号中的两项互相抵消，因此只剩电子 $1$ 的升阶贡献。要求 $\hat L_+\Phi=0$，便有 $c+d=0$。结合归一化，得到 $L=1$ 的最高投影态

$$
\Phi({}^{2}P,1)=\frac{T_{1;-1,1}-T_{0;0,1}}{\sqrt2}.
$$

若把第二个反对称括号按 $m=1,0$ 的顺序写，并去掉基底定义中的 $1/\sqrt2$，则两个未归一化函数的系数同为 $1/2$。

### 其余轨道投影与谱项计数

逐次应用归一化的降阶关系

$$
\Phi({}^{2S+1}L,M_L-1)=
\frac{\hat L_-\,\Phi({}^{2S+1}L,M_L)}
{\sqrt{(L+M_L)(L-M_L+1)}},
\qquad
\hat L_-=\sum_i\hat l_-^{(i)},
$$

其中 $\hat l_-\psi_1=\sqrt2\,\psi_0$、$\hat l_-\psi_0=\sqrt2\,\psi_{-1}$、$\hat l_-\psi_{-1}=0$。例如，对 $T_{1;0,1}$ 降阶时，电子 $1$ 的贡献为 $\sqrt2\,T_{0;0,1}$，同自旋电子对的贡献为 $\sqrt2\,T_{1;-1,1}$。除以 $2$，即得 ${}^{2}D$ 的 $M_L=1$ 函数。全部较低投影为

| 谱项 | $M_L$ | 归一化轨道函数 $\Phi$ |
|---|---:|---|
| ${}^{2}D$ | $1$ | $(T_{0;0,1}+T_{1;-1,1})/\sqrt2$ |
| ${}^{2}D$ | $0$ | $(T_{-1;0,1}+2T_{0;-1,1}+T_{1;-1,0})/\sqrt6$ |
| ${}^{2}D$ | $-1$ | $(T_{-1;-1,1}+T_{0;-1,0})/\sqrt2$ |
| ${}^{2}D$ | $-2$ | $T_{-1;-1,0}$ |
| ${}^{2}P$ | $0$ | $(T_{1;-1,0}-T_{-1;0,1})/\sqrt2$ |
| ${}^{2}P$ | $-1$ | $(T_{0;-1,0}-T_{-1;-1,1})/\sqrt2$ |

同一 $p$ 亚层共有六个单电子自旋轨道，三个等效电子的态空间维数为 $\binom63=20$。${}^{4}S$、${}^{2}D$ 和 ${}^{2}P$ 分别有 $4$、$10$ 和 $6$ 个态，合计 $20$，所以谱项已经列全。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the states $^{4}S$ the spin projections $\sigma$ of all the electrons are the same, and the values of $m$ are therefore different. The wave function is given by a determinant of the form (61.5) composed of the functions $\psi_0, \psi_1, \psi_{-1}$ (where the suffix shows the value of $m$ ).

For the $^2D$ term we consider the state with the maximum possible value $M_L = 2$ . Two of the components $m$ will be 1 and the other 0. Let electrons 2 and 3 have $\sigma = +\frac{1}{2}$ and electron 1 have $\sigma = -\frac{1}{2}$ (corresponding to total spin $S = \frac{1}{2}$ ). The orbital wave function having the required symmetry is

$$
\psi = \frac {1}{\sqrt {2}} \phi_ {1} (1) [ \phi_ {0} (2) \phi_ {1} (3) - \phi_ {0} (3) \phi_ {1} (2) ],
$$

the argument of each function $\psi$ being the number of the electron to which it refers.

For the $^{2}P$ term we consider the state with $M_{L}=1$ and the same values of the electron spin components as previously. This state can be obtained with two different sets of values of m, so that the orbital wave function is given by the linear combination

$$
\begin{array}{r} \psi = a \psi_ {- 1 1 1} + b \psi_ {1 0 0}, \\ \psi_ {- 1 1 1} = \psi_ {1} (1) [ \psi_ {- 1} (2) \psi_ {1} (3) - \psi_ {- 1} (3) \psi_ {1} (2) ], \\ \psi_ {1 0 0} = \psi_ {0} (1) [ \psi_ {1} (2) \psi_ {0} (3) - \psi_ {1} (3) \psi_ {0} (2) ]. \end{array}
$$

To determine the coefficients, we use the relation

$$
\hat {L} _ {+} \psi = (\hat {l} _ {+} ^ {(1)} + \hat {l} _ {+} ^ {(2)} + \hat {l} _ {+} ^ {(3)}) \psi = 0,
$$

which must be satisfied by the wave function with $M_L = L$ (see (27.8)). Using the matrix elements (27.12), we find that

$$
l _ {+} \psi_ {1} = 0, l _ {+} \psi_ {- 1} = \sqrt {2} \psi_ {0}, l _ {+} \psi_ {0} = \sqrt {2} \psi_ {1},
$$

and so

$$
\hat {L} _ {+} \psi = \backslash 2 (a - b) \psi_ {0 1 1} = 0.
$$

Hence $a - b = 0$ , and using also the normalization condition, we have $a = b = \frac{1}{2}$

The wave functions of states with $M_{L} < L$ are obtained from those found above by applying to them the operator $L_{-}$ .

[Source: Quantum Mechanics, §67, Problem 1, English PDF pp. 269–270.]

---
