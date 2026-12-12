## 题面

> [中文第 6 卷 · §17 · 第 4 题 · 原书 PDF 第 75 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex) / [英文第 6 卷 · §17 · 第 4 题 · 原书 PDF 第 66 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex)

半径为 $R_1$ 的内圆柱在半径为 $R_2$ 的静止同轴外圆柱内，以速度 $u$ 沿共同轴线运动，其中 $R_2>R_1$。两圆柱面之间充满黏性流体。求相应的流动。

## 解答

### 解题思路

两个壁面的轴向速度不同，无滑移条件给出速度在内外壁的值。先用轴向动量方程确定速度怎样随半径变化，再用径向速度梯度求壁面的摩擦力。

### 速度与压强

取 $z$ 轴沿内圆柱的运动方向，$r$ 为到轴线的距离。考虑忽略端部效应、没有外加轴向压强梯度的定常流动。速度为 $\boldsymbol v=v(r)\boldsymbol e_z$，自动满足不可压缩条件，对流加速度 $v\,\partial_z\boldsymbol v$ 也为零。径向和周向动量方程分别给出 $\partial_r p=0$ 和 $\partial_\varphi p=0$，再由无轴向压强梯度的条件得到 $p$ 为常量。两种原文中的“压强亦然”至多可理解为压强没有轴向依赖，纯轴向速度场的径向动量平衡进一步排除了径向压强变化。

令 $\eta$ 为动力黏度。轴向方程为

$$
\frac{\eta}{r}\frac{\mathrm d}{\mathrm dr}
\left(r\frac{\mathrm dv}{\mathrm dr}\right)=0.
$$

积分一次得 $r\,\mathrm dv/\mathrm dr=C$。以外壁无滑移条件 $v(R_2)=0$ 为积分起点，得到 $v(r)=C\ln(r/R_2)$。再由内壁条件 $v(R_1)=u$ 得

$$
v(r)=u\,\frac{\ln(R_2/r)}{\ln(R_2/R_1)}.
$$

### 两圆柱受到的摩擦力

流体的剪应力为

$$
\sigma_{zr}=\eta\frac{\mathrm dv}{\mathrm dr}
=-\frac{\eta u}{r\ln(R_2/R_1)}.
$$

从固体指向流体的法向在内壁为 $+\boldsymbol e_r$，在外壁为 $-\boldsymbol e_r$。各自的剪应力乘以单位轴向长度的壁面面积 $2\pi R_i$，得到流体对两壁的轴向力

$$
\frac{\boldsymbol F_1}{l}
=-\frac{2\pi\eta u}{\ln(R_2/R_1)}\boldsymbol e_z,
\qquad
\frac{\boldsymbol F_2}{l}
=+\frac{2\pi\eta u}{\ln(R_2/R_1)}\boldsymbol e_z.
$$

内壁受到与其运动方向相反的阻力，外壁受到沿流动方向的拖曳力。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take cylindrical polar coordinates, with the z-axis along the axis of the cylinders. The velocity is everywhere along the z-axis and depends only on r (as does the pressure): $v_{z} = v(r)$ . We obtain for v the equation

$$
\triangle v = \frac {1}{r} \frac {\mathrm{d}}{\mathrm{d} r} \left(r \frac {\mathrm{d} v}{\mathrm{d} r}\right) = 0;
$$

the term $(\mathbf{v} \cdot \mathbf{grad})\mathbf{v} = v \partial v / \partial z$ vanishes identically. Using the boundary conditions $v = u$ for $r = R_1$ and $v = 0$ for $r = R_2$ , we find

$$
v = u \frac {\log (r / R _ {2})}{\log (R _ {1} / R _ {2})}.
$$

The frictional force per unit length of either cylinder is $2\pi\eta u/\log(R_{2}/R_{1})$ .

---
