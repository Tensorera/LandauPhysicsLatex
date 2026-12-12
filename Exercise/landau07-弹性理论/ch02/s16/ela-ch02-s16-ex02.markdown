## 题面

> [中文第 7 卷 · §16 · 第 2 题 · 原书 PDF 第 85 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex) / [英文第 7 卷 · §16 · 第 2 题 · 原书 PDF 第 84 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex)

求实心椭圆截面杆的扭转刚度。椭圆截面的两个半轴分别为 $a$ 和 $b$。

## 解答

### 解题思路

椭圆边界是一个二次曲线，可用它的方程直接构造边界上为零的二次应力函数。椭圆缩放到单位圆盘后，刚度积分只剩一个径向积分。

### 扭转刚度与翘曲函数

以椭圆中心为原点，$x,y$ 轴分别沿半轴 $a,b$。沿用上题的应力函数约定，设

$$
\chi=k\left(1-\frac{x^2}{a^2}-\frac{y^2}{b^2}\right).
$$

它在椭圆边界上为零。由 $\nabla^2\chi=-1$ 得

$$
2k\left(\frac{1}{a^2}+\frac{1}{b^2}\right)=1,\qquad
k=\frac{a^2b^2}{2(a^2+b^2)}.
$$

设 $\mu$ 为剪切模量，$\tau$ 为单位长度扭角，$A$ 为截面区域。由 $\sigma_{xz}=2\mu\tau\chi_y$、$\sigma_{yz}=-2\mu\tau\chi_x$ 得刚度

$$
C=-2\mu\int_A(x\chi_x+y\chi_y)\,\mathrm dA
=4\mu\int_A\chi\,\mathrm dA.
$$

第二个等号来自分部积分，边界项因 $\chi=0$ 消失。令 $x=ar\cos\phi$、$y=br\sin\phi$，则 $\mathrm dA=ab\,r\,\mathrm dr\,\mathrm d\phi$，于是

$$
\int_A\chi\,\mathrm dA=2\pi abk\int_0^1(1-r^2)r\,\mathrm dr=\frac{\pi abk}{2}.
$$

因此

$$
\boxed{C=\pi\mu\frac{a^3b^3}{a^2+b^2}.}
$$

轴向翘曲位移为 $u_z=\tau\psi$。由 $\psi_x=y+2\chi_y$、$\psi_y=-x-2\chi_x$ 得

$$
\psi_x=\frac{b^2-a^2}{a^2+b^2}y,\qquad
\psi_y=\frac{b^2-a^2}{a^2+b^2}x.
$$

略去整体轴向平移，

$$
\boxed{\psi=\frac{b^2-a^2}{b^2+a^2}\,xy.}
$$

当 $a=b=R$ 时，刚度化为 $\pi\mu R^4/2$，翘曲也随之消失。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The torsional rigidity is $C = \pi \mu a^{3} b^{3} / (a^{2} + b^{2})$ . The distribution of longitudinal displacements is given by the torsion function $\psi = (b^{2} - a^{2}) x y / (b^{2} + a^{2})$ , where the co-ordinate axes coincide with those of the ellipse.

---
