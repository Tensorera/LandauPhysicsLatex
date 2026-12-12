## 题面

> [中文第 6 卷 · §83 · 第 1 题 · 原书 PDF 第 379 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch09-ex-s83-problems.tex) / [英文第 6 卷 · §83 · 第 1 题 · 原书 PDF 第 332 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch09-ex-s83-problems.tex)

在定常、无耗散的理想气体流动中，设比热容为常数。用马赫数 $M=v/c$ 表示沿一条流线的温度、压强和密度，其中 $v$ 为局部流速，$c$ 为局部声速。

## 解答

### 解题思路

沿流线守恒的是静焓与单位质量动能之和，所以可先用马赫数求静温与滞止温度之比。再用等熵状态关系，把温度比换成压强比和密度比。

### 温度与马赫数的关系

记 $T_0,p_0,\rho_0$ 为沿该流线将气体等熵减速到零时的滞止温度、滞止压强和滞止密度。定常无耗散气流的能量方程给出

$$
c_pT+\frac{v^2}{2}=c_pT_0,
$$

其中 $c_p$ 为单位质量的定压热容。设 $R_{\mathrm g}$ 为单位质量的气体常数，$\gamma=c_p/c_v$，则

$$
c^2=\gamma R_{\mathrm g}T=(\gamma-1)c_pT.
$$

将 $v^2=M^2c^2$ 代入能量方程，得到

$$
\boxed{\frac{T_0}{T}=1+\frac{\gamma-1}{2}M^2}.
$$

### 压强和密度与马赫数的关系

沿流线熵保持不变，因此 $p/\rho^\gamma=p_0/\rho_0^\gamma$。再用理想气体状态方程 $p=\rho R_{\mathrm g}T$，可得

$$
\frac{T_0}{T}
=\frac{p_0}{p}\frac{\rho}{\rho_0}
=\left(\frac{\rho_0}{\rho}\right)^{\gamma-1}.
$$

联立温度比和等熵关系，得到

$$
\boxed{
\frac{p_0}{p}
=\left(1+\frac{\gamma-1}{2}M^2\right)^{\gamma/(\gamma-1)},
\qquad
\frac{\rho_0}{\rho}
=\left(1+\frac{\gamma-1}{2}M^2\right)^{1/(\gamma-1)}
}.
$$

给定该流线的滞止参数，便可由三个比值求出局部的 $T,p,\rho$。在 $M=0$ 时，三个比值均为 $1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Using the formulae obtained above, we find

$$
\begin{array}{r} T _ {0} / T = 1 + \frac {1}{2} (\gamma - 1) \mathbf {M} ^ {2}, \qquad p _ {0} / p = [ 1 + \frac {1}{2} (\gamma - 1) \mathbf {M} ^ {2} ] ^ {\gamma / (\gamma - 1)}, \\ \rho_ {0} / \rho = [ 1 + \frac {1}{2} (\gamma - 1) \mathbf {M} ^ {2} ] ^ {1 / (\gamma - 1)}. \end{array}
$$

---
