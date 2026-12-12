## 题面

> [中文第 10 卷 · §15 · 第 3 题 · 原书 PDF 第 70 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex) / [英文第 10 卷 · §15 · 第 3 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex)

一个重量可忽略的薄平盘，两面分别保持在温度 $T_1$ 和 $T_2$，置于原先静止的高度稀薄气体中。求平盘的稳态运动速率和方向。采用小温差、小速度下的线性近似，忽略盘边缘的作用。记 $\delta$ 为法向阻力系数，$\gamma$ 为单位面积法向力对盘面温度的线性响应系数，两面采用相同的系数。

## 解答

### 解题思路

较热一侧逸出的分子带走更多法向动量，平盘因此受到推向冷面一侧的力。平盘开始运动后，两面的速度阻力相加，稳态时恰好抵消温差产生的推力。

### 平衡两面的法向力

设第 1 面的外法向为 $\boldsymbol n$，取盘速为 $V\boldsymbol n$，其中 $V$ 可带符号。设气体温度为 $T_{\rm g}$，压强为 $P$。两面各受指向盘内的分子撞击和反冲，单位面积上这两股力的大小在线性近似下为

$$
p_1=P+\gamma(T_1-T_{\rm g})+\delta V,
\qquad
p_2=P+\gamma(T_2-T_{\rm g})-\delta V.
$$

第 1 面的力沿 $-\boldsymbol n$，第 2 面的力沿 $+\boldsymbol n$。令盘面面积为 $S$，则沿 $\boldsymbol n$ 的合力为

$$
S(p_2-p_1)=S\left[\gamma(T_2-T_1)-2\delta V\right].
$$

合力为零给出 $V=\gamma(T_2-T_1)/(2\delta)$。当 $T_2>T_1$ 时，第 1 面朝前。一般地，平盘沿盘面法线朝较冷的一面运动，速率为

$$
\boxed{\frac{\gamma}{2\delta}|T_2-T_1|.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The speed V of the disc (in the direction perpendicular to its plane) is found from the condition that the total forces acting on the two sides of zero. It moves with the cooler side forwards at a speed given (when $T_{2} > T_{1}$ ) by

$$
V = \gamma (T _ {2} - T _ {1}) / 2 \delta .
$$

---
