## 题面

> [中文第 7 卷 · §19 · 第 5 题 · 原书 PDF 第 98 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex) / [英文第 7 卷 · §19 · 第 5 题 · 原书 PDF 第 97 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex)

将圆截面杆在集中力作用下发生空间大挠度弯曲的问题化为积分，以确定杆的中心线。

## 解答

### 解题思路

在相邻施力点之间，内力是常矢量，弯矩平衡可以先直接积分一次。把内力方向选作柱坐标轴，再利用单位切线的长度恒为一，就能将空间曲线的三个坐标归结为对柱半径的积分。

### 弯矩平衡的第一积分

用 $\mathbf r(l)$ 表示中心线，$l$ 为弧长，撇号表示对 $l$ 求导。设 $\mathbf F$ 为截面内力，$EI$ 为弯曲刚度。在只考虑弯曲、无扭转力矩的杆段上，弯矩为 $\mathbf M=EI\,\mathbf r'\times\mathbf r''$。杆段内没有外力，故 $\mathbf F$ 恒定，力矩平衡式为

$$
\mathbf M'=\mathbf F\times\mathbf r'.
$$

积分一次得到 $\mathbf M=\mathbf F\times\mathbf r+\mathbf C$。先设 $\mathbf F\neq0$。平移坐标原点时，$\mathbf F\times\mathbf r$ 的变化量可以是任意垂直于 $\mathbf F$ 的矢量，因此可以把 $\mathbf C$ 的垂直分量吸收到原点的选择中。写 $\mathbf C_{\parallel}=c\mathbf F$，便有

$$
EI\,\mathbf r'\times\mathbf r''=\mathbf F\times\mathbf r+c\mathbf F.
$$

与 $\mathbf r'$ 作标量积，再对等式两边从右叉乘 $\mathbf r'$。利用 $\mathbf r'\cdot\mathbf r''=0$ 和 $|\mathbf r'|=1$，得到

$$
\begin{aligned}
0&=\mathbf F\cdot(\mathbf r\times\mathbf r')+c\mathbf F\cdot\mathbf r',\\
EI\,\mathbf r''&=(\mathbf F\times\mathbf r)\times\mathbf r'
+c\mathbf F\times\mathbf r'.
\end{aligned}
$$

### 柱坐标下的积分

取 $z$ 轴沿 $\mathbf F$，记 $F=|\mathbf F|$，用 $\rho$ 表示柱半径，$\varphi$ 表示方位角。上面第一式除以 $F$，第二式取 $z$ 分量。由 $xy'-yx'=\rho^2\varphi'$ 和 $xx'+yy'=\rho\rho'$ 得

$$
\rho^2\varphi'+cz'=0,\qquad EI\,z''=-F\rho\rho'.
$$

第二式可直接积分。以 $A$ 表示积分常数，令 $k=F/(2EI)$，则

$$
z'=k(A-\rho^2),\qquad
\varphi'=-\frac{ck(A-\rho^2)}{\rho^2}.
$$

将这两式代入单位切线的条件，得到

$$
\begin{aligned}
1&=\rho'^2+\rho^2\varphi'^2+z'^2,\\
\rho'^2
&=1-k^2(A-\rho^2)^2\left(1+\frac{c^2}{\rho^2}\right)
=\frac{G(\rho)^2}{\rho^2},\\
G(\rho)&=\sqrt{\rho^2-k^2(\rho^2+c^2)(A-\rho^2)^2}.
\end{aligned}
$$

在 $\rho>0$ 且半径单调的一段上，令 $\sigma=\operatorname{sgn}\rho'$，以 $\rho_*$ 处的坐标和弧长作为积分初值，得到

$$
\begin{aligned}
l-l_*&=\sigma\int_{\rho_*}^{\rho}\frac{u\,du}{G(u)},\\
z-z_*&=\sigma k\int_{\rho_*}^{\rho}\frac{(A-u^2)u\,du}{G(u)},\\
\varphi-\varphi_*&=-\sigma ck\int_{\rho_*}^{\rho}
\frac{A-u^2}{uG(u)}\,du.
\end{aligned}
$$

再以 $x=\rho\cos\varphi$、$y=\rho\sin\varphi$ 得到中心线。实曲线要求 $G(\rho)^2\geq0$。在半径的转折点两侧用相反的 $\sigma$，并保持位置和切线连续。若曲线经过柱轴，方位角在那里失去定义，可用直角坐标接续。

### 退化情形与施力点的接续

若 $\rho$ 恒为正值，则 $z'$ 和 $\varphi'$ 都是常量，中心线为等半径螺旋线，圆是 $z'=0$ 的特例。由于此时不能以 $\rho$ 为积分变量，须直接满足原矢量方程。其径向分量给出 $EI(\varphi')^2=F(c\varphi'-z')$，并须同时满足 $\rho^2\varphi'+cz'=0$ 和 $\rho^2(\varphi')^2+(z')^2=1$。位于柱轴上的直线则可直接代入矢量方程，此时须有 $c=0$。

