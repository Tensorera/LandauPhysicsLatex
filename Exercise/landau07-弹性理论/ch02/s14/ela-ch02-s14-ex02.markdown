## 题面

> [中文第 7 卷 · §14 · 第 2 题 · 原书 PDF 第 74 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s14-problems.tex) / [英文第 7 卷 · §14 · 第 2 题 · 原书 PDF 第 72 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s14-problems.tex)

求一张半径为 $R$、在重力场中水平放置的圆形膜的形变。按本题采用的膜模型，膜面具有均匀的各向同性张力，圆周支承在原水平面内。

## 解答

### 解题思路

重力在膜的单位面积上产生均匀的向下载荷，圆形边界和均匀张力使挠度只依赖于离圆心的距离。用张力的竖直分量平衡自重，再由圆心正则和圆周挠度为零确定积分常数。

### 轴对称平衡与挠度

设膜的厚度为 $h$，体密度为 $\rho$，重力加速度大小为 $g$。取向下的挠度 $\zeta$ 为正。记 $T>0$ 为单位长度上的膜张力，单位面积上的重力为 $P=\rho gh$。忽略弯曲刚度，并在小斜率近似下把 $T$ 视为给定常量。对半径为 $r$ 的内圆，圆内重力为 $\pi r^2P$，圆周张力的向上分量为 $-2\pi rT\,\mathrm d\zeta/\mathrm dr$。等价的微分平衡方程为

$$
T\,\frac1r\frac{\mathrm d}{\mathrm dr}
\left(r\frac{\mathrm d\zeta}{\mathrm dr}\right)=-\rho gh.
$$

积分一次得到

$$
r\frac{\mathrm d\zeta}{\mathrm dr}
=-\frac{\rho gh}{2T}r^2+C.
$$

$C\ne0$ 会在挠度中产生 $C\ln(r/R)$ 项，使圆心的挠度发散，因此 $C=0$。再用 $\zeta(R)=0$，得

$$
\zeta(r)=\frac{\rho gh}{4T}(R^2-r^2),
\qquad 0\le r\le R.
$$

最大下垂发生在圆心，大小为 $\rho ghR^2/(4T)$。解中的 $T$ 是单位长度上的张力，与上一节圆孔题中用同一字母表示的应力有不同量纲。这里最大斜率为 $\rho ghR/(2T)$，它须远小于 $1$ 才与所用的线性膜平衡式相容。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We have $P = \rho gh$ ; in polar co-ordinates, (14.9) becomes

$$
\frac {1}{r} \frac {\mathrm{d}}{\mathrm{d} r} \left(r \frac {\mathrm{d} \zeta}{\mathrm{d} r}\right) = - \frac {\rho g h}{T}.
$$

The solution finite for r = 0 and zero for r = R is $\zeta = \rho gh(R^{2} - r^{2}) / 4T$ .

---
