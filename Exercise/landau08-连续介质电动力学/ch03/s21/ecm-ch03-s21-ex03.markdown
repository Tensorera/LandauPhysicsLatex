## 题面

> [中文第 8 卷 · §21 · 第 3 题 · 原书 PDF 第 134 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch03-ex-s21-problems.tex) / [英文第 8 卷 · §21 · 第 3 题 · 原书 PDF 第 103 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch03-ex-s21-problems.tex)

证明导电介质中的稳恒电流分布使能量耗散率达到极小。比较满足电荷守恒 $\nabla\cdot\boldsymbol j=0$ 且具有同样边界通流条件的电流分布。若边界由等势电极和绝缘部分组成，可固定各电极的总电流，并令绝缘边界上的法向电流为零。

## 解答

### 解题思路

把任意允许的电流写成实际电流加上一个无散度的改变量，再展开焦耳功率。用实际电场的电势表示把一次项化成边界积分，剩下的二次项为非负量。

### 比较实际电流和任意允许的电流

设介质各处的标量电导率为 $\sigma(\boldsymbol r)>0$，实际电流为 $\boldsymbol j_*$。稳恒欧姆定律给出 $\boldsymbol j_*/\sigma=-\nabla\varphi$。电流为 $\boldsymbol j$ 时的耗散泛函是

$$
P[\boldsymbol j]=\int_V\frac{|\boldsymbol j|^2}{\sigma}\,\mathrm dV.
$$

这里的平方来自 $\boldsymbol j\cdot\boldsymbol E=|\boldsymbol j|^2/\sigma$，英文 OCR 中的 $j^3$ 应为 $j^2$。令 $\boldsymbol j=\boldsymbol j_*+\delta\boldsymbol j$，则 $\nabla\cdot\delta\boldsymbol j=0$，并有

$$
P[\boldsymbol j]-P[\boldsymbol j_*]
=2\int_V\frac{\boldsymbol j_*}{\sigma}\cdot\delta\boldsymbol j\,\mathrm dV
+\int_V\frac{|\delta\boldsymbol j|^2}{\sigma}\,\mathrm dV.
$$

对一次项分部积分，得

$$
\int_V\frac{\boldsymbol j_*}{\sigma}\cdot\delta\boldsymbol j\,\mathrm dV
=-\int_{\partial V}\varphi\,\delta\boldsymbol j\cdot\boldsymbol n\,\mathrm dS
+\int_V\varphi\,\nabla\cdot\delta\boldsymbol j\,\mathrm dV.
$$

体积项由电荷守恒消去。若边界法向电流逐点给定，边界项也为零。若给定的是各等势电极的总电流，则在每个电极上提出常数 $\varphi_a$ 后，剩下的是该电极净电流的改变量，仍为零。绝缘边界没有贡献。故

$$
\boxed{
P[\boldsymbol j]-P[\boldsymbol j_*]
=\int_V\frac{|\delta\boldsymbol j|^2}{\sigma}\,\mathrm dV\ge 0}.
$$

等号要求 $\delta\boldsymbol j$ 几乎处处为零，所以实际电流在上述约束下是唯一的极小分布。边界通流条件是这个极值命题的一部分。若仅施加无散度约束并允许各电极的电流自由改变，零电流便使该泛函为零。

## 原始解答

> 英文版未辨出独立解答标记，保留该题原段。 公式和符号可对照上方原页链接核查。

<!-- Source: Vol 8 - Landau, Lifshitz - Electrodynamics Of Continuous Media (2ed, 1984).pdf | §21, problem 3 | PDF p. 103 -->

PROBLEM 3. Show that the current distribution in a conductor is such that the energy dissipated is a minimum.

<!-- Source PDF p. 104 -->

SOLUTION The minimum concerned is that of the integral $\int \mathbf{j} \cdot \mathbf{E} \, dV = \int (j^3 / \sigma) \, dV$ , with the subsidiary condition $\operatorname{div} \mathbf{j} = 0$ (conservation of charge). Varying with respect to $\mathbf{j}$ the integral $\int [(j^3 / \sigma) - 2\phi \operatorname{div} \mathbf{j}] \, dV$ , where $2\phi$ is an undetermined Lagrange multiplier, and equating the result to zero, we obtain the equation $\mathbf{j} = -\sigma \operatorname{grad} \phi$ or $\operatorname{curl} (\mathbf{j} / \sigma) = 0$ , which is the same as (21.2) and (21.3).

---
