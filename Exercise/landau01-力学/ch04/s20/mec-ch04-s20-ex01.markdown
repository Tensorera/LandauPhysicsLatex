## 题面

> [中文第 1 卷 · §20 · 第 1 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s20-problems.tex) / [英文第 1 卷 · §20 · 第 1 题 · 原书 PDF 第 83 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s20-problems.tex)

从中心力散射的角度积分公式（18.4）推导小角度散射公式（20.3）。

## 解答

### 解题思路

直接在转向点处展开角度积分，会遇到随势能移动的积分下限。先把角度积分写成径向作用量对瞄准距离的导数，利用作用量的被积函数在转向点为零这一性质，再对势能作一阶展开。

### 在有限上限处展开径向作用量

设质点质量为 $m$，无穷远入射速率为 $v_\infty$，瞄准距离为 $\rho>0$，势能为 $U(r)$，并取 $U(\infty)=0$。引入参数 $\lambda$，把势能写成 $\lambda U(r)$，用 $\lambda$ 追踪一阶近似。记转向半径为 $r_{\min}(\lambda)$，即下式根号内表达式为零的外侧根。先用有限的上限 $R$，定义

$$
I_R(\rho,\lambda)=
\int_{r_{\min}(\lambda)}^R
\sqrt{1-\frac{\rho^2}{r^2}-\frac{2\lambda U(r)}{mv_\infty^2}}\,\mathrm dr.
$$

对 $\rho$ 求偏导时，下限的边界项为零。因此（18.4）中从转向点到 $R$ 的角度增量可写为

$$
\varphi_{0,R}=-\frac{\partial I_R}{\partial\rho}.
$$

同样，对 $\lambda$ 求一阶导数时，下限的边界项也为零。无势场时 $r_{\min}(0)=\rho$，故

$$
\left.\frac{\partial I_R}{\partial\lambda}\right|_{\lambda=0}
=-\frac{1}{mv_\infty^2}
\int_\rho^R \frac{U(r)\,\mathrm dr}{\sqrt{1-\rho^2/r^2}}.
$$

这个一阶积分在 $r=\rho$ 处只有可积的平方根奇性。自由运动部分给出 $\varphi_{0,R}^{(0)}=\arccos(\rho/R)$，其极限为 $\pi/2$。小角度散射对应自由值 $\pi-2\varphi_0=0$ 附近的一阶修正。

### 消去边界项并取无穷远极限

记

$$
J_R(\rho)=\int_\rho^R \frac{U(r)\,\mathrm dr}{\sqrt{1-\rho^2/r^2}}.
$$

因为 $\mathrm d\sqrt{r^2-\rho^2}/\mathrm dr=1/\sqrt{1-\rho^2/r^2}$，分部积分得

$$
J_R(\rho)=U(R)\sqrt{R^2-\rho^2}
-\int_\rho^R U'(r)\sqrt{r^2-\rho^2}\,\mathrm dr.
$$

现在对 $\rho$ 求导，积分的下限项为零，得到

$$
\frac{\partial J_R}{\partial\rho}
=-\frac{\rho U(R)}{\sqrt{R^2-\rho^2}}
+\rho\int_\rho^R
\frac{U'(r)\,\mathrm dr}{\sqrt{r^2-\rho^2}}.
$$

取 $R\to\infty$ 时，第一项趋于零。这一步在求导后取极限，对 $U\propto 1/r$ 这类原积分 $J_R$ 会对数发散的势也适用。由 $\chi_{\mathrm s}=\pi-2\varphi_0$ 得到有符号的一阶偏转角

$$
\chi_{\mathrm s}
=-\frac{2\rho}{mv_\infty^2}
\int_\rho^\infty
\frac{U'(r)}{\sqrt{r^2-\rho^2}}\,\mathrm dr.
$$

### 与横向冲量公式对照

取未偏转的直线轨道，令 $z$ 为沿入射方向的坐标，则 $r=\sqrt{\rho^2+z^2}$，$\mathrm dt=\mathrm dz/v_\infty$。以远离力心为横向正方向，横向力为 $-U'(r)\rho/r$。将横向冲量除以入射动量 $mv_\infty$，正好给出上式，因为在 $z\geq0$ 上有 $\mathrm dz/r=\mathrm dr/\sqrt{r^2-\rho^2}$，前后两半轨道贡献相等。

排斥势 $U'(r)<0$ 给出正偏转，吸引势 $U'(r)>0$ 给出负偏转。若把散射角定义为非负的夹角，则公式（20.3）写成

$$
\chi=\frac{2\rho}{mv_\infty^2}
\left|\int_\rho^\infty
\frac{U'(r)}{\sqrt{r^2-\rho^2}}\,\mathrm dr\right|.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In order to avoid spurious divergences, we write (18.4) in the form

$$
\phi_ {0} = - \frac {\partial}{\partial \rho} \int_ {r _ {\mathrm{min}}} ^ {R} \sqrt {\left[ 1 - \frac {\rho^ {2}}{r ^ {2}} - \frac {2 U}{m v _ {\infty} {} ^ {2}} \right]} \mathrm{d} r,
$$

and take as the upper limit some large finite quantity R, afterwards taking the value as $R \rightarrow \infty$ . Since U is small, we expand the square root in powers of U, and approximately replace $r_{min}$ by $\rho$ :

$$
\phi_ {0} = \int_ {\rho} ^ {R} \frac {\rho \mathrm{d} r}{r ^ {2} \sqrt {(1 - \rho^ {2} / r ^ {2})}} + \frac {\partial}{\partial \rho} \int_ {\rho} ^ {\infty} \frac {U (r) \mathrm{d} r}{m v _ {\infty} ^ {2} \sqrt {(1 - \rho^ {2} / r ^ {2})}}.
$$

The first integral tends to $\frac{1}{2}\pi$ as $R\to\infty$ . The second integral is integrated by parts, giving

$$
= \pi - 2 \phi_ {0} = 2 \frac {\partial}{\partial \rho} \int_ {\rho} ^ {\infty} \frac {\sqrt {(r ^ {2} - \rho^ {2})}}{m v _ {\infty} {} ^ {2}} \frac {\mathrm{d} U}{\mathrm{d} r} \mathrm{d} r
$$

$$
= - \frac {2 \rho}{m v _ {\infty} {} ^ {2}} \int_ {\rho} ^ {\infty} \frac {\mathrm{d} U}{\mathrm{d} r} \frac {\mathrm{d} r}{\sqrt {(r ^ {2} - \rho^ {2})}}.
$$

This is equivalent to (20.3).

[Source: Mechanics, §20, Problem 1, English PDF p. 83.]

---
