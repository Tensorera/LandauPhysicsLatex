## 题面

> [中文第 1 卷 · §32 · 第 2 题 · 原书 PDF 第 117 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex) / [英文第 1 卷 · §32 · 第 2 题 · 原书 PDF 第 129 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex)

求下列均匀连续体相对于各自质心的主转动惯量。各物体的总质量记为 $\mu$。

a) 长为 $l$ 的细长杆，忽略杆的横截面尺寸。

b) 半径为 $R$ 的实心球体。提示可先求三个主转动惯量之和。

c) 半径为 $R$、高为 $h$ 的圆柱体。

d) 棱长为 $a,b,c$ 的长方体。

e) 高为 $h$、底面半径为 $R$ 的实心圆锥体。按图 38 可先以锥顶为原点求惯量，再将轴平移到质心。

f) 半轴长为 $a,b,c$ 的实心三轴椭球体。可将三个坐标分别除以对应的半轴，把积分化为单位球上的积分。

## 解答

### 解题思路

先根据反射或旋转对称性选好主轴，再积分质量元到各轴的距离平方。圆锥的质心不在几何端点或中点，先用从锥顶量起的截面半径积分，再用平行轴定理。

### a) 细长杆

一般地，过质心的第 $i$ 轴的转动惯量为
$$
I_i=\int (r^2-x_i^2)\,\mathrm dm,\qquad r^2=x_1^2+x_2^2+x_3^2.
$$
取杆沿 $x_3$ 轴，原点在杆的中点，线密度为 $\mu/l$。忽略杆的粗细时，质量元到杆轴的距离为零，到任一横轴的距离为 $|x_3|$。因此
$$
\boxed{I_1=I_2=\frac{\mu}{l}\int_{-l/2}^{l/2}x_3^2\,\mathrm dx_3
=\frac{\mu l^2}{12},\qquad I_3=0.}
$$

### b) 实心球体

以球心为原点，球对称性使三个主惯量相等。设体密度为 $\rho=3\mu/(4\pi R^3)$，三个转动惯量相加时，每个坐标的平方恰好出现两次。因此
$$
3I_1=2\rho\int r^2\,\mathrm dV
=8\pi\rho\int_0^R r^4\,\mathrm dr
=\frac{8\pi\rho R^5}{5}.
$$
代入密度得到
$$
\boxed{I_1=I_2=I_3=\frac25\mu R^2.}
$$
英文材料中的 $2/6$ 与球壳积分不符，分母应为 5。

### c) 圆柱体

以圆柱中心为原点，$x_3$ 轴沿圆柱轴。均匀截面圆盘上，距轴为 $r$ 的面积元为 $2\pi r\,\mathrm dr$。各截面的半径均为 $R$，所以
$$
I_3=\frac{\mu}{\pi R^2}\int_0^R r^2\,2\pi r\,\mathrm dr
=\frac{\mu R^2}{2}.
$$
圆截面内的对称性给出 $\int x_1^2\,\mathrm dm=\int x_2^2\,\mathrm dm=I_3/2$。沿轴的单位长度质量为 $\mu/h$，故
$$
\int x_3^2\,\mathrm dm=\frac{\mu}{h}\int_{-h/2}^{h/2}x_3^2\,\mathrm dx_3
=\frac{\mu h^2}{12}.
$$
与相应的截面坐标平方积分相加，得到
$$
\boxed{I_1=I_2=\frac{\mu}{4}\left(R^2+\frac{h^2}{3}\right),\qquad I_3=\frac{\mu R^2}{2}.}
$$

### d) 长方体

取过几何中心、分别平行于棱 $a,b,c$ 的三条轴为 $x_1,x_2,x_3$。关于三个坐标平面的反射对称性使各乘积矩为零。对每个坐标，垂直于相应轴的截面积为常量，因此该坐标的质量加权平方平均值就是在对应棱长区间上的均匀平均值。例如
$$
\frac1\mu\int x_1^2\,\mathrm dm
=\frac1a\int_{-a/2}^{a/2}x_1^2\,\mathrm dx_1
=\frac{a^2}{12}.
$$
三个坐标的平方平均值分别为 $a^2/12$、$b^2/12$、$c^2/12$。每个惯量取与其轴垂直的两个坐标的贡献，故
$$
\boxed{I_1=\frac{\mu}{12}(b^2+c^2),\qquad
I_2=\frac{\mu}{12}(a^2+c^2),\qquad
I_3=\frac{\mu}{12}(a^2+b^2).}
$$

### e) 实心圆锥体

