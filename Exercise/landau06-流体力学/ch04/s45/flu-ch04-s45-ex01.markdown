## 题面

> [中文第 6 卷 · §45 · 第 1 题 · 原书 PDF 第 216 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch04-ex-s45-problems.tex) / [英文第 6 卷 · §45 · 第 1 题 · 原书 PDF 第 194 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch04-ex-s45-problems.tex)

求气泡在液体中运动时所受的大雷诺数阻力。考虑气体黏性可忽略、气泡仍近似保持球形的情形。

## 解答

### 解题思路

洁净气液界面允许液体沿气泡表面滑动，故可用绕球势流估计主体流场的黏性耗散。把耗散体积分化为球面上的积分，再由阻力功率 $FU$ 求出阻力。

### 界面条件与外部势流

设气泡半径为 $R$，相对液体的速度大小为 $U$，液体的动力黏度为 $\eta$。在气泡静止的参考系中，取远处来流方向为球坐标的极轴。忽略气体黏性，并取表面张力均匀，气液界面的液体切向应力为零。对不可穿透的球面，这一条件为

$$
\sigma_{r\theta}
=\eta\left(\partial_r v_\theta-\frac{v_\theta}{r}
+\frac{1}{r}\partial_\theta v_r\right)_{r=R}=0,
\qquad
v_r(R,\theta)=0.
$$

因而曲面上的准确条件是 $\partial_r v_\theta=v_\theta/R$，或 $\partial_r(v_\theta/r)=0$。题给解答把它简写为切向速度的法向导数为零，这种写法省略了曲率项。气泡表面无须把切向速度从 $O(U)$ 降到零。在大雷诺数、尾迹很窄的近似下，可略去满足切向应力条件的薄表面修正层和窄尾迹，用绕球势流计算主导耗散。

绕球势流的速度势和速度为

$$
\Phi=U\left(r+\frac{R^3}{2r^2}\right)\cos\theta,
$$

$$
v_r=U\left(1-\frac{R^3}{r^3}\right)\cos\theta,
\qquad
v_\theta=-U\left(1+\frac{R^3}{2r^3}\right)\sin\theta.
$$

它满足无穿透条件，并在远处趋于均匀来流。

### 黏性耗散与阻力

令 $e_{ij}=(\partial_i v_j+\partial_j v_i)/2$ 为应变率张量。正的黏性耗散功率为 $\mathcal D=2\eta\int e_{ij}e_{ij}\,\mathrm dV$，重复指标求和。在不可压缩势流中，速度梯度对称且 $\Delta\boldsymbol v=0$，故

$$
\Delta|\boldsymbol v|^2
=2\sum_{i,j}(\partial_i v_j)^2
=2e_{ij}e_{ij}.
$$

应用散度定理。液体区域在球面上的外法向指向泡内，无穷远的曲面积分趋于零，于是

$$
\mathcal D\simeq-\eta\int_{r=R}\partial_r|\boldsymbol v|^2\,\mathrm dS.
$$

球面上 $v_r=0$，因此 $\partial_r(v_r^2)=0$。切向速度给出

$$
\left.\partial_r|\boldsymbol v|^2\right|_{r=R}
=2\left(-\frac{3U}{2}\sin\theta\right)
  \left(\frac{3U}{2R}\sin\theta\right)
=-\frac{9U^2}{2R}\sin^2\theta.
$$

代入 $\mathrm dS=2\pi R^2\sin\theta\,\mathrm d\theta$，用 $\int_0^\pi\sin^3\theta\,\mathrm d\theta=4/3$，得到

$$
\mathcal D\simeq12\pi\eta RU^2.
$$

黏性耗散引起的动能变化率为 $-\mathcal D$，而维持相对运动所需的功率为 $FU=\mathcal D$，故阻力大小为

$$
F\simeq12\pi\eta RU.
$$

阻力方向与气泡相对液体的运动方向相反。速度继续增大时，气泡可能明显变形，球形近似随之失效。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. At the boundary between the liquid and the gas the tangential fluid velocity component does not vanish, but its normal derivative does (we neglect the viscosity of the gas). Hence the velocity gradient near the boundary will not be particularly high, and there will be no boundary layer in the sense of §39; there will therefore be no separation over almost the whole surface of the bubble. In calculating the energy dissipation from the volume integral (16.3) we can therefore use in all space the velocity distribution corresponding to potential flow past a sphere (§10, Problem 2), neglecting the surface layer of liquid and the very narrow turbulent wake. Using the formula obtained in §16, Problem, we find

<!-- Source PDF p. 195 -->

$$
\dot {E} _ {\mathrm{kin}} = - \eta \int \left(\frac {\partial v ^ {2}}{\partial r}\right) _ {r = R} 2 \pi R ^ {2} \sin \theta \mathrm{d} \theta = - 1 2 \pi \eta R U ^ {2}.
$$

Hence we see that the required dissipative drag is $F = 12\pi\eta RU$ .

The range of applicability of this formula is actually not large, since, when the velocity increases sufficiently, the bubble ceases to be spherical.

---
