## 题面

> [中文第 2 卷 · §88 · 第 1 题 · 原书 PDF 第 293 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch10-ex-s88-problems.tex) / [英文第 2 卷 · §88 · 第 1 题 · 原书 PDF 第 263 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch10-ex-s88-problems.tex)

求恒定引力场中作用在粒子上的力。这里的恒定引力场指时空度规在所选坐标系中与时间无关的场。

## 解答

### 解题思路

把四维测地线方程写成协变动量的演化方程，时间坐标不显含便给出一个守恒的时间分量。用这个守恒量整理空间分量，再按三维度规求动量随局部观测者时间的协变变化，就能得到所求的力。

### 将四维运动方程写成空间动量方程

取 $x^0=ct$。在坐标静止的观测者具有类时世界线的区域，记 $h=g_{00}>0$、$g_\alpha=-g_{0\alpha}/h$、$\gamma_{\alpha\beta}=-g_{\alpha\beta}+h g_\alpha g_\beta$。空间指标取 $1,2,3$，三维指标用正定空间度规 $\gamma_{\alpha\beta}$ 升降。时空线元、空间距离元和沿路径的局部时间元分别为

$$
\mathrm ds^2=h(\mathrm dx^0-g_\alpha\mathrm dx^\alpha)^2-\mathrm dl^2,
\qquad
\mathrm dl^2=\gamma_{\alpha\beta}\mathrm dx^\alpha\mathrm dx^\beta,
\qquad
\mathrm dT=\frac{\sqrt h}{c}(\mathrm dx^0-g_\alpha\mathrm dx^\alpha).
$$

其中 $\mathrm dT$ 是局部坐标静止观测者用于测量粒子速度的时间元。设 $v^\alpha=\mathrm dx^\alpha/\mathrm dT$、$v^2=\gamma_{\alpha\beta}v^\alpha v^\beta$、$L=(1-v^2/c^2)^{-1/2}$。由 $\mathrm ds^2=c^2\mathrm dT^2-\mathrm dl^2$，四维速度 $u^i=\mathrm dx^i/\mathrm ds$ 满足

$$
u^\alpha=\frac{L v^\alpha}{c},
\qquad
Q\equiv u^0-g_\alpha u^\alpha=\frac{L}{\sqrt h}.
$$

测地线方程的降指标形式是

$$
\frac{\mathrm du_i}{\mathrm ds}=\frac12\,\partial_i g_{jk}\,u^ju^k,
\qquad u_i=g_{ij}u^j.
$$

度规与 $x^0$ 无关，所以 $u_0=hQ$ 沿粒子轨迹守恒。把时空协变分量写成 $u_\alpha=-g_\alpha u_0-\gamma_{\alpha\beta}u^\beta$。由线元的分解，在固定 $u^i$ 时对度规求偏导，有

$$
\frac12\partial_\alpha g_{jk}\,u^ju^k
=\frac12(\partial_\alpha h)Q^2
-hQ(\partial_\alpha g_\beta)u^\beta
-\frac12(\partial_\alpha\gamma_{\beta\delta})u^\beta u^\delta.
$$

将这两式代入空间分量的运动方程，并利用 $\mathrm du_0/\mathrm ds=0$，得到

$$
\frac{\mathrm d}{\mathrm ds}(\gamma_{\alpha\beta}u^\beta)
-\frac12(\partial_\alpha\gamma_{\beta\delta})u^\beta u^\delta
=-\frac12(\partial_\alpha h)Q^2
+hQ(\partial_\alpha g_\beta-\partial_\beta g_\alpha)u^\beta.
$$

左边是三维协变导数 $\gamma_{\alpha\beta}\mathrm D u^\beta/\mathrm ds$。其中度规偏导项来自空间克里斯托夫符号，扣除了沿曲线移动时坐标基底变化的贡献。

### 求局部观测者测得的力

局部观测者测得的三动量为 $p^\alpha=mLv^\alpha=mc\,u^\alpha$。力定义为 $f^\alpha=\mathrm Dp^\alpha/\mathrm dT$。利用 $\mathrm ds/\mathrm dT=c/L$，把上式乘以 $mc^2/L$，再代入 $Q$ 和 $u^\beta$，得到

$$
\boxed{
f_\alpha=\frac{mc^2}{\sqrt{1-v^2/c^2}}
\left[
-\partial_\alpha\ln\sqrt h
+\sqrt h\,(\partial_\alpha g_\beta-\partial_\beta g_\alpha)
\frac{v^\beta}{c}
\right].
}
$$

