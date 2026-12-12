## 题面

> [中文第 6 卷 · §93 · 第 2 题 · 原书 PDF 第 418 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch09-ex-s93-problems.tex) / [英文第 6 卷 · §93 · 第 2 题 · 原书 PDF 第 366 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch09-ex-s93-problems.tex)

用非线性代换将伯格斯方程 (93.7a)

$$
\frac{\partial u}{\partial t}+u\frac{\partial u}{\partial\zeta}
=\mu\frac{\partial^2u}{\partial\zeta^2},\qquad \mu>0,
$$

化为线性热传导方程。这里 $\zeta$ 是空间坐标，$u$ 是待求函数，$\mu$ 是常数扩散系数（E. 霍普夫，1950）。

## 解答

### 解题思路

把 $u\,\partial_\zeta u$ 写成 $\partial_\zeta(u^2/2)$，就可对空间积分一次，得到关于 $u$ 的势函数的方程。指数代换的系数要选得使势函数导数的平方恰好与扩散项合并为一个二阶导数。

### 势函数与指数代换

令 $u=\partial_\zeta F$，其中 $F(\zeta,t)$ 是势函数。伯格斯方程可写为

$$
\partial_\zeta\left(\partial_tF+\frac{1}{2}(\partial_\zeta F)^2
-\mu\partial_\zeta^2F\right)=0.
$$

因此括号内等于某个仅依赖于时间的函数 $g(t)$。令 $F=-2\mu\ln\varphi$，其中 $\varphi>0$。这给出所需的非线性代换

$$
\boxed{u=-2\mu\,\partial_\zeta\ln\varphi}.
$$

计算势函数方程中的空间导数项：

$$
\begin{aligned}
\frac{1}{2}(\partial_\zeta F)^2
&=2\mu^2\left(\frac{\partial_\zeta\varphi}{\varphi}\right)^2,\\
-\mu\partial_\zeta^2F
&=2\mu^2\left[
\frac{\partial_\zeta^2\varphi}{\varphi}
-\left(\frac{\partial_\zeta\varphi}{\varphi}\right)^2
\right].
\end{aligned}
$$

平方项恰好相消。再代入 $\partial_tF=-2\mu\,\partial_t\varphi/\varphi$，得到

$$
\partial_t\varphi-\mu\partial_\zeta^2\varphi
=f'(t)\varphi,\qquad f'(t)=-\frac{g(t)}{2\mu}.
$$

定义新函数 $\psi=e^{-f(t)}\varphi$，则

$$
\boxed{
\partial_t\psi=\mu\partial_\zeta^2\psi,\qquad
u=-2\mu\,\partial_\zeta\ln\psi
}.
$$

由于 $f$ 与空间无关，$u$ 保持相同。材料中的 $\varphi\to\varphi e^f$ 若指把旧函数写成 $\varphi=e^f\psi$ 后代入，便与这里的结果一致；直接把 $e^f\varphi$ 定义为新函数则会使右边的系数变为 $2f'(t)$。

### 从初始速度构造热方程的解

若 $u(\zeta,0)=u_0(\zeta)$，对 $u_0=-2\mu\,\partial_\zeta\ln\psi_0$ 积分可得

$$
\psi_0(\zeta)=C\exp\left[-\frac{1}{2\mu}
\int_{\zeta_*}^{\zeta}u_0(\eta)\,\mathrm d\eta\right],
\qquad C>0.
$$

基点 $\zeta_*$ 可以任取，改变它相当于乘上一个常数，求对数的空间导数时这个常数会消去。若空间为整条实轴，且初值使下列积分收敛，则 $t>0$ 时

$$
\psi(\zeta,t)=\frac{1}{\sqrt{4\pi\mu t}}
\int_{-\infty}^{\infty}\psi_0(\eta)
\exp\left[-\frac{(\zeta-\eta)^2}{4\mu t}\right]\mathrm d\eta.
$$

高斯核和 $\psi_0$ 都为正，故可用 $u=-2\mu\,\partial_\zeta\ln\psi$ 恢复伯格斯方程的解。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. By the substitution

$$
u (\zeta , t) = - 2 \mu \frac {\partial}{\partial \zeta} \log \phi (\zeta , t),\tag{1}
$$

equation (93.7a) is brought to the form

$$
2 \mu \frac {\partial}{\partial \zeta} \left[ \frac {1}{\phi} \left(- \frac {\partial \phi}{\partial t} + \mu \frac {\partial^ {2} \phi}{\partial \zeta^ {2}}\right) \right] = 0,
$$

whence

$$
\frac {\partial \phi}{\partial t} - \mu \frac {\partial^ {2} \phi}{\partial \zeta^ {2}} = \phi \frac {\mathrm{d} f (t)}{\mathrm{d} t},\tag{2}
$$

where $\mathrm{d}f / \mathrm{d}t$ is an arbitrary function of $t$ . By making the change $\phi \to \phi e^f$ (which does not affect the function $u(\zeta, t)$ sought), we convert this equation to the required form

$$
\partial \phi / \partial t = \mu \partial^ {2} \phi / \partial \zeta^ {2}.\tag{3}
$$

The solution with the initial condition $\phi (\zeta ,0) = \phi_0(\zeta)$ is given by (51.3):

$$
\phi (\zeta , t) = \frac {1}{2} \frac {1}{\sqrt {(\pi \mu t)}} \int_ {- \infty} ^ {\infty} \phi_ {0} \left(\zeta^ {\prime}\right) \exp \left[ - \left(\zeta - \zeta^ {\prime}\right) ^ {2} / 4 \mu t \right] d \zeta^ {\prime}.\tag{4}
$$

The initial function $\phi_0(\zeta)$ is related to the initial value of $u(\zeta, t)$ by

$$
\log \phi_ {0} (\xi) = - \frac {1}{2 \mu} \int_ {0} ^ {\zeta} u _ {0} (\zeta) d \zeta ,\tag{5}
$$

the lower limit of the integral being chosen arbitrarily.

---
