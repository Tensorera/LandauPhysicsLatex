## 题面

> [中文第 6 卷 · §61 · 第 2 题 · 原书 PDF 第 285 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch07-ex-s61-problems.tex) / [英文第 6 卷 · §61 · 第 2 题 · 原书 PDF 第 254 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch07-ex-s61-problems.tex)

液体处于重力场中，一侧以竖直平壁为界。液体与壁面的接触角为 $\theta$，从液体一侧量取，如图 42 所示。求液体自由表面的形状。

## 解答

### 解题思路

远离壁面时液面平坦，可用该处的压强作为基准，把任一点的静压差写成液面高度的函数。将它和拉普拉斯压差相等，再用接触角确定壁面处的高度及积分常量。

### 静压与曲率平衡

令 $x=0$ 为壁面，$x$ 向液体区域内增大，$z$ 竖直向上，远处平坦液面为 $z=0$。液面沿平行于壁面的水平方向平移不变，所以一个主曲率为零。设表面张力为 $\sigma$，液相与气相的密度差为 $\Delta\rho$。忽略气体静压的变化时，可取 $\Delta\rho$ 为液体密度。定义毛细常量

$$
a=\sqrt{\frac{2\sigma}{\Delta\rho\,g}}.
$$

以远处平面为基准，液面两侧的静压差为 $-\Delta\rho\,gz$。沿从液体指向气体的法线，截线的有符号曲率为 $-z''/(1+z'^2)^{3/2}$。拉普拉斯公式于是给出

$$
\frac{z''}{(1+z'^2)^{3/2}}=\frac{2z}{a^2},
\qquad z'=\frac{\mathrm dz}{\mathrm dx}.
$$

两边乘以 $z'$，用远处的 $z=z'=0$ 确定积分常量，得到

$$
\boxed{\frac{1}{\sqrt{1+z'^2}}=1-\frac{z^2}{a^2}.}
$$

### 壁面高度与完整轮廓

在壁面上，接触角条件为 $z'(0)=-\cot\theta$。代入首次积分可得 $z(0)^2=a^2(1-\sin\theta)$。若 $\theta<\pi/2$，液面从壁面向远处下降，所以壁面处 $z(0)>0$。若 $\theta>\pi/2$，液面向远处回升，所以壁面处 $z(0)<0$。因此带符号的高度为

$$
\boxed{z(0)=a\,\operatorname{sgn}(\cos\theta)\sqrt{1-\sin\theta}.}
$$

当 $\theta=\pi/2$ 时，液面为 $z(x)=0$。接触角为 $0$ 或 $\pi$ 的情况可取相应极限，此时壁面处切线竖直。

对非平坦液面，令 $y=|z(x)|$，$H=|z(0)|$。液面向远处趋于平坦，故 $y$ 随 $x$ 减小。由首次积分，

$$
\frac{\mathrm dx}{\mathrm dy}
=-\frac{a^2-y^2}{y\sqrt{2a^2-y^2}}.
$$

取壁面处 $x=0$、$y=H$，积分得到

$$
\begin{aligned}
x
&=\int_y^H\frac{a^2-s^2}{s\sqrt{2a^2-s^2}}\,\mathrm ds\\
&=\frac{a}{\sqrt2}
\left[
\operatorname{arcosh}\!\left(\frac{\sqrt2\,a}{y}\right)
-\operatorname{arcosh}\!\left(\frac{\sqrt2\,a}{H}\right)
\right]
+\sqrt{2a^2-H^2}-\sqrt{2a^2-y^2},
\\
z&=\operatorname{sgn}(\cos\theta)\,y .
\end{aligned}
$$

反双曲余弦的自变量 $\sqrt2\,a/y$ 无量纲。在 $x$ 朝液体内部增大的坐标约定下，$y\to0$ 时必须有 $x\to+\infty$，这也确定了反双曲余弦项的正号。给定材料中的自变量和积分式的符号需按这一坐标约定修正。远离壁面时，轮廓按 $e^{-\sqrt2 x/a}$ 衰减，与将曲率方程线性化为 $z''=2z/a^2$ 的结果一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the coordinate axes as shown in Fig. 42. The plane $x = 0$ is the plane of the wall, and $z = 0$ is the plane of the fluid surface far from the wall. The radii of curvature of the surface $z = z(x)$ are $R_{1} = \infty$ , $R_{2} = -(1 + z'^{2})^{\frac{3}{2}} / z''$ , so that equation (61.6) becomes

$$
\frac {2 z}{a ^ {2}} - \frac {z ^ {\prime \prime}}{(1 + z ^ {\prime 2}) ^ {\frac {3}{2}}} = \text { constant },\tag{1}
$$

where $a$ is the capillary constant. For $x = \infty$ we must have $z = 0, 1 / R_2 = 0$ , and the constant is therefore zero. A first integral of the resulting equation is

$$
\frac {1}{\sqrt {(1 + z ^ {\prime 2})}} = A - \frac {z ^ {2}}{a ^ {2}}.\tag{2}
$$

From the condition at infinity (z = z' = 0 for x = ∞) we have A = 1. A second integration gives

$$
x = - \frac {a}{\sqrt {2}} \cosh^ {- 1} \frac {\sqrt {2 a}}{z} + a \sqrt {\left(2 - \frac {z ^ {2}}{a ^ {2}}\right)} + x _ {0}.
$$

The constant $x_0$ must be chosen so that, at the surface of the wall ( $x = 0$ ), we have $z' = -\cot \theta$ or, by (2), $z = h$ , where $h = a\sqrt{(1 - \sin \theta)}$ is the height to which the fluid rises at the wall itself.

---
