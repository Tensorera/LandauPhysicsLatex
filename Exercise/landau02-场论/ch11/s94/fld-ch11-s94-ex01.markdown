## 题面

> [中文第 2 卷 · §94 · 第 1 题 · 原书 PDF 第 318 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s94-problems.tex) / [英文第 2 卷 · §94 · 第 1 题 · 原书 PDF 第 283 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s94-problems.tex)

在四维伪欧几里得空间中，考察实二阶对称张量 $A_{ik}$ 在洛伦兹正交标架下可化成的各种正则形式。度规号差取 $(+---)$。

## 解答

### 解题思路

把 $A_{ik}$ 升起一个指标，得到对洛伦兹内积自伴的线性算符，再研究它的本征值和本征矢量。遇到重实根时还要检查本征矢量能否张成整个空间，因为零范数本征矢量可能属于一条无法用本征矢量替代的广义本征链。

### 主值与正交条件

记 $L^i{}_k=g^{ij}A_{jk}$，并写 $g(u,v)=g_{ik}u^iv^k$。对称性 $A_{ik}=A_{ki}$ 意味着

$$
g(Lu,v)=g(u,Lv).
$$

本征方程 $Ln=\lambda n$ 等价于 $A_{ik}n^k=\lambda n_i$，故主值由 $\det(A-\lambda g)=0$ 确定。若 $Lu=\lambda u$、$Lv=\nu v$，则

$$
(\lambda-\nu)g(u,v)=0.
$$

讨论复本征值时，把 $g$ 按双线性延拓到复向量。另一方面，实洛伦兹空间中两个互相正交的实零范数矢量必须平行。确实，在将其中一个放在 $(1,1,0,0)$ 方向后，与之正交的实矢量满足 $v^0=v^1$，其平方为 $-(v^2)^2-(v^3)^2$，只有横向分量同时为零时才可能是零范数矢量。这个事实限制了可能出现的复本征对和广义本征链。

### 实主值且存在完整本征基

若所有主值为实数且 $L$ 可对角化，不同本征空间彼此正交。由于它们的直和是整个空间，而整个度规非退化，每个本征空间上的度规也非退化。可在各本征空间内选取正交归一基，即使有重根也可以这样做。总共得到一个类时轴和三个类空轴。因为 $A(u,v)=g(u,Lv)$，双下标分量为

$$
\boxed{
(A_{ik})=\operatorname{diag}
\bigl(\lambda^{(0)},-\lambda^{(1)},-\lambda^{(2)},-\lambda^{(3)}\bigr).
}
$$

### 有一对非实共轭主值

设 $\lambda=\lambda'+i\lambda''$，其中 $\lambda''\ne0$，取对应的本征矢量 $n=a+ib$，$a,b$ 为实矢量。共轭本征值不同，所以 $g(n,\bar n)=0$，即 $g(a,a)+g(b,b)=0$。$a,b$ 必须线性无关，否则可用一个实矢量作为非实本征值的本征矢量，与 $L$ 为实算符矛盾。若再有 $g(n,n)=0$，则 $a,b$ 会是两个独立而互相正交的实零范数矢量。因此 $g(n,n)\ne0$，可将 $n$ 乘以复常数，使 $g(n,n)=1$。分离实部和虚部后，

$$
g(a,a)=\tfrac12,\qquad g(b,b)=-\tfrac12,\qquad g(a,b)=0.
$$

令 $e_0=\sqrt2\,a$、$e_1=\sqrt2\,b$，本征方程给出

$$
Le_0=\lambda'e_0-\lambda''e_1,\qquad
Le_1=\lambda''e_0+\lambda'e_1.
$$

这两个矢量张成的平面含一个类时方向，其正交补为负定且在 $L$ 下不变。负定空间中的自伴算符有实正交本征基，所以剩余两个主值均为实数，也就排除了第二对非实共轭根。于是

