## 题面

> [中文第 6 卷 · §50 · 第 2 题 · 原书 PDF 第 235 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s50-problems.tex) / [英文第 6 卷 · §50 · 第 2 题 · 原书 PDF 第 211 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s50-problems.tex)

静止流体中原先维持着恒定的温度梯度 $\boldsymbol A$。在流体中浸入一个半径为 $R$ 的球体，远处仍维持给定的温度梯度。求球内和球外流体中的定常温度分布。

## 解答

### 解题思路

远处给定的线性温度场在球面上按 $\cos\theta$ 变化，因此应寻找具有同一角向依赖的球内和球外调和解。用球面上的温度连续和法向热流连续确定两个待定系数。

### 构造调和温度场并匹配球面条件

以球心为原点，记 $\boldsymbol r$ 为位置矢量，$r=|\boldsymbol r|$，$\theta$ 为 $\boldsymbol r$ 与 $\boldsymbol A$ 的夹角。下标 $1$ 表示球体，下标 $2$ 表示流体，两者的常热导率分别为 $\varkappa_1$、$\varkappa_2$。两区域内均无热源，且流体静止，所以各自满足 $\Delta T_i=0$。设球面热接触良好，在 $r=R$ 处有

$$
T_1=T_2,\qquad
\varkappa_1\partial_rT_1=\varkappa_2\partial_rT_2.
$$

对角向因子 $\cos\theta$，拉普拉斯方程给出的两种径向依赖为 $r$ 和 $r^{-2}$。前者对应 $\boldsymbol A\cdot\boldsymbol r$，后者对应 $\boldsymbol A\cdot\boldsymbol r/r^3$。球内解在球心有限，球外解在远处恢复给定的均匀梯度，因此可写成

$$
T_1=T_*+c_1\boldsymbol A\cdot\boldsymbol r,\qquad
T_2=T_*+\left(1+c_2\frac{R^3}{r^3}\right)\boldsymbol A\cdot\boldsymbol r.
$$

$T_*$ 是共同的温度基准，仅给定梯度时可任取。球面匹配条件的系数与角度无关，各阶球谐函数独立。对于未受远场驱动的阶数 $j\geq1$，内外径向解分别与 $r^j$ 和 $r^{-j-1}$ 成正比。若它们在球面有共同振幅 $U_j$，导数匹配要求 $\varkappa_1 j U_j=-\varkappa_2(j+1)U_j$，故这些阶的振幅为零。对于常数阶，球内径向导数为零，热流连续排除了球外的 $1/r$ 项。

温度连续给出 $c_1=1+c_2$。利用 $\boldsymbol A\cdot\boldsymbol r=|\boldsymbol A|r\cos\theta$，内外径向导数在球面上的系数分别为 $c_1$ 和 $1-2c_2$，故

$$
\varkappa_1c_1=\varkappa_2(1-2c_2),\qquad
c_1=\frac{3\varkappa_2}{\varkappa_1+2\varkappa_2},\qquad
c_2=\frac{\varkappa_2-\varkappa_1}{\varkappa_1+2\varkappa_2}.
$$

所求分布为

$$
\boxed{
\begin{aligned}
T_1&=T_*+\frac{3\varkappa_2}{\varkappa_1+2\varkappa_2}\,
\boldsymbol A\cdot\boldsymbol r,\qquad r\le R,\\
T_2&=T_*+\left[1+\frac{\varkappa_2-\varkappa_1}{\varkappa_1+2\varkappa_2}
\left(\frac Rr\right)^3\right]\boldsymbol A\cdot\boldsymbol r,\qquad r\ge R.
\end{aligned}
}
$$

英文材料的球内末式在系数后多出一个减号。该系数应当乘以 $\boldsymbol A\cdot\boldsymbol r$，这既由球面匹配决定，也保证两种热导率相等时，内外都恢复同一个均匀温度梯度。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The temperature distribution satisfies the equation $\triangle T = 0$ in all space, with the boundary conditions

$$
T _ {1} = T _ {2}, \quad \kappa_ {1} \partial T _ {1} / \partial r = \kappa_ {2} \partial T _ {2} / \partial r
$$

for $r = R$ (where $R$ is the radius of the sphere; quantities with the suffixes 1 and 2 refer to the sphere and the fluid respectively), and $\mathbf{grad}T = \mathbf{A}$ at infinity, where $\mathbf{A}$ is the given temperature gradient. By the symmetry of the problem, $\mathbf{A}$ is the only vector which can determine the required solution. Such solutions of Laplace's equation are constant $\times \mathbf{A} \cdot \mathbf{r}$ and constant $\times \mathbf{A} \cdot \mathbf{grad}(1/r)$ . Noticing also that the solution must remain finite at the centre of the sphere, we seek the temperatures $T_{1}$ and $T_{2}$ in the forms

$$
T _ {1} = c _ {1} \mathbf {A} \cdot \mathbf {r}, \quad T _ {2} = c _ {2} \mathbf {A} \cdot \mathbf {r} / r ^ {3} + \mathbf {A} \cdot \mathbf {r}.
$$

The constants $c_{1}$ and $c_{2}$ are determined from the conditions for r = R, the result being

$$
T _ {1} = \frac {3 \kappa_ {2}}{\kappa_ {1} + 2 \kappa_ {2}} - \mathbf {A} \cdot \mathbf {r}, \quad T _ {2} = \left[ 1 + \frac {\kappa_ {2} - \kappa_ {1}}{\kappa_ {1} + 2 \kappa_ {2}} \left(\frac {R}{r}\right) ^ {3} \right] \mathbf {A} \cdot \mathbf {r}.
$$

---
