## 题面

> [中文第 7 卷 · §7 · 第 11 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 11 题 · 原书 PDF 第 34 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

在极坐标 $(r,\varphi)$ 中，试用应力函数的导数表示平面应变时的应力分量 $\sigma_{rr}$、$\sigma_{\varphi\varphi}$ 和 $\sigma_{r\varphi}$。

## 解答

### 解题思路

在待求点把笛卡儿坐标轴转到径向和切向，就能直接使用应力函数的笛卡儿公式。二阶导数必须先按链式法则展开，再令该点的极角为零，否则会漏掉极坐标基底随位置转动产生的项。

### 把笛卡儿二阶导数换成极坐标导数

记艾里应力函数为 $\chi(r,\varphi)$。在无体力的平面应变问题中，面内应力由下式表示，其中下标逗号后的字母表示偏导数。

$$
\sigma_{xx}=\chi_{,yy},\qquad
\sigma_{yy}=\chi_{,xx},\qquad
\sigma_{xy}=-\chi_{,xy}.
$$

由 $x=r\cos\varphi$、$y=r\sin\varphi$，一阶导数算符为

$$
\partial_x=\cos\varphi\,\partial_r-\frac{\sin\varphi}{r}\,\partial_\varphi,
\qquad
\partial_y=\sin\varphi\,\partial_r+\frac{\cos\varphi}{r}\,\partial_\varphi.
$$

选取 $x$ 轴沿待求点的径向，使该点满足 $\varphi=0$。计算 $\partial_y(\partial_y\chi)$ 时，外层导数在该点为 $r^{-1}\partial_\varphi$，它也要作用在内层的 $\sin\varphi$ 和 $\cos\varphi$ 上。因此

$$
\left.\chi_{,yy}\right|_{\varphi=0}
=\left.\frac{1}{r}\partial_\varphi
  \left(\sin\varphi\,\chi_{,r}+\frac{\cos\varphi}{r}\chi_{,\varphi}\right)
  \right|_{\varphi=0}
=\left.\left(\frac{\chi_{,r}}{r}+
             \frac{\chi_{,\varphi\varphi}}{r^2}\right)\right|_{\varphi=0}.
$$

外层导数取 $\partial_x$ 时，它在该点为 $\partial_r$，所以

$$
\left.\chi_{,xx}\right|_{\varphi=0}=\left.\chi_{,rr}\right|_{\varphi=0},
\qquad
\left.\chi_{,xy}\right|_{\varphi=0}
=\left.\partial_r\left(\frac{1}{r}\chi_{,\varphi}\right)\right|_{\varphi=0}.
$$

在所选坐标轴上，$(x,y)$ 两方向分别与 $(r,\varphi)$ 两方向重合。由于极角的起始线可对任意待求点这样选取，结果对所有 $r>0$ 的点成立。

$$
\boxed{
\sigma_{rr}=\frac{1}{r}\frac{\partial\chi}{\partial r}
+\frac{1}{r^2}\frac{\partial^2\chi}{\partial\varphi^2},
\qquad
\sigma_{\varphi\varphi}=\frac{\partial^2\chi}{\partial r^2},
\qquad
\sigma_{r\varphi}=-\frac{\partial}{\partial r}
 \left(\frac{1}{r}\frac{\partial\chi}{\partial\varphi}\right).
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since the required expressions cannot depend on the choice of the initial line of $\phi$ , they do not contain $\phi$ explicitly. Hence we can proceed as follows: we transform the Cartesian derivatives (7.10) into derivatives with respect to $r$ , $\phi$ , and use the results that $\sigma_{rr} = (\sigma_{xx})_{\phi=0}$ , $\sigma_{\phi\phi} = (\sigma_{yy})_{\phi=0}$ , $\sigma_{r\phi} = (\sigma_{xy})_{\phi=0}$ , the angle $\phi$ being measured from the $x$ -axis. Thus

$$
\sigma_ {r r} = \frac {1}{r} \frac {\partial \chi}{\partial r} + \frac {1}{r ^ {2}} \frac {\partial^ {2} \chi}{\partial \phi^ {2}}; \quad \sigma_ {\phi \phi} = \frac {\partial^ {2} \chi}{\partial r ^ {2}}, \quad \sigma_ {r \phi} = - \frac {\partial}{\partial r} \left(\frac {1}{r} \frac {\partial \chi}{\partial \phi}\right).
$$

---
