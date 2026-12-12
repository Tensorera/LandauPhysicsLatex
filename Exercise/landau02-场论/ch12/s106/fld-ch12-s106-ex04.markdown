## 题面

> [中文第 2 卷 · §106 · 第 4 题 · 原书 PDF 第 394 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s106-problems.tex) / [英文第 2 卷 · §106 · 第 4 题 · 原书 PDF 第 343 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s106-problems.tex)

求一个球形陀螺在绕轴自转的中心物体的引力场中作轨道运动时的进动频率。

## 解答

### 解题思路

把每个质量元的速度分成陀螺中心的轨道速度与绕陀螺中心的转动速度，从引力拉格朗日量中找出与自转角速度成正比的项。球形陀螺的质量二阶矩各向同性，积分后这两项都可写成角动量与某个向量的点积，由此读出进动角速度。

### 中心质量产生的进动

用 $k$ 表示牛顿引力常数，$c$ 表示光速。中心物体的质量和自转角动量分别为 $m'$ 和 $\boldsymbol M'$。陀螺中心位于 $\boldsymbol R_0$，令 $R_0=|\boldsymbol R_0|$、$\boldsymbol n=\boldsymbol R_0/R_0$，轨道速度为 $\boldsymbol V=\dot{\boldsymbol R}_0$。对陀螺内相对于其质心位于 $\boldsymbol r$ 的质量元 $\mathrm dm$，有
$$
\boldsymbol R=\boldsymbol R_0+\boldsymbol r,\qquad
\boldsymbol v=\boldsymbol V+\boldsymbol\omega\times\boldsymbol r,\qquad
\int \boldsymbol r\,\mathrm dm=0.
$$

