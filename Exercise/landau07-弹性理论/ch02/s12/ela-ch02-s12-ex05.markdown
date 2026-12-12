## 题面

> [中文第 7 卷 · §12 · 第 5 题 · 原书 PDF 第 64 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex) / [英文第 7 卷 · §12 · 第 5 题 · 原书 PDF 第 62 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex)

一块圆薄板在重力场中由中心一点悬挂，圆周边缘自由。试求圆板在自重作用下的形变。

## 解答

### 解题思路

远离中心处，圆板受均布自重。悬挂点的向上反力集中在中心，所以应保留可传递集中力的 $r^2\ln(r/R)$ 项，再用自由外缘的横向剪力和径向弯矩均为零来确定挠度。

### 写出含悬挂反力的轴对称解

设圆板半径为 $R$，厚度为 $h$，质量密度为 $\rho$，杨氏模量为 $E$，泊松比为 $\sigma$。以悬挂点为挠度零点，取挠度 $\zeta$ 向下为正。令

$$
q=\rho hg,\qquad D=\frac{Eh^3}{12(1-\sigma^2)},\qquad
\beta=\frac{q}{64D}.
$$

对 $r>0$，有 $\Delta^2\zeta=64\beta$。轴对称拉普拉斯算符满足 $\Delta^2r^4=64$，故可写成

$$
\zeta=\beta r^4+a r^2+b+c r^2\ln\frac rR+d\ln\frac rR.
$$

中心挠度有限要求 $d=0$。由于 $r^2\ln(r/R)$ 在中心趋于零，$\zeta(0)=0$ 给出 $b=0$。材料中的中文和英文解答都写成由 $\zeta(0)=0$ 得 $c=0$。按这里写明的通解，中心条件固定的是 $b$，而 $c$ 由自由边界的剪力条件确定。

### 用自由边条件确定系数

用撇号表示对 $r$ 求导。圆周上没有外加横向线力和力矩，自由边条件为

$$
(\Delta\zeta)'(R)=0,\qquad
\zeta''(R)+\frac{\sigma}{R}\zeta'(R)=0.
$$

由于

$$
\Delta\zeta=16\beta r^2+4a+4c\left(\ln\frac rR+1\right),
$$

第一个条件给出 $32\beta R+4c/R=0$，即 $c=-8\beta R^2$。第二个条件给出

$$
4\beta(3+\sigma)R^2+2(1+\sigma)a+(3+\sigma)c=0,
$$

所以 $a=2\beta R^2(3+\sigma)/(1+\sigma)$。挠度为

$$
\boxed{
\zeta(r)=\beta r^2\left[
r^2+8R^2\ln\frac Rr+2R^2\frac{3+\sigma}{1+\sigma}
\right],
\qquad
\beta=\frac{3\rho g(1-\sigma^2)}{16Eh^2}.
}
$$

对数项对应的中心力为 $8\pi Dc=-64\pi D\beta R^2=-\pi R^2q$，方向向上，大小恰等于整块圆板的重量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The equation for $\zeta$ and its general solution are the same as in Problem 1. Since the displacement at the centre is $\zeta = 0$ , we have $c = 0$ . The constants $a$ and $b$ are determined from the boundary conditions (12.6) and (12.7), which are, for circular symmetry,

$$
\frac {\mathrm{d} \triangle \zeta}{\mathrm{d} r} = \frac {\mathrm{d}}{\mathrm{d} r} \left(\frac {\mathrm{d} ^ {2} \zeta}{\mathrm{d} r ^ {2}} + \frac {1}{r} \frac {\mathrm{d} \zeta}{\mathrm{d} r}\right) = 0, \quad \frac {\mathrm{d} ^ {2} \zeta}{\mathrm{d} r ^ {2}} + \frac {\sigma}{r} \frac {\mathrm{d} \zeta}{\mathrm{d} r} = 0.
$$

The result is

$$
\zeta = \beta r ^ {2} \left[ r ^ {2} + 8 R ^ {2} \log \frac {R}{r} + 2 R ^ {2} \frac {3 + \sigma}{1 + \sigma} \right].
$$

---
