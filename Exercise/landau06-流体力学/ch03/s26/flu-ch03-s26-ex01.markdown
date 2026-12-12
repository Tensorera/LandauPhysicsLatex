## 题面

> [中文第 6 卷 · §26 · 第 1 题 · 原书 PDF 第 125 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch03-ex-s26-problems.tex) / [英文第 6 卷 · §26 · 第 1 题 · 原书 PDF 第 110 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch03-ex-s26-problems.tex)

对不可压缩黏性流体的定常基本流，推导基本流与叠加在其上的扰动流之间的能量平衡方程。扰动的振幅任意。采用无量纲变量，扰动在固壁上满足齐次无滑移条件，或在无穷远充分衰减，使积分能量通量消失。

## 解答

### 解题思路

先从总流的方程中减去定常基本流的方程，保留扰动自平流项。再用扰动速度点乘所得方程，把各项写成能量交换、黏性耗散和穿过边界的通量。

### 有限振幅扰动的局部能量方程

把总速度和压强分解为 $\boldsymbol v=\boldsymbol v_0+\boldsymbol v_1$、$p=p_0+p_1$，下标 $0$ 和 $1$ 分别表示基本流和扰动。$\mathrm{Re}$ 为雷诺数，$\nabla\cdot\boldsymbol v_0=\nabla\cdot\boldsymbol v_1=0$。总流与基本流具有相同的外力和边界驱动。两组无量纲动量方程相减，得到

$$
\begin{aligned}
\partial_t\boldsymbol v_1
+(\boldsymbol v_0\cdot\nabla)\boldsymbol v_1
+(\boldsymbol v_1\cdot\nabla)\boldsymbol v_0
+(\boldsymbol v_1\cdot\nabla)\boldsymbol v_1
=-\nabla p_1+\mathrm{Re}^{-1}\nabla^2\boldsymbol v_1 .
\end{aligned}
$$

令 $e_1=|\boldsymbol v_1|^2/2$。用 $\boldsymbol v_1$ 点乘上式后，基本流平流和扰动自平流分别给出 $\boldsymbol v_0\cdot\nabla e_1$ 和 $\boldsymbol v_1\cdot\nabla e_1$，两者由不可压缩条件都可写成散度。压强功也可写成散度，因为 $-\boldsymbol v_1\cdot\nabla p_1=-\nabla\cdot(p_1\boldsymbol v_1)$。对黏性项使用乘积法则，

$$
v_{1i}\partial_k\partial_k v_{1i}
=\partial_k(v_{1i}\partial_k v_{1i})-(\partial_k v_{1i})^2,
$$

其中 $\partial_k=\partial/\partial x_k$，重复空间指标求和。于是

$$
\partial_t e_1
=-v_{1i}v_{1k}\partial_k v_{0i}
-\mathrm{Re}^{-1}(\partial_k v_{1i})^2
+\partial_k\left[
-e_1(v_{0k}+v_{1k})-p_1v_{1k}
+\mathrm{Re}^{-1}v_{1i}\partial_k v_{1i}
\right].
$$

### 积分能量平衡和稳定性条件

在整个流动区域 $\mathcal V$ 积分，散度项化为边界通量。固壁上 $\boldsymbol v_1=0$ 已足以使该通量消失。对无界域则要求远处通量趋零。得到

$$
\boxed{\frac{\mathrm d E_1}{\mathrm dt}=T-\frac{D}{\mathrm{Re}}},
$$

$$
E_1=\int_{\mathcal V}\frac{|\boldsymbol v_1|^2}{2}\,\mathrm dV,
\qquad
T=-\int_{\mathcal V}v_{1i}v_{1k}\partial_k v_{0i}\,\mathrm dV,
\qquad
D=\int_{\mathcal V}\sum_{i,k}(\partial_k v_{1i})^2\,\mathrm dV.
$$

$T>0$ 时基本流向扰动传递能量，$T<0$ 时扰动向基本流返还能量。黏性损失率为 $D/\mathrm{Re}$，其中 $D\ge0$，在上述边界条件下非常量扰动有 $D>0$。扰动自平流只通过通量改变能量在区域内的分布，因此任意有限振幅下的积分平衡都没有额外的非线性源项。

若要据此估计稳定范围，只需考虑能从基本流获得能量的扰动。对满足边界条件和不可压缩条件的扰动定义

