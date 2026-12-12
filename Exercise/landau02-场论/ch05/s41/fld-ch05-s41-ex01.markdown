## 题面

> [中文第 2 卷 · §41 · 第 1 题 · 原书 PDF 第 125 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch05-ex-s41-problems.tex) / [英文第 2 卷 · §41 · 第 1 题 · 原书 PDF 第 111 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch05-ex-s41-problems.tex)

求一个均匀带电的实心椭球相对于其中心的电四极矩。

## 解答

### 解题思路

沿椭球的三条主轴选取坐标，利用反射对称性消去四极矩的非对角元。再按三个半轴分别缩放坐标，把所需的二阶矩积分化为单位球上的积分。

### 计算椭球的二阶矩

设椭球的半轴为 $a,b,c$，均匀体电荷密度为 $\rho$，总电荷为 $e=(4\pi/3)abc\rho$。原点取在椭球中心，坐标轴沿三条主轴。按本题的约定，四极矩张量为

$$
D_{ij}
=\rho\int_{\rm 椭球}(3x_i x_j-r^2\delta_{ij})\,\mathrm d^3r,
\qquad r^2=x^2+y^2+z^2.
$$

当 $i\ne j$ 时，对 $x_i$ 作反射，积分区域不变而被积函数反号，所以 $D_{xy}=D_{xz}=D_{yz}=0$。

令 $x=au$、$y=bv$、$z=cw$，体积元变为 $abc\,\mathrm du\,\mathrm dv\,\mathrm dw$，积分区域变为单位球 $\mathcal B$，即 $u^2+v^2+w^2\le1$。由球对称性，$u^2$、$v^2$ 和 $w^2$ 的积分相等，各为三者之和的三分之一。设 $s=\sqrt{u^2+v^2+w^2}$，则

$$
\int_{\mathcal B}u^2\,\mathrm d^3u
=\frac{1}{3}\int_{\mathcal B}s^2\,\mathrm d^3u
=\frac{4\pi}{3}\int_0^1s^4\,\mathrm ds
=\frac{4\pi}{15}.
$$

因此三个二阶矩分别为

$$
\rho\int_{\rm 椭球}x^2\,\mathrm d^3r=\frac{ea^2}{5},\qquad
\rho\int_{\rm 椭球}y^2\,\mathrm d^3r=\frac{eb^2}{5},\qquad
\rho\int_{\rm 椭球}z^2\,\mathrm d^3r=\frac{ec^2}{5}.
$$

### 四极矩的主分量

代回四极矩定义，得到

$$
\boxed{
\begin{aligned}
D_{xx}&=\frac{e}{5}(2a^2-b^2-c^2),\\
D_{yy}&=\frac{e}{5}(2b^2-a^2-c^2),\\
D_{zz}&=\frac{e}{5}(2c^2-a^2-b^2).
\end{aligned}
}
$$

三个主分量之和为零，符合四极矩张量的无迹定义。当 $a=b=c$ 时，三个分量都为零，符合球对称性。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Replacing the summation in (41.3) by an integration over the volume of the ellipsoid, we have:

$$
D _ {x x} = \rho \int \int \int (2 x ^ {2} - y ^ {2} - z ^ {2}) d x   d y   d z, \quad \text { etc. }
$$

Let us choose the coordinate axes along the axes of the ellipsoid with the origin at its center; from symmetry considerations it is obvious that these axes are the principal axes of the tensor $D_{\alpha\beta}$ . By means of the transformation

$$
x = x ^ {\prime} a, \quad y = y ^ {\prime} b, \quad z = z ^ {\prime} c
$$

the integration over the volume of the ellipsoid

$$
\frac {x ^ {2}}{a ^ {2}} + \frac {y ^ {2}}{b ^ {2}} + \frac {z ^ {2}}{c ^ {2}} = 1
$$

is reduced to integration over the volume of the unit sphere

$$
x ^ {\prime 2} + y ^ {\prime 2} + z ^ {\prime 2} = 1.
$$

As a result we obtain:

$$
D _ {x x} = \frac {e}{5} (2 a ^ {2} - b ^ {2} - c ^ {2}), \quad D _ {y y} = \frac {e}{5} (2 b ^ {2} - a ^ {2} - c ^ {2}),
$$

$$
D _ {z z} = \frac {e}{5} (2 c ^ {2} - a ^ {2} - b ^ {2}),
$$

where $e = (4\pi / 3)abcq$ is the total charge of the ellipsoid.

[Source: The Classical Theory of Fields, §41, Problem 1, English PDF pp. 111–112.]

---
