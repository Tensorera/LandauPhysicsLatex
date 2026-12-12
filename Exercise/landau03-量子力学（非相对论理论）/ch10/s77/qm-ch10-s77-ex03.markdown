## 题面

> [中文第 3 卷 · §77 · 第 3 题 · 原书 PDF 第 288 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s77-problems.tex) / [英文第 3 卷 · §77 · 第 3 题 · 原书 PDF 第 311 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s77-problems.tex)

求势阱中的电子在均匀交变电场 $\mathcal E(t)=\mathcal E_0\cos\omega t$ 作用下脱出势阱的概率，只需求到指数精度。设电场频率和振幅满足

$$
\hbar\omega\ll |E|,
\qquad
|e|\mathcal E_0\ll\frac{\hbar^2\kappa^3}{m},
\qquad
\kappa=\frac{\sqrt{2m|E|}}{\hbar},
$$

其中 $|E|$ 是电子的结合能，$m$ 是电子质量，$-|e|$ 是电子电荷。

例如，本题可描述经典强光场使单负离子电离的情形，此时势阱由电子与中性原子实的相互作用形成。

## 解答

### 解题思路

指数由电子从束缚态接入阱外运动时积累的虚作用量决定。阱外均匀电场可用只随时间变化的矢势表示，因此正则动量守恒，可以先对每个动量求复时间鞍点，再找出衰减最小的逸出轨道。

### 求阱外波与束缚态的匹配条件

按局域势阱模型处理，逸出区的阱势可以忽略，弱场下用未扰动的束缚能 $-|E|$ 匹配阱口的波函数。取 $z$ 轴沿 $t=0$ 时的电场方向，并用矢势 $A_z=-c\mathcal E_0\sin\omega t/\omega$ 描述电场，其中 $c$ 是光速。电子在阱外的哈密顿量为

$$
\hat H=\frac{1}{2m}
\left(-i\hbar\frac{\partial}{\partial z}-b\sin\omega t\right)^2,
\qquad
b=\frac{|e|\mathcal E_0}{\omega}.
$$

这里用了电子电荷 $-|e|$。若反向选取 $z$ 轴，括号内场项变为正号，最终指数相同。阱外哈密顿量与 $z$ 无关，因此正则动量 $p$ 守恒，瞬时动能为 $K(p,t)=(p-b\sin\omega t)^2/(2m)$。先考虑沿场运动。横向动量只会给 $K$ 加上正的常数，从而增大逸出指数。

以 $\Psi\propto\exp(iS/\hbar)$ 表示阱外波，把阱口取为 $z=0$。束缚态在阱口的时间因子为 $\exp(i|E|t/\hbar)$，故从阱口的复时刻 $t_s$ 到达 $(z,t)$ 的作用量可写成

