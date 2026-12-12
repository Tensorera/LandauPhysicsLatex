## 题面

> [中文第 1 卷 · §42 · 第 1 题 · 原书 PDF 第 156 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s42-problems.tex) / [英文第 1 卷 · §42 · 第 1 题 · 原书 PDF 第 164 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s42-problems.tex)

求质点的动量 $\boldsymbol p$ 的笛卡儿分量与角动量 $\boldsymbol M=\boldsymbol r\times\boldsymbol p$ 的笛卡儿分量之间的泊松括号。

## 解答

### 解题思路

把角动量分量写成坐标和动量的乘积。由于括号中另一个量是正则动量 $p_j$，按本节的符号约定，混合括号直接化为角动量分量对 $x_j$ 的负偏导。

### 九个混合泊松括号

记 $(x_1,x_2,x_3)=(x,y,z)$，采用本节定义

$$
\{F,G\}=\sum_{k=1}^3
\left(
\frac{\partial F}{\partial p_k}\frac{\partial G}{\partial x_k}
-\frac{\partial F}{\partial x_k}\frac{\partial G}{\partial p_k}
\right).
$$

由于 $\partial p_j/\partial x_k=0$，且 $\partial p_j/\partial p_k$ 只在 $k=j$ 时等于 $1$，所以 $\{F,p_j\}=-\partial F/\partial x_j$。例如 $M_x=yp_z-zp_y$，故

$$
\{M_x,p_x\}=0,\qquad
\{M_x,p_y\}=-p_z,\qquad
\{M_x,p_z\}=p_y.
$$

用完全反对称符号 $\varepsilon_{ijk}$ 写成 $M_i=\sum_{k,l=1}^3\varepsilon_{ikl}x_kp_l$，其中 $\varepsilon_{xyz}=1$。对 $x_j$ 求导可一次得到全部结果

$$
\boxed{\{M_i,p_j\}=-\sum_{k=1}^3\varepsilon_{ijk}p_k}.
$$

以 $M_x,M_y,M_z$ 为行，以 $p_x,p_y,p_z$ 为列，这九个括号依次为

$$
\begin{pmatrix}
0 & -p_z & p_y\\
p_z & 0 & -p_x\\
-p_y & p_x & 0
\end{pmatrix}.
$$

由反对称性，颠倒括号中两量的顺序会改变符号。中文材料中的 $M_{\dot x}$ 应为 $M_x$。英文材料把 $\{M_x,p_y\}$ 的结果误写成了 $-p_x$，并重复写了 $\{M_x,p_z\}$，其中等于零的是 $\{M_x,p_x\}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Formula (42.12) gives $[M_{x}, p_{y}] = -\partial M_{x}/\partial y = -\partial (yp_{z} - zp_{y})/\partial y = -p_{x}$ , and similarly $[M_{x}, p_{z}] = 0$ , $[M_{x}, p_{z}] = p_{y}$ . The remaining brackets are obtained by cyclically permuting the suffixes x, y, z.

[Source: Mechanics, §42, Problem 1, English PDF p. 164.]

---
