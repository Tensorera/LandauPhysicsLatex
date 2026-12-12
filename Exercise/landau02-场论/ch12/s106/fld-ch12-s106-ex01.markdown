## 题面

> [中文第 2 卷 · §106 · 第 1 题 · 原书 PDF 第 392 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s106-problems.tex) / [英文第 2 卷 · §106 · 第 1 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s106-problems.tex)

求牛顿近似中引力场的作用量。

## 解答

### 解题思路

在牛顿近似下，场变量是标量引力势 $\varphi$。把弱场度规代入引力作用量，保留空间梯度的最低非零阶，再用物质耦合所给出的泊松方程核对作用量的符号和系数。

### 从弱场度规求场作用量

设 $k$ 为引力常量，$c$ 为光速，$u=\varphi/c^2$。在牛顿近似下，度规可取为

$$
\mathrm ds^2=(1+2u)c^2\mathrm dt^2
-(1-2u)\delta_{ij}\,\mathrm dx^i\mathrm dx^j.
$$

记时间方向的 lapse 函数为 $N=\sqrt{g_{00}}=1+u+O(u^2)$，正定空间度规为 $\gamma_{ij}=e^{2\psi}\delta_{ij}$，其中 $\psi=-u+O(u^2)$。牛顿近似只需保留空间曲率项。舍去边界项后，引力作用量的这一部分为

$$
S_{\mathrm g}=\frac{c^4}{16\pi k}\int
 N\sqrt{\det\gamma}\,{}^{(3)}R\,\mathrm dV\,\mathrm dt,
$$

其中 $\mathrm dV=\mathrm d^3x$，空间标量曲率采用球面曲率为正的约定。三维共形度规的曲率为

$$
{}^{(3)}R=e^{-2\psi}
\bigl[-4\Delta\psi-2(\nabla\psi)^2\bigr],
\qquad
\sqrt{\det\gamma}=e^{3\psi}.
$$

这里的 $\nabla$ 和 $\Delta=\nabla^2$ 都按平直空间坐标计算。对含 $\Delta\psi$ 的项分部积分，空间被积式化为

$$
\begin{aligned}
&4\nabla(Ne^\psi)\cdot\nabla\psi
-2Ne^\psi(\nabla\psi)^2\\
&\qquad
=4e^\psi\nabla N\cdot\nabla\psi+2Ne^\psi(\nabla\psi)^2
=-2(\nabla u)^2
\end{aligned}
$$

至二次阶。最后一步用了 $\nabla N=\nabla u+O(u\nabla u)$ 和 $\nabla\psi=-\nabla u+O(u\nabla u)$。于是牛顿引力场的作用量是

$$
\boxed{
S_{\mathrm g}
=-\frac{1}{8\pi k}\int(\nabla\varphi)^2\,\mathrm dV\,\mathrm dt
}.
$$

给出的中、英文在中间量 $G$ 的符号上相反，却写出了相同的 $S_{\mathrm g}$。判断 $G$ 的符号须同时知道其定义和它在作用量中的整体前因子。这里采用的空间曲率约定已明确，而最终作用量的相对符号可以直接由物质耦合和泊松方程确定。

### 泊松方程与引力能

设物质的质量密度为 $\mu$，速度为 $\mathbf v$。略去常数静质量项，单位质量物质的拉格朗日函数为 $v^2/2-\varphi$，所以总作用量为

$$
S=\int\left[
\frac{\mu v^2}{2}-\mu\varphi
-\frac{(\nabla\varphi)^2}{8\pi k}
\right]\mathrm dV\,\mathrm dt.
$$

固定物质分布，对 $\varphi$ 作变分，并令边界上的 $\delta\varphi$ 为零。分部积分给出

$$
\delta S
=\int\left[
-\mu+\frac{\Delta\varphi}{4\pi k}
\right]\delta\varphi\,\mathrm dV\,\mathrm dt,
\qquad
\Delta\varphi=4\pi k\mu.
$$

对于孤立的点质量 $m$，该方程给出 $\varphi=-km/r$，相应加速度 $-\nabla\varphi$ 指向质量所在处。这个检验固定了场项相对于物质耦合项的符号。

拉格朗日密度不含 $\partial_t\varphi$，所以能量密度由物质动能、耦合能和梯度项组成，即 $\mu v^2/2+\mu\varphi+(\nabla\varphi)^2/(8\pi k)$。计算全空间总能量时，用泊松方程和孤立系统的无穷远边界条件得到

$$
\int\mu\varphi\,\mathrm dV
=\frac{1}{4\pi k}\int\varphi\Delta\varphi\,\mathrm dV
=-\frac{1}{4\pi k}\int(\nabla\varphi)^2\,\mathrm dV.
$$

因此可将总能量和引力势能分别写成

$$
E=\int\left[\frac{\mu v^2}{2}
-\frac{(\nabla\varphi)^2}{8\pi k}\right]\mathrm dV,
\qquad
U=\frac12\int\mu\varphi\,\mathrm dV
=-\frac{1}{8\pi k}\int(\nabla\varphi)^2\,\mathrm dV.
$$

在这种把物质与引力势的耦合项一并计入引力能的写法中，引力能密度为 $-(\nabla\varphi)^2/(8\pi k)$。它包含物质耦合的贡献，不能直接认作引力能动赝张量的单独分量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Using the $g_{ik}$ from (106.3), we find from the general formula (93.3), $G = -(2 / c^4)(\nabla \varphi)^2$ , so that the action for the field is

$$
S _ {g} = - \frac {1}{8 \pi k} \int \int (\nabla \varphi) ^ {2} d V d t.
$$

The total action, for the field plus the masses distributed in space with density $\mu$ , is:

$$
S = \int \int \left[ \frac {\mu v ^ {2}}{2} - \mu \varphi - \frac {1}{8 \pi k} (\nabla \varphi) ^ {2} \right] d V d t.\tag{1}
$$

One easily verifies that variation of $S$ with respect to $\varphi$ gives the Poisson equation (96.2), as it should.

The energy density is found from the Lagrangian density $\Lambda$ [the integrand in (1)] by using the general formula (32.5), which reduces in the present case (because of the absence of time derivatives of $\varphi$ in $\triangle$ ) to changing the signs of the second and third terms. Integrating the energy density over all space, where we substitute $\mu\varphi = (1/4\pi k)\varphi\triangle\varphi$ in the second term and integrate by parts, we finally obtain the total energy of field plus matter in the form

$$
\int \left[ \frac {\mu v ^ {2}}{2} - \frac {1}{8 \pi k} (\nabla \varphi) ^ {2} \right] d V.
$$

Consequently the energy density of the gravitational field in the Newtonian theory is $W = -(1/8\pi k)(\nabla \varphi)^2. \ddagger$

[Source: The Classical Theory of Fields, §106, Problem 1, English PDF p. 342.]

---