记 $\boldsymbol g$ 为协变分量为 $g_\alpha$ 的空间矢量。取与空间度规相容的右手定向，叉积和旋度满足 $(\boldsymbol v\times\operatorname{curl}\boldsymbol g)_\alpha=v^\beta(\partial_\alpha g_\beta-\partial_\beta g_\alpha)$。于是

$$
\boxed{
\boldsymbol f=\frac{mc^2}{\sqrt{1-v^2/c^2}}
\left[
-\operatorname{grad}\ln\sqrt h
+\sqrt h\,\frac{\boldsymbol v}{c}\times
  (\operatorname{curl}\boldsymbol g)
\right].
}
$$

粒子瞬时静止时，力由势能 $mc^2\ln\sqrt h$ 的负梯度给出。在弱静态场中，若 $h\simeq 1+2\Phi/c^2$，这给出牛顿引力 $-m\operatorname{grad}\Phi$。低速时第二项具有科里奥利力 $2m\boldsymbol v\times\boldsymbol\Omega$ 的形式，其中局部对应的角速度是 $\boldsymbol\Omega=(c/2)\sqrt h\,\operatorname{curl}\boldsymbol g$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: For the components of $\Gamma_{kl}$ which we need, we find the following expressions:

$$
\begin{array}{l} \Gamma_ {0 0} ^ {\alpha} = \frac {1}{2} h _ {;} ^ {; \alpha}, \\ \Gamma_ {0 \beta} ^ {\alpha} = \frac {h}{2} (g _ {; \beta} ^ {\alpha} - g _ {\beta} ^ {; \alpha}) - \frac {1}{2} g _ {\beta} h ^ {; \alpha}, \\ \Gamma_ {\beta \gamma} ^ {\alpha} = \lambda_ {\beta \gamma} ^ {\alpha} + \frac {h}{2} [ g _ {\beta} (g _ {\gamma} ^ {: \alpha} - g _ {; \gamma} ^ {\alpha} + g _ {\gamma} (g _ {\beta} ^ {: \alpha} - g _ {; \beta} ^ {\alpha}) ] + \frac {1}{2} g _ {\beta} g _ {\gamma} h ^ {; \alpha}. \end{array}\tag{1}
$$

In these expressions all the tensor operations (covariant differentiation, raising and lowering of indices) are carried out in the three-dimensional space with metric $\gamma_{\alpha\beta}$ , on the three-dimensional vector $g^{\alpha}$ and the three-dimensional scalar h (88.11); $\lambda_{\beta\gamma}^{\alpha}$ is the three-dimensional Christoffel symbol, constructed from the components of the tensor $\gamma_{\alpha\beta}$ in just the same way as $\Gamma_{kl}^{i}$ is constructed from the components of $g_{tk}$ ; in the computations we use (84.9–12).

Substituting (1) in the equation of motion

$$
\frac {d u ^ {\alpha}}{d s} = - \Gamma (u _ {0 0} ^ {\alpha 0}) ^ {2} - 2 \Gamma_ {0 \beta} ^ {\alpha} u ^ {0} u ^ {\beta} - \Gamma_ {\beta \gamma} ^ {\alpha} u ^ {\beta} u ^ {\gamma}
$$

and using the expression (88.14) for the components of the four-velocity, we find after some simple transformations:

$$
\frac {d}{d s} \frac {v ^ {\alpha}}{c \sqrt {1 - \frac {v ^ {2}}{c ^ {2}}}} = - \frac {h ^ {: \alpha}}{2 h \left(1 - \frac {v ^ {2}}{c ^ {2}}\right)} - \frac {\sqrt {h} (g _ {; \beta} ^ {\alpha} - g _ {\beta} ^ {: \alpha}) v ^ {\beta}}{c \left(1 - \frac {v ^ {2}}{c ^ {2}}\right)} - \frac {\lambda_ {\beta \gamma} ^ {\alpha} v ^ {\beta} v ^ {\gamma}}{c ^ {2} \left(1 - \frac {v ^ {2}}{c ^ {2}}\right)}.\tag{2}
$$

The force f acting on the particle is the derivative of its momentum p with respect to the (synchronized) proper time, as defined by the three-dimensional covariant differential:

$$
f ^ {\alpha} = c \sqrt {1 - \frac {v ^ {2}}{c ^ {2}} \frac {D p ^ {\alpha}}{d s}} = c \sqrt {1 - \frac {v ^ {2}}{c ^ {2}} \frac {d}{d s} \frac {m v ^ {\alpha}}{\sqrt {1 - \frac {v ^ {2}}{c ^ {2}}}}} + \lambda_ {\beta \gamma} \frac {m v ^ {\beta} v ^ {\gamma}}{\sqrt {1 - \frac {v ^ {2}}{c ^ {2}}}}.
$$

From (2) we therefore have (for convenience we lower the index $\alpha$ ):

$$
f _ {\alpha} = \frac {m c ^ {2}}{\sqrt {1 - \frac {v ^ {2}}{c ^ {2}}}} \left\{- \frac {\partial}{\partial x ^ {\alpha}} \ln \sqrt {h} + \sqrt {h} \left(\frac {\partial g _ {\beta}}{\partial x ^ {\alpha}} - \frac {\partial g _ {\alpha}}{\partial x ^ {\beta}}\right) \frac {v ^ {\beta}}{c} \right\},
$$

or, in the usual three-dimensional notation,†

$$
\mathbf {f} = \frac {m c ^ {2}}{\sqrt {1 - \frac {v ^ {2}}{c ^ {2}}}} \left\{- \nabla \ln \sqrt {h} + \sqrt {h} \frac {\mathbf {v}}{c} \times (\operatorname{curl} \mathbf {g}) \right\}.\tag{3}
$$

We note that if the body is at rest, then the force acting on it [the first term in (3)] has a potential. For low velocities of motion the second term in (3) has the form $mc\sqrt{h}\mathbf{v}\times(\operatorname{curl}\mathbf{g})$ analogous to the Coriolis force which would appear (in the absence of the field) in a coordinate system rotating with angular velocity

$$
\Omega = \frac {c}{2} \sqrt {h} \operatorname{curl} \mathbf {g}.
$$

Original footnotes

† In three-dimensional curvilinear coordinates, the unit antisymmetric tensor is defined as

$\eta_{\alpha \beta \gamma} = \sqrt{\gamma} e_{\alpha \beta \gamma},\quad \eta^{\alpha \beta \gamma} = \frac{1}{\sqrt{\gamma}} e^{\alpha \beta \gamma},$

where $e_{123}=e^{123}=1$ , and the sign changes under transposition of indices [compare (83.13–14)]. Accordingly the vector $c=a\times b$ , defined as the vector dual to the antisymmetric tensor $c_{\beta\gamma}=a_{\beta}b_{\gamma}-a_{\gamma}b_{\beta}$ , has components:

$c_{\alpha} = \frac{1}{2}\sqrt{\gamma} e_{\alpha \beta \gamma}c^{\beta \gamma} = \sqrt{\gamma} e_{\alpha \beta \gamma}a^{\beta}b^{\gamma},\quad c^{\alpha} = \frac{1}{2\sqrt{\gamma}} e^{\alpha \beta \gamma}c_{\beta \gamma} = \frac{1}{\sqrt{\gamma}} e^{\alpha \beta \gamma}a_{\beta}b_{\gamma}.$

Conversely,

$c_{\alpha \beta} = \sqrt{\gamma} e_{\alpha \beta \gamma}c^{\gamma},\quad c^{\alpha \beta} = \frac{1}{\sqrt{\gamma}} e^{\alpha \beta \gamma}c_{\gamma}.$

In particular, curl a should be understood in this same sense as the vector dual to the tensor $a_{\beta; \alpha} - a_{\alpha; \beta} = (\partial a_{\beta} / \partial x^{\alpha}) - (\partial a_{\alpha} / \partial x^{\beta})$ , so that its contravariant components are

(curl a) $^{\alpha}$ = $\frac{1}{2\sqrt{\gamma}}e^{\alpha\beta\gamma}\left(\frac{\partial a_{\gamma}}{\partial x^{\beta}}-\frac{\partial a_{\beta}}{\partial x^{\gamma}}\right)$ .

In this same connection we repeat that for the three-dimensional divergence of a vector [see (86.9)]:

div $\mathbf{a} = \frac{1}{\sqrt{\gamma}}\frac{\partial}{\partial x^{\alpha}} (\sqrt{\gamma} a^{\alpha})$

To avoid misunderstandings when comparing with formulas frequently used for the three-dimensional vector operations in orthogonal curvilinear coordinates (see, for example, Electrodynamics of Continuous Media, appendix), we point out that in these formulas the components of the vectors are understood to be the quantities $\sqrt{g_{11}} A^{1} (= \sqrt{A_{1} A^{1}})$ , $\sqrt{g_{22}} A^{2}$ , $\sqrt{g_{33}} A^{3}$ .

[Source: The Classical Theory of Fields, §88, Problem 1, English PDF pp. 263–264.]

---