按图 38，以锥顶为原点，沿锥轴指向底面的坐标记为 $z$。高度 $z$ 处的圆盘半径为 $Rz/h$，质量为
$$
\mathrm dm=\rho\pi R^2\frac{z^2}{h^2}\,\mathrm dz
=\frac{3\mu z^2}{h^3}\,\mathrm dz,\qquad 0\le z\le h.
$$
由此算得质心到锥顶的距离 $z_{\mathrm c}$，以及高度坐标的平方积分
$$
z_{\mathrm c}=\frac1\mu\int_0^h z\,\mathrm dm=\frac{3h}{4},\qquad
\int_0^h z^2\,\mathrm dm=\frac{3\mu h^2}{5}.
$$
每个圆盘对锥轴的惯量为 $(Rz/h)^2\,\mathrm dm/2$，所以
$$
I_3'=\frac{R^2}{2h^2}\int_0^h z^2\,\mathrm dm
=\frac{3\mu R^2}{10}.
$$
过锥顶的两条横轴各获得一半的截面惯量，再加上高度的贡献，即
$$
I_1'=I_2'=\frac{I_3'}2+\int_0^h z^2\,\mathrm dm
=\frac35\mu\left(\frac{R^2}{4}+h^2\right).
$$
将横轴平移到质心，用平行轴定理减去 $\mu z_{\mathrm c}^2$。锥轴本身经过质心，故
$$
\boxed{I_1=I_2=\frac{3\mu}{20}\left(R^2+\frac{h^2}{4}\right),\qquad
I_3=I_3'=\frac{3\mu R^2}{10}.}
$$
英文材料中的质心位置 $h/2$ 和惯量系数与截面质量随 $z^2$ 增长的实心圆锥不符。质心偏向底面，积分值为 $3h/4$。

### f) 实心三轴椭球体

质心在椭球中心，三个椭球轴是惯量主轴。令
$$
x_1=a\xi,\qquad x_2=b\eta,\qquad x_3=c\zeta.
$$
椭球内部变为单位球 $B$，即 $\xi^2+\eta^2+\zeta^2\le1$，体积元变为 $abc\,\mathrm d\xi\,\mathrm d\eta\,\mathrm d\zeta$。单位球内，由旋转对称性，
$$
\int_B \xi^2\,\mathrm dV
=\int_B \eta^2\,\mathrm dV
=\int_B \zeta^2\,\mathrm dV
=\frac{4\pi}{3}\int_0^1 r^4\,\mathrm dr
=\frac{4\pi}{15}.
$$
这里用到三个坐标平方的积分之和等于 $\int_B r^2\,\mathrm dV$。于是
$$
I_1=\rho abc\int_B(b^2\eta^2+c^2\zeta^2)\,\mathrm dV
=\rho abc\,\frac{4\pi}{15}(b^2+c^2).
$$
三个坐标的质量加权平方积分分别为 $\mu a^2/5$、$\mu b^2/5$、$\mu c^2/5$，其中 $\mu=4\pi\rho abc/3$。因此
$$
\boxed{I_1=\frac{\mu}{5}(b^2+c^2),\qquad
I_2=\frac{\mu}{5}(a^2+c^2),\qquad
I_3=\frac{\mu}{5}(a^2+b^2).}
$$
当 $a=b=c=R$ 时，三个结果均化为实心球体的 $\frac25\mu R^2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. (a) $I_{1} = I_{2} = \frac{1}{12}\mu l^{2}, I_{3} = 0$ (we neglect the thickness of the rod).

(b) $I_{1}=I_{2}=I_{3}=\frac{2}{6}\mu R^{2}$ (found by calculating the sum $I_{1}+I_{2}+I_{3}=2\rho\int r^{2}dV$ ).

(c) $I_{1} = I_{2} = \frac{1}{4}\mu (R^{2} + \frac{1}{3} h^{2}), I_{3} = \frac{1}{2}\mu R^{2}$ (where the $x_{3}$ -axis is along the axis of the cylinder).

(d) $I_{1}=\frac{1}{12}\mu(b^{2}+c^{2})$ , $I_{2}=\frac{1}{12}\mu(a^{2}+c^{2})$ , $I_{3}=\frac{1}{12}\mu(a^{2}+b^{2})$ (where the axes $x_{1}, x_{2}, x_{3}$ are along the sides a, b, c respectively).

(e) We first calculate the tensor $I'_{tk}$ with respect to axes whose origin is at the vertex of the cone (Fig. 38). The calculation is simple if cylindrical co-ordinates are used, and the result is $I'_{1} = I'_{2} = \frac{3}{2}\mu (\frac{1}{4}R^{2} + h^{2})$ , $I'_{3} = \frac{3}{4}\mu R^{2}$ . The centre of mass is easily shown to be on the axis of the cone and at a distance $a = \frac{1}{2}h$ from the vertex. Formula (32.12) therefore gives $I_{1} = I_{2} = I'_{1} - \mu a^{2} = \frac{3}{4}\mu (R^{2} + \frac{1}{4}h^{2})$ , $I'_{3} = I_{3} = \frac{1}{4}\mu R^{2}$ .

FIG. 38 [English PDF p. 129]

(f) The centre of mass is at the centre of the ellipsoid, and the principal axes of inertia are along the axes of the ellipsoid. The integration over the volume of the ellipsoid can be reduced to one over a sphere by the transformation $x = a\xi$ , $y = b\eta$ , $z = c\zeta$ , which converts the equation of the surface of the ellipsoid $x^2 /a^2 +y^2 /b^2 +z^2 /c^2 = 1$ into that of the unit sphere $\xi^2 +\eta^2 +\zeta^2 = 1$ .

For example, the moment of inertia about the x-axis is

$$
\begin{array}{r l} I _ {1} & = \rho \iiint (y ^ {2} + z ^ {2}) \mathrm{d} x \mathrm{d} y \mathrm{d} z \\ & = \rho a b c \iiint (b ^ {2} \eta^ {2} + c ^ {2} \zeta^ {2}) \mathrm{d} \xi \mathrm{d} \eta \mathrm{d} \zeta \\ & = \frac {1}{2} a b c I ^ {\prime} (b ^ {2} + c ^ {2}), \end{array}
$$

where $I'$ is the moment of inertia of a sphere of unit radius. Since the volume of the ellipsoid is $4\pi abc / 3$ , we find the moments of inertia $I_1 = \frac{1}{t}\mu (b^2 + c^2)$ , $I_2 = \frac{1}{t}\mu (a^2 + c^2)$ , $I_3 = \frac{1}{t}\mu (a^2 + b^2)$ .

[Source: Mechanics, §32, Problem 2, English PDF p. 129.]

---
