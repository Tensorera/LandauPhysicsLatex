## 题面

> [中文第 2 卷 · §92 · 第 2 题 · 原书 PDF 第 311 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s92-problems.tex) / [英文第 2 卷 · §92 · 第 2 题 · 原书 PDF 第 276 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s92-problems.tex)

在一组使四维度规张量为对角形式的坐标中，即 $i\ne k$ 时 $g_{ik}=0$，求曲率张量 $R_{iklm}$ 和里奇张量 $R_{ik}$ 的分量。

## 解答

### 解题思路

先把每个对角度规分量写成带符号的指数，度规的一阶导数就只含指数函数的对数导数。再按曲率张量的两对反对称指标共有几个指标来分组计算，最后利用度规的对角性直接缩并。

### 对角度规与曲率公式

取号差 $(+---)$，在各对角元非零且符号固定的坐标区间，写成

$$
G_i\equiv g_{ii}=e_i\exp(2F_i),\qquad
e_0=1,\qquad e_1=e_2=e_3=-1.
$$

逗号后的指标表示普通偏导，例如 $F_{l,i,k}=\partial_k\partial_i F_l$。以下所有分量公式只对显式写出的求和指标求和。用 $\Gamma_{a b c}=g_{ad}\Gamma^d_{bc}$ 表示第一指标降低后的联络系数。由其定义和 $G_{i,k}=2G_iF_{i,k}$，得到

$$
\Gamma_{iii}=G_iF_{i,i},\qquad
\Gamma_{iik}=\Gamma_{iki}=G_iF_{i,k},\qquad
\Gamma_{kii}=-G_iF_{i,k}\quad(i\ne k).
$$

三个指标互异时，联络系数为零。取曲率符号使 $R_{ik}=R^l{}_{ilk}$，并使 $R^a{}_{bcd}$ 的导数部分为 $\partial_c\Gamma^a_{db}-\partial_d\Gamma^a_{cb}$。于是

$$
\begin{aligned}
R_{abcd}={}&
\frac12(g_{ad,bc}+g_{bc,ad}-g_{bd,ac}-g_{ac,bd})\\
&+\sum_m\frac{\Gamma_{mad}\Gamma_{mbc}
                  -\Gamma_{mac}\Gamma_{mbd}}{G_m}.
\end{aligned}
$$

### 曲率张量的独立分量

同一反对称指标对内若出现相同指标，该分量为零。四个指标互异时，度规二阶导数项都是非对角元的导数，联络乘积中的两个因子也找不到共同的非零求和指标 $m$，故该分量为零。利用两对指标内的反对称性和两对指标之间的交换对称性，其余分量由 $R_{lilk}$ 和 $R_{lili}$ 两类给出。

对 $l,i,k$ 两两不同的 $R_{lilk}$，二阶导数项只有 $-G_{l,i,k}/2$。乘积 $\Gamma_{mlk}\Gamma_{mil}$ 只在 $m=l$ 时有贡献，而 $\Gamma_{mll}\Gamma_{mik}$ 只在 $m=i,k$ 时有贡献。因此

$$
R_{lilk}
=-\tfrac12 G_{l,i,k}
 +G_l(F_{l,k}F_{l,i}+F_{l,i}F_{i,k}+F_{l,k}F_{k,i}).
$$

展开 $G_{l,i,k}=2G_l(F_{l,i,k}+2F_{l,i}F_{l,k})$，得

$$
\boxed{
R_{lilk}=G_l\bigl(
F_{l,k}F_{k,i}+F_{i,k}F_{l,i}-F_{l,i}F_{l,k}-F_{l,i,k}
\bigr),\qquad l,i,k\ \text{两两不同}.
}
$$

对 $R_{lili}$，二阶导数项是 $-(G_{l,i,i}+G_{i,l,l})/2$。第一组联络乘积 $\Gamma_{mli}^2/G_m$ 在 $m=l,i$ 处分别给出 $G_lF_{l,i}^2$ 和 $G_iF_{i,l}^2$。第二组联络乘积为

$$
-\sum_m\frac{\Gamma_{mll}\Gamma_{mii}}{G_m}
=G_iF_{l,l}F_{i,l}+G_lF_{i,i}F_{l,i}
 -\sum_{m\ne i,l}\frac{G_lG_i}{G_m}F_{i,m}F_{l,m}.
$$

合并各项，得到

