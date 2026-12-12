## 题面

> [中文第 7 卷 · §16 · 第 4 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex) / [英文第 7 卷 · §16 · 第 4 题 · 原书 PDF 第 84 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex)

求长条形薄板状杆的扭转刚度。杆的截面为宽 $d$、厚 $h$ 的矩形，且 $h\ll d$。

## 解答

### 解题思路

截面的大部分区域离两个短边很远，应力函数主要随厚度坐标变化。先用两条长边的自由边界条件解出这个一维分布，再沿宽度积分。

### 薄矩形截面的首阶刚度

取 $x$ 沿宽度，$y$ 沿厚度，截面中心为原点。实心截面的应力函数满足 $\nabla^2\chi=-1$，并可在全部自由边界上取 $\chi=0$。远离 $x=\pm d/2$ 的短边时，一维近似给出

$$
\frac{\mathrm d^2\chi_0}{\mathrm dy^2}=-1,\qquad
\chi_0(\pm h/2)=0,\qquad
\chi_0(y)=\frac{h^2/4-y^2}{2}.
$$

这个分布与两平行壁之间充分发展的黏性流速具有相同的抛物线形式。为满足短边条件，须加上一个在两条长边为零的调和修正。其厚度方向的最低波数为 $\pi/h$，所以从短边向内的衰减距离为 $h$ 的量级。这使短边修正对积分的相对贡献为 $O(h/d)$。

设 $\mu$ 为剪切模量，则首阶刚度为

$$
C\simeq4\mu d\int_{-h/2}^{h/2}\frac{h^2/4-y^2}{2}\,\mathrm dy
=4\mu d\,\frac{h^3}{12}
=\boxed{\frac{\mu dh^3}{3}}.
$$

所给英文解答中的系数为 $1/2$，而按题设 $h$ 为整个厚度，抛物线应力函数在厚度上的积分为 $h^3/12$，给出的首阶系数是 $1/3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The problem is equivalent to that of viscous fluid flow between plane parallel walls. The result is that $C = \frac{1}{2}\mu dh^{3}$ .

---
