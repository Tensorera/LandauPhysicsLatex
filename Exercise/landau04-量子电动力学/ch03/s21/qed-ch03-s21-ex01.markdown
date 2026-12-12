## 题面

> [中文第 4 卷 · §21 · 第 1 题 · 原书 PDF 第 99 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s21-problems.tex) / [英文第 4 卷 · §21 · 第 1 题 · 原书 PDF 第 93 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s21-problems.tex)

求狄拉克波函数在无限小洛伦兹推动和无限小空间转动下的变换公式，并写出统一的四维形式。采用自然单位 $c=\hbar=1$。

## 解答

### 解题思路

把坐标变换写成一个反对称的无穷小参数张量。要求变换后的波函数仍满足同形式的狄拉克方程，就能确定作用在旋量上的矩阵，再分别取出推动和转动的分量。

### 从狄拉克方程的协变性求生成元

取 $g=\operatorname{diag}(1,-1,-1,-1)$，记 $\{\gamma^\mu,\gamma^\nu\}=2g^{\mu\nu}I$。采用被动变换的约定

$$
x'^\mu=\bigl(\delta^\mu{}_\nu+\delta\varepsilon^\mu{}_\nu\bigr)x^\nu,
\qquad
\delta\varepsilon^{\mu\nu}=-\delta\varepsilon^{\nu\mu},
\qquad
\psi'(x')=(I+G)\psi(x).
$$

狄拉克方程 $(\mathrm i\gamma^\mu\partial_\mu-m)\psi=0$ 的协变性要求

$$
(I-G)\gamma^\rho(I+G)
=\gamma^\rho+\delta\varepsilon^\rho{}_\nu\gamma^\nu
$$

成立到一阶。定义 $\sigma^{\mu\nu}=\tfrac12[\gamma^\mu,\gamma^\nu]$。由 Clifford 反对易关系，

$$
[\gamma^\rho,\sigma^{\mu\nu}]
=2(g^{\rho\mu}\gamma^\nu-g^{\rho\nu}\gamma^\mu).
$$

因此取 $G=\tfrac14\sigma^{\mu\nu}\delta\varepsilon_{\mu\nu}$，与 $\gamma^\rho$ 作对易便恰好给出所需的 $\delta\varepsilon^\rho{}_\nu\gamma^\nu$。在通常的旋量表示约定下，

$$
\boxed{
\psi'(x')=
\left(I+\frac14\sigma^{\mu\nu}\delta\varepsilon_{\mu\nu}\right)\psi(x).
}
$$

### 推动与转动

令 $\epsilon^{123}=1$，取 $\delta\varepsilon^{0i}=\delta V^i$、$\delta\varepsilon^{ij}=-\epsilon^{ijk}\delta\theta^k$。这样坐标系沿 $\delta\mathbf V$ 推动时，$t'=t-\delta\mathbf V\cdot\mathbf x$；坐标轴转过 $\delta\boldsymbol\theta$ 时，$\mathbf x'=\mathbf x-\delta\boldsymbol\theta\times\mathbf x$。定义

$$
\alpha^i=\gamma^0\gamma^i,\qquad
\sigma^{0i}=\alpha^i,\qquad
\sigma^{ij}=-\mathrm i\epsilon^{ijk}\Sigma^k.
$$

降低 $0i$ 两个指标会引入一个负号，降低 $ij$ 两个指标则保持原符号。求和中每个独立的反对称指标对出现两次，所以

$$
\sigma^{\mu\nu}\delta\varepsilon_{\mu\nu}
=-2\boldsymbol\alpha\cdot\delta\mathbf V
+2\mathrm i\boldsymbol\Sigma\cdot\delta\boldsymbol\theta.
$$

于是纯推动与纯转动分别给出

$$
\boxed{
\begin{aligned}
\psi'(x')&=\left(I-\tfrac12\boldsymbol\alpha\cdot\delta\mathbf V\right)\psi(x),\\
\psi'(x')&=\left(I+\tfrac{\mathrm i}{2}\boldsymbol\Sigma\cdot
\delta\boldsymbol\theta\right)\psi(x).
\end{aligned}}
$$

纯转动的自旋生成元为 $\boldsymbol\Sigma/2$，相应矩阵到一阶是幺正的。在本书所用的两分量旋量排列 $\psi=(\xi,\eta)^{\mathsf T}$ 中，$\boldsymbol\alpha=\operatorname{diag}(\boldsymbol\sigma,-\boldsymbol\sigma)$，因此推动分别给 $\xi$ 和 $\eta$ 乘上 $I-\boldsymbol\sigma\cdot\delta\mathbf V/2$ 和 $I+\boldsymbol\sigma\cdot\delta\mathbf V/2$。更换表象时，$\psi$ 和各生成矩阵须一起变换。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the spinor representation of $\psi$ , an infinitesimal Lorentz transformation gives

$$
\xi^ {\prime} = (1 - \frac {1}{2} \boldsymbol {\sigma} \cdot \delta \mathbf {V}) \xi , \quad \eta^ {\prime} = (1 + \frac {1}{2} \boldsymbol {\sigma} \cdot \delta \mathbf {V}) \eta ;
$$

see (18.8), (18.8a), (18.10). These formulae may be combined as

$$
\psi^ {\prime} = (1 - \frac {1}{2} \boldsymbol {\alpha} \cdot \delta \mathbf {V}) \psi .\tag{1}
$$

Similarly, the transformation under an infinitesimal rotation is

$$
\psi^ {\prime} = (1 + \frac {1}{2} i \boldsymbol {\Sigma} \cdot \delta \boldsymbol {\theta}) \psi .\tag{2}
$$

In this form the results are valid for any representation of $\psi$ if $\alpha$ and $\Sigma$ are matrices in that representation.

It is easily verified that the matrices $\alpha$ and $\Sigma$ are the components of an antisymmetric “matrix 4-tensor”,

$$
\sigma^ {\mu \nu} = \frac {1}{2} (\gamma^ {\mu} \gamma^ {\nu} - \gamma^ {\nu} \gamma^ {\mu}) = (\alpha , i \Sigma);
$$

the components are arranged as shown in (19.15). Using also the infinitesimal antisymmetric tensor $\delta \varepsilon^{\mu \nu} = (\delta \mathbf{V},\delta \pmb {\theta})$ , we have

$$
\sigma^ {\mu \nu} \delta \varepsilon_ {\mu \nu} = 2 i \boldsymbol {\Sigma} \cdot \delta \boldsymbol {\theta} - 2 \boldsymbol {\alpha} \cdot \delta \mathbf {V},
$$

and formulae (1) and (2) above may be combined as

$$
\psi^ {\prime} = (1 + \frac {1}{4} \sigma^ {\mu \nu} \delta \varepsilon_ {\mu \nu}) \psi .\tag{3}
$$

---
