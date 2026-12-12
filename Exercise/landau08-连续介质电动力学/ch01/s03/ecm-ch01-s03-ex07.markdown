## 题面

> [中文第 8 卷 · §3 · 第 7 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex) / [英文第 8 卷 · §3 · 第 7 题 · 原书 PDF 第 29 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex)

在高斯静电单位制中，求两根平行、无限长的圆柱形导体每单位长度的互电容。两柱半径分别为 $a$ 和 $b$，轴间距为 $c$。讨论两柱彼此外置的情形（图 4）、其中一柱趋于导体平面的极限，以及一根空心圆柱套在另一根空心圆柱内的情形（图 5）。

原注提示，两根等量异号线电荷产生的等势面是圆柱面，而两个等量异号点电荷产生的等势面并非球面。两球的类似问题不能用这里的有限形式求解。

## 解答

### 解题思路

两根等量异号线电荷的电势正比于到两线距离之比的对数。先在线心连线上找两个点，使两柱面上的距离比分别为常数，再用两柱电势差除以单位长度电荷量求电容的倒数。

### 两个等势圆的共同焦点

在垂直柱轴的截面内，取两圆心 $O$、$O'$ 的坐标分别为 $0$ 和 $c$。把单位长度电荷为 $+\lambda$、$-\lambda$ 的辅助线电荷分别放在通过 $A$、$A'$ 的位置。记截面上一点到 $A$、$A'$ 的距离为 $r$、$r'$。由高斯定律，单根线电荷的电场为 $2\lambda/r$，因此两线电荷的总电势可写成

