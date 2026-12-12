## 题面

> [中文第 6 卷 · §10 · 第 5 题 · 原书 PDF 第 40 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex) / [英文第 6 卷 · §10 · 第 5 题 · 原书 PDF 第 35 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex)

求不可压缩理想流体绕过物体时，在物体表面驻点附近的势流（图 2）。

![原书图 2](<../../../../ConvertedLatex(CN)/06Fluid Mechanics/images/p0035-0514.jpg>)

## 解答

### 解题思路

驻点的速度为零，所以速度势的一次项消失，通常由二次项决定最低阶的局部速度场。取物面在驻点处的切平面，先用不可穿透条件去掉含法向坐标的交叉项，再用拉普拉斯方程约束二次项。

### 驻点附近的速度势

把驻点取为原点，物面在该点的切平面取为 $z=0$。记 $r=\sqrt{x^2+y^2+z^2}$。略去势的常数项，由 $\nabla\varphi(0)=0$，光滑速度势的展开为

$$
\varphi=Ax^2+By^2+Cz^2+Dxy+Eyz+Fzx+O(r^3).
$$

在所求的线性速度阶次，物面可用切平面代替。对于光滑曲面，曲面相对切平面的高度偏差是二阶小量，法向的变化是一阶小量，而驻点附近的速度本身也是一阶小量。因此曲率对法向速度条件的贡献从二阶起出现。要求 $v_z=\partial_z\varphi$ 在 $z=0$ 上的一次项为零，即 $Ey+Fx=0$，故 $E=F=0$。不可压缩性给出 $\nabla^2\varphi=0$，因而 $A+B+C=0$。

在切平面内转动坐标轴，可将实对称二次型 $Ax^2+By^2+Dxy$ 对角化。仍记对角化后的两个系数为 $A,B$，于是最低阶的势和速度为

$$
\varphi_2=Ax^2+By^2-(A+B)z^2,
\qquad
\mathbf v_1=\big(2Ax,\ 2By,\ -2(A+B)z\big).
$$

$A,B$ 的量纲均为时间的倒数，其数值由来流和物体整体形状等条件决定。若二次项全部为零，局部流动的首项需要从更高阶求得。

### 关于法线轴对称的流动

若流动绕 $z$ 轴对称，则 $A=B$。此时

$$
\varphi_2=A(x^2+y^2-2z^2),\qquad
\mathbf v_1=(2Ax,2Ay,-4Az).
$$

用参数 $\lambda$ 沿流线积分 $\mathrm d\mathbf r/\mathrm d\lambda=\mathbf v_1$，有

$$
x=x_0e^{2A\lambda},\qquad
y=y_0e^{2A\lambda},\qquad
z=z_0e^{-4A\lambda},
$$

其中 $x_0,y_0,z_0$ 是流线上一点的坐标。方位角保持不变，且 $x^2z$、$y^2z$ 各自为常数。在固定的子午面内，令 $r_\perp=\sqrt{x^2+y^2}$，一般流线满足 $r_\perp^2z=\text{常数}$，是三次双曲线。轴线和切平面内的径向直线是对应的特殊流线。

### 沿一个切向方向均匀的流动

若流动沿 $y$ 方向均匀，例如沿 $z$ 方向的来流绕轴线平行于 $y$ 的圆柱流动，则速度场不依赖 $y$。在线性速度场中，这要求 $B=0$，于是

$$
\varphi_2=A(x^2-z^2),\qquad
\mathbf v_1=(2Ax,0,-2Az).
$$

流线位于 $y=\text{常数}$ 的平面内，且沿流线有

$$
\frac{\mathrm d(xz)}{\mathrm d\lambda}
=z(2Ax)+x(-2Az)=0.
$$

所以一般流线为双曲线 $xz=\text{常数}$。当该常数为零时，流线沿截面内的坐标轴方向。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. A small part of the surface of the body near the stagnation point may be regarded as plane. Let us take it as the xy-plane. Expanding $\phi$ for x, y, z small, we have as far as the second-order terms

$$
\phi = a x + b y + c z + A x ^ {2} + B y ^ {2} + C z ^ {2} + D x y + E y z + F z x;
$$

a constant term in $\phi$ is immaterial. The constant coefficients are determined so that $\phi$ satisfies the equation $\triangle\phi = 0$ and the boundary conditions $v_{z} = \partial\phi/\partial z = 0$ for $z = 0$ and all $x, y, \partial\phi/\partial x = \partial\phi/\partial y = 0$ for $x = y = z = 0$ (the stagnation point). This gives $a = b = c = 0; C = -A - B, E = F = 0$ . The term $Dxy$ can always be removed by an appropriate rotation of the $x$ and $y$ axes. We then have

$$
\phi = A x ^ {2} + B y ^ {2} - (A + B) z ^ {2}.\tag{1}
$$

If the flow is axially symmetrical about the z-axis (symmetrical flow past a solid of revolution), we must have A = B, so that

$$
\phi = A (x ^ {2} + y ^ {2} - 2 z ^ {2}).
$$

The velocity components are $v_{x}=2Ax, v_{y}=2Ay, v_{z}=-4Az$ . The streamlines are given by equations (5.2), from which we find $x^{2}z=c_{1}, y^{2}z=c_{2}$ , i.e. the streamlines are cubical hyperbolae.

If the flow is uniform in the y-direction (e.g. flow in the z-direction past a cylinder with its axis in the y-direction), we must have B = 0 in (1), so that

$$
\phi = A (x ^ {2} - z ^ {2}).
$$

The streamlines are the hyperbolae $xz = \text{constant}$ .

<!-- Source footnote, PDF p. 35 -->
‡ If the boundary planes are supposed infinite, Problems 5 and 6 involve degeneracy, in that the values of the constants A and B in the solutions are indeterminate. In actual cases of flow past finite bodies, they are determined by the general conditions of the problem.

---
