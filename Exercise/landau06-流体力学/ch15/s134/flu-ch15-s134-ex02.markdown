## 题面

> [中文第 6 卷 · §134 · 第 2 题 · 原书 PDF 第 584 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch15-ex-s134-problems.tex) / [英文第 6 卷 · §134 · 第 2 题 · 原书 PDF 第 522 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch15-ex-s134-problems.tex)

写出极端相对论介质的流体动力学方程。介质中的粒子数可以变化，其平衡值由热力学平衡条件决定。

## 解答

### 解题思路

粒子数由平衡条件确定，可以用熵密度和温度来表达热力学量。把能量动量守恒分别投影到四速度方向及其正交方向，就能得到熵守恒式和运动方程。

### 零化学势下的热力学关系

设 $e$、$p$、$\sigma$ 为静止系中的能量密度、压强和熵密度，$T$ 为温度，$w=e+p$。对题设中可自由改变、没有独立守恒荷约束的粒子数，平衡时相应的化学势为零。因此热力学欧拉关系和第一定律化为

$$
w=T\sigma,\qquad
\mathrm de=T\,\mathrm d\sigma,\qquad
\mathrm dw=T\,\mathrm d\sigma+\mathrm dp.
$$

另一方面，直接微分 $w=T\sigma$ 得 $\mathrm dw=T\,\mathrm d\sigma+\sigma\,\mathrm dT$，故

$$
\mathrm dp=\sigma\,\mathrm dT.
$$

焓密度微分中的熵项是 $T\,\mathrm d\sigma$，与 $\mathrm dw$ 同为微分量。

### 熵守恒和运动方程

取 $x^0=ct$，度规号差为 $(+,-,-,-)$，四速度满足 $u^ku_k=1$。理想流体的能量动量张量为 $T^{ik}=wu^iu^k-pg^{ik}$。由 $\partial_kT^{ik}=0$ 沿四速度投影，并用 $u_i\partial_k u^i=0$，得到

$$
u^k\partial_k e+w\,\partial_k u^k=0.
$$

代入 $\mathrm de=T\,\mathrm d\sigma$ 和 $w=T\sigma$，得到绝热方程

$$
\boxed{\partial_k(\sigma u^k)=0}.
$$

垂直于四速度的投影给出欧拉方程

$$
w u^k\partial_k u_i=\partial_i p-u_i u^k\partial_k p.
$$

用 $w=T\sigma$ 和 $\partial_i p=\sigma\,\partial_i T$ 代入，移项并合并乘积的导数，得到

$$
\boxed{
u^k\frac{\partial(Tu_i)}{\partial x^k}
=\frac{\partial T}{\partial x^i}
}.
$$

这两式与平衡状态方程联立使用。若取三维理想无质量气体模型，$e=3p$，于是 $T\,\mathrm dp/\mathrm dT=4p$，给出 $p\propto T^4$ 和 $\sigma\propto T^3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The condition of thermodynamic equilibrium which determines the number of particles in such a medium is that all the chemical potentials be zero. Then $e - T\sigma + p = 0$ , i.e. $w = T\sigma$ , and the thermodynamic expression for the differential of the heat function with a fixed (unit) volume and zero chemical potentials is $dw = T\sigma + dp$ ; these two formulae give $dp = \sigma dT$ . Equation (134.5) (in which we have not yet used the continuity equation) gives the adiabatic equation in the form (134.8). Equation (134.9) becomes

$$
u ^ {k} \partial (T u _ {i}) / \partial x ^ {k} = \partial T / \partial x ^ {i}.
$$

---
