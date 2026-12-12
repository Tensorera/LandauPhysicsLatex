## 题面

> [中文第 7 卷 · §27 · 第 2 题 · 原书 PDF 第 142 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s27-problems.tex) / [英文第 7 卷 · §27 · 第 2 题 · 原书 PDF 第 139 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s27-problems.tex)

求各向同性介质中直线螺型位错周围的形变。取位错线为 $z$ 轴，位错线切向 $\boldsymbol\tau$ 指向 $z$ 轴负方向，伯格斯矢量为 $\mathbf b=b\,\mathbf e_z$。按此约定，沿从 $+z$ 一侧观察的逆时针方向绕线一周，位移增量为 $\mathbf b$。

## 解答

### 解题思路

螺型位错的伯格斯矢量沿位错线，因此可用沿 $z$ 轴的位移描述它。这个位移在方位角增加 $2\pi$ 时必须增加 $b$，由此可确定其角度依赖，再用梯度求剪应变、应力和能量。

### 位移、应变与应力

在没有外加变形的均匀介质中，直线位错产生的场沿 $z$ 方向平移不变。取柱坐标 $(r,\varphi,z)$，其中 $\varphi$ 从 $x$ 轴朝 $y$ 轴增加，并令 $\mathbf u=u_z(r,\varphi)\mathbf e_z$。此时 $\nabla\cdot\mathbf u=\partial_z u_z=0$，且 $\boldsymbol\tau\times\mathbf b=0$，所以上一题的平衡方程在芯部以外化为

$$
\frac1r\partial_r(r\partial_r u_z)+\frac1{r^2}\partial_\varphi^2 u_z=0.
$$

方位角 $\varphi$ 在每个局部分支上满足这个方程。由 $u_z(r,\varphi+2\pi)-u_z(r,\varphi)=b$ 得

$$
\boxed{u_z=\frac{b}{2\pi}\,\varphi.}
$$

沿方位方向的实际距离增量为 $r\,\mathrm d\varphi$，故在柱坐标的正交单位基底中，只有以下剪切分量及其对称分量非零：

$$
\boxed{
\varepsilon_{z\varphi}=\varepsilon_{\varphi z}
=\frac1{2r}\partial_\varphi u_z=\frac{b}{4\pi r},
\qquad
\sigma_{z\varphi}=\sigma_{\varphi z}
=2\mu\varepsilon_{z\varphi}=\frac{\mu b}{2\pi r}.
}
$$

应变的迹为零，所以形变是纯剪切。

### 单位长度的弹性自由能

能量密度为 $\tfrac12\sigma_{ik}\varepsilon_{ik}$。两个对称的剪切分量各贡献一次，故能量密度等于 $\sigma_{z\varphi}\varepsilon_{z\varphi}$。设芯部截断半径为 $r_c$，外截断半径为 $R$。对垂直于位错线的截面积分，得到单位长度的弹性自由能

$$
F_{\mathrm{el}}
=\int_{r_c}^{R}2\pi r\,
\frac{\mu b^2}{8\pi^2r^2}\,\mathrm dr
=\boxed{\frac{\mu b^2}{4\pi}\ln\frac{R}{r_c}}.
$$

积分在 $r\to0$ 和 $r\to\infty$ 时都对数发散。内截断 $r_c$ 取原子尺度，量级为 $|b|$，因为到了芯部，应变已很大，宏观线弹性近似失效。若位错长度 $L$ 是限制直线位错场的外部尺度，则 $R\sim L$，从而得到对数精度下的单位长度能量 $\mu b^2\ln(L/|b|)/(4\pi)$。在有限试样中，边界也可能先限制该场，此时 $R$ 由相应的几何尺度决定。

芯部截面积的量级为 $b^2$，以 $\mu$ 估计芯部能量密度的量级，得到芯部能量每单位长度约为 $\mu b^2$。只有在对数因子很大时，芯能相对于外部弹性能才可作为小量。实际的对数因子通常有限，芯部可以占总能量的可观部分。这些对截断尺度和芯能的数量级估计也适用于其他类型的位错。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take cylindrical polar co-ordinates $z, r, \phi$ , with the $z$ -axis along the dislocation line; the Burgers vector is $b_x = b_y = 0$ , $b_z = b$ . It is evident from symmetry that the displacement $\mathbf{u}$ is parallel to the $z$ -axis and is independent of the co-ordinate $z$ . The equation of equilibrium (3), Problem 1, reduces to $\triangle u_z = 0$ . The solution which satisfies the condition (27.1) is $\dagger u_z = b\phi/2\pi$ . The only non-zero components of the tensors $u_{ik}$ and $\sigma_{ik}$ are $u_{z\phi} = b/4\pi r$ , $\sigma_{z\phi} = \mu b/2\pi r$ , and the deformation is therefore a pure shear.

The free energy of the dislocation (per unit length) is given by the integral

$$
F = \frac {1}{2} \int 2 u _ {z \phi} \sigma_ {z \phi} \mathrm{d} V
$$

$$
= \frac {\mu b ^ {2}}{4 \pi} \int \frac {\mathrm{d} r}{r},
$$

which diverges logarithmically at both limits. As the lower limit we must take the order of magnitude of the interatomic distances ( $\sim b$ ), at which the deformation is large and the macroscopic theory is inapplicable. The upper limit is determined by a dimension of the order of the length L of the dislocation. Then $F = (\mu b^{2}/4\pi) \log(L/b)$ . The energy of the deformation in the “core” of the dislocation near its axis (in a region of cross-sectional area $\sim b^{2}$ ) can be estimated as $\sim \mu b^{2}$ . When $\log(L/b) \gg 1$ this energy is small in comparison with that of the elastic deformation field.‡

† In all the problems on straight dislocations we take the vector $\tau$ in the negative z-direction.

$\ddagger$ These estimates are general ones and are valid in order of magnitude for any dislocation (and not only for a screw dislocation).

It should be noted that in practice the values of $\log(L/b)$ are usually not very large, and the energy of the “core” is therefore a considerable fraction of the total energy of the dislocation.

---