$$
\boxed{
\begin{aligned}
R_{lili}={}&G_l(F_{i,i}F_{l,i}-F_{l,i}^{\,2}-F_{l,i,i})\\
&+G_i(F_{l,l}F_{i,l}-F_{i,l}^{\,2}-F_{i,l,l})
 -\sum_{m\ne i,l}\frac{G_lG_i}{G_m}F_{i,m}F_{l,m},
\qquad i\ne l .
\end{aligned}}
$$

这里 $R_{lilk}$ 中的二阶偏导是 $F_{l,i,k}$，因为剩下的度规导数来自 $g_{ll}$。$R_{lili}$ 第一组括号中的乘积含有 $F_{i,i}$，来自 $\Gamma_{iii}$。这两步也确定了中英材料中相关指标的读法。

### 里奇张量的分量

由于逆度规也是对角的，$R_{ik}=\sum_l R_{lilk}/G_l$。对 $i\ne k$，$l=i$ 和 $l=k$ 的项由反对称性消失，所以

$$
\boxed{
R_{ik}=\sum_{l\ne i,k}\bigl(
F_{l,k}F_{k,i}+F_{i,k}F_{l,i}-F_{l,i}F_{l,k}-F_{l,i,k}
\bigr),\qquad i\ne k .
}
$$

对角分量中，先将 $R_{lili}$ 除以 $G_l$，再对 $l\ne i$ 求和。末项可交换两个求和指标，整理成

$$
-\sum_{l\ne i}\sum_{m\ne i,l}\frac{G_i}{G_m}F_{i,m}F_{l,m}
=-\sum_{l\ne i}\frac{G_i}{G_l}F_{i,l}\sum_{m\ne i,l}F_{m,l}.
$$

于是

$$
\boxed{
\begin{aligned}
R_{ii}=\sum_{l\ne i}\Bigg\{&
F_{i,i}F_{l,i}-F_{l,i}^{\,2}-F_{l,i,i}\\
&+\frac{G_i}{G_l}
 \biggl(F_{l,l}F_{i,l}-F_{i,l}^{\,2}-F_{i,l,l}
        -F_{i,l}\sum_{m\ne i,l}F_{m,l}\biggr)
\Bigg\}.
\end{aligned}}
$$

其中 $G_i/G_l=e_i e_l\exp(2(F_i-F_l))$。若每个 $F_i$ 都只依赖自身坐标 $x^i$，所有这些分量均为零。这与分别重新参数化各坐标即可把度规化为常系数的结果一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We represent the nonzero components of the metric tensor in the form

$$
g _ {i i} = e _ {i} e ^ {2 F _ {i}}, \quad e _ {0} = 1, \quad e _ {\alpha} = - 1.
$$

The calculation according to formula (92.4) gives the following expressions for the nonzero components of the curvature tensor:

$$
\begin{array}{r l} & {R _ {\mathrm{llk}} = e _ {l} e ^ {2 F _ {l}} [ F _ {l, k} F _ {k - i} + F _ {i, k} F _ {l, i} - F _ {l, i} F _ {l, k} - F _ {i, i, k} ], i \neq k \neq l;} \\ & {R _ {\mathrm{lii}} = e _ {l} e ^ {2 F _ {l}} (F _ {l, i} F _ {l, i} - F _ {l, i} ^ {2} - F _ {l, i, i}) + e _ {i} e ^ {2 F _ {i}} (F _ {l, l} F _ {i, l} - F _ {i, l} ^ {2} - F _ {i, l, l}) -} \\ & {- e _ {l} e ^ {2 F _ {l}} \sum_ {m \neq i, l} e _ {i} e _ {m} e ^ {2 (F _ {i} - F _ {m})} F _ {i, m} F _ {l, m}, i \neq l.} \end{array}
$$

(no summation over repeated indices!). The subscripts preceded by a comma denote ordinary differentiation with respect to the corresponding coordinate.

Contracting the curvature tensor on two indices, we obtain:

$$
\begin{array}{l} R _ {i k} = \sum_ {l \neq i, k} (F _ {l, k} F _ {k, i} + F _ {i, k} F _ {l, i} - F _ {l, i} F _ {l, k} - F _ {l, i, k}), i \neq k; \\ R _ {i l} = \sum_ {l \neq i} [ F _ {i, i} F _ {l, i} - F _ {i, i} ^ {2} - F _ {l, i, i} + e _ {i} e _ {i} e ^ {2 (F _ {i} - F _ {l})} (F _ {l, l} F _ {i, l} - F _ {i, l} ^ {2} - F _ {i, l, l} - F _ {i, l} \sum_ {m \neq i, l} F _ {m, l}) ]. \end{array}
$$

[Source: The Classical Theory of Fields, §92, Problem 2, English PDF p. 276.]

---
