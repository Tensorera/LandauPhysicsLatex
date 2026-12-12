## 题面

> [中文第 6 卷 · §84 · 第 1 题 · 原书 PDF 第 382 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch09-ex-s84-problems.tex) / [英文第 6 卷 · §84 · 第 1 题 · 原书 PDF 第 334 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch09-ex-s84-problems.tex)

研究均匀可压缩介质（气体或液体）中的平面切向间断对无穷小扰动的稳定性。

## 解答

### 解题思路

界面波纹的位移通过运动学条件决定两侧流体的法向速度，再由欧拉方程把法向速度换成压强扰动。用界面上的压强连续条件求频率，并检查所得增长模态是否确实向两侧远处衰减。

### 界面条件与色散方程

令未扰动界面为 $z=0$。在介质 2 的静止系中，下半空间 $z<0$ 的速度为零，上半空间 $z>0$ 的速度为 $\mathbf v$，且 $\mathbf v$ 平行于界面。两侧是同一均匀介质，未扰动密度和声速分别为 $\rho$ 和 $c$。设界面位移为

$$
\zeta(\mathbf r_\parallel,t)
=\zeta_0 e^{\mathrm i(\mathbf q\cdot\mathbf r_\parallel-\omega t)},
\qquad
\mathbf r_\parallel=(x,y),\qquad q=|\mathbf q|>0.
$$

记 $\varphi$ 为 $\mathbf q$ 与 $\mathbf v$ 的夹角，并定义速度跃变沿波矢的投影及两侧的随流频率

$$
u=\frac{\mathbf q\cdot\mathbf v}{q}=v\cos\varphi,\qquad
\Omega_1=\omega-qu,\qquad \Omega_2=\omega.
$$

在第 $j$ 侧，令 $D_j=\partial_t+\mathbf v_j\cdot\nabla$。线性化连续性方程、欧拉方程及声学关系为

$$
D_j\rho'_j+\rho\,\nabla\cdot\mathbf v'_j=0,\qquad
\rho D_j\mathbf v'_j=-\nabla p'_j,\qquad
p'_j=c^2\rho'_j.
$$

消去密度和速度扰动，得到 $(D_j^2-c^2\nabla^2)p'_j=0$。对增长模态 $\operatorname{Im}\omega>0$，压强在两侧都须向远处衰减。略去共同的沿面与时间因子，写成

$$
p'_1=P_1 e^{-\alpha_1 z},\qquad
p'_2=P_2 e^{\alpha_2 z},\qquad
\alpha_j^2=q^2-\frac{\Omega_j^2}{c^2},
\qquad \operatorname{Re}\alpha_j>0.
$$

界面是物质面，所以 $v'_{jz}(0)=D_j\zeta$。法向欧拉方程随即给出

$$
\left.\partial_z p'_j\right|_{z=0}
=-\rho D_jv'_{jz}(0)
=\rho\Omega_j^2\zeta
$$

其中最后一步使用了 $D_j\zeta=-\mathrm i\Omega_j\zeta$。取振幅后，上侧有 $-\alpha_1 P_1=\rho\Omega_1^2\zeta_0$，下侧有 $\alpha_2 P_2=\rho\Omega_2^2\zeta_0$。两侧平衡压强均匀，故界面上的压强连续条件就是 $P_1=P_2$。于是非零波纹满足

$$
\frac{\alpha_1}{\Omega_1^2}+\frac{\alpha_2}{\Omega_2^2}=0.
\tag{1}
$$

速度跃变只通过 $\mathbf q\cdot\mathbf v$ 进入这些方程，因此斜向扰动与沿流扰动可以用同一方程处理。

### 求根并判定增长范围

平方消去 $\alpha_j$，由 $\alpha_1^2/\Omega_1^4=\alpha_2^2/\Omega_2^4$ 得

$$
\left(\frac{1}{\omega^2}-\frac{1}{(\omega-qu)^2}\right)
\left(\frac{1}{c^2q^2}-\frac{1}{\omega^2}
-\frac{1}{(\omega-qu)^2}\right)=0.
\tag{2}
$$

先取 $u\ne0$。第一个因式只给出实频率 $\omega=qu/2$。对第二个因式，令 $X=\omega/q-u/2$，则

$$
\frac{1}{c^2}
=\frac{1}{(X+u/2)^2}+\frac{1}{(X-u/2)^2},
\qquad
\left(X^2-\frac{u^2}{4}\right)^2
=2c^2\left(X^2+\frac{u^2}{4}\right).
$$

把它作为 $X^2$ 的二次方程求解，得到

$$
X^2=c^2+\frac{u^2}{4}\pm c\sqrt{c^2+u^2}.
$$

带加号的一支恒为正。带减号的一支的符号可由下式判定

$$
\left(c^2+\frac{u^2}{4}\right)^2-c^2(c^2+u^2)
=\frac{u^2}{16}(u^2-8c^2).
$$

因此当 $0<|u|<2\sqrt2\,c$ 时，带减号的一支产生一对复频率，其中增长根为

$$
\omega=\frac{qu}{2}
+\mathrm i q\sqrt{c\sqrt{c^2+u^2}-c^2-\frac{u^2}{4}}.
\tag{3}
$$

还须检查平方前的条件。取两侧的衰减平方根，并沿区间 $0<|u|<2\sqrt2\,c$ 考察式（3）。平方后的方程说明 $\alpha_1/\Omega_1^2$ 与 $\alpha_2/\Omega_2^2$ 的比值只能是 $+1$ 或 $-1$。当 $|u|/c\to0$ 时，$\alpha_j\to q$，而 $\Omega_2\simeq q(u+\mathrm i|u|)/2$、$\Omega_1\simeq q(-u+\mathrm i|u|)/2$，两者的平方之比趋于 $-1$。在整个开区间内 $\operatorname{Im}\omega>0$，两项连续、有限且非零，故比值始终为 $-1$。增长根确实满足式（1）。

