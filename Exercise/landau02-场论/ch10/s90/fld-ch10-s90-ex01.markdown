## 题面

> [中文第 2 卷 · §90 · 第 1 题 · 原书 PDF 第 299 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch10-ex-s90-problems.tex) / [英文第 2 卷 · §90 · 第 1 题 · 原书 PDF 第 268 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch10-ex-s90-problems.tex)

在给定的引力场中，按照下列定义引入三维矢量 $\boldsymbol E$、$\boldsymbol D$ 和反对称三维张量 $B_{\alpha\beta}$、$H^{\alpha\beta}$：

$$
E_\alpha=F_{0\alpha},\qquad B_{\alpha\beta}=F_{\alpha\beta},\qquad
D^\alpha=-\sqrt{g_{00}}\,F^{0\alpha},\qquad
H^{\alpha\beta}=\sqrt{g_{00}}\,F^{\alpha\beta}.
$$

在度规为 $\gamma_{\alpha\beta}$ 的三维空间中写出麦克斯韦方程组。取 $x^0=ct$，使用高斯单位制。

## 解答

### 解题思路

先按时间指标与空间指标拆开四维麦克斯韦方程，再把反对称空间张量 $B_{\alpha\beta}$ 和 $H^{\alpha\beta}$ 对偶成磁场矢量，使方程呈现为散度和旋度的形式。四组场量来自同一个 $F_{ik}$，还须用四维度规的升降指标关系确定它们之间的代数约束。

### 三维度规与场量之间的关系

以下拉丁指标取 $0,1,2,3$，希腊指标取 $1,2,3$。在时间坐标线为类时的区域，记 $h=g_{00}>0$、$g_\alpha=-g_{0\alpha}/h$。时空间隔可写为

$$
ds^2=h(dx^0-g_\alpha dx^\alpha)^2
      -\gamma_{\alpha\beta}dx^\alpha dx^\beta,\qquad
\gamma_{\alpha\beta}=-g_{\alpha\beta}+h g_\alpha g_\beta.
$$

令 $\gamma=\det(\gamma_{\alpha\beta})$，则 $\sqrt{-\det(g_{ik})}=\sqrt h\sqrt\gamma$。三维指标用 $\gamma_{\alpha\beta}$ 及其逆矩阵升降，例如 $g^\alpha=\gamma^{\alpha\beta}g_\beta$。由间隔的表达式可得四维逆度规分量 $g^{0\alpha}=-g^\alpha$ 及 $g^{\alpha\beta}=-\gamma^{\alpha\beta}$。

在 $F_{0\alpha}=g_{0i}g_{\alpha k}F^{ik}$ 中，合并含 $F^{0\beta}$ 的项，再代入空间分量，得到

$$
\begin{aligned}
E_\alpha
&=-h\gamma_{\alpha\beta}F^{0\beta}
  +h g_\beta\gamma_{\alpha\delta}F^{\beta\delta}\\
&=\sqrt h\bigl(D_\alpha-g^\beta H_{\alpha\beta}\bigr).
\end{aligned}
$$

用逆度规展开 $F^{\alpha\beta}=g^{\alpha i}g^{\beta k}F_{ik}$，得到

$$
\frac{H^{\alpha\beta}}{\sqrt h}
=B^{\alpha\beta}+g^\alpha E^\beta-g^\beta E^\alpha.
$$

取定空间定向，令 $e^{123}=e_{123}=1$，其中 $e^{\alpha\beta\delta}$、$e_{\alpha\beta\delta}$ 是完全反对称符号。按题中的场量约定，定义对偶矢量

$$
B^\alpha=-\frac{1}{2\sqrt\gamma}e^{\alpha\beta\delta}B_{\beta\delta},
\qquad
H_\alpha=-\frac{\sqrt\gamma}{2}e_{\alpha\beta\delta}H^{\beta\delta}.
$$

这个负号使平直时空惯性直角坐标中的 $\boldsymbol B$ 和 $\boldsymbol H$ 与通常的磁场约定一致。用三维度规和所选定向定义叉积，代数关系即为

$$
\boxed{
\boldsymbol D=\frac{\boldsymbol E}{\sqrt h}+\boldsymbol H\times\boldsymbol g,
\qquad
\boldsymbol B=\frac{\boldsymbol H}{\sqrt h}+\boldsymbol g\times\boldsymbol E.
}
$$

### 无源方程的三维形式

记 $\partial_i=\partial/\partial x^i$。三维散度和旋度的分量公式为

