## 题面

> [中文第 2 卷 · §95 · 第 1 题 · 原书 PDF 第 324 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s95-problems.tex) / [英文第 2 卷 · §95 · 第 1 题 · 原书 PDF 第 289 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s95-problems.tex)

写出恒定引力场的爱因斯坦方程，将对空间坐标的一切微分运算都表示为度规 $\gamma_{\alpha\beta}$（84.7）所定义的三维空间中的协变导数。

## 解答

### 解题思路

先把时空度规写成时间方向和三维空间度规的组合。空间各点可以重新选取计时零点，因此宜沿与静止观察者时间方向正交的基底计算曲率，这时 $g_\alpha$ 通过它的反对称导数进入方程。

### 稳态度规与适配基底

取号差 $(+---)$，令 $x^0=ct$。恒定场的度规分量与 $x^0$ 无关。在 $h=g_{00}>0$ 的区域，定义 $g_{0\alpha}=-hg_\alpha$、$N=\sqrt h$，则

$$
ds^2=N^2(dx^0-g_\alpha dx^\alpha)^2
-\gamma_{\alpha\beta}dx^\alpha dx^\beta,
\qquad
\gamma_{\alpha\beta}=-g_{\alpha\beta}+hg_\alpha g_\beta.
$$

记 $\gamma_{\alpha\beta}$ 的协变导数为 $D_\alpha$，对应的克里斯托夫符号为 $\lambda^\alpha_{\beta\gamma}$。三维指标用 $\gamma_{\alpha\beta}$ 升降。定义

$$
f_{\alpha\beta}
=D_\alpha g_\beta-D_\beta g_\alpha
=\partial_\alpha g_\beta-\partial_\beta g_\alpha.
$$

对坐标变换 $x'^0=x^0+\chi(x^\alpha)$、$x'^\alpha=x^\alpha$，有 $dx^0=dx'^0-\partial_\alpha\chi\,dx^\alpha$，故在新坐标中 $g'_\alpha=g_\alpha+\partial_\alpha\chi$。两份材料把这个梯度项写成了负号，负号对应逆向的坐标变换。$N$、$\gamma_{\alpha\beta}$ 和 $f_{\alpha\beta}$ 在这两种写法下都保持不变。

取时间基矢和空间基矢

$$
e_{\hat 0}=N^{-1}\partial_0,\qquad
e_\alpha=\partial_\alpha+g_\alpha\partial_0.
$$

它们在上述变换下保持不变，且 $g(e_{\hat 0},e_{\hat 0})=1$、$g(e_{\hat 0},e_\alpha)=0$、$g(e_\alpha,e_\beta)=-\gamma_{\alpha\beta}$。下文用帽号标出归一化的时间方向。

### 计算里奇张量

令 $A_\alpha=D_\alpha\ln N$、$F_{\alpha\beta}=Nf_{\alpha\beta}/2$。基矢的对易关系为

$$
[e_{\hat 0},e_\alpha]=A_\alpha e_{\hat 0},
\qquad
[e_\alpha,e_\beta]=2F_{\alpha\beta}e_{\hat 0}.
$$

把这两个对易关系代入度规相容、无挠联络的 Koszul 公式，得到

$$
\begin{aligned}
\nabla_{e_{\hat 0}}e_{\hat 0}&=A^\alpha e_\alpha,\\
\nabla_{e_\alpha}e_{\hat 0}&=F_\alpha{}^\beta e_\beta,\\
\nabla_{e_{\hat 0}}e_\alpha&=A_\alpha e_{\hat 0}+F_\alpha{}^\beta e_\beta,\\
\nabla_{e_\alpha}e_\beta&=\lambda^\gamma_{\alpha\beta}e_\gamma
+F_{\alpha\beta}e_{\hat 0}.
\end{aligned}
$$

采用曲率约定 $R(X,Y)Z=\nabla_X\nabla_Y Z-\nabla_Y\nabla_X Z-\nabla_{[X,Y]}Z$。记 $\gamma_{\alpha\beta}$ 的里奇张量为 $P_{\alpha\beta}$。在待计算点取三维正规坐标，从联络计算曲率并缩并，可将三组分量分别写成

$$
\begin{aligned}
R_{\hat 0\hat 0}
&=D_\alpha A^\alpha+A_\alpha A^\alpha
-F_\alpha{}^\beta F_\beta{}^\alpha,\\
R_{\hat 0\alpha}
&=D_\beta F_\alpha{}^\beta+2A_\beta F_\alpha{}^\beta,\\
R_{\alpha\beta}\big|_{e}
&=\bigl(P_{\alpha\beta}+3F_{\alpha\gamma}F_\beta{}^\gamma\bigr)
-\bigl(D_\alpha A_\beta+A_\alpha A_\beta
+F_{\alpha\gamma}F_\beta{}^\gamma\bigr).
\end{aligned}
$$

