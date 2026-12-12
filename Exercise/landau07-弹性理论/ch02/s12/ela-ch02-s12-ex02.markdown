## 题面

> [中文第 7 卷 · §12 · 第 2 题 · 原书 PDF 第 63 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex) / [英文第 7 卷 · §12 · 第 2 题 · 原书 PDF 第 61 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex)

半径为 $R$ 的圆薄板水平放置在重力场中，整个圆周简支。试求圆板在自重作用下的形变。

## 解答

### 解题思路

圆板内部仍受均布自重，中心也没有集中力，因此可先求中心正则的轴对称解。简支边缘约束挠度，但允许转动，第二个边界条件要用径向弯矩为零来写。

### 求解并施加简支条件

取挠度 $\zeta$ 向下为正，$r$ 从板中心量起。记 $h,\rho,E,\sigma$ 分别为板厚、质量密度、杨氏模量和泊松比。弯曲刚度为 $D=Eh^3/[12(1-\sigma^2)]$，均布载荷为 $q=\rho hg$。令 $\beta=q/(64D)$，则 $D\Delta^2\zeta=q$ 的轴对称解中，$\beta r^4$ 是特解。齐次解由 $1$、$r^2$、$\ln(r/R)$ 和 $r^2\ln(r/R)$ 组成。中心挠度有限排除 $\ln(r/R)$，中心无集中力排除 $r^2\ln(r/R)$，于是

$$
\zeta=\beta r^4+a r^2+b.
$$

用撇号表示对 $r$ 求导。轴对称弯曲的径向弯矩为 $M_r=-D(\zeta''+\sigma\zeta'/r)$，其中 $\zeta''$ 和 $\zeta'/r$ 是径向和环向的曲率项。外缘的简支条件为

$$
\zeta(R)=0,\qquad \zeta''(R)+\frac{\sigma}{R}\zeta'(R)=0.
$$

代入多项式解，先从弯矩条件得到

$$
4\beta(3+\sigma)R^2+2(1+\sigma)a=0,
\qquad
a=-2\beta\frac{3+\sigma}{1+\sigma}R^2.
$$

由挠度条件得 $b=-\beta R^4-aR^2$。将解按 $R^2-r^2$ 因式分解，得到

$$
\boxed{
\zeta(r)=\beta(R^2-r^2)
\left(\frac{5+\sigma}{1+\sigma}R^2-r^2\right),
\qquad
\beta=\frac{3\rho g(1-\sigma^2)}{16Eh^2}.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The boundary conditions (12.11) for a circular plate are

$$
\zeta = 0, \quad \frac {\mathrm{d} ^ {2} \zeta}{\mathrm{d} r ^ {2}} + \frac {\sigma}{r} \frac {\mathrm{d} \zeta}{\mathrm{d} r} = 0.
$$

The solution is similar to that of Problem 1, and the result is

$$
\zeta = \beta (R ^ {2} - r ^ {2}) \left(\frac {5 + \sigma}{1 + \sigma} R ^ {2} - r ^ {2}\right).
$$

---