$$
\operatorname{div}\boldsymbol V
=\frac{1}{\sqrt\gamma}\partial_\alpha(\sqrt\gamma V^\alpha),
\qquad
(\operatorname{rot}\boldsymbol V)^\alpha
=\frac{1}{\sqrt\gamma}e^{\alpha\beta\delta}\partial_\beta V_\delta.
$$

四维齐次方程 $\partial_i F_{kl}+\partial_k F_{li}+\partial_l F_{ik}=0$ 给出两组分量式：

$$
\begin{aligned}
\partial_\delta B_{\alpha\beta}
+\partial_\beta B_{\delta\alpha}
+\partial_\alpha B_{\beta\delta}&=0,\\
\partial_0 B_{\alpha\beta}
+\partial_\beta E_\alpha-\partial_\alpha E_\beta&=0.
\end{aligned}
$$

第一式与 $e^{\alpha\beta\delta}$ 缩并，三个循环项相等。第二式乘以 $e^{\mu\alpha\beta}/2$ 后，时间导数项为 $-\partial_0(\sqrt\gamma B^\mu)$，两个电场项合成 $-e^{\mu\alpha\beta}\partial_\alpha E_\beta$。因此

$$
\boxed{
\operatorname{div}\boldsymbol B=0,\qquad
(\operatorname{rot}\boldsymbol E)^\alpha
=-\frac{1}{c\sqrt\gamma}\frac{\partial}{\partial t}
   (\sqrt\gamma B^\alpha).
}
$$

### 有源方程及电荷守恒

以 $j^i$ 表示四维电流。与题设 $F_{0\alpha}=E_\alpha$ 的约定相配的有源方程是

$$
\partial_k\bigl(\sqrt{-\det(g_{ik})}\,F^{ik}\bigr)
=-\frac{4\pi}{c}\sqrt{-\det(g_{ik})}\,j^i.
$$

这里把根号内的行列式理解为整个四维度规的行列式。定义三维电荷密度 $\rho=\sqrt h\,j^0/c$ 和电流密度 $s^\alpha=\sqrt h\,j^\alpha$。对随电荷一起运动的单一流束，$j^\alpha/j^0=dx^\alpha/dx^0$，故 $s^\alpha=\rho\,dx^\alpha/dt$。分别取方程的时间分量和空间分量，得到

$$
\begin{aligned}
\frac{1}{\sqrt\gamma}\partial_\alpha(\sqrt\gamma D^\alpha)&=4\pi\rho,\\
\frac{1}{\sqrt\gamma}\partial_\beta(\sqrt\gamma H^{\alpha\beta})
+\frac{1}{\sqrt\gamma}\partial_0(\sqrt\gamma D^\alpha)
&=-\frac{4\pi}{c}s^\alpha.
\end{aligned}
$$

由对偶定义，$\sqrt\gamma H^{\alpha\beta}=-e^{\alpha\beta\delta}H_\delta$。所以有源的三维方程为

$$
\boxed{
\operatorname{div}\boldsymbol D=4\pi\rho,\qquad
(\operatorname{rot}\boldsymbol H)^\alpha
=\frac{1}{c\sqrt\gamma}\frac{\partial}{\partial t}
  (\sqrt\gamma D^\alpha)+\frac{4\pi}{c}s^\alpha.
}
$$

对第二式取散度。旋度的散度为零，因为两次普通空间偏导对称，而反对称符号在对应指标上反对称。代入第一式即可得到连续性方程

$$
\boxed{
\frac{1}{\sqrt\gamma}\frac{\partial}{\partial t}(\sqrt\gamma\rho)
+\operatorname{div}\boldsymbol s=0.
}
$$

### 静态引力场的形式类比

在适配于静态引力场的正交时间坐标中，$g_\alpha=0$，且 $h$ 和 $\gamma_{\alpha\beta}$ 都与时间无关。此时 $\sqrt\gamma$ 可从时间导数中提出并约去，场量关系化为 $\boldsymbol D=\boldsymbol E/\sqrt h$、$\boldsymbol B=\boldsymbol H/\sqrt h$。在高斯单位制下，这两式在形式上对应于介电常数和磁导率均为 $1/\sqrt h$ 的介质。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The quantities introduced above are not independent. Writing out the equations

$$
F _ {0 \alpha} = g _ {0 l} g _ {\alpha m} F ^ {l m}, \quad F ^ {\alpha \beta} = g ^ {\alpha l} g ^ {\beta m} F _ {l m},
$$

and introducing the three-dimensional metric tensor $\gamma_{\alpha\beta} = -g_{\alpha\beta} + hg_{\alpha}g_{\beta}$ [with g and h from (88.11)], and using formulas (84.9) and 84.12), we get:

