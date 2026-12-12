## 题面

> [中文第 6 卷 · §39 · 第 1 题 · 原书 PDF 第 194 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch04-ex-s39-problems.tex) / [英文第 6 卷 · §39 · 第 1 题 · 原书 PDF 第 174 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch04-ex-s39-problems.tex)

求驻点（见 §10）附近的层流边界层厚度。

## 解答

### 解题思路

驻点附近的外缘速度 $U$ 虽然趋于零，但 $U/x$ 趋于有限的速度梯度。用这一梯度定出对流的时间尺度，与黏性扩散过边界层的时间尺度相比较。

### 驻点附近的量级平衡

令 $x$ 为沿壁面从驻点量起的距离，$y$ 为壁面法向坐标。对通常的线性驻点流，边界层外缘速度满足 $U(x)\simeq cx$，其中 $c>0$ 是外缘切向速度的梯度。设边界层厚度为 $\delta$，层内切向速度 $v_x$ 的量级为 $cx$。不可压缩连续性方程给出

$$
\frac{\partial v_y}{\partial y}=-\frac{\partial v_x}{\partial x}\sim c,
\qquad
|v_y|\sim c\delta.
$$

于是边界层切向动量方程中的对流项 $v_x\partial_xv_x$、$v_y\partial_yv_x$ 和外流给出的压强项 $U\,\mathrm dU/\mathrm dx$ 都具有 $c^2x$ 的量级。法向黏性扩散项的量级为

$$
\nu\frac{\partial^2 v_x}{\partial y^2}\sim \frac{\nu cx}{\delta^2}.
$$

在驻点邻域比较两类项，消去共同的 $x$ 因子，得到

$$
\delta\sim\sqrt{\frac{\nu}{c}}.
$$

其中 $\nu$ 为运动黏度，$c$ 的量纲为时间的倒数。这个厚度在趋近驻点时保持有限，数值系数取决于采用的厚度定义。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Near the stagnation point the fluid velocity (outside the boundary layer) is proportional to the distance x from that point, so that we can put U = cx. By estimating the magnitudes of the terms in the equations (39.5) and (39.6) we find $\delta \sim \sqrt{(v/c)}$ . Thus the thickness of the boundary layer near the stagnation point is finite.

---
