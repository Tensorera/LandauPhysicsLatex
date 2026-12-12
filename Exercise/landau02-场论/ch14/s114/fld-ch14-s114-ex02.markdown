## 题面

> [中文第 2 卷 · §114 · 第 2 题 · 原书 PDF 第 430 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch14-ex-s114-problems.tex) / [英文第 2 卷 · §110 · 第 2 题 · 原书 PDF 第 362 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s110-problems.tex)

在均匀分布着星系的宇宙模型中，求以观测者为球心、给定半径的球内星系总数，作为球面边界上观测红移的函数的展开式的头几项。采用本节的封闭或开放尘埃模型。

## 解答

### 解题思路

均匀分布使星系总数正比于球的共动体积。共动体积的首项正比于 $\chi^3$，因此只需把边界的共动坐标 $\chi$ 用红移表示到二阶，就能得到计数的前两项。

### 从共动体积换算为红移

设 $n_{\mathrm{com}}$ 为单位共动体积内的星系数，随宇宙流运动的星系按固定共动数密度计数。以观测者为中心，球内的星系数为
$$
N(\chi)=4\pi n_{\mathrm{com}}\int_0^\chi S_k^2(y)\,dy
=\frac{4\pi n_{\mathrm{com}}}{3}\chi^3+O(\chi^5).
$$
其中 $S_k(y)=\sin y$ 对应封闭模型，$S_k(y)=\sinh y$ 对应开放模型。两者的平方都是 $y^2+O(y^4)$，所以积分中没有 $\chi^4$ 项。

令 $B=aH/c$，其中 $a$ 和 $H$ 取观测时刻的值。由 $1+z=a(\eta)/a(\eta-\chi)$ 展开到二阶，并用本节尘埃模型的 $-\ddot a/(aH^2)=q/2$，得到
$$
z=B\chi+\frac{2+q}{4}B^2\chi^2+O(\chi^3),
\qquad
\chi=\frac{z}{B}\left[1-\frac{2+q}{4}z+O(z^2)\right].
$$
把后一式立方并代入体积公式，得
$$
\boxed{
N(z)=\frac{4\pi n_{\mathrm{com}}}{3}
\left(\frac{c}{aH}\right)^3 z^3
\left[1-\frac34(2+q)z+O(z^2)\right].
}
$$
$q=\mu/\mu_k$ 在封闭模型中大于 $1$，在开放模型中小于 $1$。若用观测时刻的物理数密度 $n_0=n_{\mathrm{com}}/a^3$，前因子也可写成 $4\pi n_0(c/H)^3/3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The number N of galaxies at “distances” ≤ χ is (in the closed model)

$$
N = \mathrm{const} \cdot \int_ {0} ^ {x} \sin^ {2} \chi d \chi \cong \mathrm{const} \cdot \chi^ {3}.
$$

Substituting the first two terms in the expansion of the function $\chi(z)$ , we obtain:

$$
N = \mathrm{const} \cdot z ^ {3} \left[ 1 - \frac {3}{4} (2 + q) z \right].
$$

In this form the formula also holds for the open model.

[Source: The Classical Theory of Fields, §110, Problem 2, English PDF p. 362.]

---
