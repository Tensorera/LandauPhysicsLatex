## 题面

> [中文第 6 卷 · §57 · 第 2 题 · 原书 PDF 第 267 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s57-problems.tex) / [英文第 6 卷 · §57 · 第 2 题 · 原书 PDF 第 238 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s57-problems.tex)

对方程（57.12）所确定的瑞利数 $Ra$ 本征值问题，表述相应的变分原理。

## 解答

### 解题思路

浮力方程中温度项带有 $Ra$，而温度方程中速度项的系数为 $1$。把温度扰动乘以 $\sqrt{Ra}$，两个耦合项便有相同的系数，可由同一个速度与温度的乘积积分变分得到。

### 对称方程与积分恒等式

设 $\boldsymbol v$ 为无量纲速度扰动，$v_z=\boldsymbol v\cdot\boldsymbol e_z$，$\boldsymbol e_z$ 竖直向上。记 $w$ 为压力扰动，$\tau$ 为原温度扰动，并令 $\lambda=\sqrt{Ra}$、$\widetilde\tau=\lambda\tau$。无量纲临界方程可写为

$$
-\Delta\boldsymbol v+\nabla w
=\lambda\widetilde\tau\,\boldsymbol e_z,
\qquad
-\Delta\widetilde\tau=\lambda v_z,
\qquad
\nabla\cdot\boldsymbol v=0.
$$

试探场须满足本征值问题的边界条件。以下分部积分使用刚性壁面上的无滑移条件，以及定温壁面上 $\widetilde\tau=0$ 或绝热壁面上 $\partial_n\widetilde\tau=0$。若所有壁面均绝热，可固定温度扰动的加性常量。

将动量方程与 $\boldsymbol v$ 作内积并积分，压力项由不可压缩条件和壁面条件消去。将温度方程乘 $\widetilde\tau$ 并积分，也得到一个平方积分。定义

$$
N=\int v_z\widetilde\tau\,\mathrm dV,
$$

这两个等式为

$$
\int |\nabla\times\boldsymbol v|^2\,\mathrm dV
=\lambda N,
\qquad
\int |\nabla\widetilde\tau|^2\,\mathrm dV
=\lambda N.
$$

第一式用到了无滑移且不可压缩时 $\int|\nabla\boldsymbol v|^2\,\mathrm dV=\int|\nabla\times\boldsymbol v|^2\,\mathrm dV$。第二式给出非平凡正本征模的 $N>0$，并确定了换算因子

$$
N=Ra^{-1/2}\int|\nabla\widetilde\tau|^2\,\mathrm dV.
$$

中文材料在这一处的 $Ra$ 指数应为 $-1/2$。

### 变分表述

定义

$$
J=\frac12\int
\bigl(|\nabla\times\boldsymbol v|^2
+|\nabla\widetilde\tau|^2\bigr)\,\mathrm dV.
$$

在满足边界条件的试探场中，对 $J$ 求驻值，附加约束为 $\nabla\cdot\boldsymbol v=0$ 和 $N=1$。对归一化约束引入乘子 $\lambda$，对不可压缩约束引入乘子 $w$，则驻值条件为

$$
\delta\left(
J-\lambda(N-1)-\int w\,\nabla\cdot\boldsymbol v\,\mathrm dV
\right)=0.
$$

分别变分 $\boldsymbol v$、$\widetilde\tau$ 和 $w$，并分部积分，即恢复上面的三个对称方程。两个积分恒等式又给出 $J=\lambda N$，所以

$$
\boxed{
\sqrt{Ra_{\min}}
=\min_{\substack{\nabla\cdot\boldsymbol v=0\\N=1}}J
=\min_{\substack{\nabla\cdot\boldsymbol v=0\\N>0}}\frac{J}{N}.
}
$$

两种写法等价，因为同时缩放速度和温度时，$J$ 与 $N$ 按同一个平方因子变化。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We put the equations in a more symmetrical form by replacing $\tau$ by a new function $\tilde{\tau} = \tau \sqrt{\mathcal{R}}$ , again changing the unit of temperature measurement. Then

$$
\sqrt {\mathcal {R} \tilde {\tau} \mathbf {n}} = \operatorname{grad} w - \triangle \mathbf {v}, \quad \sqrt {\mathcal {R}} v _ {z} = - \triangle \tilde {\tau} ^ {n}, \quad \operatorname{div} \mathbf {v} = 0.
$$

Proceeding as in the derivation of (57.7), we find $\sqrt{\mathcal{R}} = J / N$ , where

$$
J = \frac {1}{2} \int [ (\mathbf {c u r l v}) ^ {2} + (\mathbf {g r a d} \tilde {\tau}) ^ {2} ] \mathrm{d} V, \quad N = \int v _ {z} \tilde {\tau} \mathrm{d} V;
$$

N is positive, as is easily seen by converting it to $\mathcal{R}^{-\frac{1}{2}}\int(\text{grad}\bar{\tau})^{2}\mathrm{d}V$ . The variational principle is formulated as requiring an extremum of J under the constraints div v=0 and N=1. The minimum of J determines the smallest eigenvalue of $\sqrt{R}$ .

---
