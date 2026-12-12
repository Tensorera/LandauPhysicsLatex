## 题面

> [中文第 8 卷 · §21 · 第 1 题 · 原书 PDF 第 133 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch03-ex-s21-problems.tex) / [英文第 8 卷 · §21 · 第 1 题 · 原书 PDF 第 102 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch03-ex-s21-problems.tex)

一组电极浸在导电介质中。第 $a$ 个电极保持在恒定电势 $\varphi_a$，由该电极流入介质的电流记为 $J_a$。介质的其余边界没有电流通过。求稳恒状态下介质在 $1\,\mathrm{s}$ 内放出的总焦耳热。

## 解答

### 解题思路

从单位体积的焦耳热功率 $\boldsymbol j\cdot\boldsymbol E$ 出发。稳恒电流满足 $\nabla\cdot\boldsymbol j=0$，因此可以把体积分转化为只含电极电势和电流的边界积分。

### 从体积耗散求电极功率

设 $V$ 为导电介质所占区域，$\boldsymbol n$ 为从介质指向外部的单位法向。用 $\boldsymbol E=-\nabla\varphi$ 和 $\nabla\cdot\boldsymbol j=0$，得到总焦耳热功率

$$
\begin{aligned}
P
&=\int_V\boldsymbol j\cdot\boldsymbol E\,\mathrm dV\\
&=-\int_V\nabla\cdot(\varphi\boldsymbol j)\,\mathrm dV\\
&=-\int_{\partial V}\varphi\,\boldsymbol j\cdot\boldsymbol n\,\mathrm dS.
\end{aligned}
$$

介质的其余边界上 $\boldsymbol j\cdot\boldsymbol n=0$。在第 $a$ 个电极与介质接触的表面 $S_a$ 上，$\varphi=\varphi_a$。由于 $\boldsymbol n$ 指向电极，流入介质的电流为 $J_a=-\int_{S_a}\boldsymbol j\cdot\boldsymbol n\,\mathrm dS$。因此

$$
\boxed{P=\sum_a\varphi_aJ_a},\qquad
\boxed{Q_{1\,\mathrm{s}}=(1\,\mathrm{s})\sum_a\varphi_aJ_a}.
$$

对整个介质应用电荷守恒得 $\sum_aJ_a=0$。所以所有电极电势同时加上一个常数，焦耳热功率保持相同。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required amount of heat $Q$ is given by the integral

$$
Q = \int \mathbf {j} \cdot \mathbf {E} d V = - \int \mathbf {j} \cdot \operatorname{grad} \phi d V = - \int \operatorname{div} (\phi \mathbf {j}) d V,
$$

taken over the volume of the medium. We transform this into a surface integral, using the fact that $j_{n} = 0$ at the outer boundary of the medium, while on the surfaces of the electrodes $\phi = \text{constant} \equiv \phi_{a}$ . The result is $Q = \Sigma \phi_{a} J_{a}$ .

---
