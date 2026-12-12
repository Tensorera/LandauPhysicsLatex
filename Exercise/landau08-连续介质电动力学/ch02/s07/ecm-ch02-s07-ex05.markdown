## 题面

> [中文第 8 卷 · §7 · 第 5 题 · 原书 PDF 第 69 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s07-problems.tex) / [英文第 8 卷 · §7 · 第 5 题 · 原书 PDF 第 53 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s07-problems.tex)

在任意非均匀介电体中，点电荷 $e$ 放在 $\mathbf r_A$ 处时，在 $\mathbf r_B$ 处产生的电势为 $\varphi_A(\mathbf r_B)$。证明把相同的电荷放在 $\mathbf r_B$ 处时，它在 $\mathbf r_A$ 处产生的电势满足 $\varphi_B(\mathbf r_A)=\varphi_A(\mathbf r_B)$。

## 解答

### 解题思路

要从场方程中取出 $\varphi_B(\mathbf r_A)$，可以用 $\varphi_B$ 乘以含有点源 $\delta(\mathbf r-\mathbf r_A)$ 的方程，再对空间积分。交换 $A$、$B$ 做同样的事，两式相减后，场的梯度项恰好合并成一个可用边界条件处理的通量。

### 场方程与边界通量

取高斯单位制，记介电常量为 $\varepsilon(\mathbf r)$。由 $\mathbf E=-\nabla\varphi$、$\mathbf D=\varepsilon\mathbf E$ 和 $\nabla\cdot\mathbf D=4\pi\rho_{\mathrm f}$，两次放置点电荷时分别有

$$
\nabla\cdot(\varepsilon\nabla\varphi_A)
=-4\pi e\,\delta(\mathbf r-\mathbf r_A),\qquad
\nabla\cdot(\varepsilon\nabla\varphi_B)
=-4\pi e\,\delta(\mathbf r-\mathbf r_B).
$$

第一式乘 $\varphi_B$，第二式乘 $\varphi_A$，然后相减。用乘积法则，两边产生的交叉项 $\varepsilon\nabla\varphi_A\cdot\nabla\varphi_B$ 相消，得到

$$
\nabla\cdot\bigl[\varepsilon(\varphi_B\nabla\varphi_A
-\varphi_A\nabla\varphi_B)\bigr]
=-4\pi e\,\varphi_B\,\delta(\mathbf r-\mathbf r_A)
+4\pi e\,\varphi_A\,\delta(\mathbf r-\mathbf r_B).
$$

对包含 $A$、$B$ 两点的区域 $\Omega$ 积分，散度定理和 $\delta$ 函数的取值性质给出

$$
\oint_{\partial\Omega}\varepsilon
\left(\varphi_B\frac{\partial\varphi_A}{\partial n}
-\varphi_A\frac{\partial\varphi_B}{\partial n}\right)dS
=4\pi e\bigl[\varphi_A(\mathbf r_B)-\varphi_B(\mathbf r_A)\bigr],
$$

其中 $\partial/\partial n$ 表示沿外法线的导数。若介质内部有分界面，分区积分时两侧的法线相反，而电势和无自由面电荷处的 $\varepsilon\,\partial\varphi/\partial n$ 沿同一方向连续，所以内部界面项相消。

两次比较采用同一介质和同一齐次边界条件。对通常的全空间点源问题，电势以无穷远为零，并取使无穷远通量消失的衰减条件。例如，远处均匀时，电势按 $1/r$ 衰减，法向导数按 $1/r^2$ 衰减，球面上的积分随半径增大而趋于零。有固定电势的导体边界时，取点电荷引起的电势增量，两组增量在该边界上均为零。于是

$$
\boxed{\varphi_A(\mathbf r_B)=\varphi_B(\mathbf r_A).}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The potentials $\phi_A(\mathbf{r})$ and $\phi_B(\mathbf{r})$ satisfy the equations

$$
\operatorname{div} \left(\varepsilon \operatorname{grad} \phi_ {A}\right) = - 4 \pi e \delta (\mathbf {r} - \mathbf {r} _ {A}), \quad \operatorname{div} \left(\varepsilon \operatorname{grad} \phi_ {B}\right) = - 4 \pi e \delta (\mathbf {r} - \mathbf {r} _ {B}).
$$

Multiplying the first by $\phi_B$ and the second by $\phi_A$ and subtracting, we have

$$
\operatorname{div} (\phi_ {B} \varepsilon \mathbf {g r a d} \phi_ {A}) - \operatorname{div} (\phi_ {A} \varepsilon \mathbf {g r a d} \phi_ {B}) = - 4 \pi e \delta (\mathbf {r} - \mathbf {r} _ {A}) \phi_ {B} (\mathbf {r}) + 4 \pi e \delta (\mathbf {r} - \mathbf {r} _ {B}) \phi_ {A} (\mathbf {r}).
$$

Integration of this equation over all space gives the required relation:

$$
\phi_ {A} (\mathbf {r} _ {B}) = \phi_ {B} (\mathbf {r} _ {A}).
$$

---
