## 题面

> [中文第 2 卷 · §56 · 第 1 题 · 原书 PDF 第 170 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s56-problems.tex) / [英文第 2 卷 · §56 · 第 1 题 · 原书 PDF 第 151 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s56-problems.tex)

利用两个光轴重合的轴对称光学系统成像。求组合系统的焦距。

## 解答

### 解题思路

第一个系统的像就是第二个系统的物。用两个系统之间的焦点间距把各自的牛顿成像公式接起来，再用组合系统的横向放大率确定焦距的符号。

### 组合系统的焦点与焦距

在近轴近似下，沿光的传播方向取轴向坐标为正。对第 $i$ 个系统，分别令 $X_i$ 为物点相对于前焦点的有向距离，$X'_i$ 为像点相对于后焦点的有向距离，$f_i$ 为带符号的焦距。牛顿成像公式为

$$
X_1 X'_1=-f_1^2,\qquad X_2 X'_2=-f_2^2.
$$

以 $l$ 表示从第一系统的后焦点到第二系统的前焦点的有向距离。由于这两个系统共用同一个中间像点，有 $X_2=X'_1-l$，从而

$$
X'_2=-\frac{f_2^2}{X'_1-l}
=\frac{X_1 f_2^2}{f_1^2+lX_1}.
$$

当 $l\ne 0$ 时，令分母为零，可知组合系统的前焦点在 $X_1=-f_1^2/l$ 处。令物点趋于无穷远，则 $X'_2\to f_2^2/l$，这给出组合系统的后焦点。分别改用这两个焦点作坐标原点，得到

$$
\left(X_1+\frac{f_1^2}{l}\right)
\left(X'_2-\frac{f_2^2}{l}\right)
=-\left(\frac{f_1 f_2}{l}\right)^2.
$$

这一步给出 $f^2$。在上述有向坐标约定下，单个系统的横向放大率是 $m_i=f_i/X_i$。这是因为从物点发出、通过前焦点的光线以斜率 $y_i/X_i$ 入射，出射后平行于轴，像高为该斜率乘以 $f_i$。两系统的放大率相乘，得到

$$
m=\frac{f_1 f_2}{X_1X_2}
=-\frac{f_1f_2}{f_1^2+lX_1}
=\frac{-f_1 f_2/l}{X_1+f_1^2/l}.
$$

分母正是物点相对于组合系统前焦点的有向距离。因此

$$
\boxed{f=-\frac{f_1 f_2}{l}}.
$$

### 两个中间焦点重合

当 $l=0$ 时，第一系统把轴向平行光聚到第二系统的前焦点，第二系统再把光变为平行光。组合系统无焦，焦距为无穷大，形成望远镜式成像。此时

$$
X'_2=X_1\left(\frac{f_2}{f_1}\right)^2,\qquad
m=-\frac{f_2}{f_1}.
$$

若把纵向关系写成 $X'_2=\alpha^2 X_1$，取 $\alpha=f_2/f_1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Let $f_{1}$ and $f_{2}$ be the focal lengths of the two systems. For each system separately, we have

$$
X _ {1} X _ {1} ^ {\prime} = - f _ {1} ^ {2}, \quad X _ {2} X _ {2} ^ {\prime} = - f _ {2} ^ {2}.
$$

Since the image produced by the first system acts as the object for the second, then denoting by l the distance between the rear principal focus of the first system and the front focus of the second, we have $X_{2} = X_{1}' - l$ ; expressing $X_{2}'$ in terms of $X_{1}$ , we obtain

$$
X _ {2} ^ {\prime} = \frac {X _ {1} f _ {2} ^ {2}}{f _ {1} ^ {2} + l X _ {1}}
$$

or

$$
\left(X _ {1} + \frac {f _ {1} {} ^ {2}}{l}\right) \left(X _ {2} ^ {\prime} - \frac {f _ {2} {} ^ {2}}{l}\right) = - \left(\frac {f _ {1} f _ {2}}{l}\right) ^ {2},
$$

from which it is clear that the principal foci of the composite system are located at the points $X_{1} = -f_{1}^{2} / l$ , $X_{2}' = f_{2}^{2} / l$ and the focal length is

$$
f = - \frac {f _ {1} f _ {2}}{l}
$$

(to choose the sign of this expression, we must write the corresponding equation for the transverse magnification).

In case $l = 0$ , the focal length $f = \infty$ , that is, the composite system gives telescopic image formation. In this case we have $X_2' = X_1(f_2 / f_1)^2$ , that is, the parameter $\alpha$ in the general formula (56.9) is $\alpha = f_2 / f_1$ .

[Source: The Classical Theory of Fields, §56, Problem 1, English PDF pp. 151–152.]

---
