## 题面

> [中文第 1 卷 · §42 · 第 2 题 · 原书 PDF 第 156 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s42-problems.tex) / [英文第 1 卷 · §42 · 第 2 题 · 原书 PDF 第 165 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s42-problems.tex)

求质点的角动量 $\boldsymbol M=\boldsymbol r\times\boldsymbol p$ 的笛卡儿分量彼此之间的泊松括号。

## 解答

### 解题思路

先把 $M_x$ 和 $M_y$ 对坐标、动量的梯度代入泊松括号定义，确定一个非零括号的符号。其余分量由坐标指标的循环置换和括号的反对称性确定。

### 角动量分量的括号

按本节约定，记 $\nabla_{\boldsymbol r}$ 和 $\nabla_{\boldsymbol p}$ 分别为对位置和动量的梯度，则

$$
\{F,G\}
=\nabla_{\boldsymbol p}F\cdot\nabla_{\boldsymbol r}G
-\nabla_{\boldsymbol r}F\cdot\nabla_{\boldsymbol p}G.
$$

取 $M_x=yp_z-zp_y$、$M_y=zp_x-xp_z$，有

$$
\begin{aligned}
\nabla_{\boldsymbol p}M_x&=(0,-z,y),&
\nabla_{\boldsymbol r}M_y&=(-p_z,0,p_x),\\
\nabla_{\boldsymbol r}M_x&=(0,p_z,-p_y),&
\nabla_{\boldsymbol p}M_y&=(z,0,-x).
\end{aligned}
$$

两个点积分别为 $yp_x$ 和 $xp_y$，所以

$$
\{M_x,M_y\}=yp_x-xp_y=-M_z.
$$

循环置换 $x\to y\to z\to x$ 保持坐标系的取向，从而得到

$$
\boxed{
\{M_x,M_y\}=-M_z,\qquad
\{M_y,M_z\}=-M_x,\qquad
\{M_z,M_x\}=-M_y
}.
$$

同一分量与自身的括号为零，反序的括号取相反符号。用 $\varepsilon_{xyz}=1$ 的完全反对称符号，可统一写成 $\{M_i,M_j\}=-\sum_k\varepsilon_{ijk}M_k$。

### 推广到质点系

设 $\boldsymbol M^{(a)}=\boldsymbol r_a\times\boldsymbol p_a$ 为质点 $a$ 关于同一原点的角动量，$\boldsymbol M_{\mathrm{总}}=\sum_a\boldsymbol M^{(a)}$，$\boldsymbol P=\sum_a\boldsymbol p_a$。不同质点的正则变量相互独立，因此两个质点指标不同时，括号中的对应项为零。利用双线性，只需将各质点自身的结果相加，得

$$
\{M_{\mathrm{总},i},M_{\mathrm{总},j}\}
=-\sum_k\varepsilon_{ijk}M_{\mathrm{总},k},
\qquad
\{M_{\mathrm{总},i},P_j\}
=-\sum_k\varepsilon_{ijk}P_k.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. A direct calculation from formula (42.5) gives $[M_x, M_y] = -M_z$ , $[M_y, M_z] = -M_x$ , $[M_z, M_x] = -M_y$ .

Since the momenta and co-ordinates of different particles are mutually independent variables, it is easy to see that the formulae derived in Problems 1 and 2 are valid also for the total momentum and angular momentum of any system of particles.

[Source: Mechanics, §42, Problem 2, English PDF p. 165.]

---