令 $v_k=2\sqrt2\,c$。给定方向的波纹存在指数增长模态的条件为

$$
\boxed{0<|v\cos\varphi|<v_k.}
$$

投影取绝对值是因为反转 $\mathbf q$ 只改变相位传播方向，增长率不变。恰在 $|v\cos\varphi|=v_k$ 时，式（3）的增长率降为零。若 $u=0$，两侧的随流频率相等，式（1）对 $\operatorname{Im}\omega>0$ 无解；此时允许静止波纹，含频率倒数的式（2）不能用来判定 $\omega=0$。

只要速度跃变非零，三维空间中总能选择近乎垂直于 $\mathbf v$ 的波矢，使其速度投影非零而又低于临界值。因此切向间断总存在不稳定的斜向扰动。若限制波矢平行于速度跃变，则只有 $0<v<v_k$ 时才有上述指数增长。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The calculations are similar to those in §29 for an incompressible fluid. As there, the z-axis is taken to be normal to the surface.

In medium 2 (velocity $\mathbf{v}_2 = 0, z < 0$ ), the pressure satisfies the equation

$$
\tilde {p} _ {2} ^ {\prime} - c ^ {2} \triangle p _ {2} ^ {\prime} = 0
$$

instead of Laplace's equation (29.2) for an incompressible fluid. We seek $p'_{2}$ in the form

$$
p _ {2} ^ {\prime} = \text { constant } \times \exp (- i \omega t + i q x + i \kappa_ {2} z),
$$

where the wave number of the surface "ripples" is denoted by $q$ , instead of $k$ as in §29; if $\kappa_{2}$ is complex, it must be chosen so that $\operatorname{im} \kappa_{2} < 0$ . The wave equation gives

$$
\omega^ {2} = c ^ {2} (q ^ {2} + \kappa_ {2} ^ {2}).\tag{1}
$$

Instead of (29.7), we now find by the same procedure

$$
p _ {2} ^ {\prime} = \zeta \rho \omega^ {2} / i \kappa_ {2}.
$$

In medium 1, moving with velocity $\mathbf{v}_1 = \mathbf{v}$ ( $z > 0$ ), we seek $p'_1$ in the form

$$
p _ {1} ^ {\prime} = \text { constant } \times \exp (- i \omega t + i q x - i \kappa_ {1} z).
$$

To simplify the derivations, we first assume that v also is in the x-direction. The relation between $\omega$ , q and $\kappa_{1}$

$$
(\omega - v q) ^ {2} = c ^ {2} (q ^ {2} + \kappa_ {1} ^ {2});\tag{2}
$$

cf. (68.1). Instead of (29.6), we now have

$$
p _ {1} ^ {\prime} = - \zeta (\omega - q v) ^ {2} \rho / i \kappa_ {1},
$$

and the condition $p'_{1} = p'_{2}$ gives

$$
\frac {\kappa_ {1}}{(\omega - q v) ^ {2}} + \frac {\kappa_ {2}}{\omega^ {2}} = 0.\tag{3}
$$

The assumption made above concerning the direction of v can be avoided if we note that the unperturbed velocity appears in the original linearized continuity equation and Euler's equation only as v·grad, in the terms v·grad p' and (v·grad)v' respectively. Hence, to change to an arbitrary direction of v (in the xy-plane) it is sufficient to replace v in (1)-(3) by v cos φ, where φ is the angle between v and q; see the second footnote to §29.

Eliminating $\kappa_{1}$ and $\kappa_{2}$ from (1)–(3), we get the following dispersion relation for the perturbation frequency $\omega$ in terms of the wave number q:

$$
\left[ \frac {1}{\omega^ {2}} - \frac {1}{(\omega - q v \cos \phi) ^ {2}} \right] \left[ \frac {1}{c ^ {2} q ^ {2}} - \frac {1}{\omega^ {2}} - \frac {1}{(\omega - q v \cos \phi) ^ {2}} \right] = 0.\tag{4}
$$

The zero of the first factor,

$$
\omega = \frac {1}{2} q v \cos \phi ,\tag{5}
$$

is always real. The zeros of the second factor are

$$
\omega = \frac {1}{2} q v \cos \phi \pm q \sqrt {\left[ \frac {1}{4} v ^ {2} \cos^ {2} \phi + c ^ {2} \pm c \sqrt {\left(c ^ {2} + v ^ {2} \cos^ {2} \phi\right)} \right]};\tag{6}
$$

they are real only if $v \cos \phi > v_k$ , where

$$
v _ {k} = c \sqrt {8}.\tag{7}
$$

Thus, when $v \cos \phi < v_k$ , the dispersion relation has a pair of complex conjugate roots, one of which has im $\omega > 0$ ; the corresponding perturbations cause instability. When $v < v_k$ , these are perturbations with any angle $\phi$ ; when $v > v_k$ , only those with $\cos \phi < v_k / k$ are unstable. The tangential discontinuity is therefore always unstable. The fact of instability (though not the perturbations which cause it) is evident from that which occurs in an incompressible fluid, coupled with the fact that $v$ appears in the dispersion relation only in the combination $v\cos \phi$ : whatever the value of $v$ , there must be angles $\phi$ for which $v\cos \phi \ll c$ , and the fluid therefore behaves like an incompressible one with respect to such perturbations. $\dagger$

<!-- Source footnote, PDF p. 335 -->
† The value (7) was derived by L. D. Landau (1944). The need to allow for the non-collinearity of v and q in this problem was noted by S. I. Syrovat'skii (1954).

---
