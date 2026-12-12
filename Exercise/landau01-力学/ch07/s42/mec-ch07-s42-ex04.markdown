## 题面

> [中文第 1 卷 · §42 · 第 4 题 · 原书 PDF 第 157 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s42-problems.tex) / [英文第 1 卷 · §42 · 第 4 题 · 原书 PDF 第 165 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s42-problems.tex)

设 $\boldsymbol f(\boldsymbol r,\boldsymbol p)$ 是质点坐标和动量的可微矢量函数，$M_z=(\boldsymbol r\times\boldsymbol p)_z$，$\boldsymbol n$ 是沿 $z$ 轴正方向的单位矢量。按本节的泊松括号约定，证明

$$
\{\boldsymbol f,M_z\}=\boldsymbol f\times\boldsymbol n.
$$

## 解答

### 解题思路

先算坐标和动量与 $M_z$ 的括号，识别它们对应的无穷小转动。由于 $\boldsymbol f$ 随 $\boldsymbol r$ 和 $\boldsymbol p$ 一起转动，对这个转动求导就能得到所求括号。

### 泊松括号与无穷小转动

本节采用的泊松括号为

$$
\{A,B\}
=\sum_{i=x,y,z}\left(
\frac{\partial A}{\partial p_i}\frac{\partial B}{\partial r_i}
-\frac{\partial A}{\partial r_i}\frac{\partial B}{\partial p_i}
\right).
$$

令 $M_z=xp_y-yp_x$。分别取 $A=\boldsymbol r$ 和 $A=\boldsymbol p$，按分量计算得

$$
\{\boldsymbol r,M_z\}=(y,-x,0)=\boldsymbol r\times\boldsymbol n,
\qquad
\{\boldsymbol p,M_z\}=(p_y,-p_x,0)=\boldsymbol p\times\boldsymbol n.
$$

记 $R_z(\epsilon)$ 为绕 $z$ 轴按右手定则转过 $\epsilon$ 的旋转。任意矢量 $\boldsymbol u$ 满足

$$
\left.\frac{\mathrm d}{\mathrm d\epsilon}R_z(-\epsilon)\boldsymbol u
\right|_{\epsilon=0}
=\boldsymbol u\times\boldsymbol n.
$$

因此，由链式法则，

$$
\{\boldsymbol f,M_z\}
=\left.\frac{\mathrm d}{\mathrm d\epsilon}
\boldsymbol f\bigl(R_z(-\epsilon)\boldsymbol r,R_z(-\epsilon)\boldsymbol p\bigr)
\right|_{\epsilon=0}.
$$

题设中的「矢量函数」意味着同时旋转两个自变量时，函数值也作同一旋转。因此上式右端等于

$$
\left.\frac{\mathrm d}{\mathrm d\epsilon}
R_z(-\epsilon)\boldsymbol f(\boldsymbol r,\boldsymbol p)
\right|_{\epsilon=0}
=\boldsymbol f\times\boldsymbol n.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. An arbitrary vector $\mathbf{f}(\mathbf{r},\mathbf{p})$ may be written as $\mathbf{f} = \mathbf{r}\phi_1 + \mathbf{p}\phi_2 + \mathbf{r} \times \mathbf{p}\phi_3$ , where $\phi_1, \phi_2, \phi_3$ are scalar functions. The required relation may be verified by direct calculation from formulae (42.9), (42.11), (42.12) and the formula of Problem 3.

[Source: Mechanics, §42, Problem 4, English PDF p. 165.]

---
