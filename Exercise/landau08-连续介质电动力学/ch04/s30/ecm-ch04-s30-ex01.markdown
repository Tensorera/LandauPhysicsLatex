## 题面

> [中文第 8 卷 · §30 · 第 1 题 · 原书 PDF 第 160 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s30-problems.tex) / [英文第 8 卷 · §30 · 第 1 题 · 原书 PDF 第 125 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s30-problems.tex)

本节习题 1–4 均假定处处 $\mu=1$。采用高斯单位制，求一根载有稳恒电流 $J$ 的闭合细导线在导线外产生的磁场标势。

## 解答

### 解题思路

从闭合电流的矢势出发，用斯托克斯公式把线积分化为跨接回路的曲面积分。在观察点避开积分曲面时，$1/R$ 满足拉普拉斯方程，因此对矢势取旋度后可以直接提出一个梯度。

### 将矢势改写为曲面积分

以 $C$ 表示电流回路，$\mathrm d\boldsymbol\ell'$ 沿电流方向。取以 $C$ 为边界的曲面 $S$，其有向面积元 $\mathrm d\boldsymbol S'$ 按右手定则与 $\mathrm d\boldsymbol\ell'$ 配向。设观察点为 $\boldsymbol r$，源点为 $\boldsymbol r'$，$\boldsymbol R=\boldsymbol r-\boldsymbol r'$，$R=|\boldsymbol R|$，$c$ 为光速。线电流的矢势为

$$
\boldsymbol A(\boldsymbol r)=\frac{J}{c}\oint_C\frac{\mathrm d\boldsymbol\ell'}{R}.
$$

将斯托克斯公式用于这个积分的各分量，并用 $\nabla'(1/R)=-\nabla(1/R)$，得到

$$
\boldsymbol A
=\frac{J}{c}\int_S\mathrm d\boldsymbol S'\times\nabla'\frac1R
=-\frac{J}{c}\int_S\mathrm d\boldsymbol S'\times\nabla\frac1R.
$$

这里 $\nabla$ 对观察点求导。若用观察点的梯度而将曲面积分写成正号，相应的面积元就应取与这里相反的方向。给定材料中的积分符号可按这一取向理解。

### 用有向立体角表示磁标势

当 $\boldsymbol r$ 在 $S$ 之外时，$\Delta(1/R)=0$。对于与观察坐标无关的面积元，有

$$
\nabla\times\left(\mathrm d\boldsymbol S'\times\nabla\frac1R\right)
=\mathrm d\boldsymbol S'\,\Delta\frac1R
-(\mathrm d\boldsymbol S'\cdot\nabla)\nabla\frac1R.
$$

代入 $\boldsymbol B=\nabla\times\boldsymbol A$，并利用混合偏导数可交换，得到

$$
\boldsymbol B=\frac{J}{c}\nabla\int_S\mathrm d\boldsymbol S'\cdot\nabla\frac1R.
$$

因此按 $\boldsymbol B=-\nabla\psi$ 定义磁标势，有

$$
\boxed{
\psi(\boldsymbol r)
=-\frac{J}{c}\int_S\mathrm d\boldsymbol S'\cdot\nabla\frac1R
=\frac{J}{c}\int_S\frac{\mathrm d\boldsymbol S'\cdot\boldsymbol R}{R^3}
=\frac{J}{c}\,\Omega_S(\boldsymbol r)}
$$

其中 $\Omega_S$ 是按上述面积元取向定义的有向立体角，$\psi$ 还可加任意常数。

选定 $S$ 就选定了标势的一个分支。观察点从曲面正侧穿向负侧时，穿越处附近的面积元贡献由 $2\pi$ 变为 $-2\pi$，所以这一分支的立体角跳变 $-4\pi$。沿与导线链接一次的闭路连续延拓磁标势，回到起点时势值相差 $4\pi J/c$，符号由绕行方向决定。这与高斯单位制下的安培环路定律 $\oint\boldsymbol B\cdot\mathrm d\boldsymbol\ell=\pm4\pi J/c$ 一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We transform the curvilinear integral into one over a surface bounded by the curve, obtaining

$$
\begin{array}{l} \mathbf {A} = \frac {J}{c} \oint \frac {\mathrm{d} \mathbf {1}}{R} = \frac {J}{c} \int \mathrm{d} \mathbf {f} \times \operatorname{grad} \frac {1}{R}, \\ \mathbf {B} = \operatorname{curl} \mathbf {A} = - \frac {J}{c} \int (\mathrm{d} \mathbf {f} \cdot \operatorname{grad}) \operatorname{grad} \frac {1}{R} \end{array}
$$

<!-- Source PDF p. 126 -->

(where we have used the fact that $\triangle (1 / R) = 0$ ). Since $\mathbf{B} = -\mathrm{grad}\psi$ , we have for the scalar potential

$$
\psi = \frac {J}{c} \int \mathrm{d} \mathbf {f} \cdot \operatorname{grad} \frac {1}{R} = - \frac {J}{c} \int \frac {\mathrm{d} \mathbf {f} \cdot \mathbf {R}}{R ^ {3}}.
$$

The integral is, geometrically, the solid angle $\Omega$ subtended by the closed contour at the point considered. The above-mentioned many-valuedness of the potential is seen from the fact that, as this point describes a closed path embracing the wire, the angle $\Omega$ changes suddenly from $2\pi$ to $-2\pi$ .

<!-- Source footnote, PDF p. 125 -->
‡ In Problems 1–4, μ = 1.

---
