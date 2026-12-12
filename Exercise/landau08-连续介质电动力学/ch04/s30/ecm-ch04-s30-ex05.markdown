## 题面

> [中文第 8 卷 · §30 · 第 5 题 · 原书 PDF 第 163 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s30-problems.tex) / [英文第 8 卷 · §30 · 第 5 题 · 原书 PDF 第 127 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s30-problems.tex)

求线电流在磁各向异性介质中产生的磁场。（A. S. 维格林，1954 年。）

## 解答

### 解题思路

在磁导率张量为常量的介质中，构造一个辅助矢量势，使 $\boldsymbol\nabla\cdot\boldsymbol B=0$ 自动成立。安培方程随后化为各向异性的泊松方程，通过线性坐标变换即可求出它的格林函数。

### 建立辅助矢量势的方程

取均匀、无限延伸的线性介质，磁导率张量 $\boldsymbol\mu$ 为常量、对称且正定，线电流为所给的自由电流。这些条件使下述常系数格林函数及其无穷远边界条件适用。用高斯单位制，本构关系和静磁场方程为

$$
B_i=\mu_{ik}H_k,\qquad
\partial_i B_i=0,\qquad
(\boldsymbol\nabla\times\boldsymbol H)_i=\frac{4\pi}{c}j_i.
$$

这里 $\partial_i=\partial/\partial x_i$，重复指标求和。引入辅助势 $\boldsymbol C$，令

$$
H_i=\epsilon_{ikl}\mu_{km}\partial_m C_l,
\qquad
\partial_l C_l=0,
$$

其中 $\epsilon_{ikl}$ 为列维–奇维塔符号。由于 $\mu_{pi}\partial_p$ 与 $\mu_{km}\partial_m$ 的乘积对 $i,k$ 对称，和反对称的 $\epsilon_{ikl}$ 缩并后为零，因此 $\partial_p B_p=0$ 自动成立。

取 $\boldsymbol H$ 的旋度，并用 $\epsilon_{ikl}\epsilon_{lmn}=\delta_{im}\delta_{kn}-\delta_{in}\delta_{km}$，得到

$$
\begin{aligned}
(\boldsymbol\nabla\times\boldsymbol H)_i
&=\epsilon_{ikl}\epsilon_{lmn}\mu_{mp}\partial_k\partial_p C_n\\
&=\mu_{ip}\partial_p(\partial_k C_k)
-\mu_{kp}\partial_k\partial_p C_i
=\frac{4\pi}{c}j_i.
\end{aligned}
$$

由散度条件，第一项为零。于是每个分量都满足

$$
\mu_{kp}\partial_k\partial_p C_i=-\frac{4\pi}{c}j_i.
$$

### 求格林函数并写出线电流的磁场

令 $\boldsymbol R=\boldsymbol x-\boldsymbol x'$ 从源点指向观察点，并作变换 $\boldsymbol u=\boldsymbol\mu^{-1/2}\boldsymbol R$。算符 $\mu_{kp}\partial_k\partial_p$ 在 $\boldsymbol u$ 坐标中化为普通拉普拉斯算符。记 $D_\mu=\det\boldsymbol\mu$，则 $\delta^{(3)}(\boldsymbol R)=\delta^{(3)}(\boldsymbol u)/\sqrt{D_\mu}$。利用 $\nabla_{\boldsymbol u}^2(1/|\boldsymbol u|)=-4\pi\delta^{(3)}(\boldsymbol u)$，得到

$$
G(\boldsymbol R)=\frac{1}{\sqrt{D_\mu}\sqrt{\boldsymbol R\cdot\boldsymbol\mu^{-1}\boldsymbol R}},
\qquad
\mu_{kp}\partial_k\partial_pG=-4\pi\delta^{(3)}(\boldsymbol R).
$$