$$
\phi=-2\lambda\ln\frac{r}{r'}.
$$

设 $A$、$A'$ 相对于某圆心的有向坐标为 $u_1$、$u_2$。对于该圆上半径为 $a$ 的点 $\mathbf x$，若 $u_1u_2=a^2$，则

$$
|\mathbf x-u_1\hat{\mathbf x}|^2
=a^2-2u_1 x+u_1^2
=\frac{u_1}{u_2}\bigl(a^2-2u_2x+u_2^2\bigr).
$$

所以 $r/r'$ 沿圆周为常数。记 $A$、$A'$ 相对于 $O$ 的坐标为 $u$、$v$，两个圆同时为等势圆的条件就是

$$
uv=a^2,\qquad (u-c)(v-c)=b^2.
$$

对于 $c>0$，由此得到

$$
u+v=\frac{a^2+c^2-b^2}{c}.
$$

在外置情形 $c>a+b$ 中，取 $u$ 为较小的根，则 $0<u<a$，$c-b<v<c$。两根辅助线分别在两个导体内。在内套情形 $0<c<b-a$ 中，取 $u$ 为较大的根，则 $-a<u<0$，另一根满足 $v<c-b$，位于外圆之外。因此两种布置的辅助线电荷都处在待求场区域之外。辅助电势满足导体等势条件，且高斯定律给出面对场区域的各柱面单位长度电荷为 $\pm\lambda$。内套时取两柱总电荷为零，外部也没有施加电场，故外柱之外的电场为零。

### 电容、平面极限与同轴极限

为直接算出电势差，把截面坐标沿 $AA'$ 重新取为 $A$ 在 $0$、$A'$ 在 $s=|AA'|$。等势圆 $r/r'=k$ 的圆心坐标和半径分别是

$$
X(k)=\frac{s k^2}{k^2-1},\qquad
R(k)=\frac{s k}{|k^2-1|}.
$$

两柱面的距离比分别为 $k_1$、$k_2$，其中靠近正线电荷的柱面满足 $k_1<k_2$。因而

$$
\phi_1-\phi_2=2\lambda\ln\frac{k_2}{k_1},
\qquad
\frac{1}{C}=2\ln\frac{k_2}{k_1}.
$$

把两圆的圆心和半径代入，并用 $c^2=(X(k_1)-X(k_2))^2$，得

$$
\frac{|a^2+b^2-c^2|}{2ab}
=\frac{k_1^2+k_2^2}{2k_1k_2}
=\cosh\left(\ln\frac{k_2}{k_1}\right).
$$

外置两柱和平行内套两柱的结果分别为

$$
\begin{aligned}
\frac{1}{C}
&=2\operatorname{arcosh}\frac{c^2-a^2-b^2}{2ab},
&&c>a+b,\\
\frac{1}{C}
&=2\operatorname{arcosh}\frac{a^2+b^2-c^2}{2ab},
&&0<c<b-a.
\end{aligned}
$$

两式的反双曲余弦均取非负实值。外置情形若记 $d_1=OA$、$d_2=O'A'$，则 $k_1=d_1/a$、$k_2=b/d_2$。故对数应为 $\ln(ab/(d_1d_2))$。把分数写倒会给出负电容。

若圆柱轴到导体平面的距离为 $h>a$，令 $c=b+h$，再取 $b\to\infty$，则

$$
\frac{c^2-a^2-b^2}{2ab}
=\frac{h}{a}+\frac{h^2-a^2}{2ab}
\longrightarrow \frac{h}{a},
\qquad
\frac{1}{C}=2\operatorname{arcosh}\frac{h}{a}.
$$

内套两柱同轴时，间隙中的场为 $E_r=2\lambda/r$，直接积分给出 $1/C=2\ln(b/a)$。这也等于内套公式在 $c\to0$ 时的极限。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The field due to the two cylinders is the same as that which would be produced (in the region outside the cylinders) by two charged wires passing through certain points A and A' (Fig. 4). The wires have charges ± e per unit length, equal to the charges on the cylinders, and the points and A' lie on OO' in such a way that the surfaces of the cylinders are equipotential surfaces. For this to be so, the distances OA and OA' must be such that OA·OA' = a $^{3}$ , OA'·OA'·O' = b $^{2}$ , i.e., d $_{1}$ (d $_{-2}$ ) = a $^{3}$ , d $_{2}$ (c $_{-4}$ ) = b $^{2}$ . Then, for each cylinder, the ratio r/r' of the distances from A and A' is constant. On cylinder 1, r/r' = a/OO' = a/(c $_{-2}$ ) = d $_{1}$ /i $_{a}$ and on cylinder 2, r/r' = d $_{2}$ /b. Increasingly, the potentials of the cylinders are $\phi_{1} = -2e \log(r/r') = -2e \log(d_{1/a}) / \phi_{2} = 2e \log(d_{2/b}) / b$ , $\phi_{2} = -\phi_{1} = 2e \log(d_{1/a}) / ab$ . Hence we find the required mutual capacitance C' = e/(φ $_{2}$ ·φ $_{1}$ ):

$$
1 / C = 2 \log (d _ {1} d _ {2} / a b) = 2 \cosh^ {- 1} [ (c ^ {2} - a ^ {2} - b ^ {2}) / 2 a b ].
$$

In particular, for a cylinder with radius $a$ at a distance $h (>a)$ from a conducting plane, we put $c = b + h$ and take the limit as $b \to \infty$ , obtaining $1 / C = 2\cosh^{-1}(h / a)$ .

If two hollow cylinders are placed one inside the other $(c < b - a)$ , there is no field outside, while the field between the cylinders is the same as that due to two wires with charges $\pm e$ passing through A and $A'$ (Fig. 5). The same method gives

$$
1 / C = 2 \cosh^ {- 1} [ (a ^ {2} + b ^ {2} - c ^ {2}) / 2 a b ].
$$

<!-- Source figure: PDF p. 30, v08_0001_0160, block 366, bbox [310, 620, 705, 815] -->
FIG. 5

<!-- Source footnote, PDF p. 29 -->
‡ The corresponding problem for two spheres cannot be solved in closed form. The difference arises because, in the field of two parallel wires bearing equal and opposite charges, all the equipotential surfaces are circular cylinders, whereas in the field of two equal and opposite point charges the equipotential surfaces are not spheres.

---
