## 题面

> [中文第 3 卷 · §33 · 第 2 题 · 原书 PDF 第 115 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch05-ex-s33-problems.tex) / [英文第 3 卷 · §33 · 第 2 题 · 原书 PDF 第 125 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch05-ex-s33-problems.tex)

求很深的球对称方势阱中不同轨道角动量能级的排列次序（W. Elsasser，1933）。势阱半径为 $a$，在 $r<a$ 时 $U=-U_0$，在 $r>a$ 时 $U=0$，且 $U_0\gg\hbar^2/(ma^2)$。

## 解答

### 解题思路

把能量从阱底算起，考察固定的低位能级。随着阱深增加，阱外衰减长度缩短，阱边趋于硬壁条件，能级排序便归结为比较各阶球贝塞尔函数的正零点。

### 深阱的径向边界条件

将波函数写成 $R_l(r)Y_{lm_l}(\theta,\varphi)$。令 $k=\sqrt{2m(E+U_0)}/\hbar$，阱内径向方程为

$$
R_l''+\frac{2}{r}R_l'+\left(k^2-\frac{l(l+1)}{r^2}\right)R_l=0.
$$

原点正则解为 $R_l(r)\propto j_l(kr)$，其中 $j_l(z)=\sqrt{\pi/(2z)}J_{l+1/2}(z)$。对固定能级，$U_0\to\infty$ 时阱外衰减率 $\kappa=\sqrt{2m|E|}/\hbar$ 趋于无穷。阱外衰减径向解的对数导数在 $r=a$ 处为 $-\kappa+O(1/a)$，阱内解须与之匹配，故在极限中 $j_l(ka)=0$。

记 $x_{l,n}$ 为 $j_l$ 的第 $n$ 个正零点，则

$$
J_{l+1/2}(x_{l,n})=0,\qquad
E_{nl}+U_0\longrightarrow\frac{\hbar^2x_{l,n}^2}{2ma^2}.
$$

所以按阱底以上的能量排序，等价于按 $x_{l,n}$ 从小到大排序。

### 比较各阶的正零点

可从 $j_0(x)=\sin x/x$ 和 $j_1(x)=\sin x/x^2-\cos x/x$ 出发，利用 $j_{l+1}(x)=(2l+1)j_l(x)/x-j_{l-1}(x)$ 逐阶求根。字母 $\mathrm{s,p,d,f,g,h}$ 对应 $l=0,1,2,3,4,5$，前面的数字是同一 $l$ 内的径向次序。

| 能级 | $1\mathrm{s}$ | $1\mathrm{p}$ | $1\mathrm{d}$ | $2\mathrm{s}$ | $1\mathrm{f}$ | $2\mathrm{p}$ |
|---|---:|---:|---:|---:|---:|---:|
| $x_{l,n}$ | 3.142 | 4.493 | 5.763 | 6.283 | 6.988 | 7.725 |

| 能级 | $1\mathrm{g}$ | $2\mathrm{d}$ | $1\mathrm{h}$ | $3\mathrm{s}$ | $2\mathrm{f}$ |
|---|---:|---:|---:|---:|---:|
| $x_{l,n}$ | 8.183 | 9.095 | 9.356 | 9.425 | 10.417 |

同一径向序号的硬壁能量随 $l$ 增大而上升，因为离心势随 $l$ 增大。核对尚未列入的各组，$l=6$ 的首根约为 $10.513$，第二组中 $2\mathrm{f}$ 之后的 $2\mathrm{g}$ 约为 $11.705$，第三组中 $3\mathrm{p}$ 约为 $10.904$，第四组最小的 $4\mathrm{s}$ 为 $4\pi$。因此从基态向上的次序为

$$
\boxed{
1\mathrm{s},\ 1\mathrm{p},\ 1\mathrm{d},\ 2\mathrm{s},\
1\mathrm{f},\ 2\mathrm{p},\ 1\mathrm{g},\ 2\mathrm{d},\
1\mathrm{h},\ 3\mathrm{s},\ 2\mathrm{f},\ \ldots
}
$$

这个排序取固定径向序号和 $l$ 的深阱极限。对有限阱深、接近连续谱阈值的能级，须保留阱外解的对数导数来匹配。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The condition at the boundary of the well requires that $\psi \to 0$ as $U_0 \to \infty$ (see §22). Writing the radial wave function within the well in the form (33.10), we thus have the equation

$$
J _ {l + 1 / 2} (k a) = 0.
$$

whose roots give the position of the levels above the bottom of the well $(U_{0}-|E|=\hbar^{2}k^{3}/2m)$ for various values of l. The order of the levels from the ground state is found to be

$$
1 s, 1 p, 1 d, 2 s, 1 f, 2 p, 1 g, 2 d, 1 h, 3 s, 2 f, \dots
$$

The numbers preceding the letters give the sequence of levels for each $l$ .†

[Source: Quantum Mechanics, §33, Problem 2, English PDF p. 125.]

---
