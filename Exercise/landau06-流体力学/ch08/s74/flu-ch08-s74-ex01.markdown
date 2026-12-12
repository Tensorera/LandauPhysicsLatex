## 题面

> [中文第 6 卷 · §74 · 第 1 题 · 原书 PDF 第 337 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex) / [英文第 6 卷 · §74 · 第 1 题 · 原书 PDF 第 298 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex)

一个半径为 $R$ 的球体以角频率 $\omega$ 作小幅简谐平动。声波的波长与球半径大小相当。求球体的总声辐射功率。

## 解答

### 解题思路

球面法向速度是平动速度沿半径的投影，因此声场具有偶极角分布。先用球面的速度条件确定向外传播的偶极振幅，再对远场的平均能流作球面积分。

### 求球外速度势

设 $\rho$ 为流体的平衡密度，$c$ 为声速，$k=\omega/c$。用复数表示球速 $\boldsymbol u(t)=\boldsymbol u_0e^{-i\omega t}$，物理量取实部。振幅足够小时，可在平衡球面 $r=R$ 上施加线性化的法向速度条件。令 $\boldsymbol n=\boldsymbol r/r$，则

$$
\left.\partial_r\varphi\right|_{r=R}=\boldsymbol u(t)\cdot\boldsymbol n.
$$

球外的速度势满足 $(\nabla^2+k^2)\varphi=0$。取向外球面波 $e^{ikr}/r$ 沿 $\boldsymbol u$ 的方向导数，即可得到所需的角分布。令

$$
\varphi=(\boldsymbol u\cdot\boldsymbol n)g'(r),\qquad
g(r)=B\,\frac{e^{ik(r-R)}}{r}.
$$

径向函数的二阶导数在球面上为

$$
g''(R)=\frac{B}{R^3}\bigl(2-2ikR-k^2R^2\bigr).
$$

因此 $g''(R)=1$ 给出 $B=R^3/D$，其中 $D=2-2ikR-k^2R^2$。球外的速度势为

$$
\varphi=(\boldsymbol u\cdot\boldsymbol n)\,
\frac{R^3 e^{ik(r-R)}(ikr-1)}{D r^2}.
$$

### 积分远场能流

当 $kr\gg1$ 时，势的主项为 $ik R^3(\boldsymbol u\cdot\boldsymbol n)e^{ik(r-R)}/(D r)$，径向流速满足 $v_r\simeq ik\varphi$。压强扰动为 $p'=-\rho\,\partial_t\varphi=i\rho\omega\varphi$，故远场中 $p'\simeq\rho c v_r$。用复数振幅计算周期平均时，径向能流密度为 $\rho c|v_r|^2/2$。于是

$$
I=\frac{\rho c k^4R^6}{2|D|^2}
\int_{S^2}|\boldsymbol u_0\cdot\boldsymbol n|^2\,\mathrm d\Omega.
$$

由 $\int_{S^2}n_i n_j\,\mathrm d\Omega=(4\pi/3)\delta_{ij}$，角积分等于 $(4\pi/3)|\boldsymbol u_0|^2$。再用 $|D|^2=(2-k^2R^2)^2+4k^2R^2=4+(kR)^4$，得到

$$
\boxed{
I=\frac{2\pi\rho}{3c^3}|\boldsymbol u_0|^2
\frac{R^6\omega^4}{4+(\omega R/c)^4}.
}
$$

这是一整个球面上的平均功率。两种极限为

$$
\begin{aligned}
kR\ll1:\qquad I&\simeq\frac{\pi\rho R^6}{6c^3}\omega^4|\boldsymbol u_0|^2,\\
kR\gg1:\qquad I&\simeq\frac{2\pi\rho c}{3}R^2|\boldsymbol u_0|^2.
\end{aligned}
$$

### 球面压力给出的流体作用力

