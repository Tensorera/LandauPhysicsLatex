## 题面

> [中文第 7 卷 · §12 · 第 1 题 · 原书 PDF 第 63 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex) / [英文第 7 卷 · §12 · 第 1 题 · 原书 PDF 第 61 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex)

半径为 $R$ 的圆薄板水平放置在重力场中，整个圆周固支。试求圆板在自重作用下的形变。

## 解答

### 解题思路

自重和固支边界都具有轴对称性，可将薄板方程化成关于半径的常微分方程。先找出均布载荷对应的径向特解，再用中心的正则性和外缘的固支条件确定其余各项。

### 建立并求解轴对称挠曲方程

以板中心为原点，$r$ 为径向坐标，取挠度 $\zeta$ 向下为正。记 $h$ 为板厚，$\rho$ 为质量密度，$E$ 为杨氏模量，$\sigma$ 为泊松比。各向同性薄板的弯曲刚度 $D$ 与单位面积的重力 $q$ 为

$$
D=\frac{Eh^3}{12(1-\sigma^2)},\qquad q=\rho hg.
$$

小挠度方程和轴对称拉普拉斯算符为

$$
D\Delta^2\zeta=q,\qquad
\Delta\zeta=\frac1r\frac{\mathrm d}{\mathrm dr}
\left(r\frac{\mathrm d\zeta}{\mathrm dr}\right).
$$

由于 $\Delta r^4=16r^2$，$\Delta r^2=4$，有 $\Delta^2r^4=64$，故特解为 $\beta r^4$，其中

$$
\beta=\frac{q}{64D}=\frac{3\rho g(1-\sigma^2)}{16Eh^2}.
$$

材料中的中文系数写成了 $1-\sigma$。从薄板弯曲刚度代入可知，此处应为 $1-\sigma^2$。

在 $r>0$ 处，齐次方程要求 $\Delta\zeta$ 的齐次部分为常数与 $\ln(r/R)$ 的线性组合，再积分一次径向拉普拉斯方程，得到通解

$$
\zeta=\beta r^4+a r^2+b+c r^2\ln\frac rR+d\ln\frac rR .
$$

$\ln(r/R)$ 在中心发散，故 $d=0$。虽然 $r^2\ln(r/R)$ 在中心趋于零，它的拉普拉斯却等于 $4\ln(r/R)+4$。在任意半径 $r$ 的圆周上，这个拉普拉斯的径向导数通量为 $2\pi r(4/r)=8\pi$，对应中心集中力。题中载荷均布，半径趋于零的圆内所受的力也趋于零，故 $c=0$。

### 施加固支条件

固支边缘的挠度和径向斜率均为零，因此

$$
\beta R^4+aR^2+b=0,\qquad
4\beta R^3+2aR=0.
$$

解得 $a=-2\beta R^2$、$b=\beta R^4$。挠度为

$$
\boxed{\zeta(r)=\frac{3\rho g(1-\sigma^2)}{16Eh^2}(R^2-r^2)^2,\qquad 0\le r\le R.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take polar co-ordinates, with the origin at the centre of the plate. The force on unit area of the surface of the plate is $P = \rho hg$ . Equation (12.5) becomes $\Delta^2\zeta = 64\beta$ , where $\beta = 3\rho g(1 - \sigma^2) / 16h^2E$ ; positive values of $\zeta$ correspond to displacements downward. Since $\zeta$ is a function of $r$ only, we can put $\Delta = r^{-1}\mathrm{d}(\mathrm{rd} / \mathrm{dr}) / \mathrm{dr}$ . The general integral is $\zeta = \beta r^4 + ar^2 + b + cr^2\log (r / R) + d\log (r / R)$ . In the case in question we must put $d = 0$ , since $\log (r / R)$ becomes infinite at $r = 0$ , and $c = 0$ , since this term gives a singularity in $\Delta \zeta$ at $r = 0$ (corresponding to a force applied at the centre of the plate; see Problem 3). The constants $a$ and $b$ are determined from the boundary conditions $\zeta = 0$ , $\mathrm{d}\zeta /\mathrm{d}r = 0$ for $r = R$ . The result is $\zeta = \beta (R^2 -r^2)^2$ .

---
