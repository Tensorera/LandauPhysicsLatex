## 题面

> [中文第 6 卷 · §62 · 第 2 题 · 原书 PDF 第 291 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch07-ex-s62-problems.tex) / [英文第 6 卷 · §62 · 第 2 题 · 原书 PDF 第 259 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch07-ex-s62-problems.tex)

求表面张力波的黏性阻尼系数。取深水中的洁净自由面，波的回复力以表面张力为主。

## 解答

### 解题思路

在弱黏性极限，可用无黏波形计算主导的黏性耗散。先求单位面积的平均波能和耗散功率，再用能量随振幅平方衰减的关系求振幅阻尼系数。

### 波能与黏性耗散

设液体占据 $z<0$，密度为 $\rho$，动力黏度为 $\eta$，表面张力系数为 $\alpha$。取波数 $k>0$，无黏表面张力波的角频率为 $\omega$，满足 $\omega^2=\alpha k^3/\rho$。速度势取为

$$
\varphi=\operatorname{Re}\!\left(\varphi_0 e^{kz}e^{i(kx-\omega t)}\right).
$$

设 $\eta k^2/(\rho\omega)\ll1$。洁净自由面的切向应力为零，为满足这一条件，势流在表面附近需要黏性修正。它局限在厚度量级为 $\sqrt{\eta/(\rho\omega)}$ 的薄层中，所需的速度修正小于外部势流速度，因而主导耗散可由势流求得。

定义周期平均为上横线。两个非零速度分量的复振幅分别为 $ik\varphi_0 e^{kz}$ 和 $k\varphi_0 e^{kz}$，所以 $\overline{|\boldsymbol v|^2}=k^2|\varphi_0|^2e^{2kz}$。线性行波的平均动能与平均表面张力势能相等，故单位水平面积的总波能为

$$
\overline E=\rho\int_{-\infty}^{0}\overline{|\boldsymbol v|^2}\,\mathrm dz
=\frac{\rho k}{2}|\varphi_0|^2.
$$

牛顿液体单位体积的耗散率为 $2\eta\sum_{i,j}e_{ij}^2$，其中 $e_{ij}=(\partial_i v_j+\partial_j v_i)/2$。对势流，$e_{ij}=\partial_i\partial_j\varphi$。$xx$、$xz$、$zx$、$zz$ 四项的复振幅模均为 $k^2|\varphi_0|e^{kz}$，平方取周期平均时各乘 $1/2$。因此单位面积的平均耗散功率为

$$
D=2\eta\int_{-\infty}^{0}2k^4|\varphi_0|^2e^{2kz}\,\mathrm dz
=2\eta k^3|\varphi_0|^2.
$$

### 振幅阻尼系数

定义波幅按 $e^{-\gamma t}$ 衰减，则 $-\mathrm d\overline E/\mathrm dt=2\gamma\overline E$。用上面的 $D$ 除以 $2\overline E$，再以色散关系消去 $k$，得到

$$
\boxed{
\gamma=\frac{2\eta k^2}{\rho}
=\frac{2\eta\omega^{4/3}}{\rho^{1/3}\alpha^{2/3}}
}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Substituting (62.3) in (25.5), we find $\gamma = 2\eta k^{2}/\rho = 2\eta\omega^{4/3}/\rho^{1/3}\alpha^{2/3}$ .

---
