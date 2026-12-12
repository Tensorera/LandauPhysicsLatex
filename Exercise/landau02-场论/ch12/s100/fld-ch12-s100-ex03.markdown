## 题面

> [中文第 2 卷 · §100 · 第 3 题 · 原书 PDF 第 352 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s100-problems.tex) / [英文第 2 卷 · §97 · 第 2 题 · 原书 PDF 第 298 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s97-problems.tex)

求一个欧几里得空间中的旋转曲面，使曲面上的内禀几何与中心对称真空引力场中经过中心方向的“平面”几何相同。可取史瓦西静态外区的赤道截面 $\theta=\pi/2$，其距离元为

$$
\mathrm dl^2=\frac{\mathrm dr^2}{1-r_{\mathrm g}/r}+r^2\mathrm d\varphi^2,
\qquad r>r_{\mathrm g}.
$$

## 解答

### 解题思路

截面上半径坐标为 $r$ 的圆周长是 $2\pi r$，所以在旋转曲面上应把 $r$ 取作到旋转轴的柱半径。让旋转曲面的母线弧长与原度规给出的径向固有距离相等，即可求出母线 $z(r)$。

### 比较线元并积分

欧几里得空间的柱坐标线元为 $\mathrm dr^2+\mathrm dz^2+r^2\mathrm d\varphi^2$。母线 $z=z(r)$ 绕轴旋转后，曲面上的线元是

$$
\mathrm dl^2=\bigl(1+z'(r)^2\bigr)\mathrm dr^2+r^2\mathrm d\varphi^2.
$$

与题给线元逐项比较，得到

$$
1+z'(r)^2=\left(1-\frac{r_{\mathrm g}}r\right)^{-1},
\qquad
z'(r)=\pm\sqrt{\frac{r_{\mathrm g}}{r-r_{\mathrm g}}}.
$$

把 $r=r_{\mathrm g}$ 对应的高度定为零，积分得

$$
\boxed{
z=\pm2\sqrt{r_{\mathrm g}(r-r_{\mathrm g})},
\qquad
r=r_{\mathrm g}+\frac{z^2}{4r_{\mathrm g}}.
}
$$

任一半支都表示原来的一个静态外区。两支关于 $z=0$ 镜像，拼接后形成有最小圆周的旋转曲面，称为弗拉姆抛物面。

### 最小圆周处的几何

$z(r)$ 在 $r=r_{\mathrm g}$ 处有平方根分支，且 $\mathrm dz/\mathrm dr$ 发散。改用 $z$ 作径向参数，诱导度规则为

$$
\mathrm dl^2=
\left(1+\frac{z^2}{4r_{\mathrm g}^2}\right)\mathrm dz^2
+\left(r_{\mathrm g}+\frac{z^2}{4r_{\mathrm g}}\right)^2\mathrm d\varphi^2.
$$

两个系数在 $z=0$ 都有限且为正。史瓦西面积半径 $r$ 在这里取极小值，因而无法作为跨越最小圆周的光滑坐标。题给材料所说的奇异性出现在 $z(r)$ 和以 $r$ 表示的静态空间线元中。静态外区可在该圆周处作光滑的空间补全，补全后的另一半对应另一份外区。将同一史瓦西坐标表达式直接代到 $r<r_{\mathrm g}$，径向项变成负值，超出了这道题所用正定空间度规的适用范围。

若用母线弧长 $\ell$ 描述曲面，则 $K=-r_{\ell\ell}/r=-r_{\mathrm g}/(2r^3)$。因此前一题的径向截面确实具有负高斯曲率，并且在最小圆周处曲率有限。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The geometry on the surface of rotation $z = z(r)$ is determined (in cylindrical coordinates) by the element of length:

$$
d l ^ {2} = d r ^ {2} + d z ^ {2} + r ^ {2} d \varphi^ {2} = d r ^ {2} (1 + z ^ {\prime 2}) + r ^ {2} d \varphi^ {2}.
$$

Comparing with the element of length (97.4) in the “plane” $\theta = \pi/2$

$$
d l ^ {2} = r ^ {2} d \varphi^ {2} + \frac {d r ^ {2}}{1 - r _ {g} / r},
$$

we find

$$
1 + z ^ {\prime 2} = \left(1 - \frac {r _ {g}}{r}\right) ^ {- 1},
$$

from which

$$
z = 2 \sqrt {r _ {g} (r - r _ {g})}.
$$

For $r = r_g$ this function has a singularity—a branch point. The reason for this is that the spatial metric (97.15) in contrast to the space-time metric (97.14), actually has a singularity at $r = r_g$ .

The general properties of the geometry on “planes” passing through the center, which were mentioned in the preceding problem, can also be found by considering the curvature in the pictorial model given here.

[Source: The Classical Theory of Fields, §97, Problem 2, English PDF pp. 298–299.]

---