$$
\boxed{
(A_{ik})=
\begin{pmatrix}
\lambda'&\lambda''&0&0\\
\lambda''&-\lambda'&0&0\\
0&0&-\lambda^{(2)}&0\\
0&0&0&-\lambda^{(3)}
\end{pmatrix}.
}
$$

### 实重根允许多长的广义本征链

若主值全实而 $L$ 不可对角化，按不同的主值将空间分解成广义本征空间。在主值 $\lambda$ 的广义本征空间内，记 $N=L-\lambda I$，则 $N$ 幂零且仍自伴。不同主值的广义本征空间也彼此正交。事实上，若 $(L-\lambda I)^r x=0$，而 $y$ 属于另一个主值的广义本征空间，则 $(L-\lambda I)^r$ 在后者上可逆，可把 $y$ 写成 $(L-\lambda I)^r z$，从而 $g(x,y)=g((L-\lambda I)^r x,z)=0$。

若 $N$ 的幂零指数为 $m$，取 $w$ 使 $N^{m-1}w\ne0$。自伴性给出

$$
g(N^p w,N^q w)=g(w,N^{p+q}w).
$$

倘若 $m\ge4$，则 $N^{m-1}w$ 和 $N^{m-2}w$ 的平方及相互内积均为零，而它们线性无关。这在洛伦兹号差下不可能，因此非平凡广义本征链的长度只有二或三。

### 长度为二的广义本征链

在 $N^2=0$、$N\ne0$ 的广义本征空间内，可以选取 $w$ 使 $g(w,Nw)\ne0$，因为非零自伴算符给出的对称双线性型 $g(x,Ny)$ 若在所有对角元上为零，便会恒为零。$Nw$ 的平方为零，$w,Nw$ 张成的平面的 Gram 行列式为 $-g(w,Nw)^2<0$，所以它是洛伦兹平面。这个平面在 $L$ 下不变，其正交补为负定，可选取两个正交归一的本征矢量。

在该平面内取正交归一轴，使零范数本征矢量沿 $e_0+e_1$。本征方程给出 $A_{00}+A_{01}=\lambda$、$A_{10}+A_{11}=-\lambda$。令 $A_{01}=-\mu$，便有

$$
\boxed{
(A_{ik})=
\begin{pmatrix}
\lambda+\mu&-\mu&0&0\\
-\mu&-\lambda+\mu&0&0\\
0&0&-\lambda^{(2)}&0\\
0&0&0&-\lambda^{(3)}
\end{pmatrix},\qquad \mu\ne0 .
}
$$

这个块的两个主值都等于 $\lambda$。这里的 $\mu$ 由实张量分量给出，本来就是实数。平面内的洛伦兹推动会缩放零方向，从而把 $\mu$ 乘以一个正数，可以把其绝对值归一化。若 $\mu=0$，该块已属于完整实本征基的情形。同样，单凭存在零范数本征矢量也无法判定存在广义本征链，例如具有相同主值的一条类时轴和一条类空轴可相加得到零范数本征矢量。

### 长度为三的广义本征链

现在令 $N^3=0$、$N^2w\ne0$。矢量 $Nw$ 与零范数矢量 $N^2w$ 正交，且二者线性无关，所以 $Nw$ 是类空的。记

$$
C=g(Nw,Nw)=g(w,N^2w)<0.
$$

用 $w+aNw+bN^2w$ 替换 $w$。新矢量与其 $N$ 像的内积为 $g(w,Nw)+2aC$，可先选 $a$ 将它置零。新矢量的平方中含 $2bC$，再选 $b$ 将平方置零。最后缩放整条链，使 $C=-1$。于是取 $e_+=N^2w$、$e_1=Nw$、$e_-=-w$，得到

$$
g(e_+,e_-)=1,\qquad g(e_1,e_1)=-1,\qquad
Ne_+=0,\quad Ne_1=e_+,\quad Ne_-=-e_1.
$$

这三个基矢的其他内积均为零，且它们张成非退化的不变子空间，因而其一维类空正交补有单位本征矢量 $e_3$。取 $e_0=(e_++e_-)/\sqrt2$、$e_2=(e_+-e_-)/\sqrt2$，在正交归一基 $(e_0,e_1,e_2,e_3)$ 中有

