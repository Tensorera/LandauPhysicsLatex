## 题面

> [中文第 8 卷 · §71 · 第 1 题 · 原书 PDF 第 321 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch08-ex-s71-problems.tex) / [英文第 8 卷 · §71 · 第 1 题 · 原书 PDF 第 258 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch08-ex-s71-problems.tex)

求旋转间断在黏性和有限电导率的作用下随时间展宽的规律。采用高斯单位制。

## 解答

### 解题思路

在随间断移动的参考系中，把横向流速和按速度单位表示的横向磁场取和与差。和变量承载两侧的跳跃，差变量则以非零速度通过过渡层。求出和变量在长波极限下的扩散系数，就能确定层宽。

### 一维过渡层的方程

取 $x$ 沿间断面的法向，采用一维不可压缩近似，密度 $\rho$、运动黏度 $\nu$ 和电导率 $\sigma$ 均为常数。记

$$
\boldsymbol u=\frac{\boldsymbol H}{\sqrt{4\pi\rho}},
\qquad
D_{\rm m}=\frac{c^2}{4\pi\sigma}.
$$

下标 $t$ 表示切向分量，$D_{\rm m}$ 是磁扩散率。由 $\nabla\cdot\boldsymbol v=\nabla\cdot\boldsymbol H=0$，$v_x$ 和 $u_x$ 沿 $x$ 不变。取 $v_x=u_x\ne0$ 的旋转间断分支，并用共同的切向参考系，使两侧远处均有 $\boldsymbol v_t=\boldsymbol u_t$。另一分支可通过将 $\boldsymbol u$ 反号化为这一情形。

在所选参考系中，感应方程和切向动量方程为

$$
\begin{aligned}
\partial_t\boldsymbol u_t+u_x\partial_x\boldsymbol u_t
&=u_x\partial_x\boldsymbol v_t+D_{\rm m}\partial_x^2\boldsymbol u_t,\\
\partial_t\boldsymbol v_t+u_x\partial_x\boldsymbol v_t
&=u_x\partial_x\boldsymbol u_t+\nu\partial_x^2\boldsymbol v_t.
\end{aligned}
$$

令 $\boldsymbol S=\boldsymbol v_t+\boldsymbol u_t$、$\boldsymbol T=\boldsymbol v_t-\boldsymbol u_t$，并记 $D=(\nu+D_{\rm m})/2$、$\Delta D=(\nu-D_{\rm m})/2$。两式相加和相减，得到

$$
\begin{aligned}
\partial_t\boldsymbol S
&=D\partial_x^2\boldsymbol S+\Delta D\,\partial_x^2\boldsymbol T,\\
\partial_t\boldsymbol T+2u_x\partial_x\boldsymbol T
&=D\partial_x^2\boldsymbol T+\Delta D\,\partial_x^2\boldsymbol S.
\end{aligned}
$$

### 长时间的扩散展宽

过渡层两侧的 $\boldsymbol T$ 都为零。为判断它在层内的作用，取时间和空间因子为 $\mathrm e^{\lambda t+\mathrm ikx}$。承载间断的慢模满足

$$
(\lambda+2\mathrm ik u_x+Dk^2)\boldsymbol T
=-\Delta D\,k^2\boldsymbol S.
$$

随着波数 $k$ 趋于零，这个分支的 $\lambda$ 为 $O(k^2)$，而左侧系数的首项是 $2\mathrm ik u_x$，因此 $\boldsymbol T$ 相对于 $\boldsymbol S$ 小一个 $k$ 的阶次。代回和变量的方程，得到 $\lambda=-Dk^2+O(k^3)$。所以长时间主导规律为

$$
\partial_t\boldsymbol S
=D\partial_x^2\boldsymbol S.
$$

例如，理想阶跃的左右值分别为 $\boldsymbol S_-$ 和 $\boldsymbol S_+$，则在这一近似下

$$
\boldsymbol S(x,t)
=\frac{\boldsymbol S_++\boldsymbol S_-}{2}
+\frac{\boldsymbol S_+-\boldsymbol S_-}{2}
\operatorname{erf}\left(\frac{x}{2\sqrt{Dt}}\right).
$$

以固定的过渡百分比定义层宽 $\delta$，便有

$$
\boxed{\delta(t)\sim
\sqrt{\left(\nu+\frac{c^2}{4\pi\sigma}\right)t}}.
$$

宽度定义决定根号前的数值因子。若 $\nu=D_{\rm m}$，和变量与差变量完全解耦，扩散方程直接成立。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Assuming all quantities to depend only on the coordinate $x$ (and on the time), we find from the equations $\operatorname{div} v = 0$ and $\operatorname{div} \mathbf{H} = 0$ that $v_x = \text{constant}$ and $H_x = \text{constant}$ . Let the coordinate system be such that the values of $v$ and $H$ on each side of the discontinuity (outside the transitional layer) are related by (71.8). Then $v_y = u_x$ , where $u$ has the same meaning as in (71.9)-(71.1). For the transverse components $u_y$ and $v_y$ we have from equations (66.8) and (66.9)

$$
\left. \begin{array}{l} \frac {\partial \mathbf {u} _ {t}}{\partial t} + u _ {x} \frac {\partial \mathbf {u} _ {t}}{\partial x} = u _ {x} \frac {\partial \mathbf {v} _ {t}}{\partial x} + \frac {c ^ {2}}{4 \pi \sigma} \frac {\partial^ {2} \mathbf {u} _ {t}}{\partial x ^ {2}}, \\ \frac {\partial \mathbf {v} _ {t}}{\partial t} + u _ {x} \frac {\partial \mathbf {v} _ {t}}{\partial x} = u _ {x} \frac {\partial \mathbf {u} _ {t}}{\partial x} + v \frac {\partial^ {2} \mathbf {v} _ {t}}{\partial x ^ {2}}. \end{array} \right\}\tag{1}
$$

Since the difference $v_{t}-u_{t}$ tends to zero for $x\to\pm\infty$ , because of the relations (71.8), this difference must be small in the transitional layer in comparison with the sum $v_{t}+u_{t}$ . Adding the equations (1), we can therefore neglect a term in $v_{t}-u_{t}$ , obtaining

$$
\frac {\partial}{\partial t} (\mathbf {v} _ {t} + \mathbf {u} _ {t}) = \frac {1}{2} \left(\frac {c ^ {2}}{4 \pi \sigma} + v\right) \frac {\partial^ {2}}{\partial x ^ {2}} (\mathbf {v} _ {t} + \mathbf {u} _ {t}).
$$

<!-- Source PDF p. 259 -->

From this we see that the width of the discontinuity varies in a manner given by

$$
\delta \sim \sqrt {\left\{\left(\frac {c ^ {2}}{4 \pi \sigma} + v\right) t \right\}}.
$$

---