取弱场、低速近似，保留首阶相对论修正及陀螺自转的一次项，并假定陀螺尺寸远小于 $R_0$。中心质量引起的速度相关项为 $3km'v^2\,\mathrm dm/(2c^2R)$，其中 $R=|\boldsymbol R|$。取出其中的自转一次项，得到
$$
\delta L_1=\frac{3km'}{c^2}\int
\frac{\boldsymbol V\cdot(\boldsymbol\omega\times\boldsymbol r)}{R}\,\mathrm dm.
$$
展开 $1/R$，
$$
\frac1R=\frac1{R_0}-\frac{\boldsymbol n\cdot\boldsymbol r}{R_0^2}
+O\!\left(\frac{|\boldsymbol r|^2}{R_0^3}\right).
$$
常数项乘上 $\boldsymbol r$ 积分为零。设 $I$ 为球形陀螺绕任一直径的转动惯量，则各向同性给出 $\int r_i r_j\,\mathrm dm=C\delta_{ij}$，而 $I=\int(r_2^2+r_3^2)\,\mathrm dm=2C$。所以
$$
\int \boldsymbol r(\boldsymbol n\cdot\boldsymbol r)\,\mathrm dm
=\frac I2\boldsymbol n,\qquad
\delta L_1=-\frac{3km'}{2c^2R_0^2}
(I\boldsymbol\omega)\cdot(\boldsymbol n\times\boldsymbol V).
$$
分母的距离是陀螺中心距离 $R_0$，质量元的距离 $R$ 已在积分中展开。

### 中心物体自转产生的进动

取中心物体外部引力场中与 $\boldsymbol M'$ 成正比的最低阶项。与陀螺自转成正比的拉格朗日量修正为
$$
\delta L_2=\frac{2k}{c^2}\int
\boldsymbol M'\cdot
\left[(\boldsymbol\omega\times\boldsymbol r)\times
\frac{\boldsymbol R}{R^3}\right]\mathrm dm.
$$
展开到 $\boldsymbol r$ 的一次，
$$
\frac{\boldsymbol R}{R^3}
=\frac{\boldsymbol n}{R_0^2}
+\frac{\boldsymbol r-3\boldsymbol n(\boldsymbol n\cdot\boldsymbol r)}{R_0^3}
+O\!\left(\frac{|\boldsymbol r|^2}{R_0^4}\right).
$$
第一项仍由质心条件消去。令线性算符 $A$ 满足 $A\boldsymbol r=\boldsymbol r-3\boldsymbol n(\boldsymbol n\cdot\boldsymbol r)$。由向量三重积及 $\operatorname{tr}A=0$，
$$
\begin{aligned}
\int(\boldsymbol\omega\times\boldsymbol r)\times A\boldsymbol r\,\mathrm dm
&=\int\left[\boldsymbol r(\boldsymbol\omega\cdot A\boldsymbol r)
-\boldsymbol\omega(\boldsymbol r\cdot A\boldsymbol r)\right]\mathrm dm\\
&=\frac I2 A\boldsymbol\omega .
\end{aligned}
$$
于是
$$
\delta L_2=\frac{k}{c^2R_0^3}
\left[(I\boldsymbol\omega)\cdot\boldsymbol M'
-3(\boldsymbol n\cdot I\boldsymbol\omega)(\boldsymbol n\cdot\boldsymbol M')\right].
$$

### 进动方程与频率

两项合起来是 $\delta L=-I\boldsymbol\omega\cdot\boldsymbol\Omega$，其中
$$
\boxed{
\boldsymbol\Omega=
\frac{3km'}{2c^2R_0^2}\,\boldsymbol n\times\boldsymbol V
+\frac{k}{c^2R_0^3}
\left[3\boldsymbol n(\boldsymbol n\cdot\boldsymbol M')-\boldsymbol M'\right].
}
$$

把轨道视为给定，转动拉格朗日量为 $I\omega^2/2-I\boldsymbol\omega\cdot\boldsymbol\Omega$。与转动共轭的空间角动量是 $\boldsymbol M=\partial L/\partial\boldsymbol\omega=I(\boldsymbol\omega-\boldsymbol\Omega)$，其零阶值为 $I\boldsymbol\omega$。对空间中的无穷小转角 $\boldsymbol\eta$，有 $\delta\boldsymbol\omega=\dot{\boldsymbol\eta}+\boldsymbol\eta\times\boldsymbol\omega$。将作用量变分中的 $\boldsymbol M\cdot\dot{\boldsymbol\eta}$ 分部积分，便得
$$
\dot{\boldsymbol M}=\boldsymbol\omega\times\boldsymbol M
=\boldsymbol\Omega\times\boldsymbol M,\qquad
\frac{\mathrm d}{\mathrm dt}|\boldsymbol M|^2=0.
$$
因此 $\boldsymbol\Omega$ 是瞬时进动角速度矢量，大小为 $|\boldsymbol\Omega|$，单位为反时间。第一项沿轨道角动量方向，在中心物体停止自转后仍存在。一般轨道上 $\boldsymbol\Omega$ 会随位置和速度变化。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: In the first approximation the effect is the sum of two independent parts, one of which is related to the non-Newtonian character of the centrally symmetric field, and the other to the rotation of the central body.†

The first part is described by an additional term in the Lagrangian of the top, corresponding to the second term in (106.17). We write the velocities of individual elements of the top (with mass dm) in the form $v = V + \omega \times r$ , where V is the velocity of the orbital motion, $\omega$ is the angular velocity, and r is the radius vector of the element dm relative to the center of the top (so that the integral over the volume of the top $\int r dm = 0$ ). Dropping terms independent of $\omega$ and also neglecting terms quadratic in $\omega$ , we have:

$$
\delta^ {(1)} L = \frac {3 k m ^ {\prime}}{2 c ^ {2}} \int 2 \frac {\mathbf {V} \cdot \boldsymbol {\omega} \times \mathbf {r}}{R} d m,
$$

† The first effect was treated by H. Weyl (1923) and the second by L. Schiff (1960).

where $m'$ is the mass of the central body, $R = |R_{0} + r|$ is the distance from the center of the field to the element dm, $R_{0}$ is the radius vector of the center of inertia of the top. In the expansion $1/R \approx 1/R_{0} - (\mathbf{n} \cdot \mathbf{r}/R_{0}^{2})$ (where $n = R_{0}/R_{0}$ ) the integral of the first term vanishes, while integration of the second term is done using the formula

$$
\int x _ {\alpha} x _ {\beta} d m = \frac {1}{2} I \delta_ {\alpha \beta}
$$

where $I$ is the moment of inertia of the top. As a result we get:

$$
\delta^ {(1)} L = \frac {3 k m ^ {\prime}}{2 c ^ {2} R ^ {2}} \mathbf {M} \cdot \mathbf {v} _ {0} \times \mathbf {n},
$$

where $\mathbf{M} = I\omega$ is the angular momentum of the top.

The additional term in the Lagrangian, due to the rotation of the central body, can also be found from (106.17), but it is even simpler to calculate it using formula (1) of the problem in § 104:

$$
\delta^ {(2)} L = \frac {2 k}{c ^ {2}} \int \frac {\mathbf {M} ^ {\prime} \cdot (\boldsymbol {\omega} \times \mathbf {r}) \times \mathbf {R}}{R ^ {3}} d m,
$$

where $M'$ is the angular momentum of the central body. Expanding,

$$
\frac {\mathbf {R}}{R ^ {3}} \approx \frac {\mathbf {n}}{R _ {0} ^ {2}} + \frac {1}{R _ {0} ^ {3}} (\mathbf {r} - 3 \mathbf {n} (\mathbf {n} \cdot \mathbf {r}))
$$

and performing the integration, we get:

$$
\delta^ {(2)} L = \frac {k}{c ^ {2} R _ {0} ^ {3}} \left\{\mathbf {M} \cdot \mathbf {M} ^ {\prime} - 3 (\mathbf {n} \cdot \mathbf {M}) (\mathbf {n} \cdot \mathbf {M} ^ {\prime}) \right\}.
$$

Thus the total correction to the Lagrangian is

$$
\delta L = - \mathbf {M} \cdot \boldsymbol {\Omega}, \quad \boldsymbol {\Omega} = \frac {3 k m ^ {\prime}}{2 c ^ {2} R _ {0} ^ {2}} \mathbf {n} \times \mathbf {v} _ {0} + \frac {k}{c ^ {2} R _ {0} ^ {3}} \left\{3 \mathbf {n} (\mathbf {n} \cdot \mathbf {M} ^ {\prime}) - \mathbf {M} ^ {\prime} \right\}.
$$

To this function there corresponds the equation of motion

$$
\frac {d \mathbf {M}}{d t} = \boldsymbol {\Omega} \times \mathbf {M}
$$

[see equation (2) of the problem in § 104]. This means that the angular momentum M of the top precesses with angular velocity $\Omega$ , remaining constant in magnitude.

[Source: The Classical Theory of Fields, §106, Problem 4, English PDF pp. 343–344.]

---
