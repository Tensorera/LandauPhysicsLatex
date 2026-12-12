## 题面

> [中文第 2 卷 · §89 · 第 1 题 · 原书 PDF 第 297 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch10-ex-s89-problems.tex) / [英文第 2 卷 · §89 · 第 1 题 · 原书 PDF 第 266 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch10-ex-s89-problems.tex)

求以恒定角速度 $\Omega$ 绕 $z$ 轴旋转的坐标系中的空间距离元。

## 解答

### 解题思路

先把平直时空的柱坐标线元变换到旋转坐标，得到时间与方位角的交叉项。旋转观测者测得的局部空间距离由他们的局部同时条件确定，用这个条件消去时间微分即可。

### 旋转坐标中的线元和局部距离

用 $\Phi$ 表示惯性系的方位角，用 $\varphi=\Phi-\Omega t$ 表示旋转系的方位角，$t,r,z$ 在变换中保持不变。代入平直时空线元，有

$$
\begin{aligned}
\mathrm ds^2
&=c^2\mathrm dt^2-\mathrm dr^2-\mathrm dz^2
-r^2(\mathrm d\varphi+\Omega\,\mathrm dt)^2\\
&=(c^2-\Omega^2r^2)\mathrm dt^2
-2\Omega r^2\mathrm dt\,\mathrm d\varphi
-\mathrm dr^2-\mathrm dz^2-r^2\mathrm d\varphi^2.
\end{aligned}
$$

旋转坐标中保持 $r,\varphi,z$ 不变的观测者只在 $|\Omega|r<c$ 时具有类时世界线。令 $x^0=ct$，则 $g_{00}=1-\Omega^2r^2/c^2$、$g_{0\varphi}=-\Omega r^2/c$。中英材料列出的距离公式编号不一致，所需关系可直接从局部测距定义得到。相邻事件在旋转观测者的瞬时静止系中同时，意味着它们的位移与该观测者的四速度正交，即 $g_{00}\mathrm dx^0+g_{0\alpha}\mathrm dx^\alpha=0$。在这个条件下，$\mathrm dl^2=-\mathrm ds^2$，所以

$$
\mathrm dl^2=
\left(-g_{\alpha\beta}+\frac{g_{0\alpha}g_{0\beta}}{g_{00}}\right)
\mathrm dx^\alpha\mathrm dx^\beta.
$$

径向和轴向没有时间交叉项。方位角项的系数为

$$
r^2+\frac{\Omega^2r^4/c^2}{1-\Omega^2r^2/c^2}
=\frac{r^2}{1-\Omega^2r^2/c^2}.
$$

因而旋转坐标系中的空间距离元为

$$
\boxed{
\mathrm dl^2=\mathrm dr^2+\mathrm dz^2
+\frac{r^2\,\mathrm d\varphi^2}{1-\Omega^2r^2/c^2}.
}
$$

### 圆周长与半径

在 $z$ 为常数的平面中，从转轴到半径坐标为 $r$ 的圆周，沿径向积分得到空间距离 $r$。沿圆周积分则给出周长 $C=2\pi r/\sqrt{1-\Omega^2r^2/c^2}$。因此

$$
\frac{C}{r}=\frac{2\pi}{\sqrt{1-\Omega^2r^2/c^2}}.
$$

当 $0<|\Omega|r<c$ 时，这个比值大于 $2\pi$。当 $\Omega\to 0$ 时，距离元恢复为欧氏空间的柱坐标形式。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: With the help of (84.6) and (84.7), we find

$$
d l ^ {2} = d r ^ {2} + d z ^ {2} + \frac {r ^ {2} d \phi^ {2}}{1 - \Omega^ {2} \frac {r ^ {2}}{c ^ {2}}},
$$

which determines the spatial geometry in the rotating reference system. We note that the ratio of the circumference of a circle in the plane $z =$ constant (with center on the axis of rotation) to its radius $r$ is

$$
2 \pi / \sqrt {1 - \Omega^ {2} r ^ {2} / c ^ {2}},
$$

i.e. larger than $2\pi$ .

[Source: The Classical Theory of Fields, §89, Problem 1, English PDF p. 266.]

---