$$
\mathrm{Re}_E=\inf_{T>0}\frac{D}{T}.
$$

对 $T\le0$ 的非零扰动，能量直接下降。对 $T>0$ 的扰动，$\mathrm{Re}<\mathrm{Re}_E$ 给出 $T<D/\mathrm{Re}$，能量也下降。$T$ 和 $D$ 同为二次齐次泛函，故此条件与扰动振幅无关。原式把下确界写成极小值，并以二次齐次性说明其存在。齐次性只允许固定一个振幅归一化，极小值能否取到还取决于区域和边界条件。例如在有界区域中，若基本流速度梯度有界且扰动满足庞加莱不等式，就有 $T\le C D$，从而得到正的能量稳定下界。在同一条件下，$\mathrm{Re}<\mathrm{Re}_E$ 还给出扰动能量的指数衰减。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Substituting (26.2) in (26.1), but not omitting the term of the second order in $v_{1}$ , we have

$$
\partial \mathbf {v} _ {1} / \partial t + (\mathbf {v} _ {0} \cdot \mathbf {g r a d}) \mathbf {v} _ {1} + (\mathbf {v} _ {1} \cdot \mathbf {g r a d}) \mathbf {v} _ {0} + (\mathbf {v} _ {1} \cdot \mathbf {g r a d}) \mathbf {v} _ {1} = - \mathbf {g r a d} p _ {1} + (1 / R) \triangle \mathbf {v} _ {1};\tag{1}
$$

<!-- Source PDF p. 111 -->

all quantities are assumed to be brought to dimensionless form, as described in §19. Taking the scalar product of this equation with $\mathbf{v}_1$ and using the equations $\operatorname{div} \mathbf{v}_0 = 0$ , $\operatorname{div} \mathbf{v}_1 = 0$ , we obtain

$$
\frac {\partial}{\partial t} \left(\frac {1}{2} v _ {1} ^ {2}\right) = - v _ {1 i} v _ {1 k} \frac {\partial v _ {0 i}}{\partial x _ {k}} - \frac {1}{R} \frac {\partial v _ {1 i}}{\partial x _ {k}} \frac {\partial v _ {1 i}}{\partial x _ {k}} + \frac {\partial}{\partial x _ {k}} \left\{- \frac {1}{2} v _ {1} ^ {2} \left(v _ {0 k} + v _ {1 k}\right) - p _ {1} v _ {1 k} + \frac {1}{R} v _ {1 i} \frac {\partial v _ {1 i}}{\partial x _ {k}} \right\}.
$$

The last term on the right gives zero on integration over the whole region of the flow, since $v_{0} = v_{1} = 0$ on the boundary surfaces of the region or at infinity. This gives as the required relation

$$
\dot {E} _ {1} = T - D / \mathbf {R},\tag{2}
$$

$$
E _ {1} = \int \frac {1}{2} v _ {1} ^ {2} \mathrm{d} V, \quad T = - \int v _ {1 i} v _ {1 k} \frac {\partial v _ {0 i}}{\partial x _ {k}} \mathrm{d} V, \quad D = \int \left(\frac {\partial v _ {1 i}}{\partial x _ {k}}\right) ^ {2} \mathrm{d} V.\tag{3}
$$

The functional T represents the energy exchange between the unperturbed flow and the perturbation, and may have either sign. The functional D is the dissipative energy loss, and D > 0 always. Note that the term in (1) nonlinear in $v_{1}$ does not contribute to the relation (2).

The relation (2) provides a lower limit of $R_{\alpha}$ (O. Reynolds 1894; W. M'F. Orr 1907): the derivative $dE_{1}/dt$ must be negative, i.e. the perturbation decreases with time, if $R < R_{E}$ , where

$$
\mathbf {R} _ {E} = \min (D / T),\tag{4}
$$

the minimum of the functional being taken with respect to functions $v_{1}(r)$ which satisfy the boundary conditions and the equation div $v_{1}=0$ . The existence of a finite minimum arises mathematically from the fact that T and D are both second-order homogeneous functionals. This proves the existence of a lower limit of R for metastability, below which the unperturbed flow is stable with respect to any perturbations. The “energy estimate” given by (4) is, however, much too low in the majority of cases.

---