因此 $\boldsymbol C=c^{-1}\int G(\boldsymbol R)\boldsymbol j(\boldsymbol x')\,\mathrm dV'$。对它取散度，把作用在观察点的导数换成作用在源点的负导数，再分部积分，体积分正比于 $\boldsymbol\nabla'\cdot\boldsymbol j=0$，局域电流的边界项也为零。这就验证了所得的 $\boldsymbol C$ 满足所用的散度条件。

对沿闭合细线流动的恒定电流 $J$，可将 $\boldsymbol j\,\mathrm dV'$ 换成 $J\,\mathrm d\boldsymbol l'$，其中 $\mathrm d\boldsymbol l'$ 沿电流方向。于是

$$
\boldsymbol C(\boldsymbol x)
=\frac{J}{c\sqrt{D_\mu}}
\oint\frac{\mathrm d\boldsymbol l'}{\sqrt{\boldsymbol R\cdot\boldsymbol\mu^{-1}\boldsymbol R}}.
$$

根号内是整个二次型，其中 $\boldsymbol\mu^{-1}$ 是磁导率张量的矩阵逆。令 $Q=\boldsymbol R\cdot\boldsymbol\mu^{-1}\boldsymbol R$，则 $\mu_{km}\partial_m Q^{-1/2}=-R_k/Q^{3/2}$。代回辅助势的定义，得到所求磁场

$$
\boldsymbol H(\boldsymbol x)
=\frac{J}{c\sqrt{D_\mu}}\oint
\frac{\mathrm d\boldsymbol l'\times\boldsymbol R}
{\bigl(\boldsymbol R\cdot\boldsymbol\mu^{-1}\boldsymbol R\bigr)^{3/2}},
\qquad
\boldsymbol B=\boldsymbol\mu\,\boldsymbol H.
$$

在各向同性极限 $\boldsymbol\mu=\mu\boldsymbol I$ 中，$\sqrt{D_\mu}=\mu^{3/2}$，二次型为 $R^2/\mu$，两处的 $\mu$ 因子抵消，$\boldsymbol H$ 恢复通常的毕奥–萨伐尔积分。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the anisotropic medium surrounding the conductor we have

$$
\mathrm{div} \mathbf {B} = \mu_ {i k} \partial H _ {k} / \partial x _ {i} = 0,\tag{1}
$$

where $\mu_{\mathrm{a}}$ is the magnetic permeability tensor of the medium. Instead of introducing the vector potential by B = curl A, we use another vector C defined by

$$
H _ {i} = e _ {i k i} \mu_ {k m} \partial C _ {l} / \partial x _ {m},\tag{2}
$$

where $e_{\mathrm{M}}$ is the antisymmetrical unit tensor. Then equation (1) is again satisfied identically. We can also impose on the vector $\mathbf{C}$ thus defined the condition

$$
\operatorname{div} \mathbb {C} \equiv \partial C _ {l} / \partial x _ {l} = 0.\tag{3}
$$

Substituting (2) in curl $\mathbf{H} = 4\pi \mathrm{j} / c$ , we obtain $e_{ikl}\partial H_l / \partial x_k = -\mu_{kp}\partial^2 C_l / \partial x_k\partial x_p = 4\pi j_l / c$ (using the condition (3) and the fact that $e_{ikl}e_{lmn} = \delta_{lm}\delta_{kn} - \delta_{in}\delta_{km}$ ). The equation thus obtained for $\mathbf{C}$ is the same in form as that for the electric field potential resulting from charges in an anisotropic medium (§13, Problem 2). The solution is

$$
\mathbf {C} = \frac {1}{c} \int \frac {\mathbf {j} \mathrm{d} V}{\sqrt {(| \mu | \mu^ {- 1} {} _ {i k} R _ {i} R _ {k})}},
$$

where $|\mu|$ is the determinant of the tensor $\mu_{\mathrm{ik}}$ , and $\mathbf{R}$ the radius vector from the point considered to $\mathrm{d}V$ . For a linear current we have

$$
\mathbf {C} = \frac {J}{c \sqrt {| \mu |}} \oint \frac {\mathrm{d} \mathbf {l}}{\sqrt {(\mu^ {- 1} {} _ {i k} R _ {i} R _ {k})}}.
$$

---
