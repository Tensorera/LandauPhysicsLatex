## 题面

> [中文第 7 卷 · §7 · 第 10 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 10 题 · 原书 PDF 第 34 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

在无体力的情况下，试用任意双调和矢量表示各向同性弹性体平衡方程的通解（B. G. 伽辽金，1930 年）。

## 解答

### 解题思路

位移平衡方程只含矢量拉普拉斯和散度的梯度。用这两个算符作用于同一个双调和矢量，再选取系数，使代入平衡方程后剩余的项相消。要说明所得表示是通解，还需从任意一个平衡位移反求势矢量。

### 求出势矢量的表示式

设 $\sigma$ 为泊松比，$\boldsymbol u$ 为位移，$\Delta$ 为逐分量作用的拉普拉斯算符。对均匀、各向同性的可压缩线弹性体，无体力时的平衡方程为

$$
(1-2\sigma)\Delta\boldsymbol u+\nabla(\nabla\cdot\boldsymbol u)=0.
$$

令 $\boldsymbol u=\Delta\boldsymbol f+A\nabla(\nabla\cdot\boldsymbol f)$，其中 $A$ 为常数。利用各偏导数可交换，有

$$
\begin{aligned}
\nabla\cdot\boldsymbol u
  &=(1+A)\nabla\cdot\Delta\boldsymbol f,\\
\Delta\boldsymbol u
  &=\Delta^2\boldsymbol f+A\nabla(\nabla\cdot\Delta\boldsymbol f).
\end{aligned}
$$

代入平衡方程得到

$$
(1-2\sigma)\Delta^2\boldsymbol f
+\bigl[1+2(1-\sigma)A\bigr]\nabla(\nabla\cdot\Delta\boldsymbol f)=0.
$$

第一项因 $\boldsymbol f$ 双调和而消失。取 $A=-1/[2(1-\sigma)]$，第二项也消失，所求表示式为

$$
\boxed{
\boldsymbol u
=\Delta\boldsymbol f-\frac{1}{2(1-\sigma)}\nabla(\nabla\cdot\boldsymbol f),
\qquad \Delta^2\boldsymbol f=0.
}
$$

### 验证任意平衡位移都可这样表示

给定任意平衡位移 $\boldsymbol u$，先局部逐分量解泊松方程 $\Delta\boldsymbol g=\boldsymbol u$，再选取标量 $\phi$ 满足

$$
\Delta\phi=-\frac{A}{1+A}\nabla\cdot\boldsymbol g.
$$

令 $\boldsymbol f=\boldsymbol g+\nabla\phi$。由于

$$
\Delta\boldsymbol f+A\nabla(\nabla\cdot\boldsymbol f)
=\boldsymbol u+\nabla\bigl[A\nabla\cdot\boldsymbol g+(1+A)\Delta\phi\bigr]
=\boldsymbol u,
$$

该势确实重现给定的位移。再利用 $A/(1+A)=-1/(1-2\sigma)$，可得

$$
\Delta^2\boldsymbol f
=\Delta\boldsymbol u-\frac{A}{1+A}\nabla(\nabla\cdot\boldsymbol u)
=\Delta\boldsymbol u+\frac{1}{1-2\sigma}\nabla(\nabla\cdot\boldsymbol u)=0.
$$

因此，这一表示给出了平衡方程的局部通解。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. It is natural to seek a solution of equation (7.4) in the form

$$
\mathbf {u} = \triangle \mathbf {f} + A \operatorname{grad} \operatorname{div} \mathbf {f}.
$$

Hence $\operatorname{div} \mathbf{u} = (1 + A) \operatorname{div} \triangle \mathbf{f}$ . Substituting in (7.4), we obtain

$$
(1 - 2 \sigma) \triangle \triangle \mathbf {f} + [ 2 (1 - \sigma) A + 1 ] \text {   grad   div   } \triangle \mathbf {f} = 0.
$$

From this we see that, if $\mathbf{f}$ is an arbitrary biharmonic vector $(\triangle \Delta \mathbf{f} = 0)$ , then

$$
\mathbf {u} = \triangle \mathbf {f} - \frac {1}{2 (1 - \sigma)} \operatorname{grad} \operatorname{div} \mathbf {f}.
$$

---
