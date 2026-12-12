## 题面

> [中文第 8 卷 · §17 · 第 5 题 · 原书 PDF 第 114 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s17-problems.tex) / [英文第 8 卷 · §17 · 第 5 题 · 原书 PDF 第 87 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s17-problems.tex)

一块属于 $C_{6v}$ 晶类的压电晶体以通过其对称轴 $z$ 的 $xz$ 平面为表面。取晶体占据 $y>0$，另一侧为真空，表面自由且无自由面电荷。求沿 $x$ 方向传播的表面波的相速度。这种波只有位移分量 $u_z$ 和电势 $\varphi$ 发生振荡。采用高斯单位制。

题后的人名和年份在中英材料中的配对不一致。英文对照列为 J. L. 布鲁斯坦（Bleustein，1968）和 Yu. V. 古里亚耶夫（Gulyaev，1969）。

## 解答

### 解题思路

先把电势中与剪切位移 $u_z$ 成正比的部分移出，得到一个满足拉普拉斯方程的新变量。再用自由表面和晶体—真空界面的三个条件确定机械位移的衰减率，进而求相速度。

### 晶体内的位移方程和电势方程

记 $u=u_z$，$\varphi^{(i)}$ 和 $\varphi^{(e)}$ 分别为晶体内外的振荡电势。所有振荡量均与 $z$ 无关。由 $C_{6v}$ 对称性，取

$$
\lambda=\lambda_{xzxz}=\lambda_{yzyz},\qquad
\beta=\beta_{x,xz}=\beta_{y,yz},\qquad
\varepsilon=\varepsilon_{xx}=\varepsilon_{yy}.
$$

对 $\alpha=x,y$，剪切应变为 $u_{z\alpha}=\tfrac12\partial_\alpha u$，电场为 $E_\alpha=-\partial_\alpha\varphi^{(i)}$。线性本构关系给出

$$
\sigma_{z\alpha}
=\lambda\,\partial_\alpha u-\beta\,\partial_\alpha\varphi^{(i)},\qquad
D_\alpha
=-4\pi\beta\,\partial_\alpha u-\varepsilon\,\partial_\alpha\varphi^{(i)}.
$$

恒定的热释电电感应强度 $D_z=D_0$ 沿界面切向，对 $\nabla\cdot\boldsymbol D$ 和界面法向条件均无贡献。设 $\rho$ 为晶体的质量密度，$\Delta=\partial_x^2+\partial_y^2$。由 $z$ 方向的动量方程和晶体内的无自由电荷条件得到

$$
\rho\,\ddot u=\lambda\Delta u-\beta\Delta\varphi^{(i)},\qquad
\varepsilon\Delta\varphi^{(i)}+4\pi\beta\Delta u=0.
$$

引入

$$
\bar\lambda=\lambda+\frac{4\pi\beta^2}{\varepsilon},\qquad
\eta=\frac{4\pi\beta}{\varepsilon},\qquad
\psi=\varphi^{(i)}+\eta u.
$$

于是晶体内有 $\rho\ddot u=\bar\lambda\Delta u$ 和 $\Delta\psi=0$，真空中有 $\Delta\varphi^{(e)}=0$。英文 OCR 中的弹性常数指标须由这里的剪切应变确定，分别为 $xzxz$ 和 $yzyz$。动量方程中的惯性项含位移的二阶时间导数。

### 界面条件和相速度

令 $k>0$，省去所有振幅共有的因子 $e^{i(kx-\omega t)}$。远离表面时振幅应衰减，因此取

$$
u=Ae^{-\kappa y},\qquad
\psi=Be^{-ky}\quad (y>0),\qquad
\varphi^{(e)}=Ce^{ky}\quad (y<0),
$$

其中 $\kappa>0$。将位移代入波动方程，得到

$$
\rho\omega^2=\bar\lambda(k^2-\kappa^2).
$$

界面上电势连续、法向电感应强度连续，且 $z$ 向切应力为零。界面法线沿 $y$，所以自由表面条件涉及 $\sigma_{zy}$，英文 OCR 中的 $\sigma_{xy}$ 须改为 $\sigma_{zy}$。高斯单位制中真空的 $D_y^{(e)}=-\partial_y\varphi^{(e)}$。利用

$$
\varphi^{(i)}=\psi-\eta u,\qquad
D_y^{(i)}=-\varepsilon\,\partial_y\psi,\qquad
\sigma_{zy}=\bar\lambda\,\partial_yu-\beta\,\partial_y\psi,
$$

三个界面条件化为

$$
B-\eta A=C,\qquad
\varepsilon kB=-kC,\qquad
-\bar\lambda\kappa A+\beta kB=0.
$$

前两式给出 $(1+\varepsilon)B=\eta A$。取非零位移振幅 $A$，第三式即给出衰减率和相速度

$$
\boxed{\frac{\kappa}{k}
=\frac{4\pi\beta^2}{\bar\lambda\,\varepsilon(1+\varepsilon)}
\equiv\Lambda},
\qquad
\boxed{\frac{\omega}{k}
=\sqrt{\frac{\bar\lambda}{\rho}\left(1-\Lambda^2\right)}}.
$$

