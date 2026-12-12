## 题面

> [中文第 7 卷 · §19 · 第 7 题 · 原书 PDF 第 99 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex) / [英文第 7 卷 · §19 · 第 7 题 · 原书 PDF 第 98 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex)

一根柔索悬挂在两个给定点之间，受均匀重力作用。与其承受拉力的能力相比，抗弯能力可以忽略。给定柔索的长度，求其平衡形状。

## 解答

### 解题思路

柔索的弯矩可忽略，所以拉力沿局部切线。微段平衡给出恒定的水平张力分量，而竖直张力分量等于从水平切点到该处的索段重量。利用这两个分量和切线的关系即可积分出索形。

### 从张力平衡得到悬链线

取水平坐标 $x$ 向右、竖直坐标 $y$ 向上，以 $s$ 表示从左向右增加的弧长。设 $q$ 为柔索单位弧长的恒定重量，$T$ 为张力大小。对微段作受力平衡，右端拉力沿切线，左端拉力与切线反向，重力为 $-q\mathbf e_y\,ds$，于是

$$
\frac{d}{ds}\left(T\frac{dx}{ds}\right)=0,\qquad
\frac{d}{ds}\left(T\frac{dy}{ds}\right)=q.
$$

设两挂点的水平距离大于零。记水平张力分量为 $H>0$，平移弧长的零点以吸收竖直分量的积分常数，就有

$$
T\frac{dx}{ds}=H,\qquad T\frac{dy}{ds}=qs,\qquad
T=\sqrt{H^2+q^2s^2}.
$$

$s=0$ 对应悬链线的最低点，可能位于两挂点之间，也可能只位于该曲线的延长线上。令 $a=H/q$，代入切线分量并积分，得到

$$
x=x_0+a\,\operatorname{arsinh}\frac{s}{a},\qquad
y=y_0+\sqrt{a^2+s^2}.
$$

消去 $s$，柔索的形状为悬链线

$$
\boxed{y=y_0+a\cosh\frac{x-x_0}{a}}.
$$

这里采用竖直向上的坐标，使最低点处 $y$ 取极小值。若采用材料所述的竖直向下坐标，则以正张力 $T$ 写平衡时，竖直分量的导数应为 $-q$，悬链线方程中的双曲余弦项也应带负号。

### 用挂点与索长确定常数

设挂点为 $(x_1,y_1)$、$(x_2,y_2)$，$D=x_2-x_1>0$，$\Delta y=y_2-y_1$，实际索长为 $S$。由 $s=a\sinh((x-x_0)/a)$，令 $u_i=(x_i-x_0)/a$，可写出

$$
S=a(\sinh u_2-\sinh u_1),\qquad
\Delta y=a(\cosh u_2-\cosh u_1).
$$

用双曲函数的和差公式消去 $(u_1+u_2)/2$，得到

$$
\sqrt{S^2-(\Delta y)^2}=2a\sinh\frac{D}{2a}.
$$

当索长大于两挂点的直线距离时，右边随 $a>0$ 增大由无穷大严格减小到 $D$，因此 $a$ 唯一确定。再由

$$
\tanh\frac{x_1+x_2-2x_0}{2a}=\frac{\Delta y}{S}
$$

确定 $x_0$，并代入任一挂点确定 $y_0$。当索长趋于两挂点的直线距离时，$a$ 趋于无穷，悬链线趋于直线。若两挂点在同一竖线上，水平张力分量为零。在忽略索的厚度和自接触的理想模型中，较长的索由两段竖直索在最低点折返，最低点的高度为 $(y_1+y_2-S)/2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the plane of the wire as the $xy$ -plane, with the $y$ -axis vertically downwards. In equation (19.3) we can neglect the term $\mathrm{d}\mathbf{M} / \mathrm{d}l$ , since $\mathbf{M}$ is proportional to $EI$ . Then $\mathbf{F} \times \mathbf{t} = 0$ , i.e. $\mathbf{F}$ is parallel to $\mathbf{t}$ at every point, and we can put $\mathbf{F} = F\mathbf{t}$ . Equation (19.2) then gives

$$
\frac {\mathrm{d}}{\mathrm{d} l} \left(F \frac {\mathrm{d} x}{\mathrm{d} l}\right) = 0, \quad \frac {\mathrm{d}}{\mathrm{d} l} \left(F \frac {\mathrm{d} y}{\mathrm{d} l}\right) = q,
$$

where $q$ is the weight of the wire per unit length; hence $F \, \mathrm{d}x / \mathrm{d}l = c$ , $F \, \mathrm{d}y / \mathrm{d}l = ql$ , and so $F = \sqrt{(c^2 + q^2l^2)}$ , so that $\mathrm{d}x / \mathrm{d}l = A / \sqrt{(A^2 + l^2)}$ , $\mathrm{d}y / \mathrm{d}l = l / \sqrt{(A^2 + l^2)}$ , where $A = c / q$ . Integration gives $x = A \sinh^{-1}(l / A)$ , $y = \sqrt{(A^2 + l^2)}$ , whence $y = A \cosh (x / A)$ , i.e. the wire takes the form of a catenary. The choice of origin and the constant $A$ are determined by the fact that the curve must pass through the two given points and have a given length.

---
