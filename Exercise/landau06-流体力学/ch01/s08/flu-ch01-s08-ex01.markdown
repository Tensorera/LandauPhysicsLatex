## 题面

> [中文第 6 卷 · §8 · 第 1 题 · 原书 PDF 第 29 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s08-problems.tex) / [英文第 6 卷 · §8 · 第 1 题 · 原书 PDF 第 25 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s08-problems.tex)

证明，对于非等熵流中的任一流体微元，量

$$
\frac{\nabla s\cdot(\nabla\times\mathbf v)}{\rho}
$$

在微元运动过程中守恒，其中 $s$ 是单位质量的熵，$\mathbf v$ 是流速，$\rho$ 是密度。这一守恒律由 H. 埃特尔于 1942 年提出。

## 解答

### 解题思路

对欧拉方程取旋度，再沿熵梯度投影。压强和密度梯度产生的涡量源在这个投影中为零，剩下的压缩项可以用连续性方程消去。

### 对涡量方程沿熵梯度投影

记 $\boldsymbol\omega=\nabla\times\mathbf v$，$D/Dt=\partial_t+\mathbf v\cdot\nabla$。对光滑的理想流体运动，欧拉方程为 $D\mathbf v/Dt=-\nabla p/\rho$。用恒等式 $(\mathbf v\cdot\nabla)\mathbf v=\nabla(v^2/2)-\mathbf v\times\boldsymbol\omega$，取旋度得到

$$
\frac{\partial\boldsymbol\omega}{\partial t}
=\nabla\times(\mathbf v\times\boldsymbol\omega)
+\frac{\nabla\rho\times\nabla p}{\rho^2}.
$$

对由 $\rho$ 和 $s$ 决定热力学状态的流体，状态方程 $p=p(\rho,s)$ 给出

$$
\nabla p=
\left(\frac{\partial p}{\partial\rho}\right)_s\nabla\rho+
\left(\frac{\partial p}{\partial s}\right)_\rho\nabla s.
$$

所以 $\nabla s\cdot(\nabla\rho\times\nabla p)=0$。记 $Q=\boldsymbol\omega\cdot\nabla s$。利用 $\nabla\times\nabla s=0$ 和向量三重积公式，有

$$
\begin{aligned}
\nabla s\cdot\frac{\partial\boldsymbol\omega}{\partial t}
&=-\nabla\cdot\big[\nabla s\times(\mathbf v\times\boldsymbol\omega)\big]\\
&=-\nabla\cdot(\mathbf v Q)
  +\nabla\cdot\big[\boldsymbol\omega(\mathbf v\cdot\nabla s)\big].
\end{aligned}
$$

### 沿微元轨迹的守恒量

光滑的绝热运动满足 $Ds/Dt=0$。又因为 $\nabla\cdot\boldsymbol\omega=0$，上式最后一项等于

$$
\boldsymbol\omega\cdot\nabla(\mathbf v\cdot\nabla s)
=-\boldsymbol\omega\cdot\nabla\frac{\partial s}{\partial t}.
$$

将它移到左边，利用乘积求导得到

$$
\frac{\partial Q}{\partial t}+\nabla\cdot(\mathbf vQ)=0,
\qquad
\frac{DQ}{Dt}=-Q\,\nabla\cdot\mathbf v.
$$

连续性方程同样给出 $D\rho/Dt=-\rho\,\nabla\cdot\mathbf v$。因此 $Q$ 与 $\rho$ 随微元压缩或膨胀而同比例变化，

$$
\frac{D}{Dt}\left(\frac{Q}{\rho}\right)
=\frac{1}{\rho}\frac{DQ}{Dt}
-\frac{Q}{\rho^2}\frac{D\rho}{Dt}
=0.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When the flow is not isentropic, the right-hand side of Euler's equation (2.3) cannot be replaced by -grad w, and (2.11) becomes

$$
\partial \omega / \partial t = \operatorname{curl} (\mathbf {v} \times \omega) + (1 / \rho^ {2}) \operatorname{grad} \rho \times \operatorname{grad} p,
$$

where for brevity $\omega = \text{curl} v$ . We multiply scalarly by $\text{grad } s$ ; since $s = s(p, \rho)$ , $\text{grad } s$ is a linear function of $\text{grad } p$ and $\text{grad } \rho$ , and $\text{grad } s \cdot (\text{grad } \rho \times \text{grad } p) = 0$ . The expression on the right-hand side can then be transformed as follows:

$$
\begin{array}{r l} \operatorname{grad} s \cdot \partial \omega / \partial t & = \operatorname{grad} s \cdot \operatorname{curl} (\mathbf {v} \times \omega) \\ & = - \operatorname{div} [ \operatorname{grad} s \times (\mathbf {v} \times \omega) ] \\ & = - \operatorname{div} [ \mathbf {v} (\omega \cdot \operatorname{grad} s) ] + \operatorname{div} [ \omega (\mathbf {v} \cdot \operatorname{grad} s) ] \\ & = - (\omega \cdot \operatorname{grad} s) \operatorname{div} \mathbf {v} - \mathbf {v} \cdot \operatorname{grad} (\omega \cdot \operatorname{grad} s) + \omega \cdot \operatorname{grad} (\mathbf {v} \cdot \operatorname{grad} s). \end{array}
$$

From (2.6), $\mathbf{v} \cdot \mathbf{grad} s = -\partial s / \partial t$ , and therefore

$$
\frac {\partial}{\partial t} (\omega \cdot \operatorname{grad} s) + \mathbf {v} \cdot \operatorname{grad} (\omega \cdot \operatorname{grad} s) + (\omega \cdot \operatorname{grad} s) \operatorname{div} \mathbf {v} = 0.
$$

The first two terms can be combined as $\mathrm{d}(\omega \cdot \mathrm{grad}s) / \mathrm{d}t$ , where $\mathrm{d} / \mathrm{d}t = \partial / \partial t + \mathbf{v} \cdot \mathrm{grad}$ ; in the last term, we put from (1.3) $\rho \operatorname{div} \mathbf{v} = -\mathrm{d}\rho / \mathrm{d}t$ . The result is

$$
\frac {\mathrm{d}}{\mathrm{d} t} \left(\frac {\omega \cdot \operatorname{grad} s}{\rho}\right) = 0,
$$

which gives the required conservation law.

---