在 $r=R$ 处，压力扰动为 $p'=i\rho\omega R(ikR-1)(\boldsymbol u\cdot\boldsymbol n)/D$。压力沿内法线作用在球上，因此对 $-p'\boldsymbol n$ 作球面积分。令 $x=kR$，得到

$$
\boldsymbol F
=\frac{4\pi}{3}\rho\omega R^3\frac{x+i}{2-2ix-x^2}\boldsymbol u
=\frac{4\pi}{3}\rho\omega R^3
\frac{-x^3+i(2+x^2)}{4+x^4}\,\boldsymbol u .
$$

与球速同相的系数为负，虚部给出与球速相差四分之一周期的力。取实部后作周期平均，流体作用力对球做功的平均功率为 $\tfrac12\operatorname{Re}(\boldsymbol F_0\cdot\boldsymbol u_0^*)=-I$，其中 $\boldsymbol F_0$ 是力的复振幅。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We write the velocity of the sphere in the form $\mathbf{u} = \mathbf{u}_0 e^{-i\omega t}$ , then $\phi$ depends on the time through a factor $e^{-i\omega t}$ also, and satisfies the equation $\triangle \phi + k^2 \phi = 0$ , where $k = \omega / c$ . We seek a solution in the form $\phi = \mathbf{u} \cdot \operatorname{grad} f(r)$ , the origin being taken at the instantaneous position of the centre of the sphere. For $f$ we obtain the equation $\mathbf{u} \cdot \operatorname{grad} (\triangle f + k^2 f) = 0$ , whence $\triangle f + k^2 f = \text{constant}$ . Apart from an unimportant additive constant, we therefore have $f = Ae^{ikr} / r$ . The constant $A$ is determined from the condition $\partial \phi / \partial r = u_r$ for $r = R$ , and the result is

$$
\phi = \mathbf {u} \cdot \mathbf {r} e ^ {i k (r - R)} \left(\frac {R}{r}\right) ^ {3} \frac {i k r - 1}{2 - 2 i k R - k ^ {2} R ^ {2}}.
$$

Thus we have dipole emission. At sufficiently large distances from the sphere, we can neglect unity in comparison with $ikr$ , and $\phi$ takes the form (74.11), the vector $\mathring{\mathbf{A}}$ being

$$
\dot {\mathbf {A}} = - \mathbf {u} e ^ {i k (r - R)} R ^ {3} \frac {i \omega}{2 - 2 i k R - k ^ {2} R ^ {2}}.
$$

Noticing that $(\mathrm{re}\ddot{\mathbf{A}})^2 = \frac{1}{2} |\ddot{\mathbf{A}}|^2$ , we obtain for the total emission, by (74.13),

$$
I = \frac {2 \pi \rho}{3 c ^ {3}} | \mathbf {u} _ {0} | ^ {2} \frac {R ^ {6} \omega^ {4}}{4 + (\omega R / c) ^ {4}}.
$$

For $\omega R / c \ll 1$ , this expression becomes $I = \pi \rho R^6 |\mathfrak{u}_0|^2 \omega^4 / 6c^3$ , a result which could also be obtained by directly substituting in (74.13) the expression $\mathbf{A} = \frac{1}{2} R^3 \mathbf{u}$ from §11, Problem 1. For $\omega R / c \gg 1$ we have $I = 2\pi \rho c R^2 |\mathfrak{u}_0|^2 / 3$ , corresponding to formula (74.4).

The drag force acting on the sphere is obtained by integrating over the surface of the sphere the component of the pressure forces $(p' = -\rho (\phi')_{r = R})$ in the direction of $\mathbf{u}$ , and is

$$
\mathbf {F} = \frac {4 \pi}{3} \rho \omega R ^ {3} \mathbf {u} \frac {- k ^ {3} R ^ {3} + i (2 + k ^ {2} R ^ {2})}{4 + k ^ {4} R ^ {4}};
$$

see the end of §24 concerning the meaning of a complex drag force.

---
