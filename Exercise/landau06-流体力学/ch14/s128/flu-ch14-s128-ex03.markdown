## 题面

> [中文第 6 卷 · §128 · 第 3 题 · 原书 PDF 第 560 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch14-ex-s128-problems.tex) / [英文第 6 卷 · §128 · 第 3 题 · 原书 PDF 第 501 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch14-ex-s128-problems.tex)

求平面火焰阵面前方气体中的温度分布。

## 解答

### 解题思路

在随火焰运动的参考系中，前方气体一边流向阵面，一边由阵面传来的热量预热。把这两种效应写成定常的一维对流–扩散方程，再用阵面温度和远处温度确定积分常数。

### 推导

取阵面为 $x=0$，$x>0$ 指向前方的未燃气体。气体以速度 $-v_1$ 流向阵面，其中 $v_1>0$。在阵面前方忽略反应放热，并把速度和热扩散率 $\chi$ 视为常数，则定常热传导方程为

$$
-v_1\frac{\mathrm dT}{\mathrm dx}
=\chi\frac{\mathrm d^2T}{\mathrm dx^2}.
$$

令 $S=\mathrm dT/\mathrm dx$，便有 $S'=-(v_1/\chi)S$。积分得到 $T(x)=C_1+C_2e^{-v_1x/\chi}$。记阵面温度为 $T_0$，远前方温度为 $T_\infty$，由 $T(0)=T_0$ 和 $T(x)\to T_\infty$ 得

$$
\boxed{T(x)=T_\infty+(T_0-T_\infty)e^{-v_1x/\chi}},\qquad x\ge 0.
$$

若以远处温度为零点，温度分布就是 $T=T_0e^{-v_1x/\chi}$，其中 $T_0$ 表示阵面相对于远处的温升。OCR 中指数分母的 $x$ 应为热扩散率 $\chi$。预热层的特征厚度为 $\chi/v_1$，具有长度量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In a system of coordinates moving with the front the temperature distribution is steady, and the gas moves with velocity $-v_{1}$ . The equation of thermal conduction,

$$
\mathbf {v} \cdot \operatorname{grad} T = - v _ {1} \mathrm{d} T / \mathrm{d} x = \chi \mathrm{d} ^ {2} T / \mathrm{d} x ^ {2},
$$

has the solution $T = T_{0}e^{-v_{1}x/x}$ , where $T_{0}$ is the temperature on the flame front, the temperature far from the front being taken as zero.

---
