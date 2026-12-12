## 题面

> [中文第 6 卷 · §52 · 第 1 题 · 原书 PDF 第 244 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s52-problems.tex) / [英文第 6 卷 · §52 · 第 1 题 · 原书 PDF 第 219 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s52-problems.tex)

半径为 $R$ 的球面保持在给定的随时间变化的温度 $T_0(t)$。求球面外介质中的温度分布。

## 解答

### 解题思路

球对称热传导方程含有径向几何因子，乘上 $r$ 后可化成半直线上的一维热方程。先求球面温度作阶跃变化时的响应，再将任意边界温度历程叠加进去。

### 化为半直线上的边界驱动问题

设球外介质的热扩散率 $\chi$ 为常量，取远处背景温度为零，并求由球面温度历程产生的响应。题面只给出球面温度。若体系还另有初始温度场，该温度场会产生额外的扩散项。

球对称时，$r>R$ 处满足

$$
\frac{\partial T}{\partial t}
=\frac{\chi}{r^2}\frac{\partial}{\partial r}
\left(r^2\frac{\partial T}{\partial r}\right)
=\frac{\chi}{r}\frac{\partial^2(rT)}{\partial r^2}.
$$

设 $x=r-R$、$F(x,t)=rT(r,t)$，则

$$
\partial_tF=\chi\partial_x^2F,\qquad F(0,t)=R T_0(t),\qquad x>0.
$$

英文材料的球对称方程写成了系数 $\chi r$，而用径向拉普拉斯算符展开可知这里应为 $\chi/r$。

### 求边界响应并检查边界值

半直线在初始为零、边界值于 $t=0$ 从零跳到 $1$ 时，阶跃响应为

$$
S(x,s)=\operatorname{erfc}\!\left(\frac{x}{2\sqrt{\chi s}}\right),
\qquad s>0,
$$

其中 $s$ 是阶跃后经过的时间，$\operatorname{erfc}$ 为互补误差函数。代入可验证 $S_s=\chi S_{xx}$，且 $S(0,s)=1$、$S(x,0^+)=0$（$x>0$）。将阶跃响应对 $s$ 求导，得到边界温度的卷积核

$$
K(x,s)=\partial_s S(x,s)
=\frac{x}{2\sqrt{\pi\chi}\,s^{3/2}}
\exp\!\left(-\frac{x^2}{4\chi s}\right).
$$

由线性叠加，若从无限久以前计入球面驱动，且温度历程使积分收敛，则

$$
\boxed{
T(r,t)=\frac{R(r-R)}{2r\sqrt{\pi\chi}}
\int_{-\infty}^{t}
\frac{T_0(\tau)}{(t-\tau)^{3/2}}
\exp\!\left[-\frac{(r-R)^2}{4\chi(t-\tau)}\right]
\,\mathrm d\tau,\qquad r>R.
}
$$

若驱动从有限时刻开始，且当时球外温度为零，积分下限改为该时刻。若当时球外已有温度分布，则还应叠加该初值在零边界条件下的扩散解。

对 $x>0$，有 $\int_0^\infty K(x,s)\,\mathrm ds=S(x,\infty)-S(x,0^+)=1$。当 $x\downarrow0$，核集中在 $s=0$，故在 $T_0$ 连续的时刻有 $T(R^+,t)=T_0(t)$。若球面始终保持常温，公式给出静态解 $T=RT_0/r$。英文材料末式中的积分符号应是普通定积分，时间分母的幂应为 $3/2$。这两处可由阶跃响应的求导及卷积核的归一化核对。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The thermal-conduction equation for a centrally symmetrical temperature distribution is, in spherical polar coordinates, $\partial T / \partial t = (\chi r)\partial^{2}(rT) / \partial r^{2}$ . The substitution $rT(r,t) = F(r,t)$ reduces this to $\partial F / \partial t = \chi \partial^{2}F / \partial r^{2}$ , which is the ordinary one-dimensional thermal-conduction equation. Hence the required solution can be found at once from (52.13), and is

$$
T (r, t) = \frac {R (r - R)}{2 r \sqrt {(\pi \chi)}} \oint_ {- \infty} ^ {t} \frac {T _ {0} (\tau)}{(t - \tau) ^ {\frac {1}{2}}} \exp [ - (r - R) ^ {2} / 4 \chi (t - \tau) ] d \tau .
$$

---
