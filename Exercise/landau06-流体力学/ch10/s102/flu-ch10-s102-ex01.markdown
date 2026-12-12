## 题面

> [中文第 6 卷 · §102 · 第 1 题 · 原书 PDF 第 457 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s102-problems.tex) / [英文第 6 卷 · §102 · 第 1 题 · 原书 PDF 第 402 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s102-problems.tex)

如图 85 所示，初始时刻的声波波形由无穷多个相同的锯齿组成。求波形及能量随时间的变化。

题注指出，锯齿形是周期波在本节所讨论的弱激波演化中的渐近波形。

![原书图 85](<../../../../ConvertedLatex(CN)/06Fluid Mechanics/images/p0457-2546.jpg>)

## 解答

### 解题思路

在以线性声速前进的参考系中，锯齿的平滑斜边由速度恒定的特征点组成，齿间的突跳则按弱激波速度移动。先用突跳两侧的速度判定齿宽如何变化，再沿特征线追溯进入突跳的质点速度值，便可求出齿高。

### 锯齿的传播与衰减

设 $c_0$ 为未扰动声速，$\alpha=1+(\rho_0/c_0)(\partial c/\partial\rho)_{s,0}>0$ 为声速非线性系数。在随线性声速前进的坐标 $y=x-c_0t$ 中，弱非线性声波的演化方程为

$$
\partial_t v+\partial_y\left(\frac{\alpha v^2}{2}\right)=0.
$$

取一个空间周期，把速度写成相对于周期平均值的扰动。若波叠加在均匀背景流上，在参考系速度中再计入背景平移即可。记初始锯齿从零点到正峰的距离为 $l_1$，峰值为 $v_1>0$。初始波形在每个齿内由 $-v_1$ 线性升至 $v_1$，整齿宽度为 $2l_1$。以到零点的距离 $l_1$ 记公式，可以区分材料中交替出现的齿宽记号 $l_0$ 和 $l_1$。

相邻两齿之间，速度从 $+v_t$ 跳到 $-v_t$，其中 $v_t$ 是时刻 $t$ 的峰值。由守恒方程的跳跃条件，突跳在 $y$ 坐标中的速度是

$$
\frac{\alpha(v_t^2-(-v_t)^2)/2}{v_t-(-v_t)}=0.
$$

每齿的零点也沿速度为零的特征线传播。因此突跳与零点在 $y$ 坐标中都固定，齿宽不变。以一个零点为原点，斜边上的特征点携带恒定的速度 $v$，其出发位置和后续位置分别为

$$
y_{\mathrm i}=\frac{l_1}{v_1}v,\qquad
y=y_{\mathrm i}+\alpha vt
=v\left(\frac{l_1}{v_1}+\alpha t\right).
$$

所以斜边保持线性，斜率随时间减小。在突跳左侧令 $y=l_1$，得到

$$
v_t=\frac{v_1}{1+\alpha v_1t/l_1}.
$$

### 能量的时间变化

以每个空间周期的能量 $E(t)$ 表示能量变化。对无穷波列，也可以用单位长度的平均能量表示，二者的衰减比例相同。在线性声学精度下，动能密度和压缩势能密度各为 $\rho_0v^2/2$。锯齿的周期平均平方速度为

$$
\frac{1}{2l_1}\int_{-l_1}^{l_1}
\left(\frac{v_t y}{l_1}\right)^2\,\mathrm dy
=\frac{v_t^2}{3}.
$$

记 $E_0=E(0)$，则

$$
E(t)=\frac{E_0}{(1+\alpha v_1t/l_1)^2}.
$$

因此在弱激波近似下，长时间后振幅按 $t^{-1}$ 衰减，声波能量按 $t^{-2}$ 衰减。声波损失的机械能在激波处转化为热。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. It is evident that, at subsequent instants, the wave profile will have the same form, with $l_{0}$ unchanged but the height $v_{t}$ less than $v_{1}$ . Let us consider one "tooth": at time t = 0, the ordinate through the point where $v = v_{t}$ cuts off a part $v_{t}l_{1}/v_{1}$ of the base of the triangle. During a time t, this point moves forward a distance $\alpha v_{t}t$ . The condition that the base of the triangle be unchanged in length is $v_{t}l_{1}/v_{1} + \alpha t v_{t} = l_{1}$ , whence $v_{t} = v_{1}/(1 + \alpha v_{1}t/l_{1})$ . As $t \to \infty$ , the wave amplitude diminishes as 1/t. The energy is $E = E_{0}/(1 + \alpha v_{1}t/l_{1})^{2}$ , i.e. it diminishes as $1/t^{2}$ for $t \to \infty$ .

<!-- Source footnote, PDF p. 402 -->
†† This is the asymptotic form of the profile for any periodic wave.

---