$$
D _ {\alpha} = \frac {E _ {\alpha}}{\sqrt {h}} + g ^ {\beta} H _ {\alpha \beta}, \quad B ^ {\alpha \beta} = \frac {H ^ {\alpha \beta}}{\sqrt {h}} + g ^ {\beta} E ^ {\alpha} - g ^ {\alpha} E ^ {\beta}.\tag{2}
$$

We introduce the vectors B and H, dual to the tensors $B_{\alpha\beta}$ and $H_{\alpha\beta}$ , in accordance with the definition:

$$
B ^ {\alpha} = - \frac {1}{2 \sqrt {\gamma}} e ^ {\alpha \beta \gamma} B _ {\beta \gamma}, \quad H _ {\alpha} = - \frac {1}{2} \sqrt {\gamma} e _ {\alpha \beta \gamma} H ^ {\beta \gamma}\tag{3}
$$

(see the footnote on p. 252; the minus sign is introduced so that in galilean coordinates the vector: H and B coincide with the ordinary magnetic field intensity). Then (2) can be written in the forms

$$
\mathbf {D} = \frac {\mathbf {E}}{\sqrt {h}} + \mathbf {H} \times \mathbf {g}, \quad \mathbf {B} = \frac {\mathbf {H}}{\sqrt {h}} + \mathbf {g} \times \mathbf {E}.\tag{4}
$$

Introducing definition (1) in (90.2), we get the equations:

$$
\frac {\partial B _ {\alpha \beta}}{\partial x ^ {\gamma}} + \frac {\partial B _ {\gamma \alpha}}{\partial x ^ {\beta}} + \frac {\partial B _ {\beta \gamma}}{\partial x ^ {\alpha}} = 0,
$$

$$
\frac {\partial B _ {\alpha \beta}}{\partial x ^ {0}} + \frac {\partial E _ {\alpha}}{\partial x ^ {\beta}} - \frac {\partial E _ {\beta}}{\partial x ^ {\alpha}} = 0,
$$

or, changing to the dual quantities (3):

$$
\operatorname{div} \mathbf {B} = 0, \quad \operatorname{curl} \mathbf {E} = - \frac {1}{c \sqrt {\gamma}} \frac {\partial}{\partial t} (\sqrt {\gamma} \mathbf {B})\tag{5}
$$

$(x^0 = ct$ ; the definitions of the operations div and curl are given in the footnote on p. 252). Similarly we find from (90.6) the equations

$$
\begin{array}{c} \frac {1}{\sqrt {\gamma}} \frac {\partial}{\partial x ^ {\alpha}} (\sqrt {\gamma} D ^ {\alpha}) = 4 \pi \varrho , \\ \frac {1}{\sqrt {\gamma}} \frac {\partial}{\partial x ^ {\beta}} (\sqrt {\gamma} H ^ {\alpha \beta}) + \frac {1}{\sqrt {\gamma}} \frac {\partial}{\partial x ^ {0}} (\sqrt {\gamma} D ^ {\alpha}) = - 4 \pi \varrho \frac {d x ^ {\alpha}}{d x ^ {0}}, \end{array}
$$

or, in three-dimensional notation:

$$
\operatorname{div} \mathbf {D} = 4 \pi \varrho , \quad \operatorname{curl} \mathbf {H} = \frac {1}{c \sqrt {\gamma}} \frac {\partial}{\partial t} (\sqrt {\gamma} \mathbf {D}) + \frac {4 \pi}{c} \mathbf {s},\tag{6}
$$

where s is the vector with components $s^{\alpha} = \varrho dx^{\alpha}/dt$ .

We also write the continuity equation (90.5) in three-dimensional form:

$$
\frac {1}{\sqrt {\gamma}} \frac {\partial}{\partial t} (\sqrt {\gamma} \varrho) + \operatorname{div} s = 0.\tag{7}
$$

The reader should note the analogy (purely formal, of course) of equations (5) and (6) to the Maxwell equations for the electromagnetic field in material media. In particular, in a static gravitational field the quantity $\sqrt{\gamma}$ drops out of the terms containing time derivatives, and relation (4) reduces to $D = E/\sqrt{h}$ , $B = H/\sqrt{h}$ . We may say that with respect to its effect on the electromagnetic field a static gravitational field plays the role of a medium with electric and magnetic permeabilities $\varepsilon = \mu = 1/\sqrt{h}$ .

[Source: The Classical Theory of Fields, §90, Problem 1, English PDF pp. 268–269.]

---