$$
\boxed{
(A_{ik})=
\begin{pmatrix}
\lambda&1/\sqrt2&0&0\\
1/\sqrt2&-\lambda&-1/\sqrt2&0\\
0&-1/\sqrt2&-\lambda&0\\
0&0&0&-\lambda^{(3)}
\end{pmatrix}.
}
$$

这个三维块的主值为三重根 $\lambda$，且 $N^2\ne0$。原解在构造长度为二的块时，已假定另两个类空坐标轴可取为本征方向。一般的实对称张量还允许这里的长度为三的块，因此原解列出的三种形式只有在排除了这种广义本征链的附加条件下才完备。

### 能量动量张量的两个例子

若物质存在一个能流为零的局部参考系，则在该标架下 $T_{\alpha0}=0$，其时间轴是类时本征方向。再在三个空间方向内对称对角化，便得到第一种形式。这个推论的物理条件是存在零能流参考系。

对沿 $x^1$ 正向传播的纯电磁波，能量动量张量可写为 $T_{ik}=U k_i k_k$，其中 $k^i=(1,1,0,0)$，$U>0$ 为该标架测得的能量密度。此时 $T_{00}=T_{11}=U$，$T_{01}=-U$，因此是长度为二的情形，其中 $\mu=U$、$\lambda=\lambda^{(2)}=\lambda^{(3)}=0$。纯波的能流大小为 $cU$，恰好达到能流的因果上界。这里的三个零主值来自纯波张量的具体形式，单凭能流不超过 $c$ 乘以能量密度的条件，无法推出这些主值为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The reduction of a symmetric tensor $A_{ik}$ to principal axes means that we find “eigenvectors” $n^{i}$ for which

$$
A _ {i k} n ^ {k} = \lambda n _ {i}.\tag{1}
$$

The corresponding principal (or “proper”) values $\lambda$ are obtained from the condition for consistency of equation (1), i.e. as the roots of the fourth degree equation

$$
\left| A _ {i k} - \lambda g _ {i k} \right| = 0,\tag{2}
$$

and are invariants of the tensor. Both the quantities $\lambda$ and the eigenvectors corresponding to them may be complex. (The components of the tensor $A_{ik}$ itself are of course assumed to be real.)

From equation (1) it is easily shown in the usual fashion that two vectors $n_{i}^{(1)}$ and $n_{i}^{(2)}$ which correspond to different principal values $\lambda^{(1)}$ and $\lambda^{(2)}$ are “mutually perpendicular”:

$$
n _ {i} ^ {(1)} n ^ {(2) l} = 0.\tag{3}
$$

In particular, if equation (2) has complex-conjugate roots $\lambda$ and $\lambda^{*}$ , to which there correspond the complex-conjugate vectors $n_{i}$ and $n_{i}^{*}$ , then we must have

$$
n _ {i} n ^ {i *} = 0.\tag{4}
$$

The tensor $A_{ik}$ is expressed in terms of its principal values and the corresponding eigenvectors by the formula

$$
A _ {i k} = \Sigma \lambda \frac {n _ {i} n _ {k}}{n _ {l} n ^ {l}}\tag{5}
$$

(so long as none of the quantities $n_{l}n^{l}$ is equal to zero—cf. below).

Depending on the character of the roots of equation (2), the following three situations may occur. (a) All four eigenvalues $\lambda$ are real. Then the vectors $n_i$ are also real, and since they are mutually perpendicular, three of them must have spacelike directions and one a timelike direction (and are normalized by the conditions $n_i n^i = -1$ and $n_i n^i = 1$ , respectively). Choosing the directions of the coordinates along these vectors, we bring the tensor $A_{ik}$ to the form