$$
S(p,t_s;z,t)
=pz+|E|t_s-\int_{t_s}^{t} K(p,t')\,\mathrm dt'.
$$

对 $p$ 和 $t_s$ 取驻值，分别得到轨道方程和能量匹配条件

$$
z=\frac{1}{m}\int_{t_s}^{t}(p-b\sin\omega t')\,\mathrm dt',
\qquad
|E|+K(p,t_s)=0.
$$

后一式在实时间上无解，因为实动量对应的动能非负。衰减解取上半复时间平面中的鞍点，概率的指数因子为 $\exp(-2\operatorname{Im}S/\hbar)$。

### 选取衰减最小的逸出轨道

在逸出后的实轨道上取实正则动量 $p$。记 $\omega t_s=\theta+iu$，其中 $\theta$ 为实数，$u>0$。由 $p-b\sin(\theta+iu)=\pm i\sqrt{2m|E|}$ 得

$$
p=b\sin\theta\cosh u,\qquad
|\cos\theta|\sinh u=\gamma,
\qquad
\gamma=\frac{\sqrt{2m|E|}}{b}
=\frac{\omega\sqrt{2m|E|}}{|e|\mathcal E_0}.
$$

$\gamma$ 是束缚态的特征动量与场所赋予的振荡动量之比。根号只覆盖 $2m|E|$，$\omega$ 在根号外，这样 $\gamma$ 才是无量纲的。

沿实时间轴积分对 $\operatorname{Im}S$ 没有贡献。沿 $\omega t'=\theta+iv$ 的竖直线段积分，得到

$$
\operatorname{Im}S=\frac{1}{\omega}\int_0^u
\left[
|E|+\frac{(p-b\sin\theta\cosh v)^2}{2m}
-\frac{b^2\cos^2\theta\,\sinh^2v}{2m}
\right]\mathrm dv.
$$

令 $u_0=\operatorname{arsinh}\gamma$。由鞍点条件可知 $u\ge u_0$，且上式的被积函数在 $0\le v\le u$ 内非负。在公共区间 $0\le v\le u_0$ 内，它至少等于 $|E|-b^2\sinh^2v/(2m)$，因为平方项非负且 $\cos^2\theta\le 1$。当 $\theta=0$ 或 $\pi$ 时恰好达到这个下界，同时 $p=0$、$u=u_0$。所以决定总逸出概率指数的是场强绝对值达到峰值时的轨道。这一比较也适用于非零横向动量，只需把 $|E|$ 换成 $|E|+p_\perp^2/(2m)$，所得最小作用量随之增大。

以 $t=0$ 的场峰为例，$t_s=iu_0/\omega$。代入轨道方程可得实出口 $z=b(1-\cosh u_0)/(m\omega)<0$，位于电子受力的一侧。此处电子的瞬时机械速度为零，随后沿实时间轨道运动，概率流继承同一个指数因子。

### 计算指数并检验两个极限

最小虚作用量为

$$
\operatorname{Im}S_{\min}
=\frac{|E|}{\omega}\int_0^{u_0}
\left(1-\frac{\sinh^2v}{\gamma^2}\right)\mathrm dv.
$$

利用 $\sinh^2v=(\cosh 2v-1)/2$，以及 $\sinh u_0=\gamma$、$\cosh u_0=\sqrt{1+\gamma^2}$，得到

$$
w\sim\exp\left[-\frac{2|E|}{\hbar\omega}f(\gamma)\right],
\qquad
f(\gamma)=
\left(1+\frac{1}{2\gamma^2}\right)\operatorname{arsinh}\gamma
-\frac{\sqrt{1+\gamma^2}}{2\gamma}.
$$

这里的 $\sim$ 表示只保留指数。题设的两个小参数并未固定 $\gamma$ 的大小，因而可以考察两个极限。

当 $\gamma\ll1$ 时，积分上限 $u_0=\gamma+O(\gamma^3)$，代入 $\sinh v=v+O(v^3)$ 可得 $f(\gamma)=2\gamma/3+O(\gamma^3)$。因此

$$
w\sim\exp\left[-\frac{2\hbar^2\kappa^3}{3m|e|\mathcal E_0}\right],
$$

正好恢复制定场强为 $\mathcal E_0$ 时的弱场隧穿指数。当 $\gamma\gg1$ 时，$\operatorname{arsinh}\gamma=\ln(2\gamma)+O(\gamma^{-2})$，故

$$
f(\gamma)=\ln(2\gamma)-\frac12+
O\left(\frac{\ln\gamma}{\gamma^2}\right).
$$

准经典指数近似要求 $2|E|f(\gamma)/(\hbar\omega)\gg1$。在小 $\gamma$ 端，这由弱场条件保证。在 $\gamma$ 固定为正值或很大的情况下，题设的 $\hbar\omega\ll |E|$ 使指数的绝对值很大。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. With the conditions stated, the removal probability $w$ is exponentially small. To calculate just the exponent (not the coefficient of the exponential), it is sufficient to regard the motion as one-dimensional in the direction of the field (the $z$ -axis).

It will be convenient to describe the electric field by a vector (not scalar) potential,

$A_{z} = A = -(c\mathcal{E}_{0}\omega)\sin \omega t.$ Then the Hamiltonian of the electron in the region outside the well is

$$
\hat {H} = \frac {1}{2 m} \left(- i \hbar \frac {\hat {c}}{\hat {c} z} + \frac {| e | \delta_ {0}}{\omega} \sin \omega t\right) ^ {2};
$$

see (111.3). It does not contain z. With the dimensionless variables and parameters

$$
\tau = \frac {h \kappa^ {2}}{2 m} t, \quad \eta = 2 \kappa z, \quad \Omega = \frac {2 m \omega}{h \kappa^ {2}} = \frac {h \omega}{| E |}, \quad F = \frac {| e | m \delta_ {0}}{h ^ {2} \kappa^ {3}},
$$

we can write Schrödinger's equation in the form

$$
\frac {1}{4} i \frac {\partial \Psi}{\partial t} = - \left(\frac {\hat {c}}{\hat {c} \eta} + \frac {i F}{\Omega} \sin \Omega \tau\right) ^ {2} \Psi .
$$

The boundary condition is that the solution $\Psi(\eta, \tau)$ with $\eta \to 0$ should be the same as the electron wave function in the well (with energy $E = -|E|$ ), unperturbed by the wave:

$$
\Psi \rightarrow e ^ {i t} \quad \text { as } \quad \eta \rightarrow 0.\tag{7}
$$

Since the problem is quasi-classical, we seek the solution (with exponential accuracy) in the form $\Psi = \exp(iS)$ , where $S(\eta, \tau)$ is the classical action. Since the Hamiltonian is independent of the coordinate $\eta$ , the generalized momentum $p_{\eta} = p$ is conserved along the classical path, so that

$$
S = - \int_ {t _ {*}} ^ {t} H (p, \tau^ {\prime}) \mathrm{d} \tau^ {\prime} + \eta p + A, \quad H (p, \tau) = 4 \left(p + \frac {F}{\Omega} \sin \Omega \tau\right) ^ {2},\tag{8}
$$

where $A$ and $\tau_0$ are constants. From the significance of the action as a function of the coordinates (see Mechanics, §43), we must take $p$ as the value which brings the path to the specified point $\eta$ at time $\tau$ , i.e. regard $p$ as a function of $\eta$ and $\tau$ determined by the equation of motion $\partial S/\partial p = \text{constant}$ :

$$
\eta = \int_ {t _ {0}} ^ {t} \frac {\partial H (p , \tau^ {\prime})}{\partial p} d \tau^ {\prime};\tag{9}
$$

the constant is chosen so that $\eta = 0$ for $\tau = \tau_0$ . Formulae (8) and (9) give the action as a function of the two constants $\tau_0$ and $A$ . In order to obtain a solution satisfying the condition (1) we must (as in finding the general integral of the Hamilton-Jacobi equation; see the footnote in Mechanics, §47) regard $A$ as a function of $\tau_0$ , and $\tau_0$ as a function of coordinate and time defined by

$$
\partial S / \partial \tau_ {0} = 0.\tag{10}
$$

It is evident that $A(\tau_0) = \tau_0$ ; then, for $\eta = 0$ and $\tau = \tau_0$ , we have $S = \tau_0$ , i.e. $S = \tau$ in accordance with the condition (7). Equation (10) then becomes

$$
H (p, \tau_ {0}) + 1 = 0.\tag{11}
$$

Equations (9) and (11) together determine the functions $\tau_0(\eta, \tau)$ and $p(\eta, \tau)$ , and hence (after substitution in (8)) the wave function $\Psi(\eta, \tau)$ .

The required probability $w$ is proportional to the current density along the $z$ -axis. In the classically accessible region, this is $t_{z}|\hat{u}|^{2}$ . The coordinate value at which this region begins is given by the point where in $S$ ceases to increase. At that point $(\partial \operatorname{im} S / \partial n)_{\tau} = 0$ , and since $\partial S / \partial v = p$ , im $p = 0$ ; from (9) and (11) it then follows that re $p = 0$ also. From this condition we find the value of $\tau_{e_0}$ , and substituting $p = 0$ in (11) gives

$$
\frac {4 F ^ {2}}{\Omega^ {2}} \sin^ {2} \Omega \tau_ {0} = - 1,
$$

whence

$$
\Omega \tau_ {0} = i \sinh^ {- 1} \gamma , \quad \gamma = \frac {\Omega}{2 F} = \frac {\sqrt {(2 m | E |) \omega}}{| e | \mathcal {E} _ {0}};
$$

the fact that the "time" $\tau_0$ is imaginary corresponds to the classical impossibility of the process. Finally

$$
w \sim \exp \left\{- 2 \mathrm{im} \left[ \int_ {t} ^ {t _ {0}} \frac {4 F ^ {2}}{\Omega^ {2}} \sin^ {2} \Omega r ^ {\prime} \mathrm{d} r ^ {\prime} + \tau_ {0} \right] \right\},
$$

and $\tau$ may be taken to have any real value; the imaginary part of the integral is unaffected. Calculation of the integral gives

$$
w \sim \exp \left\{- \frac {2 | E |}{h \omega} f (\gamma) \right\}, \quad f (\gamma) = \left(1 + \frac {1}{2 \gamma^ {2}}\right) \sinh^ {- 1} \gamma - \frac {\sqrt {(1 + \gamma^ {2})}}{2 \gamma}.\tag{12}
$$

The limiting forms of the function $f(\gamma)$ are

$$
\begin{array}{r l} f (\gamma) \approx \frac {2}{3} \gamma & \text {   for   } \quad \gamma \ll 1, \\ \approx \log 2 \gamma - \frac {1}{2} & \text {   for   } \quad \gamma \gg 1. \end{array}
$$

The limiting value of $w$ as $\gamma \to 0$ corresponds to the probability of removal of the particle from the potential well by a constant field.

Formula (12) is applicable if the exponent is large. For this we must in any case have $\hbar \omega \ll |E|$ .

Original footnotes

† This may refer, for example, to the ionization of a singly charged negative ion by an intense light-wave; here the potential well is created by the interaction of the electron with the neutral remainder of the atom. The condition $\hbar\omega\ll|E|$ then ensures that the field of the electromagnetic wave may be treated classically.

[Source: Quantum Mechanics, §77, Problem 3, English PDF pp. 311–313.]

---
