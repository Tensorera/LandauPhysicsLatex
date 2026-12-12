## 题面

> [中文第 7 卷 · §12 · 第 3 题 · 原书 PDF 第 64 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex) / [英文第 7 卷 · §12 · 第 3 题 · 原书 PDF 第 61 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s12-problems.tex)

半径为 $R$ 的圆薄板在整个圆周上固支。板中心受到一个垂直于板面的集中力 $f$。试求圆板的形变。

## 解答

### 解题思路

中心以外没有横向载荷，可先解轴对称齐次薄板方程。集中力的信息藏在 $r^2\ln(r/R)$ 项的系数中，可通过围住中心的小圆上的力通量确定它。

### 用中心集中力确定对数项

取挠度 $\zeta$ 的正方向沿力 $f$。记 $r$ 为到圆心的距离，$D=Eh^3/[12(1-\sigma^2)]$ 为弯曲刚度，其中 $E,h,\sigma$ 分别为杨氏模量、板厚和泊松比。对 $r>0$，有 $\Delta^2\zeta=0$，其中 $\Delta\zeta=r^{-1}(r\zeta')'$，撇号表示对 $r$ 求导。先积分 $\Delta(\Delta\zeta)=0$，得到 $\Delta\zeta$ 为常数和 $\ln(r/R)$ 的线性组合，再积分 $\Delta\zeta$ 得到

$$
\zeta=a r^2+b+c r^2\ln\frac rR+d\ln\frac rR.
$$

中心挠度有限给出 $d=0$。对剩余各项求拉普拉斯及其径向导数，有

$$
\Delta\zeta=4a+4c\left(\ln\frac rR+1\right),\qquad
\frac{\mathrm d}{\mathrm dr}\Delta\zeta=\frac{4c}{r}.
$$

取半径为 $\epsilon<R$ 的圆盘，对薄板方程积分。圆内的力为 $f$，而 $\Delta^2\zeta$ 的积分等于 $\Delta\zeta$ 的径向导数在圆周上的通量，故

$$
f=2\pi\epsilon D
\left.\frac{\mathrm d}{\mathrm dr}\Delta\zeta\right|_{r=\epsilon}
=8\pi Dc,
\qquad c=\frac{f}{8\pi D}.
$$

### 施加固支条件

由于 $\zeta'(r)=2ar+c r[2\ln(r/R)+1]$，在 $r=R$ 处令 $\zeta'=\zeta=0$，得到

$$
2a+c=0,\qquad aR^2+b=0.
$$

因此

$$
\boxed{
\zeta(r)=\frac{f}{8\pi D}
\left[\frac{R^2-r^2}{2}-r^2\ln\frac Rr\right].
}
$$

圆心处按极限取值，$\zeta(0)=fR^2/(16\pi D)$。对数项使曲率在理想点载荷处发散，挠度本身仍然有限。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We have $\Delta^{2}\zeta = 0$ everywhere except at the origin. Integration gives

$$
\zeta = a r ^ {2} + b + c r ^ {2} \log (r / R),
$$

the log r term again being omitted. The total force on the plate is equal to the force f at its

centre. The integral of $\Delta^{2}\zeta$ over the surface of the plate must therefore be

$$
2 \pi \int_ {0} ^ {R} r \triangle^ {2} \zeta \mathrm{d} r = \frac {1 2 (1 - \sigma^ {2})}{E h ^ {3}} f.
$$

Hence $c = 3(1 - \sigma^2)f / 2\pi Eh^3$ . The constants $a$ and $b$ are determined from the boundary conditions. The result is

$$
\zeta = \frac {3 f (1 - \sigma^ {2})}{2 \pi E h ^ {3}} [ \frac {1}{2} (R ^ {2} - r ^ {2}) - r ^ {2} \log (R / r) ].
$$

---
