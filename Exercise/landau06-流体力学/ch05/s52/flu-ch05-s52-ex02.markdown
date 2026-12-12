## 题面

> [中文第 6 卷 · §52 · 第 2 题 · 原书 PDF 第 244 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s52-problems.tex) / [英文第 6 卷 · §52 · 第 2 题 · 原书 PDF 第 220 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s52-problems.tex)

半径为 $R$ 的球面温度为 $T_0e^{-\mathrm i\omega t}$，其中 $T_0$ 是振幅，$\omega>0$ 是角频率。球外介质的热扩散率 $\chi$ 为常量，远处的温度扰动趋于零。求球外由此形成的周期温度分布。

## 解答

### 解题思路

用 $rT$ 消去球对称热方程中的径向几何项，并从中提出边界给定的时间因子。剩下的径向方程有两个指数解，由远处的衰减条件选定其中一个。

### 求复振幅并取实部

令 $F(r,t)=rT(r,t)=U(r)e^{-\mathrm i\omega t}$。代入 $\partial_tF=\chi\partial_r^2F$，得到

$$
U''=-\frac{\mathrm i\omega}{\chi}U,\qquad U(R)=RT_0.
$$

设 $k=(1-\mathrm i)\sqrt{\omega/(2\chi)}$，则 $k^2=-\mathrm i\omega/\chi$ 且 $\operatorname{Re}k>0$。径向解由 $e^{k(r-R)}$ 和 $e^{-k(r-R)}$ 组成，远场衰减要求前者的系数为零。于是

$$
\boxed{
T(r,t)=T_0e^{-\mathrm i\omega t}\frac{R}{r}
\exp\!\left[-(1-\mathrm i)(r-R)\sqrt{\frac{\omega}{2\chi}}\right],
\qquad r\ge R.
}
$$

实际温度取复表达式的实部。若 $T_0$ 为实数，令 $\delta=\sqrt{2\chi/\omega}$，则

$$
T_{\mathrm{phys}}(r,t)=T_0\frac Rr e^{-(r-R)/\delta}
\cos\!\left(\omega t-\frac{r-R}{\delta}\right).
$$

因此振幅同时受到球面几何因子 $R/r$ 和热扩散指数因子的衰减，振荡相位相对于球面滞后 $(r-R)/\delta$。在固定 $r$ 处令 $\omega\to0$，复解趋于静态分布 $RT_0/r$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Similarly to (52.15), we obtain

$$
T = T _ {0} \exp (- i \omega t) (R / r) \exp [ - (1 - i) (r - R) \sqrt {(\omega / 2 \chi)} ].
$$

---
