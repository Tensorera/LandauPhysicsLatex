## 题面

> [中文第 1 卷 · §40 · 第 2 题 · 原书 PDF 第 151 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s40-problems.tex) / [英文第 1 卷 · §40 · 第 2 题 · 原书 PDF 第 160 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s40-problems.tex)

求质点在匀速转动参考系中的哈密顿函数。

## 解答

### 解题思路

先用转动系中的位置和速度写出惯性动能，再对转动系速度求导，得到正则动量。将它代入勒让德变换，便可看出转动对哈密顿函数增加了哪一项。

### 正则动量与哈密顿函数

取转动系原点为固定点，设其恒定角速度为 $\boldsymbol{\Omega}$。记质点质量为 $m$，相对该原点的位置为 $\boldsymbol r$，在转动系中的速度为 $\boldsymbol v=\dot{\boldsymbol r}$，势能为 $U$。质点的惯性系速度用转动系的基矢表示为 $\boldsymbol v+\boldsymbol{\Omega}\times\boldsymbol r$。因而拉格朗日函数及正则动量为

$$
L=\frac m2\left|\boldsymbol v+\boldsymbol{\Omega}\times\boldsymbol r\right|^2-U,
\qquad
\boldsymbol p=\frac{\partial L}{\partial\boldsymbol v}
=m\bigl(\boldsymbol v+\boldsymbol{\Omega}\times\boldsymbol r\bigr).
$$

解出 $\boldsymbol v=\boldsymbol p/m-\boldsymbol{\Omega}\times\boldsymbol r$，并将 $L$ 中的动能写成 $p^2/(2m)$，其中 $p^2=\boldsymbol p\cdot\boldsymbol p$。于是

$$
\begin{aligned}
H
&=\boldsymbol p\cdot\boldsymbol v-L\\
&=\boldsymbol p\cdot
\left(\frac{\boldsymbol p}{m}-\boldsymbol{\Omega}\times\boldsymbol r\right)
-\frac{p^2}{2m}+U\\
&=\frac{p^2}{2m}-\boldsymbol p\cdot(\boldsymbol{\Omega}\times\boldsymbol r)+U.
\end{aligned}
$$

对混合积作循环置换，得到

$$
\boxed{
H=\frac{p^2}{2m}
-\boldsymbol{\Omega}\cdot(\boldsymbol r\times\boldsymbol p)+U
}.
$$

由此求 $\partial H/\partial\boldsymbol p$，得到 $\boldsymbol p/m-\boldsymbol{\Omega}\times\boldsymbol r$，与转动系速度一致，核对了转动项的符号。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Expressing the velocity v in the energy (39.11) in terms of the momentum p by (39.10), we have $H = p^{2}/2m - \Omega \cdot r \times p + U$ .

[Source: Mechanics, §40, Problem 2, English PDF p. 160.]

---
