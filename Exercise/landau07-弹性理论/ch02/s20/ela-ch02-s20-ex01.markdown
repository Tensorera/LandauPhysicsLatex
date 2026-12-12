## 题面

> [中文第 7 卷 · §20 · 第 1 题 · 原书 PDF 第 104 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex) / [英文第 7 卷 · §20 · 第 1 题 · 原书 PDF 第 103 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex)

求长度为 $l$ 的等截面直杆在自重作用下发生小挠度弯曲时的形状，并求最大挠度。杆原来沿水平方向，轴向坐标 $z$ 从一端起算。分别讨论两端固支、两端铰支、$z=0$ 端铰支而 $z=l$ 端固支，以及 $z=0$ 端固支而 $z=l$ 端自由四种情形。

## 解答

### 解题思路

杆的自重是均布横向载荷，挠度函数因此是四次多项式。先把端部支承条件写成挠度及其导数的条件，确定多项式系数，再由斜率为零的位置或自由端位置求最大挠度。

### 通解与端部条件

取向下的挠度 $\zeta(z)$ 为正，记单位杆长的重量为 $q$，弯曲刚度为 $EI$。均布载荷下有 $EI\,\zeta^{(4)}=q$。令 $u=z/l$，四次积分给出

$$
\zeta(z)=\frac{ql^4}{24EI}P(u),\qquad
P(u)=u^4+a u^3+b u^2+c u+d.
$$

固支端位移与转角都为零，故 $P=P'=0$。铰支端位移和弯矩为零，故 $P=P''=0$。无端部载荷的自由端弯矩和剪力都为零，故 $P''=P'''=0$。此处 $P$ 的各阶导数均对 $u$ 计算。

### 两端固支

在 $u=0$ 处，$P=P'=0$ 给出 $d=c=0$。在 $u=1$ 处，

$$
1+a+b=0,\qquad 4+3a+2b=0,
$$

所以 $a=-2$、$b=1$。因此

$$
\zeta(z)=\frac{q}{24EI}z^2(z-l)^2.
$$

$z(l-z)$ 在 $z=l/2$ 处最大，故 $\zeta_{\max}=ql^4/(384EI)$。

### 两端铰支

在 $u=0$ 处，$P=P''=0$ 给出 $d=b=0$。在 $u=1$ 处，

$$
1+a+c=0,\qquad 12+6a=0,
$$

所以 $a=-2$、$c=1$，从而

$$
\zeta(z)=\frac{q}{24EI}z(z^3-2lz^2+l^3).
$$

$P'(u)=4u^3-6u^2+1=(2u-1)(2u^2-2u-1)$ 在跨中由正变负，故 $\zeta_{\max}=\zeta(l/2)=5ql^4/(384EI)$。

### 左端铰支、右端固支

在 $u=0$ 处，$P=P''=0$ 给出 $d=b=0$。在 $u=1$ 处，

$$
1+a+c=0,\qquad 4+3a+c=0,
$$

所以 $a=-3/2$、$c=1/2$。因此

$$
\zeta(z)=\frac{q}{48EI}z(2z^3-3lz^2+l^3).
$$

跨内的驻点由 $8u^3-9u^2+1=(u-1)(8u^2-u-1)=0$ 确定。只有 $(1+\sqrt{33})/16$ 落在 $0<u<1$，且斜率在该处由正变负，因此

$$
z_{\max}=\frac{1+\sqrt{33}}{16}\,l\simeq0.422l,\qquad
\zeta_{\max}\simeq0.00542\,\frac{ql^4}{EI}.
$$

### 左端固支、右端自由

在 $u=0$ 处，$P=P'=0$ 给出 $d=c=0$。在 $u=1$ 处，

$$
12+6a+2b=0,\qquad 24+6a=0,
$$

所以 $a=-4$、$b=6$，从而

$$
\zeta(z)=\frac{q}{24EI}z^2(z^2-4lz+6l^2).
$$

由于 $P'(u)=4u(u^2-3u+3)>0$ 对 $0<u\leq1$ 成立，最大挠度在自由端，$\zeta(l)=ql^4/(8EI)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required shape is given by a solution of the equation $\zeta^{(1v)} = q/EI$ , where q is the weight per unit length, with the appropriate boundary conditions at its ends, as shown in the text. The following shapes and maximum displacements are obtained for various modes of support at the ends of the rod. The origin is at one end of the rod in each case.

(a) Both ends clamped:

$$
\zeta = q z ^ {2} (z - l) ^ {2} / 2 4 E I, \quad \zeta (\frac {1}{2} l) = q l ^ {4} / 3 8 4 E I.
$$

(b) Both ends supported:

$$
\zeta = q z (z ^ {3} - 2 l z ^ {2} + l ^ {3}) / 2 4 E I, \quad \zeta (\frac {1}{2} l) = 5 q l ^ {4} / 3 8 4 E I.
$$

(c) One end $(z = l)$ clamped, the other supported:

$$
\zeta = q z (2 z ^ {3} - 3 l z ^ {2} + l ^ {3}) / 4 8 E I, \quad \zeta (0 \cdot 4 2 l) = 0 \cdot 0 0 5 4 q l ^ {4} / E I.
$$

(d) One end $(z = 0)$ clamped, the other free:

$$
\zeta = q z ^ {2} (z ^ {2} - 4 l z + 6 l ^ {2}) / 2 4 E I, \quad \zeta (l) = q l ^ {4} / 8 E I.
$$

---
