## 题面

> [中文第 6 卷 · §17 · 第 3 题 · 原书 PDF 第 74 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex) / [英文第 6 卷 · §17 · 第 3 题 · 原书 PDF 第 66 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex)

求黏性不可压缩流体在等边三角形截面的直管中的流动。三角形的边长为 $a$。沿用前题的条件：管壁静止，流动定常且充分发展，长度为 $l$ 的管段两端压强差为 $\Delta p$。求轴向速度分布和流量。

## 解答

### 解题思路

轴向速度在三条边上都必须为零，可以用到三边的距离之积满足这一条件。再看这个乘积的横截面拉普拉斯算子是否为常量，以确定它能否平衡恒定的轴向压强梯度。

### 速度分布

取 $x$ 轴沿管轴指向低压端，$y,z$ 为横截面坐标。设轴向速度为 $v(y,z)$，动力黏度为 $\eta$。充分发展的单向流满足轴向动量方程和无滑移条件

$$
\Delta_\perp v=-\frac{\Delta p}{\eta l},
\qquad
\Delta_\perp=\frac{\partial^2}{\partial y^2}+\frac{\partial^2}{\partial z^2},
\qquad
v|_{\text{管壁}}=0.
$$

记截面内一点到三条边的距离为 $h_1,h_2,h_3$，三角形的高为 $H=\sqrt{3}a/2$。每个 $h_i$ 都是横截面坐标的线性函数加上常数，因此 $\Delta_\perp h_i=0$，而 $\nabla_\perp h_i=\boldsymbol n_i$ 是第 $i$ 条边的内单位法向量。任意两个内法向量的夹角为 $120^\circ$，点积为 $-1/2$。由乘积求导，

$$
\begin{aligned}
\Delta_\perp(h_1h_2h_3)
&=2\bigl(h_1\boldsymbol n_2\cdot\boldsymbol n_3
+h_2\boldsymbol n_3\cdot\boldsymbol n_1
+h_3\boldsymbol n_1\cdot\boldsymbol n_2\bigr)\\
&=-(h_1+h_2+h_3).
\end{aligned}
$$

把截面内该点与三个顶点相连，三个小三角形的面积之和为 $a(h_1+h_2+h_3)/2=aH/2$，所以 $h_1+h_2+h_3=H$。于是 $h_1h_2h_3$ 的拉普拉斯算子恰为 $-H$。在每条边上又恰有一个距离为零，因此速度为

$$
v=\frac{\Delta p}{\eta lH}h_1h_2h_3
=\frac{2\Delta p}{\sqrt{3}\,a\eta l}h_1h_2h_3.
$$

英文 OCR 把 $a\eta$ 也放入了根号。这里根号只覆盖 $3$，因为系数中的长度因子来自三角形的高 $H$。

### 流量

记截面面积为 $S=\sqrt{3}a^2/4$。令 $s=h_1/H$、$t=h_2/H$，则 $h_3/H=1-s-t$。这两个坐标把截面线性映射到 $0\le s\le 1$、$0\le t\le 1-s$ 的三角形，面积元为 $\mathrm dS=2S\,\mathrm ds\,\mathrm dt$。因此

$$
\begin{aligned}
\int_S h_1h_2h_3\,\mathrm dS
&=2SH^3\int_0^1\mathrm ds\int_0^{1-s}s\,t(1-s-t)\,\mathrm dt\\
&=\frac{2SH^3}{6}\int_0^1 s(1-s)^3\,\mathrm ds
=\frac{SH^3}{60}.
\end{aligned}
$$

设密度为 $\rho$，运动黏度为 $\nu=\eta/\rho$。本节用 $Q$ 表示质量流量，故

$$
Q=\rho\int_S v\,\mathrm dS
=\frac{\Delta p}{\nu l}\frac{SH^2}{60}
=\frac{\sqrt{3}\,a^4\Delta p}{320\,\nu l}.
$$

体积流量为 $Q/\rho$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The solution of equation (17.7) which vanishes on the bounding triangle is

$$
v = \frac {\Delta p}{l} \frac {2}{\sqrt {3 a \eta}} h _ {1} h _ {2} h _ {3},
$$

where $h_1, h_2, h_3$ are the lengths of the perpendiculars from a given point in the triangle to its three sides. For each of the expressions $\triangle h_1, \triangle h_2, \triangle h_3$ (where $\triangle = \partial^2 / \partial z^2 + \partial^2 / \partial y^2$ ) is zero; this is seen at once from the fact that each of the perpendiculars $h_1, h_2, h_3$ may be taken as the axis of $y$ or $z$ , and the result of applying the Laplacian to a coordinate is zero. We therefore have

$$
\triangle \left(h _ {1} h _ {2} h _ {3}\right) = 2 (h _ {1} \operatorname{grad} h _ {2} \cdot \operatorname{grad} h _ {3} + h _ {2} \operatorname{grad} h _ {3} \cdot \operatorname{grad} h _ {1} + h _ {3} \operatorname{grad} h _ {1} \cdot \operatorname{grad} h _ {2})
$$

But $\operatorname{grad} h_1 = \mathbf{n}_1$ , $\operatorname{grad} h_2 = \mathbf{n}_2$ , $\operatorname{grad} h_3 = \mathbf{n}_3$ , where $\mathbf{n}_1, \mathbf{n}_2, \mathbf{n}_3$ are unit vectors along the perpendiculars $h_1, h_2, h_3$ . Any two of $\mathbf{n}_1, \mathbf{n}_2, \mathbf{n}_3$ are at an angle $2\pi/3$ , so that $\operatorname{grad} h_1 \cdot \operatorname{grad} h_2 = \mathbf{n}_1 \cdot \mathbf{n}_2 = \cos(2\pi/3) = -\frac{1}{2}$ , and so on. We thus obtain the relation

$$
\triangle \left(h _ {1} h _ {2} h _ {3}\right) = - \left(h _ {1} + h _ {2} + h _ {3}\right) = - \frac {1}{2} \sqrt {3} a,
$$

and we see that equation (17.7) is satisfied. The discharge is

$$
Q = \frac {\sqrt {3} a ^ {4} \Delta p}{3 2 0 v l}.
$$

---
