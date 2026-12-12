## 题面

> [中文第 6 卷 · §77 · 第 1 题 · 原书 PDF 第 350 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s77-problems.tex) / [英文第 6 卷 · §77 · 第 1 题 · 原书 PDF 第 308 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s77-problems.tex)

声音从横截面积为 $S_1$ 的管道传入横截面积为 $S_2$ 的管道。求透射因子，即透射波能流与入射波能流之比。两管内为同一种流体，按只传播纵向平面波的一维近似处理。本节习题以 $p$ 表示声压扰动，即前面所用的 $p'$。

## 解答

### 解题思路

在接头处匹配声压与体积流量。反射波的传播方向与入射波相反，因此它对声压和轴向速度的贡献在匹配式中有不同的相对符号。

### 接头条件与能流之比

取接头为 $x=0$，$x$ 正向由管 1 指向管 2。设流体的平衡密度和声速为 $\rho,c$，$k=\omega/c$。略去公共时间因子 $\mathrm e^{-\mathrm i\omega t}$，入射、反射和透射波的声压分别为 $a_1\mathrm e^{\mathrm i kx}$、$b_1\mathrm e^{-\mathrm i kx}$ 和 $a_2\mathrm e^{\mathrm i kx}$。两个传播方向分别满足 $v=p/(\rho c)$ 和 $v=-p/(\rho c)$。因此接头的声压连续和体积流量 $Sv$ 连续给出
$$
a_1+b_1=a_2,\qquad
S_1(a_1-b_1)=S_2a_2.
$$
用第一式消去 $b_1$，第二式变为 $2S_1a_1=(S_1+S_2)a_2$，所以
$$
\frac{a_2}{a_1}=\frac{2S_1}{S_1+S_2}.
$$
右行平面波的平均功率为 $S|a|^2/(2\rho c)$，从而
$$
D=\frac{S_2|a_2|^2}{S_1|a_1|^2}
=\frac{4S_1S_2}{(S_1+S_2)^2}
=1-\left(\frac{S_2-S_1}{S_2+S_1}\right)^2.
$$
最后一项中的平方是反射功率分数。两管等截面时 $D=1$，接头不产生反射。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the first tube we have two waves, the incident wave $p_1 = a_1 e^{i(kx - \omega t)}$ and reflected wave $p_1' = a_1' e^{-i(kx + \omega t)}$ . In the second tube we have the transmitted wave $p_2 = a_2 e^{i(kx - \omega t)}$ . At the point where the tubes join ( $x = 0$ ), the pressures must be equal, and so must the volumes $S_t$ of gas passing from one tube to the other per unit time. These conditions give $a_1 + a_1' = a_2$ , $S_1(a_1 - a_1') = S_2a_2$ , whence $a_2 = 2a_1S_1 / (S_1 + S_2)$ . The ratio $D$ of the energy flux in the transmitted wave to that in the incident wave is

$$
\begin{array}{r l} D & = S _ {2} | \overline {{v _ {2} | ^ {2}}} / S _ {1} | \overline {{v _ {1} | ^ {2}}} \\ & = \frac {4 S _ {1} S _ {2}}{(S _ {1} + S _ {2}) ^ {2}} = 1 - \left(\frac {S _ {2} - S _ {1}}{S _ {2} + S _ {1}}\right) ^ {2}. \end{array}
$$

---