中文末式中的 $A^2$ 应为无量纲的 $\Lambda^2$，因为进入色散关系的是 $(\kappa/k)^2$，而 $A$ 是位移振幅。对于 $\lambda>0$、$\varepsilon>0$ 的稳定介质，有压电耦合时 $0<\Lambda<1$，波速低于相应的剪切体波速度 $\sqrt{\bar\lambda/\rho}$。当 $\beta\to0$ 时，穿透深度 $1/\kappa$ 趋于无穷，波失去表面局域性，速度趋于 $\sqrt{\lambda/\rho}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Under the conditions considered, two equations involving only $u_{z}$ and $\phi$ separate out from (4) and (5): these quantities depend on the coordinates $x$ and $y$ , and on the time $t$ , but not on $z$ . The non-zero components of the stress tensor and the induction vector are

$$
\begin{array}{r l r} & {\sigma_ {z x} = \beta E _ {x} + 2 \lambda u _ {z x},} & {\sigma_ {z y} = \beta E _ {y} + 2 \lambda u _ {z y},} \\ & {D _ {x} = - 8 \pi \beta u _ {z x} + \varepsilon E _ {x},} & {D _ {y} = - 8 \pi \beta u _ {z y} + \varepsilon E _ {y},} \end{array}
$$

with

$$
\begin{array}{r l} {u _ {z x} = \frac {1}{2} \partial u _ {z} / \partial x,} & {u _ {z y} = \frac {1}{2} \partial u _ {z} / \partial y,} \\ {E _ {x} = - \partial \phi / \partial x,} & {E _ {y} = - \partial \phi / \partial y,} \end{array}
$$

and writing for brevity $\beta_{x,xz} = \beta_{y,yz} \equiv \beta, \lambda_{xxxx} = \lambda_{xyz} \equiv \lambda, \varepsilon_{xx} = \varepsilon_{yy} \equiv \varepsilon$ ; the constant pyroelectric induction $D_z = D_0$ does not appear in the equations or the boundary conditions.

Equation (5) and the $z$ -component of equation (4) give, in the region occupied by the piezoelectric medium (the half-space $y > 0$ ),

$$
4 \pi \beta \triangle u _ {z} + \varepsilon \triangle \phi^ {(i)} = 0, \quad \rho \vec {u} _ {z} = - \beta \triangle \phi^ {(i)} + \lambda \triangle u _ {z},
$$

where $\partial^{2}/\partial x^{2}+\partial^{2}/\partial y^{2}$ ; these may be rewritten as

$$
\rho \ddot {u} _ {z} = \overline {{\lambda}} \triangle u _ {z}, \quad \triangle \psi = 0,\tag{6}
$$

where

$$
\overline {{\lambda}} = \lambda + 4 \pi \beta^ {2} / \varepsilon , \quad \psi = (4 \pi \beta / \varepsilon) u _ {z} + \phi^ {(i)}.
$$

In the vacuum (the half-space $y < 0$ ), the potential $\phi^{(e)}$ satisfies the equation

$$
\triangle \phi^ {(e)} = 0.\tag{7}
$$

These equations are to be solved with the following boundary conditions: at the surface of the medium,

$$
\phi^ {(i)} = \phi^ {(e)}, \sigma_ {x y} = 0, D _ {y} ^ {(i)} = - \bar {c} \phi^ {(e)} / \partial y \text {for} y = 0.\tag{8}
$$

and far from the surface

$$
u _ {z} \rightarrow 0 \quad \text {as} \quad y \rightarrow \infty ; \qquad \phi \rightarrow 0 \text {as} y \rightarrow \pm \infty .
$$

We seek the solution in the form

$$
u _ {z} = A e ^ {- \kappa y} e ^ {i (k x - \omega t)}, \quad \psi = B e ^ {- k y} e ^ {i (k x - \omega t)}, \quad \phi^ {(e)} = C e ^ {k y} e ^ {i (k x - \omega t)},
$$

with

$$
\rho \omega^ {2} = \overline {{\lambda}} (k ^ {2} - \kappa^ {2}).\tag{9}
$$

Equations (6) and (7) and the conditions at infinity are then satisfied, and the conditions (8) give three linear homogeneous equations for $A$ , $B$ and $C$ ; the condition for these to have a solution is

$$
\kappa = 4 \pi \beta^ {2} k / \overline {{\lambda}} \varepsilon (1 + \varepsilon) \equiv \Lambda k.
$$

<!-- Source PDF p. 88 -->

Finally, substitution in (9) gives the phase velocity of the waves:

$$
\omega / k = [ (\overline {{\lambda}} / \rho) (1 - \Lambda^ {2}) ] ^ {\frac {1}{2}}.
$$

The surface propagation of these waves is restricted to piezoelectric media. As $\beta \rightarrow 0$ , the penetration depth $1 / \kappa \rightarrow \infty$ , and a bulk wave is formed.

---