若某一段 $\mathbf F=0$，该段弯矩 $\mathbf M$ 恒定。$\mathbf M=0$ 时中心线为直线。$\mathbf M\neq0$ 时切线始终垂直于 $\mathbf M$，并以恒定速率 $|\mathbf M|/(EI)$ 转动，因而中心线是半径为 $EI/|\mathbf M|$ 的平面圆弧。

在施力点，集中力 $\mathbf f$ 使沿 $l$ 增大方向的内力跃变满足 $\mathbf F_+-\mathbf F_-=-\mathbf f$。若该点没有集中力偶，弯矩连续。结合位置与切线连续以及端部条件，即可将各段积分所得的曲线接起来。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let us consider a segment of the rod between points where forces are applied, on which F = constant. Integrating (19.10), we obtain

$$
E I \frac {\mathrm{d} \mathbf {r}}{\mathrm{d} l} \times \frac {\mathrm{d} ^ {2} \mathbf {r}}{\mathrm{d} l ^ {2}} = \mathbf {F} \times \mathbf {r} + c \mathbf {F};\tag{1}
$$

the constant of integration has been written as a vector $c\mathbf{F}$ parallel to $\mathbf{F}$ , since, by appropriately choosing the origin, i.e. by adding a constant vector to $\mathbf{r}$ , we can eliminate any vector perpendicular to $\mathbf{F}$ . Multiplying (1) scalarly and vectorially by $\mathbf{r}'$ (the prime denoting differentiation with respect to $l$ ), and using the fact that $\mathbf{r}' \cdot \mathbf{r}'' = 0$ (since $\mathbf{r}'^2 = 1$ ), we obtain $\mathbf{F} \cdot \mathbf{r} \times \mathbf{r}' + c\mathbf{F} \cdot \mathbf{r}' = 0$ , $EI\mathbf{r}'' = (\mathbf{F} \times \mathbf{r}) \times \mathbf{r}' + c\mathbf{F} \times \mathbf{r}'$ . In components (with the $z$ -axis parallel to $\mathbf{F}$ ) we obtain $(xy' - yx') + cz' = 0$ , $EIz'' = -F(xx' + yy')$ . Using cylindrical polar coordinates $r, \phi, z$ , we have

$$
r ^ {2} \phi^ {\prime} + c z ^ {\prime} = 0, \quad E I z ^ {\prime \prime} = - F r r ^ {\prime}.\tag{2}
$$

The second of these gives

$$
z ^ {\prime} = F (A - r ^ {2}) / 2 E I,\tag{3}
$$

where A is a constant. Combining (2) and (3) with the identity $r'^{2} + r^{2}\phi'^{2} + z'^{2} = 1$ , we find

$$
\mathrm{d} l = \frac {r \mathrm{d} r}{\sqrt {\left[ r ^ {2} - \left(r ^ {2} + c ^ {2}\right) \left(A - r ^ {2}\right) ^ {2} F ^ {2} / 4 E ^ {2} I ^ {2} \right]}},
$$

and then (2) and (3) give

$$
z = \frac {F}{2 E I} \int \frac {(A - r ^ {2}) r \mathrm{d} r}{\sqrt {[ r ^ {2} - F ^ {2} (r ^ {2} + c ^ {2}) (A - r ^ {2}) ^ {2} / 4 E ^ {2} I ^ {2} ]}},
$$

$$
\phi = - \frac {c F}{2 E I} \int \frac {(A - r ^ {2}) \mathrm{d} r}{r \sqrt {[ r ^ {2} - F ^ {2} (r ^ {2} + c ^ {2}) (A - r ^ {2}) ^ {2} / 4 E ^ {2} I ^ {2} ]}}
$$

which gives the shape of the bent rod.

---
