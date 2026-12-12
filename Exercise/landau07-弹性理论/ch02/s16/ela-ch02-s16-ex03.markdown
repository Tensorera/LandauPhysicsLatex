## 题面

> [中文第 7 卷 · §16 · 第 3 题 · 原书 PDF 第 85 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex) / [英文第 7 卷 · §16 · 第 3 题 · 原书 PDF 第 84 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex)

求边长为 $a$ 的实心等边三角形截面杆的扭转刚度。

## 解答

### 解题思路

应力函数必须在三条自由边上为零，可以把到三条边的距离相乘作为试探函数。等边三角形的对称性使这个三次多项式的拉普拉斯恰为常数，从而可直接定出系数。

### 应力函数与扭转刚度

取原点为三角形中心，$x$ 轴沿一条高且指向这条高所对应的边，$y$ 轴沿该边。记内切圆半径为 $r_i=a/(2\sqrt3)$，三条边所在的直线为 $x=r_i$、$x+\sqrt3y=-2r_i$、$x-\sqrt3y=-2r_i$。构造

$$
P=(r_i-x)(2r_i+x+\sqrt3y)(2r_i+x-\sqrt3y)
=-x^3+3xy^2-3r_i(x^2+y^2)+4r_i^3.
$$

三次项是调和多项式，故 $\nabla^2P=-12r_i$。因此 $\chi=P/(12r_i)$ 满足 $\nabla^2\chi=-1$ 和自由边界条件 $\chi=0$。

记截面面积为 $S_\triangle=\sqrt3a^2/4$。用三条边的距离除以相应的高，可得面积坐标 $\lambda_1=(r_i-x)/(3r_i)$、$\lambda_{2,3}=(2r_i+x\pm\sqrt3y)/(6r_i)$。于是 $P=108r_i^3\lambda_1\lambda_2\lambda_3$。令 $\lambda_1=s$，$\lambda_2=t$，$\lambda_3=1-s-t$，则

$$
\int_A\lambda_1\lambda_2\lambda_3\,\mathrm dA
=2S_\triangle\int_0^1\!\mathrm ds\int_0^{1-s}\!s\,t(1-s-t)\,\mathrm dt
=\frac{S_\triangle}{60}.
$$

设 $\mu$ 为剪切模量。代入实心截面的刚度公式，得到

$$
\boxed{
C=4\mu\int_A\chi\,\mathrm dA
=\frac{3}{5}\mu r_i^2 S_\triangle
=\frac{\sqrt3}{80}\mu a^4.
}
$$

所给英文式把 $\mu a^4/80$ 也括进了根号，所得量纲与扭矩除以单位长度扭角的量纲不符。积分结果表明，根号只覆盖数字 $3$。

### 纵向翘曲与边界检查

沿用 $u_z=\tau\psi$ 的约定，其中 $\tau$ 为单位长度扭角。由应力函数得到

$$
\psi_x=y+2\chi_y=\frac{xy}{r_i},\qquad
\psi_y=-x-2\chi_x=\frac{x^2-y^2}{2r_i}.
$$

积分并略去整体轴向平移，得到

$$
\boxed{
\psi=\frac{y(3x^2-y^2)}{6r_i}
=\frac{y(x\sqrt3+y)(x\sqrt3-y)}{\sqrt3\,a}.
}
$$

两份解答所列的分母都是 $6a$。按题设 $a$ 为边长，在所选的边 $x=r_i$ 上，自由边界要求 $\sigma_{xz}=\mu\tau(\psi_x-y)=0$，即 $\psi_x=y$。这直接确定了多项式系数为 $1/(6r_i)$。若将 $x$ 轴改为指向对应的顶点，翘曲多项式的整体符号随之反转。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The torsional rigidity is $C = \sqrt{3\mu a^{4}/80}$ . The torsion function is

$$
\psi = y (x \sqrt {3} + y) (x \sqrt {3} - y) / 6 a
$$

the origin being at the centre of the triangle and the x-axis along an altitude.

---
