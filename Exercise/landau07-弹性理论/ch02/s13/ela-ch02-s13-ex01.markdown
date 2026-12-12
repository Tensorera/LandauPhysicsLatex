## 题面

> [中文第 7 卷 · §13 · 第 1 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s13-problems.tex) / [英文第 7 卷 · §13 · 第 1 题 · 原书 PDF 第 65 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s13-problems.tex)

一块平面圆盘绕通过盘中心并垂直于盘面的轴作匀速旋转。试确定圆盘的形变。

## 解答

### 解题思路

在随盘转动的参考系中，圆盘受到与半径成正比的离心体力，轴对称性使盘面内的位移只有径向分量。用薄盘的平面应力关系写出径向平衡方程，再由中心位移正则和外缘径向应力为零确定解。

### 建立平面应力下的径向平衡方程

设均匀各向同性圆盘的半径为 $R$，质量密度为 $\rho$，角速度为 $\Omega$，杨氏模量为 $E$，泊松比为 $\sigma$。记径向位移为 $u(r)$，向外为正，撇号表示对 $r$ 求导。在线弹性小变形近似下，径向和环向应变分别为

$$
\varepsilon_{rr}=u',\qquad \varepsilon_{\theta\theta}=\frac ur.
$$

薄盘的上下表面自由，采用平面应力近似。径向和环向应力为

$$
\sigma_{rr}=\frac{E}{1-\sigma^2}\left(u'+\sigma\frac ur\right),
\qquad
\sigma_{\theta\theta}=\frac{E}{1-\sigma^2}\left(\frac ur+\sigma u'\right).
$$

每单位体积的离心力为 $\rho\Omega^2r$，方向向外，所以径向平衡方程为

$$
\frac{\mathrm d\sigma_{rr}}{\mathrm dr}
+\frac{\sigma_{rr}-\sigma_{\theta\theta}}r
+\rho\Omega^2r=0.
$$

代入应力关系并合并同类项，得到

$$
u''+\frac{u'}r-\frac{u}{r^2}
=-\frac{\rho\Omega^2(1-\sigma^2)}{E}\,r.
$$

### 用中心和外缘条件确定位移

左侧齐次算符作用于 $r^m$ 得 $(m^2-1)r^{m-2}$，故齐次解含 $r$ 和 $1/r$ 两项。中心位移有限排除 $1/r$ 项，而取 $m=3$ 给出与右侧成正比的特解。令 $C=\rho\Omega^2(1-\sigma^2)/(8E)$，则

$$
u(r)=Ar-Cr^3.
$$

圆盘外缘无外加径向面力，因此

$$
0=\sigma_{rr}(R)=\frac{E}{1-\sigma^2}
\left[(1+\sigma)A-(3+\sigma)CR^2\right].
$$

于是盘面内的位移为

$$
\boxed{
u_r(r)=\frac{\rho\Omega^2(1-\sigma^2)}{8E}\,
r\left(\frac{3+\sigma}{1+\sigma}R^2-r^2\right),
\qquad u_\theta=0.
}
$$

平面应力近似下，厚度方向的相对应变由泊松效应给出，为 $\varepsilon_{zz}=-\sigma(u'+u/r)/(1-\sigma)$，其中 $z$ 沿盘面法线。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required solution differs only in the constant coefficients from the solution obtained in §7, Problem 5, for the plane deformation of a rotating cylinder. The radial displacement $u_r = u(r)$ is given by the formula

$$
u = \frac {\rho \Omega^ {2} (1 - \sigma^ {2})}{8 E} r \left(\frac {3 + \sigma}{1 + \sigma} R ^ {2} - r ^ {2}\right).
$$

This is the expression which gives that of §7, Problem 5, if the substitution (13.3) is made.

---
