## 题面

> [中文第 6 卷 · §52 · 第 4 题 · 原书 PDF 第 244 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s52-problems.tex) / [英文第 6 卷 · §52 · 第 4 题 · 原书 PDF 第 220 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s52-problems.tex)

将上一题的立方体改为半径为 $R$ 的均匀球体，热扩散率 $\chi$ 为常量。分别求球面 (a) 维持在温度 $T=0$ 和 (b) 绝热时，球内温度趋于均匀的特征时间。

## 解答

### 解题思路

均匀化时间仍由最小的正衰减率决定，但球体的温度模态可以有不同的角向结构。尤其在绝热条件下，需要比较最慢的纯径向模态与具有角向变化的模态。

### (a) 球面维持零温

设模态为 $\Phi e^{-\chi k^2t}$，则 $-\Delta\Phi=k^2\Phi$。将 $\Phi$ 展开成球谐函数 $Y_{jm}$ 与径向因子 $f_j(r)$ 的乘积，$j=0,1,2,\ldots$。令 $u_j=rf_j$，得到

$$
-u_j''+\frac{j(j+1)}{r^2}u_j=k^2u_j,\qquad u_j(0)=u_j(R)=0.
$$

角向项非负，而区间 $(0,R)$ 上两端为零的函数所能达到的最小径向商 $\int |u_j'|^2\,\mathrm dr/\int |u_j|^2\,\mathrm dr$ 为 $\pi^2/R^2$，由 $u_j\propto\sin(\pi r/R)$ 达到。因此全体模态中的最小值在 $j=0$ 扇区取得，$k=\pi/R$，相应的温度模态与 $\sin(\pi r/R)/r$ 成正比。于是

$$
\boxed{\tau_a=\frac{R^2}{\pi^2\chi}.}
$$

### (b) 球面绝热

绝热条件是 $f_j'(R)=0$。首先，$j=0$ 有一个 $k=0$ 的常数模态，表示守恒的平均温度。该扇区中 $k>0$ 的正则径向解为 $f_0(r)\propto\sin(kr)/r$，因此表面条件为

$$
kR\cos(kR)-\sin(kR)=0.
$$

最小正根为 $kR\simeq4.49341$，对应纯径向温差的最慢衰减时间 $0.0495R^2/\chi$。

对于 $j=1$，球心正则的径向因子是球贝塞尔函数

$$
f_1(r)\propto j_1(kr)=\frac{\sin(kr)}{(kr)^2}-\frac{\cos(kr)}{kr}.
$$

令 $z=kR$，则绝热条件 $j_1'(z)=0$ 化为

$$
(z^2-2)\sin z+2z\cos z=0.
$$

左边对 $z$ 的导数为 $z^2\cos z$。它在 $(0,\pi/2)$ 内从零增大，在 $(\pi/2,\pi)$ 内严格减小并过零，所以这一段内的零点就是最小正根。数值为 $z\simeq2.08158$，小于纯径向扇区的最小正根。

对于 $j\ge2$，把径向方程乘以 $f_j r^2$ 并分部积分。边界项因绝热条件和球心正则性消失，由此得到

$$
k^2=
\frac{\displaystyle\int_0^R
\left(r^2|f_j'|^2+j(j+1)|f_j|^2\right)\,\mathrm dr}
{\displaystyle\int_0^R r^2|f_j|^2\,\mathrm dr}
\geq\frac{j(j+1)}{R^2}\geq\frac{6}{R^2}.
$$

因为 $2.08158^2<6$，更高阶的角向模态也衰减得更快。所以题面允许一般初始温度分布时，最慢的非均匀模态属于 $j=1$，相应时间为

$$
\boxed{\tau_b=\frac{R^2}{(2.08158)^2\chi}\simeq0.231\,\frac{R^2}{\chi}.}
$$

中英文材料中的 $0.050R^2/\chi$ 对应中心对称的初始温度场。该条件下扩散保持球对称，只有 $j=0$ 的模态参与，因而 $4.49341$ 确实是需要使用的最小正根。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The smallest value of $\lambda$ is given by the centrally symmetrical solution of (52.16) $T_{1} = (1/r)\sin kr$ ; in case (a), $k = \pi/R$ , and $\tau = 1/\chi k^{2} = R^{2}/\chi\pi^{2}$ . In case (b) k is the smallest non-zero root of the equation $kR = \tan kR$ , whence we find $kR = 4\cdot493$ and $\tau = 0\cdot050 R^{2}/\chi$ .

---
