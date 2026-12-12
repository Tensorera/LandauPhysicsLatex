## 题面

> [中文第 8 卷 · §22 · 第 1 题 · 原书 PDF 第 137 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch03-ex-s22-problems.tex) / [英文第 8 卷 · §22 · 第 1 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch03-ex-s22-problems.tex)

在右手直角坐标系中，把霍尔效应下的电导率张量写成 $\sigma_{ik}=s_{ik}+\epsilon_{ik\ell}a_\ell$，其中 $s_{ik}=s_{ki}$，$\epsilon_{ik\ell}$ 为列维–奇维塔符号，且 $\epsilon_{xyz}=1$。用 $s_{ik}$ 和 $\boldsymbol a$ 的分量表示逆张量 $(\sigma^{-1})_{ik}$。

## 解答

### 解题思路

先沿 $s_{ik}$ 的主轴取坐标，使对称部分成为对角矩阵。用代数余子式求逆矩阵，再将结果写成可在任意右手直角坐标系中使用的张量形式。

### 在主轴系求行列式与伴随矩阵

记 $s_x=s_{xx}$、$s_y=s_{yy}$、$s_z=s_{zz}$。在主轴系中，

$$
\sigma=
\begin{pmatrix}
s_x&a_z&-a_y\\
-a_z&s_y&a_x\\
a_y&-a_x&s_z
\end{pmatrix}.
$$

按第一行展开行列式，两个含 $a_xa_ya_z$ 的项相消，剩下

$$
d\equiv\det\sigma=s_xs_ys_z+s_xa_x^2+s_ya_y^2+s_za_z^2.
$$

逆矩阵等于伴随矩阵除以 $d$。例如伴随矩阵的 $xy$ 元素是原矩阵的 $yx$ 代数余子式，等于 $a_xa_y-a_zs_z$。各余子式组成

$$
\operatorname{adj}\sigma=
\begin{pmatrix}
s_ys_z+a_x^2 & a_xa_y-s_za_z & a_xa_z+s_ya_y\\
a_xa_y+s_za_z & s_zs_x+a_y^2 & a_ya_z-s_xa_x\\
a_xa_z-s_ya_y & a_ya_z+s_xa_x & s_xs_y+a_z^2
\end{pmatrix}.
$$

### 写成任意坐标系中的形式

行列式中的前三个主轴因子构成 $\det s$，其余各项构成二次型 $a_i s_{ik}a_k$。伴随矩阵的对称部分由 $\operatorname{adj}s$ 和 $a_i a_k$ 组成，反对称部分对应于向量 $-s_{ik}a_k$。因此，在任意右手直角坐标系中，沿重复指标求和，有

$$
\boxed{
(\sigma^{-1})_{ik}
=\frac{(\operatorname{adj}s)_{ik}+a_i a_k-\epsilon_{ik\ell}s_{\ell m}a_m}
{\det s+a_p s_{pq}a_q}}.
$$

若记 $(\sigma^{-1})_{ik}=\rho_{ik}+\epsilon_{ik\ell}b_\ell$，其中 $\rho_{ik}=\rho_{ki}$，则

$$
\rho_{ik}=\frac{(\operatorname{adj}s)_{ik}+a_i a_k}{d},\qquad
b_i=-\frac{s_{ik}a_k}{d}.
$$

当 $s$ 可逆时，可将 $\operatorname{adj}s$ 写成 $(\det s)s^{-1}$。伴随矩阵的写法只要求 $d\ne0$。在无霍尔项的极限 $\boldsymbol a=\boldsymbol 0$，结果还原为 $\sigma^{-1}=s^{-1}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The calculations are most simply effected by taking a system of coordinates in which the axes are the principal axes of the tensor $s_{ik}$ ; the form of the results in an arbitrary coordinate system can easily be deduced

<!-- Source PDF p. 106 -->

from their form in this particular case. The determinant $|\sigma|$ is

$$
\begin{array}{r l} | \sigma | = & \left| \begin{array}{c c c} s _ {x x} & a _ {z} & - a _ {y} \\ - a _ {z} & s _ {y y} & a _ {x} \\ a _ {y} & - a _ {x} & s _ {z z} \end{array} \right| \\ = & s _ {x x} s _ {y y} s _ {z z} + s _ {x x} a _ {x} ^ {2} + s _ {y y} a _ {y} ^ {2} + s _ {z z} a _ {z} ^ {2}. \end{array}
$$

In the general case we evidently have

$$
| \sigma | = | s | + s _ {i k} a _ {i} a _ {k}.
$$

From the minors of this determinant we find the components of the inverse tensor:

$$
\sigma_ {x x} ^ {- 1} = \rho_ {x x} = (s _ {y y} s _ {z z} + a _ {x} ^ {2}) / | \sigma |,
$$

$$
\sigma_ {x y} ^ {- 1} = \rho_ {x y} + b _ {z} = (a _ {x} a _ {y} - a _ {z} s _ {z z}) / | \sigma |, \dots
$$

The general expressions which give these results for the particular system of coordinates chosen are

$$
\rho_ {i k} = \{s _ {i k} ^ {- 1} | s | + a _ {i} a _ {k} \} / | \sigma |, \qquad b _ {i} = - s _ {i k} a _ {k} / | \sigma |.
$$

This completes the solution.

---
