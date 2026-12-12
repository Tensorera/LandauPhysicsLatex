## 题面

> [中文第 6 卷 · §10 · 第 3 题 · 原书 PDF 第 39 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex) / [英文第 6 卷 · §10 · 第 3 题 · 原书 PDF 第 34 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex)

将上一题的球体换成半径为 $R$ 的无穷长圆柱体。圆柱以速度 $\mathbf u$ 沿垂直于自身轴线的方向运动，流体不可压缩且为理想流体，远处流体静止。求圆柱外部的势流。

## 解答

### 解题思路

沿圆柱轴平移，几何形状和边界条件都不变，因而可在垂直于轴的平面内求解。用二维调和函数 $\ln r$ 的方向导数产生所需的角分布，再与柱面上的法向速度匹配。

### 二维速度势与速度场

在垂直于圆柱轴的截面内，令 $\mathbf r$ 为从轴线指向流场点的径矢，$r=|\mathbf r|$，$\mathbf n=\mathbf r/r$。取沿轴不变的流动，速度势满足二维拉普拉斯方程。因为 $\ln r$ 在 $r>R$ 时调和，可取其方向导数

$$
\varphi=C\,\mathbf u\cdot\nabla\ln r
=\frac{C}{r}\,\mathbf u\cdot\mathbf n.
$$

这给出的速度在无穷远处趋于零。柱面不可穿透，故

$$
\left.\frac{\partial\varphi}{\partial r}\right|_{r=R}
=-\frac{C}{R^2}\,\mathbf u\cdot\mathbf n
=\mathbf u\cdot\mathbf n,
$$

由此得到 $C=-R^2$。对 $\varphi=-R^2(\mathbf u\cdot\mathbf r)/r^2$ 求梯度，有

$$
\varphi=-\frac{R^2}{r}\,\mathbf u\cdot\mathbf n,
\qquad
\mathbf v=\frac{R^2}{r^2}
\big[2\mathbf n(\mathbf u\cdot\mathbf n)-\mathbf u\big].
$$

这里取单值速度势，因而绕圆柱的环量为零。若只要求柱外局部无旋，且只施加法向速度和远处静止的条件，还可以叠加沿方位角方向的环流。该环流的速度随 $1/r$ 衰减，柱面法向分量为零，但对应的势绕轴一周会改变一个常数。

### 柱面压强

忽略体力，记 $\rho$ 为流体密度，$p_0$ 为远处压强。非定常伯努利式中的时间导数要在惯性系的固定位置 $\mathbf x$ 计算。由于截面中心以速度 $\mathbf u$ 移动，

$$
\left.\frac{\partial\varphi}{\partial t}\right|_{\mathbf x}
=-\frac{R^2}{r}\mathbf n\cdot\dot{\mathbf u}
-\mathbf u\cdot\mathbf v,
\qquad
p=p_0-\rho\left(
\left.\frac{\partial\varphi}{\partial t}\right|_{\mathbf x}
+\frac{|\mathbf v|^2}{2}\right).
$$

令 $q=\mathbf u\cdot\mathbf n$、$u=|\mathbf u|$。在柱面上，$\mathbf v=2q\mathbf n-\mathbf u$，于是 $|\mathbf v|^2=u^2$、$\mathbf u\cdot\mathbf v=2q^2-u^2$。因此

$$
p\big|_{r=R}
=p_0+\frac{\rho}{2}(4q^2-3u^2)
+\rho R\,\mathbf n\cdot\dot{\mathbf u}.
$$

当 $u\ne0$ 时，$q=u\cos\theta$，$\theta$ 为径向外法线与圆柱运动方向的夹角。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The flow is independent of the axial coordinate, so that we have to solve Laplace's equation in two dimensions. The solutions which vanish at infinity are the first and higher derivatives of log r with respect to the coordinates, where r is the radius vector perpendicular to the axis of the cylinder. We seek a solution in the form

$$
\phi = \mathbf {A} \cdot \operatorname{grad} \log r = \mathbf {A} \cdot \mathbf {n} / r,
$$

and from the boundary conditions we obtain $\mathbf{A} = -R^2\mathbf{u}$ , so that

$$
\phi = - \frac {R ^ {2}}{r} \mathbf {u} \cdot \mathbf {n}, \quad \mathbf {v} = \frac {R ^ {2}}{r ^ {2}} [ 2 \mathbf {n} (\mathbf {u} \cdot \mathbf {n}) - \mathbf {u} ].
$$

The pressure at the surface of the cylinder is given by

$$
p = p _ {0} + \frac {1}{2} \rho u ^ {2} (4 \cos^ {2} \theta - 3) + \rho R \mathbf {n} \cdot d \mathbf {u} / d t.
$$

<!-- Source footnote, PDF p. 34 -->
† The solution of the more general problems of potential flow past an ellipsoid and an elliptical cylinder may be found in: N. E. Kochin, I. A. Kibel' and N. V. Roze, Theoretical Hydromechanics (Teoreticheskaya gidromekhanika), Part 1, chapter VII, Moscow 1963; H. Lamb, Hydrodynamics, 6th ed., §§103–116, Cambridge 1932.

---
