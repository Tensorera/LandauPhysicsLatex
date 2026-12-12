## 题面

> [中文第 8 卷 · §34 · 第 3 题 · 原书 PDF 第 176 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex) / [英文第 8 卷 · §34 · 第 3 题 · 原书 PDF 第 138 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex)

一个圆截面细导线弯成的圆环中通有恒定电流 $J$。求电流自身的磁场使圆环产生的伸长。沿用第 2 题的几何条件，导线横截面半径为 $a$，圆环轴线半径为 $b$，且 $a\ll b$。导线和周围介质的磁导率均为 $1$，采用高斯单位制。

## 解答

### 解题思路

电流恒定时，可由自感对圆环周长和截面半径的变化率求出磁力所做的虚功。圆环的伸长既来自沿导线方向的拉伸，也来自截面受压引起的泊松效应，因此要把两种载荷都换算成应力。

### 由自感求轴向与横向应力

设 $l=2\pi b$ 为圆环周长。由前题，在 $\mu_i=1$ 时，

$$
L(l,a)\simeq 4\pi b\left(\ln\frac{8b}{a}-\frac74\right).
$$

保持电流 $J$ 恒定，式 (33.16) 给出的磁力虚功为 $\delta W_{\rm mag}=(J^2/2c^2)\delta L$。设导线材料为均匀各向同性线弹性体，变形很小，取拉应力为正。记 $\sigma_\parallel$ 为切向应力，$\sigma_\perp$ 为截面内两个方向的等效平均正应力。均匀改变 $l$ 和 $a$ 时，三个方向的虚应变为 $\delta l/l,\ \delta a/a,\ \delta a/a$。导线体积为 $\pi a^2 l$，因而应力对应的虚功为

$$
\begin{aligned}
\delta W
&=\pi a^2l\left(\sigma_\parallel\frac{\delta l}{l}
+2\sigma_\perp\frac{\delta a}{a}\right)\\
&=\pi a^2\sigma_\parallel\,\delta l
+4\pi^2ab\,\sigma_\perp\,\delta a.
\end{aligned}
$$

横向项中的 $4\pi^2ab$ 也可直接由圆环表面积 $2\pi a\,l$ 得到。表面径向位移为 $\delta a$，所以均匀等效横向压力的虚功等于压力乘以该面积和位移。

分别对 $l$ 和 $a$ 求偏导，得到

$$
\left.\frac{\partial L}{\partial l}\right|_a
=2\left(\ln\frac{8b}{a}-\frac34\right),
\qquad
\left.\frac{\partial L}{\partial a}\right|_l
=-\frac{4\pi b}{a}.
$$

比较两种虚功中 $\delta l$ 和 $\delta a$ 的系数，得

$$
\sigma_\parallel
=\frac{J^2}{\pi a^2c^2}\left(\ln\frac{8b}{a}-\frac34\right),
\qquad
\sigma_\perp=-\frac{J^2}{2\pi a^2c^2}.
$$

给出的中英文解答均把横向虚功的面积因子写成了 $2\pi ab$，比圆环表面积少了 $2\pi$。局部直导线近似也可检验修正后的应力。导线外表面的场为 $H=2J/(ca)$，外场对截面产生的等效压强为 $H^2/(8\pi)=J^2/(2\pi a^2c^2)$，与上式中的横向压应力一致。

### 由应力求圆环伸长

设 $E$ 为杨氏模量，$\nu$ 为泊松系数。在线弹性近似下，轴向应变由轴向应力与两个横向正应力的平均值共同决定。又因 $l=2\pi b$，圆环的相对伸长等于半径的相对增量，所以

$$
\frac{\Delta l}{l}=\frac{\Delta b}{b}
=\frac{\sigma_\parallel-2\nu\sigma_\perp}{E}
=\frac{J^2}{\pi a^2c^2 E}
\left(\ln\frac{8b}{a}-\frac34+\nu\right).
$$

所求周长增量为 $\Delta l=2\pi b\,(\Delta b/b)$。对于通常具有正泊松系数的材料，横向压缩使圆环的伸长进一步增大。修正横向虚功的面积因子后，括号中的泊松项为 $\nu$，给出的解答中相应的 $2\pi\nu$ 随之修正。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The internal stresses parallel and perpendicular to the axis are, by (33.16), given by

$$
\pi a ^ {2} \sigma_ {\parallel} = \frac {J ^ {2}}{2 c ^ {2}} \frac {\partial L}{\partial (2 \pi b)}, 2 \pi a b \sigma_ {\perp} = \frac {J ^ {2}}{2 c ^ {2}} \frac {\partial L}{\partial a}.
$$

Substituting L from Problem 2, we have

$$
\sigma_ {\parallel} = \frac {J ^ {2}}{\pi a ^ {2} c ^ {2}} \left[ \log \frac {8 b}{a} - \frac {3}{4} \right], \quad \sigma_ {\perp} = - \frac {J ^ {2}}{a ^ {2} c ^ {2}}.
$$

Hence the required relative extension of the ring is

$$
\frac {\Delta b}{b} = \frac {1}{E} (\sigma_ {\parallel} - 2 \sigma \sigma_ {\perp}) = \frac {J ^ {2}}{\pi a ^ {2} c ^ {2} E} \left(\log \frac {8 b}{a} - \frac {3}{4} + 2 \pi \sigma\right).
$$

where $E$ is Young's modulus and $\sigma$ Poisson's ratio for the wire; see $TE$ , §5.

<!-- Source footnote, PDF p. 137 -->
$\dagger$ In Problems 1–6 we assume $\mu_{e}=1$ .

---
