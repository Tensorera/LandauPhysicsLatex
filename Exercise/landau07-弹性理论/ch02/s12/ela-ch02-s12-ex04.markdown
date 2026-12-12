## 题面

> [中文第 7 卷 · §12 · 第 4 题 · 原书 PDF 第 64 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex) / [英文第 7 卷 · §12 · 第 4 题 · 原书 PDF 第 62 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex)

半径为 $R$ 的圆薄板在整个圆周上简支。板中心受到一个垂直于板面的集中力 $f$。试求圆板的形变。

## 解答

### 解题思路

围住板中心的任意小圆内所受的力都是 $f$，这决定了挠度中对数项的系数。再用外缘挠度和径向弯矩为零，求出其余两个常数。

### 确定集中力项

设 $r$ 为径向坐标，挠度 $\zeta$ 沿力的方向为正，$D=Eh^3/[12(1-\sigma^2)]$ 为弯曲刚度，$E,h,\sigma$ 分别为杨氏模量、板厚和泊松比。对 $r>0$，轴对称方程 $\Delta^2\zeta=0$ 的解由 $1$、$r^2$、$\ln(r/R)$、$r^2\ln(r/R)$ 线性组合而成。舍去在中心发散的 $\ln(r/R)$ 项，得

$$
\zeta=a r^2+b+c r^2\ln\frac rR.
$$

由 $\Delta(r^2\ln(r/R))=4\ln(r/R)+4$，可知 $(\Delta\zeta)'=4c/r$，其中撇号表示径向导数。在半径 $\epsilon<R$ 的圆盘上积分薄板方程，得到 $2\pi\epsilon D(\Delta\zeta)'(\epsilon)=f$，因此 $c=f/(8\pi D)$。

### 施加简支条件

由 $\zeta(R)=0$ 得 $b=-aR^2$。径向弯矩为 $-D(\zeta''+\sigma\zeta'/r)$，简支处该弯矩为零。由

$$
\zeta'=2ar+c r\left(2\ln\frac rR+1\right),\qquad
\zeta''=2a+c\left(2\ln\frac rR+3\right)
$$

可得

$$
2(1+\sigma)a+(3+\sigma)c=0.
$$

将 $a=-c(3+\sigma)/[2(1+\sigma)]$ 和 $b=-aR^2$ 代回，得到

$$
\boxed{
\zeta(r)=\frac{f}{16\pi D}
\left[\frac{3+\sigma}{1+\sigma}(R^2-r^2)-2r^2\ln\frac Rr\right].
}
$$

中心的对数项按极限取零，因此 $\zeta(0)=fR^2(3+\sigma)/[16\pi D(1+\sigma)]$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION.

$$
\zeta = \frac {3 f (1 - \sigma^ {2})}{4 \pi E h ^ {3}} \left[ \frac {3 + \sigma}{1 + \sigma} (R ^ {2} - r ^ {2}) - 2 r ^ {2} \log \frac {R}{r} \right].
$$

---