例如，第一式来自取 $R(e_\alpha,e_{\hat 0})e_{\hat 0}$ 的空间迹。两次联络作用分别给出 $D_\alpha A^\alpha$ 和 $-F_\alpha{}^\beta F_\beta{}^\alpha$，基矢对易项给出 $A_\alpha A^\alpha$。第三式的两个括号分别来自对空间方向和时间方向缩并。空间方向缩并时，直接的联络乘积给出一个 $F_{\alpha\gamma}F_\beta{}^\gamma$，对易项再给出两个。

用 $D_\alpha A_\beta+A_\alpha A_\beta=N^{-1}D_\alpha D_\beta N$ 化简。在混合分量中，升起一个时空空间指标须用 $-\gamma^{\alpha\beta}$，所以

$$
R_{\hat 0}{}^\alpha
=-D_\beta F^{\alpha\beta}-2A_\beta F^{\alpha\beta}
=-\frac{1}{2N^2}D_\beta(N^3 f^{\alpha\beta}).
$$

这些投影与原坐标中的 $R_{00}/h$、$R_0{}^\alpha/\sqrt h$、$R^{\alpha\beta}$ 逐一对应。前两项分别用了 $dx^0-g_\alpha dx^\alpha$ 所定义的时间方向和与之正交的空间方向，第三项升起了两个空间指标。因此可以把它们直接写成对计时零点变换不变的方程。

### 代入物质源

沿用题给解答的理想流体源，记 $v^\alpha$ 为静止观察者测得的三维速度，$v^2=\gamma_{\alpha\beta}v^\alpha v^\beta$，$\Gamma_v=(1-v^2/c^2)^{-1/2}$。流体的四速度在适配基底中的分量为 $u^{\hat 0}=\Gamma_v$、$u^\alpha=\Gamma_v v^\alpha/c$。以 $\varepsilon$ 表示流体静止系中的能量密度、$p$ 表示压强，则

$$
T_{ik}=(\varepsilon+p)u_i u_k-pg_{ik},
\qquad
T=g^{ik}T_{ik}=(\varepsilon+p)-4p=\varepsilon-3p.
$$

将它们代入 $R_{ik}=(8\pi k/c^4)(T_{ik}-g_{ik}T/2)$，其中 $k$ 为引力常量，得到

$$
\frac{1}{N}D_\alpha D^\alpha N
+\frac{h}{4}f_{\alpha\beta}f^{\alpha\beta}
=
\frac{8\pi k}{c^4}
\left[
\frac{\varepsilon+p}{1-v^2/c^2}
-\frac{\varepsilon-3p}{2}
\right],
$$

$$
-\frac{1}{2N^2}D_\beta(N^3 f^{\alpha\beta})
=
\frac{8\pi k}{c^4}
\frac{\varepsilon+p}{1-v^2/c^2}\frac{v^\alpha}{c},
$$

$$
P^{\alpha\beta}
+\frac{h}{2}f^{\alpha\gamma}f^\beta{}_\gamma
-\frac{1}{N}D^\alpha D^\beta N
=
\frac{8\pi k}{c^4}
\left[
\frac{(\varepsilon+p)v^\alpha v^\beta}{c^2(1-v^2/c^2)}
+\frac{\varepsilon-p}{2}\gamma^{\alpha\beta}
\right].
$$

两份材料的时间方程都将减去的迹项写成了 $(\varepsilon-p)/2$。在理想流体假设下，这一项应为 $(\varepsilon-3p)/2$。空间方程已经将压强项 $p\gamma^{\alpha\beta}$ 与迹项合并，故其中的 $(\varepsilon-p)/2$ 正确。一个直接的检验是令流体静止，此时时间方程的物质源为 $4\pi k(\varepsilon+3p)/c^4$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We introduce the notation $g_{00} = h$ , $g_{0\alpha} = -hg_{\alpha}$ (88.11) and the three-dimensional velocity $v^{\alpha}$ (89.10). In the following all operations of raising and lowering indices and of covariant differentiation are carried out in the three-dimensional space with the metric $\gamma_{\alpha \beta}$ , on the three-dimensional vectors $g_{\alpha}, v^{\alpha}$ and the three-dimensional scalar $h$ .

The desired equations must be invariant with respect to the transformation

$$
x ^ {\alpha} \rightarrow x ^ {\alpha}, \quad x ^ {0} \rightarrow x ^ {0} + f (x ^ {\alpha}),\tag{1}
$$

which does not change the stationary character of the field. But under such a transformation, as is easily shown (see the footnote on p. 247), $g_{\alpha} \to g_{\alpha} - \partial f / \partial x^{\alpha}$ , while the scalar $h$ and the tensor $\gamma_{\alpha \beta} = -g_{\alpha \beta} + hg_{\alpha}g_{\beta}$ are unchanged. It is therefore clear that the required equations, when expressed in terms of $\gamma_{\alpha \beta}$ , $h$ and $g_{\alpha}$ , can contain $g_{\alpha}$ only in the form of combinations of derivatives that constitute a three-dimensional antisymmetric tensor:

$$
f _ {\alpha \beta} = g _ {\beta ; \alpha} - g _ {\alpha ; \beta} = \frac {\partial g _ {\beta}}{\partial x ^ {\alpha}} - \frac {\partial g _ {\alpha}}{\partial x ^ {\beta}},\tag{2}
$$

