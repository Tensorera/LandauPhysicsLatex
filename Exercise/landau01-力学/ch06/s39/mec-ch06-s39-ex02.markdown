## 题面

> [中文第 1 卷 · §39 · 第 2 题 · 原书 PDF 第 148 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s39-problems.tex) / [英文第 1 卷 · §39 · 第 2 题 · 原书 PDF 第 156 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s39-problems.tex)

一质点以初速度 $\boldsymbol v_0$ 从地球表面向上抛出。沿用上一题的近似，把抛射范围内的重力加速度视为常量，只保留地球自转角速度的一阶效应。求质点的轨迹相对于初速度和铅垂方向所确定的平面的侧向偏移，以及质点落回地面时的偏移。

## 解答

### 解题思路

在无自转近似下，速度始终位于抛射平面内。把这个速度代入科里奥利项，只取垂直于抛射平面的分量，再积分求出侧向位移。

### 飞行中的侧向偏移和落地点

取抛出点为原点，$z$ 轴竖直向上，$x$ 轴沿初速度的水平分量，$y$ 轴按右手规则确定。以 $z=0$ 表示局部地面，抛射平面为 $xz$ 平面。设初速度分量为 $(v_{0x},0,v_{0z})$，其中 $v_{0z}>0$。若恰好竖直上抛，初速度和铅垂方向重合，可选当地经线所在的竖直平面作为参考平面，并取 $v_{0x}=0$。

零阶速度为

$$
\boldsymbol v^{(0)}(t)
=v_{0x}\boldsymbol e_x+(v_{0z}-gt)\boldsymbol e_z.
$$

设地球自转角速度在所选坐标系中的分量为 $(\Omega_x,\Omega_y,\Omega_z)$。从科里奥利加速度取 $y$ 分量，有

$$
\ddot y
=2\bigl(\boldsymbol v^{(0)}\times\boldsymbol{\Omega}\bigr)_y
=2\bigl[(v_{0z}-gt)\Omega_x-v_{0x}\Omega_z\bigr].
$$

用 $y(0)=\dot y(0)=0$ 积分得飞行中的侧向偏移

$$
\boxed{
y(t)=t^2(v_{0z}\Omega_x-v_{0x}\Omega_z)
-\frac{g\Omega_x}{3}t^3
}.
$$

其中 $\Omega_x$ 通过竖直速度产生侧向加速度，$\Omega_z$ 则通过水平速度产生侧向加速度。

落回地面的零阶时间 $t_0$ 由 $v_{0z}t_0-gt_0^2/2=0$ 的非零根给出，即 $t_0=2v_{0z}/g$。自转对飞行时间的一阶修正代入 $y(t)$ 后只产生二阶影响，因为 $\dot y$ 已是一阶量。代入 $t_0$ 并用 $gt_0=2v_{0z}$ 化简，得到

$$
\boxed{
y_{\mathrm f}
=\frac{4v_{0z}^2}{g^2}
\left(\frac{v_{0z}\Omega_x}{3}-v_{0x}\Omega_z\right)
}.
$$

英文材料的时间幂次和若干分量下标有误。叉积的 $y$ 分量确定了常数项中的 $v_{0x}\Omega_z$，而随时间线性变化的加速度项积分后给出 $-g\Omega_x t^3/3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the $xz$ -plane be such as to contain the velocity $\mathbf{v}_0$ . The initial altitude $h = 0$ . The lateral deviation is given by (2), Problem 1: $y = -\frac{1}{4} t^2 g \Omega_x + t^2 (\Omega_x v_{0z} - \Omega_s v_{0z})$ or, substituting the time of flight $t \approx 2v_{0z} / g$ , $y = 4v_{0z} t^2 (\frac{1}{4} v_{0z} \Omega_z - v_{0z} \Omega_z) / g^2$ .

[Source: Mechanics, §39, Problem 2, English PDF p. 156.]

---
