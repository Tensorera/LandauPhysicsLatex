## 题面

> [中文第 8 卷 · §124 · 第 1 题 · 原书 PDF 第 560 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch16-ex-s124-problems.tex) / [英文第 8 卷 · §124 · 第 1 题 · 原书 PDF 第 457 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch16-ex-s124-problems.tex)

求边长分别为 $L_x,L_y,L_z$ 的长方体晶体产生 X 射线衍射时，主极大周围衍射斑内的强度分布。

## 解答

### 解题思路

布拉格方向上，与选定倒格矢对应的各处散射同相。偏离这个方向后，振幅由晶体体积内新增的相位因子决定，而长方体的体积分可以沿三条边分开计算。

### 长方体的散射振幅

设 $\mathbf k$ 是入射波矢，$\mathbf b$ 是所考察的倒格矢，$\mathbf k'_0=\mathbf k+\mathbf b$ 是满足 $|\mathbf k'_0|=|\mathbf k|=k$ 的主极大波矢。对实际的出射波矢 $\mathbf k'$，令 $\boldsymbol{\varkappa}=\mathbf k'-\mathbf k'_0$。将电子数密度展开为 $\sum_{\mathbf G}n_{\mathbf G}e^{i\mathbf G\cdot\mathbf r}$，则在孤立的 $\mathbf b$ 衍射斑附近，运动学散射振幅的空间因子为

$$
n_{\mathbf b}F(\boldsymbol{\varkappa}),
\qquad
F(\boldsymbol{\varkappa})=\int_V e^{-i\boldsymbol{\varkappa}\cdot\mathbf r}\,dV.
$$

取晶体中心为原点，坐标轴平行于各边。每个方向上的积分均形如

$$
\int_{-L_j/2}^{L_j/2}e^{-i\varkappa_j x_j}\,dx_j
=\frac{2\sin(\varkappa_j L_j/2)}{\varkappa_j}
=L_j\,\operatorname{sinc}\!\left(\frac{\varkappa_j L_j}{2}\right),
\qquad j=x,y,z,
$$

其中 $\operatorname{sinc}u=\sin u/u$，且 $\operatorname{sinc}0=1$。因此，$F$ 等于三个一维积分的乘积。

### 出射方向上的强度分布

对非偏振入射 X 射线，求和出射偏振后，汤姆孙散射的偏振因子为 $(1+\cos^2\vartheta)/2$，$\vartheta$ 为入射和出射波矢的夹角。记 $r_e=e^2/(mc^2)$ 为高斯单位制下的经典电子半径，$d\Omega'$ 为出射立体角元。散射强度与微分截面成正比，截面为

$$
\boxed{
\frac{d\sigma}{d\Omega'}
=\frac{r_e^2}{2}(1+\cos^2\vartheta)|n_{\mathbf b}|^2
(L_xL_yL_z)^2
\prod_{j=x,y,z}
\operatorname{sinc}^2\!\left(\frac{\varkappa_jL_j}{2}\right)
}.
$$

若把三个 $\operatorname{sinc}$ 展开，系数 $32$ 来自 $(1/2)\times 2^6$。在主极大处，形状因子取晶体体积的平方，各 $\varkappa_j=0$ 处的表观分母都由极限消去。

实际角分布只取上述三维函数在弹性散射球面上的值。由 $|\mathbf k'_0+\boldsymbol{\varkappa}|^2=k^2$ 得

$$
2\mathbf k'_0\cdot\boldsymbol{\varkappa}+|\boldsymbol{\varkappa}|^2=0.
$$

在衍射斑的小角范围内保留一阶项，得到原解中的切平面条件 $\mathbf k'_0\cdot\boldsymbol{\varkappa}\simeq0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As above, we use the vector $x = k' - k'_{0}$ , and take the axes of coordinates parallel to the sides of the cuboid, with the origin at its centre.

The integral $\int \exp (-i\mathbf{x}\cdot \mathbf{r})\mathrm{d}V$ becomes a product of three integrals of the form

$$
\int_ {- \frac {1}{2} L} ^ {\frac {1}{2} L} \exp (- i \kappa x) \mathrm{d} x = \frac {2}{\kappa} \sin \frac {1}{2} \kappa L.
$$

Thus

$$
\mathrm{d} \sigma = 3 2 \left(\frac {e ^ {2}}{m c ^ {2}}\right) ^ {2} (1 + \cos^ {2} \vartheta) | n _ {\mathfrak {b}} | ^ {2} \frac {1}{\kappa_ {x} ^ {2} \kappa_ {y} ^ {2} \kappa_ {z} ^ {2}} \sin^ {2} \frac {1}{2} \kappa_ {x} L _ {x} \sin^ {2} \frac {1}{2} \kappa_ {y} L _ {y} \sin^ {2} \frac {1}{2} \kappa_ {z} L _ {z} \mathrm{d} o ^ {\prime}.
$$

The components of the vector $x$ are not independent, being related by the condition $x \cdot k_0' = 0$ .

---
