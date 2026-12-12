## 题面

> [中文第 8 卷 · §30 · 第 3 题 · 原书 PDF 第 161 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s30-problems.tex) / [英文第 8 卷 · §30 · 第 3 题 · 原书 PDF 第 126 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s30-problems.tex)

求无限长圆柱形导体中一个圆柱形小孔内的磁场。小孔轴线与导体轴线平行，导体中的电流沿轴向流动，均匀分布在挖孔后剩余的导体截面上。图 18 中，导体外半径为 $b$，孔半径为 $a$，两轴线间距为 $h$。本节第 1—4 题均假定处处 $\mu=1$，采用高斯单位制。

![原书图 18](<../../../../ConvertedLatex(CN)/08Electrodynamics of Continuous Media/images/p0162-0023.jpg>)

## 解答

### 解题思路

把有孔导体的电流分布写成两个实心圆柱的叠加。一个圆柱填满原导体，另一个占据孔的位置，且电流密度反向。均匀载流圆柱的内部磁场与相对其轴线的位移成正比，两项相减后只剩轴线间的位移。

### 由安培定律求孔内场

取电流沿 $+z$ 方向，记实际电流密度为 $j\boldsymbol e_z$，总电流为 $J$。对于均匀载流的无限长实心圆柱，取半径为 $\rho$ 的内部同轴圆为安培环路，有

$$
2\pi\rho H_\varphi=\frac{4\pi}{c}\,j\pi\rho^2,
\qquad
H_\varphi=\frac{2\pi j\rho}{c}.
$$

若 $\boldsymbol\rho$ 是从该圆柱轴线指向观察点的横向位移，则这个场可写成 $\boldsymbol H=(2\pi j/c)\,\boldsymbol e_z\times\boldsymbol\rho$。

在同一横截面内，分别记外圆圆心为 $O$，孔的圆心为 $O'$，并令 $\boldsymbol h=\overrightarrow{OO'}$。对孔内任一点 $P$，它相对两轴线的横向位移分别为 $\boldsymbol\rho=\overrightarrow{OP}$ 和 $\boldsymbol\rho'=\overrightarrow{O'P}$。由于 $P$ 同时位于两个辅助圆柱内部，直接叠加两个内部场即可。孔内的辅助电流密度 $+j\boldsymbol e_z$ 和 $-j\boldsymbol e_z$ 正好抵消，孔外留下实际的电流分布，故

$$
\boldsymbol H
=\frac{2\pi j}{c}\,\boldsymbol e_z\times
(\boldsymbol\rho-\boldsymbol\rho')
=\frac{2\pi j}{c}\,\boldsymbol e_z\times\boldsymbol h.
$$

取 $+x$ 方向由 $O$ 指向 $O'$。由 $J=\pi(b^2-a^2)j$ 以及 $\boldsymbol B=\boldsymbol H$，得到

$$
H_x=H_z=0,\qquad
H_y=\frac{2\pi jh}{c}=\frac{2hJ}{c(b^2-a^2)}.
$$

孔内磁场处处相同。若孔与导体同轴，$h=0$，孔内场为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If there were no hole, the field in the cylinder would be given by $H_{y}^{\prime} = -2\pi jy / c$ , $H_{y}^{\prime} = 2\pi jx / c$ . The dimensions and axes are as shown in Fig. 18. If a current with density $-j$ were to flow in the inner cylinder, it would produce a field $H_{y}^{\prime} = 2\pi jy' / c$ , $H_{y}^{\prime} = -2\pi jx' / c$ . The required field in the hole is obtained by superposing these two fields. Since $x - x' = OO' = h$ , and $y = y'$ , we have $H_{x} = 0$ , $H_{y} = 2\pi jh / c = 2hJ / (b^{2} - a^{2})$ , i.e., a uniform field in the $y$ -direction.

<!-- Source PDF p. 127 -->

<!-- Source figure: PDF p. 127, v08_0001_0160, block 2391, bbox [226, 66, 650, 326] -->
FIG. 18

<!-- Source footnote, PDF p. 125 -->
‡ In Problems 1–4, μ = 1.

---
