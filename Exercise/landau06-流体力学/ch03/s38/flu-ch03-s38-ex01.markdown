## 题面

> [中文第 6 卷 · §38 · 第 1 题 · 原书 PDF 第 186 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch03-ex-s38-problems.tex) / [英文第 6 卷 · §38 · 第 1 题 · 原书 PDF 第 167 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch03-ex-s38-problems.tex)

求流体横向绕过无穷长圆柱时，圆柱下游湍流尾迹的扩展规律。圆柱轴线垂直于均匀来流。

## 解答

### 解题思路

远尾迹的速度亏损携带了与圆柱阻力相对应的动量亏损，因此速度亏损的尺度 $u$ 与尾迹半宽 $Y$ 的乘积保持同一量级。再用湍流横向混合的时间尺度把 $u$ 与尾迹展宽率联系起来。

### 动量亏损与湍流扩展

取 $x$ 沿来流方向，$U$ 为来流速度，$\rho$ 为流体密度，$f_x$ 为单位圆柱长度所受的阻力。设 $V_x(x,y)$ 为平均轴向总速度，以 $u(x)$ 表示尾迹中速度亏损 $U-V_x$ 的特征值，以 $Y(x)$ 表示尾迹半宽。充分发展的远尾迹中 $u\ll U$，压强已近似恢复到来流压强。稳态动量平衡给出

$$
f_x\simeq \rho\int_{\text{尾迹}} V_x(U-V_x)\,\mathrm dy
\sim \rho UuY.
$$

这里的积分按单位圆柱长度计。对于相似的亏损剖面，积分与 $\rho UuY$ 相差一个常系数。

湍流以速度尺度 $u$ 横向混合，跨过半宽 $Y$ 的时间量级为 $Y/u$。尾迹整体以接近 $U$ 的速度向下游输运，因此 $U\,\mathrm dY/\mathrm dx\sim u$。结合动量关系可得

$$
Y\frac{\mathrm dY}{\mathrm dx}\sim\frac{f_x}{\rho U^2}.
$$

沿 $x$ 积分，在远尾迹中略去由近区确定的积分常数，得到

$$
Y=A\sqrt{\frac{x f_x}{\rho U^2}},
\qquad
u\sim\frac{f_x}{\rho UY}\sim\sqrt{\frac{f_x}{\rho x}}.
$$

常数 $A$ 取决于宽度的定义。按湍流区的半宽定义，实验给出 $A\simeq0.9$。若定义为从中心线到轴向速度亏损降至中心线值一半处的距离，则 $A\simeq0.4$。这里在中心线达到最大值的是**速度亏损**，轴向总速度在中心线反而较小。

### 局部雷诺数

以速度亏损和半宽定义的局部雷诺数为

$$
\mathrm{Re}\sim\frac{uY}{\nu}\sim\frac{f_x}{\rho U\nu},
$$

其中 $\nu$ 为运动黏度。尾迹展宽与亏损衰减恰好互相抵消。在这一相似规律的适用范围内，局部雷诺数不会随下游距离降低，因而没有由这种机制导致的远尾迹层流化。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The drag $f_{x}$ per unit length of the cylinder is of the order of $\rho U u Y$ . Combining this with the relation (37.1), we find the width Y of the wake to be

$$
Y = A \sqrt {(x f _ {x} / \rho U ^ {2})},\tag{1}
$$

where $A$ is a constant. The mean velocity $u$ in the wake falls off in accordance with $u \sim \sqrt{(f_x / \rho x)}$ . The Reynolds number $\mathbf{R} \sim Yu / v \sim f_x / \rho Uv$ is independent of $x$ , and there is therefore no laminar wake.

We may mention that, according to experimental results, the constant coefficient in (1) is $A = 0.9$ ( $Y$ being the half-width of the wake; if $Y$ is taken as the distance at which the velocity $u_x$ falls to half its maximum value (at the centre of the wake), then $A = 0.4$ ).

---
