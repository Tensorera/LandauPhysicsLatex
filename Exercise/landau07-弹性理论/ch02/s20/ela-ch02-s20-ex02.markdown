## 题面

> [中文第 7 卷 · §20 · 第 2 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex) / [英文第 7 卷 · §20 · 第 2 题 · 原书 PDF 第 104 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex)

一根长度为 $l$ 的等截面直杆，在正中间受到横向集中力 $f$，发生小挠度弯曲。分别求两端固支和两端铰支时的杆形与最大挠度。

## 解答

### 解题思路

集中力使跨中两侧的剪力发生跃变，对称性则使跨中斜率为零。利用这些条件先求左半跨上的三次挠度函数，再反射得到右半跨。

### 跨中的连接条件

取 $z$ 从左端起算，挠度 $\zeta(z)$ 沿载荷方向为正。设 $EI$ 为弯曲刚度，取弯矩 $M=EI\zeta''$、剪力 $V=-EI\zeta'''$。除跨中 $z=l/2$ 外，杆上没有横向载荷，故两段各自满足 $EI\zeta^{(4)}=0$。由此每段的挠度都是三次多项式。给定中文材料把无载荷段的方程写成三阶导数为零，又把剪力写成含二阶导数。二阶导数对应弯矩，而剪力由弯矩沿杆长的变化确定。

记跨中右、左极限之差为 $[\,\cdot\,]$。集中力使 $[V]=-f$，等价于 $EI[\zeta''']=f$。跨中无集中力偶，且杆在该处连续，因此 $\zeta$、$\zeta'$、$\zeta''$ 都连续。由左右对称性，跨中有 $\zeta'(l/2)=0$，两侧三阶导数互为相反数，于是

$$
\zeta'''(z)=-\frac{f}{2EI},\qquad 0<z<\frac l2.
$$

左半跨的通解为

$$
\zeta(z)=-\frac{f}{12EI}z^3+a z^2+b z+c.
$$

### 两端固支

左端的 $\zeta(0)=\zeta'(0)=0$ 给出 $c=b=0$。跨中零斜率要求

$$
-\frac{fl^2}{16EI}+a l=0,
$$

故 $a=fl/(16EI)$。令 $s=\min(z,l-z)$ 表示到较近支点的距离，整根杆的挠度为

$$
\zeta(z)=\frac{f}{48EI}s^2(3l-4s),\qquad
\zeta_{\max}=\zeta(l/2)=\frac{fl^3}{192EI}.
$$

左半跨的斜率为 $fz(l-2z)/(8EI)$，在 $0<z<l/2$ 内为正，故最大挠度确在跨中。

### 两端铰支

左端的 $\zeta(0)=\zeta''(0)=0$ 给出 $c=a=0$。由 $\zeta'(l/2)=0$ 得 $b=fl^2/(16EI)$。用同一个距离 $s=\min(z,l-z)$ 表示整根杆的形状，有

$$
\zeta(z)=\frac{f}{48EI}s(3l^2-4s^2),\qquad
\zeta_{\max}=\zeta(l/2)=\frac{fl^3}{48EI}.
$$

左半跨的斜率为 $f(l^2-4z^2)/(16EI)$，至跨中才降为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We have $\zeta^{(iv)} = 0$ everywhere except at $z = \frac{1}{2} l$ . The boundary conditions at the ends of the rod ( $z = 0$ and $z = l$ ) are determined by the mode of support; at $z = \frac{1}{2} l$ , $\zeta, \zeta'$ and $\zeta''$ must be continuous, and the discontinuity in the shearing force $F = -EI\zeta'''$ must be equal to $f$ .

The shape of the rod (for $0 \leqslant z \leqslant \frac{1}{2} l$ ) and the maximum displacement are given by the following formulae:

(a) Both ends clamped:

$$
\zeta = f z ^ {2} (3 l - 4 z) / 4 8 E I, \quad \zeta (\frac {1}{2} l) = f l ^ {3} / 1 9 2 E I.
$$

(b) Both ends supported:

$$
\zeta = f z (3 l ^ {2} - 4 z ^ {2}) / 4 8 E I, \quad \zeta (\frac {1}{2} l) = f l ^ {3} / 4 8 E I.
$$

The rod is symmetrical about its mid-point, so that the functions $\zeta(z)$ in $\frac{1}{2}l \leqslant z \leqslant l$ are obtained simply by replacing $z$ by $l - z$ .

---