which is invariant under such transformations. Taking this fact into account, we can drastically simplify the computations by setting (after computing all the derivatives appearing in $R_{ik}$ ) $g_{\alpha}=0$ and $g_{\alpha;\beta}+g_{\beta;\alpha}=0.\dagger$

The Christoffel symbols are:

$$
\Gamma_ {0 0} ^ {0} = \frac {1}{2} g ^ {\alpha} h _ {; \alpha},
$$

$$
\Gamma_ {0 0} ^ {\alpha} = \frac {1}{2} h ^ {; \alpha},
$$

$$
\Gamma_ {\alpha 0} ^ {0} = \frac {h}{2 h} h _ {; \alpha} + \frac {h}{2} g ^ {\beta} f _ {\alpha \beta} + \dots ,
$$

$$
\Gamma_ {0 \beta} ^ {\alpha} = \frac {h}{2} f _ {\beta} ^ {\alpha} - \frac {1}{2} g _ {\beta} h ^ {; \alpha},
$$

$$
\Gamma_ {\alpha \beta} ^ {0} = - \frac {1}{2} \left(\frac {\partial g _ {\alpha}}{\partial x ^ {\beta}} + \frac {\partial g _ {\beta}}{\partial x ^ {\alpha}}\right) - \frac {1}{2 h} (g _ {\alpha} h _ {; \beta} - g _ {\beta} h _ {; \alpha}) + g _ {\gamma} \lambda_ {\alpha \beta} ^ {\gamma} + \dots ,
$$

$$
\Gamma_ {\beta \gamma} ^ {\alpha} = \lambda_ {\beta \gamma} ^ {\alpha} - \frac {h}{2} (g _ {\beta} f _ {\gamma} ^ {\alpha} + g _ {\gamma} f _ {\beta} ^ {\alpha}) + \dots .
$$

The terms omitted (indicated by the dots) are quadratic in the components of $g_{\alpha}$ ; these terms do drop out when we set $g_{\alpha}=0$ after performing the differentiations in $R_{ik}$ (92.10). In the calculations one uses formulas (84.9), (84.12–13); the $\lambda_{\beta\gamma}^{\alpha}$ are three-dimensional Christoffel symbols constructed from the metric $\gamma_{\alpha\beta}$ .

The tensor $T_{ik}$ is calculated using formula (94.9) with the $u^i$ from (88.14) (where again we set $g_{\alpha} = 0$ ).

As a result of the calculations, we obtain the following equations from (95.8):

$$
\frac {1}{h} R _ {0 0} = \frac {1}{\sqrt {h}} (\sqrt {h}) _ {; \alpha} ^ {; \alpha} + \frac {h}{4} f _ {\alpha \beta} f ^ {\alpha \beta} = \frac {8 \pi k}{c ^ {4}} \left(\frac {\varepsilon + p}{1 - \frac {v ^ {2}}{c ^ {2}}} - \frac {\varepsilon - p}{2}\right),\tag{3}
$$

$$
\frac {1}{\sqrt {h}} R _ {0} ^ {\alpha} = - \frac {\sqrt {h}}{2} f ^ {\alpha \beta}; _ {\beta} - \frac {3}{2} f ^ {\alpha \beta} (\sqrt {h}); _ {\beta} = \frac {8 \pi k}{c ^ {4}} \frac {p + \varepsilon}{1 - \frac {v ^ {2}}{c ^ {2}}} \frac {v ^ {\alpha}}{c},\tag{4}
$$

$$
R ^ {\alpha \beta} = P ^ {\alpha \beta} + \frac {h}{2} f ^ {\alpha \gamma} f _ {\gamma} ^ {\beta} - \frac {1}{\sqrt {h}} (\sqrt {h}) ^ {: \alpha ; \beta} = \frac {8 \pi k}{c ^ {4}} \left[ \frac {(p + \varepsilon) v ^ {\alpha} v ^ {\beta}}{c ^ {2} \left(1 - \frac {v ^ {2}}{c ^ {2}}\right)} + \frac {\varepsilon - p}{2} \gamma^ {\alpha \beta} \right].\tag{5}
$$

Here $P^{\alpha\beta}$ is a three-dimensional tensor constructed from the $\gamma_{\alpha\beta}$ in the same way as $R^{ik}$ is constructed from the $g_{ik}.\dagger$

Original footnotes

† To avoid any misunderstanding we emphasize that this simplified method for making the computations, which gives the correct field equations, would not be applicable to the calculation of arbitrary components of the $R_{tk}$ itself, since they are not invariant under the transformation (1). In equations (3)–(5) on the left are given those components of the Ricci tensor which are actually equal to the expressions given. These components are invariant under (1).

† The Einstein equations can also be written in an analogous way for the general case of a time-dependent metric. In addition to space derivatives they will also contain time derivatives of the quantities $\gamma_{\alpha\beta}$ , $g_{\alpha}$ , and h. See A. L. Zel'manov, Doklady Acad. Sci., U.S.S.R. 107, 815 (1956).

[Source: The Classical Theory of Fields, §95, Problem 1, English PDF pp. 289–290.]

---
