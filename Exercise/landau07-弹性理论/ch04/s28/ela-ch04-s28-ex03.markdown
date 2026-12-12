## 题面

> [中文第 7 卷 · §28 · 第 3 题 · 原书 PDF 第 149 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s28-problems.tex) / [英文第 7 卷 · §28 · 第 3 题 · 原书 PDF 第 144 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s28-problems.tex)

求各向同性介质中位于两个平行滑移面上的两条平行刃型位错之间的作用力。取位错线平行于 $z$ 轴，定向矢量 $\boldsymbol\tau$ 取 $z$ 轴负方向。

## 解答

### 解题思路

将第一条刃型位错的应力张量作用到第二条的伯格斯矢量上，再与位错线方向作叉积。判断滑移平衡时，把两滑移面的间距固定，只考察滑移方向力的零点及其附近的符号。

### 相互作用力的各分量

令滑移面平行于 $xz$ 平面，第一条位错位于 $z$ 轴，第二条经过横截面上的 $(x,y)$ 点。取 $\boldsymbol b_1=b_1\boldsymbol e_x$、$\boldsymbol b_2=b_2\boldsymbol e_x$。记 $r=\sqrt{x^2+y^2}$，$B=\mu/[2\pi(1-\nu)]$，$K=b_1b_2B$。由单位长度受力公式，

$$
f_x=b_2\sigma_{xy}^{(1)},\qquad
f_y=-b_2\sigma_{xx}^{(1)},\qquad f_z=0.
$$

将单条刃型位错的应力代入，得

$$
f_x=K\frac{x(x^2-y^2)}{r^4},\qquad
f_y=K\frac{y(3x^2+y^2)}{r^4}.
$$

以 $\varphi$ 表示从 $x$ 轴正向量起的极角。投影到极坐标方向，有

$$
\begin{aligned}
f_r&=\frac{x f_x+y f_y}{r}=\frac{K}{r},\\
f_\varphi&=\frac{-y f_x+x f_y}{r}
=\frac{2Kxy}{r^3}=\frac{K}{r}\sin 2\varphi.
\end{aligned}
$$

相互作用一般含有切向分量。沿滑移面的力为

$$
f_x=\frac{K}{r}\cos\varphi\cos 2\varphi.
$$

### 固定滑移面间距时的平衡

对固定的 $y\ne 0$，滑移平衡位置是 $x=0$ 和 $x=\pm|y|$。在零点附近若 $\partial_x f_x<0$，小的滑移位移就会受到回复力。由直角坐标式求导得

$$
\left.\partial_x f_x\right|_{x=0}=-\frac{K}{y^2},
\qquad
\left.\partial_x f_x\right|_{x=\pm|y|}=\frac{K}{2y^2}.
$$

故同号位错的稳定位置在 $x=0$，异号位错的稳定位置在 $x=\pm|y|$。以 $y>0$ 为例，前者是 $\varphi=\pi/2$，后者是 $\varphi=\pi/4$ 和 $3\pi/4$。这些位置的平衡条件针对沿滑移面的运动，垂直于滑移面的力通常仍然存在。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the slip planes be parallel to the $xz$ -plane and let the $z$ -axis be parallel to the dislocation lines; as in §27, Problem 4, we put $\tau_z = -1$ , $b_x = b$ . Then the force on unit length of the dislocation in the field of elastic stresses $\sigma_{ik}$ has components $f_x = b\sigma_{xy}$ , $f_y = -b\sigma_{xx}$ . In the case considered, $\sigma_{ik}$ is determined by the expressions derived in §27, Problem 4. If one dislocation is along the $z$ -axis, it exerts on the other dislocation (passing through the point $(x,y,0)$ ) a force whose polar components are $f_r = b_1b_2D/r$ , $f_\phi = (b_1b_2D/r)\sin 2\phi$ , $D = \mu/2\pi(1-\sigma)$ . The component of this force in the slip plane is $f_x = (b_1b_2D/r)\cos \phi \cos 2\phi$ , which is zero when $\phi = \frac{1}{2}\pi$ or $\frac{1}{4}\pi$ . The former position corresponds to stable equilibrium when $b_1b_2 > 0$ , the latter when $b_1b_2 < 0$ .

---