$$
A _ {i k} = \left( \begin{array}{c c c c} \lambda^ {(0)} & 0 & 0 & 0 \\ 0 & - \lambda^ {(1)} & 0 & 0 \\ 0 & 0 & - \lambda^ {(2)} & 0 \\ 0 & 0 & 0 & - \lambda^ {(3)} \end{array} \right)\tag{6}
$$

(b) Equation (2) has two real roots $(\lambda^{(2)}, \lambda^{(3)})$ and two complex-conjugate roots $(\lambda' \pm i\lambda'')$ . We write the complex-conjugate vectors $n_i, n_i^*$ , corresponding to the last two roots in the form $a_i \pm ib_i$ ; since they are defined only to within an arbitrary complex factor, we can normalize them by the condition $n_i n^i = n_i^* n^{i*} = 1$ . Also using equation (4), we find

$$
a _ {i} a ^ {i} + b _ {i} b ^ {i} = 0, \quad a _ {i} b ^ {i} = 0, \quad a _ {i} a ^ {i} - b _ {i} b ^ {i} = 1,
$$

so that

$$
a _ {i} a ^ {i} = \frac {1}{2}, \quad b _ {i} b ^ {i} = - \frac {1}{2},
$$

i.e. one of these vectors must be spacelike and the other timelike.† Choosing the coordinate axes along the vectors $a^i, b^i, n^{(2)i}, n^{(3)i}$ , we bring the tensor to the form:

$$
A _ {t k} = \left( \begin{array}{c c c c} \lambda^ {\prime} & \lambda^ {\prime \prime} & 0 & 0 \\ \lambda^ {\prime \prime} & - \lambda^ {\prime} & 0 & 0 \\ 0 & 0 & - \lambda^ {(2)} & 0 \\ 0 & 0 & 0 & - \lambda^ {(3)} \end{array} \right)\tag{7}
$$

(c) If the square of one of the vectors $n^i$ is equal to zero ( $n_i n^i = 0$ ), then this vector cannot be chosen as the direction of a coordinate axis. We can however choose one of the planes $x^0, x^\alpha$ so that the vector $n^i$ lies in it. Suppose this is the $x^0, x^1$ plane; then it follows from $n_i n^i = 0$ that $n^0 = n^1$ , and from equation (1) we have $A_{00} + A_{01} = \lambda$ , $A_{10} + A_{11} = -\lambda$ , so that $A_{11} = -\lambda + \mu$ , $A_{00} = \lambda + \mu$ , $A_{01} = -\mu$ , where $\mu$ is a quantity which is not invariant but changes under rotations in the $x^0, x^1$ plane; it can always be made real by a suitable rotation. Choosing the axes $x^2, x^3$ along the other two (spacelike) vectors $n^{(2)\mathfrak{f}}, n^{(3)\mathfrak{f}}$ , we bring the tensor $A_{ik}$ to the form

$$
A _ {t k} = \left( \begin{array}{c c c c} \lambda + \mu & - \mu & 0 & 0 \\ - \mu & - \lambda + \mu & 0 & 0 \\ 0 & 0 & - \lambda^ {(2)} & 0 \\ 0 & 0 & 0 & - \lambda^ {(3)} \end{array} \right)\tag{8}
$$

This case corresponds to the situation when two of the roots $(\lambda^{(0)}, \lambda^{(1)})$ of equation (2) are equal. We note that for the physical energy-momentum tensor $T_{lk}$ of matter moving with velocities less than the velocity of light only case (a) can occur; this is related to the fact that there must always exist a reference system in which the flux of the energy of the matter, i.e. the components $T_{\alpha0}$ are equal to zero. For the energy-momentum tensor of electromagnetic waves we have case (c) with $\lambda^{(2)} = \lambda^{(3)} = \lambda = 0$ (cf. p. 82); it can be shown that if this were not the case there would exist a reference frame in which the energy flux would exceed the value c times the energy density.

† Since only one of the vectors can have a timelike direction, it then follows that equation (2) cannot have two pairs of complex-conjugate roots.

[Source: The Classical Theory of Fields, §94, Problem 1, English PDF pp. 283–284.]

---
