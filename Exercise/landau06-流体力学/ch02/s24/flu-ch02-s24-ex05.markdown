## 题面

> [中文第 6 卷 · §24 · 第 5 题 · 原书 PDF 第 114 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex) / [英文第 6 卷 · §24 · 第 5 题 · 原书 PDF 第 101 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex)

一个半径为 $R$ 的球在远处静止的黏性流体中作简谐平移振动。求流体作用于球的阻力。采用本节的线性振动流动近似，并沿用式（24.4）的 $k$ 和 $\delta$。

## 解答

### 解题思路

先用双旋度表示球外速度，使它自动满足不可压缩条件。给动量方程取旋度以消去压强，求出径向函数后，再由球面无滑移条件确定常数，最后把压力与黏性牵引都积分到球面上。

### 球外速度与无滑移条件

设球速为 $\mathbf u(t)=\operatorname{Re}(\mathbf u_0e^{-i\omega t})$。以瞬时球心为原点，在线性近似中略去坐标平移产生的二阶对流项。记 $r$ 为距球心的距离，$\mathbf n$ 为径向单位矢量。流速和压强扰动的复振幅分别记作 $\mathbf V$ 和 $p_\omega$，满足

$$
-i\omega\mathbf V=-\frac{1}{\rho}\nabla p_\omega+\nu\Delta\mathbf V,
\qquad
\nabla\cdot\mathbf V=0.
$$

平移边界条件的角向依赖由常矢量 $\mathbf u_0$ 决定，取 $\mathbf V=\nabla\times\nabla\times(f(r)\mathbf u_0)$。记 $g=\Delta f$。有 $\nabla\times\mathbf V=-\nabla g\times\mathbf u_0$，所以消去压强后，$\nabla[(\Delta+k^2)g]\times\mathbf u_0=0$。括号内是径向函数，故为常数。该常数可通过给 $f$ 加一个不影响速度的常数倍 $r^2$ 项再配合远场条件来审视：若 $(\Delta+k^2)g$ 为非零常数，$g$ 含常数项，它对应的 $f\propto r^2$ 会产生均匀流。远处流体静止，故该项系数为零。于是

$$
(\Delta+k^2)g=0,\qquad
g=\frac{D e^{ikr}}{r}.
$$

这里取 $e^{ikr}$ 是因为 $\operatorname{Im}k>0$，它随 $r$ 衰减，另一支 $e^{-ikr}$ 则增长。令 $D=ik a$，积分 $(r^2 f')'=r^2g$ 得

$$
f'(r)=\frac{a e^{ikr}(r-1/(ik))+b}{r^2}.
$$

用双旋度恒等式展开速度，记 $\mathbf u_{0t}=\mathbf u_0-\mathbf n(\mathbf u_0\cdot\mathbf n)$，则

$$
\mathbf V=A(r)\mathbf u_{0t}+C(r)(\mathbf u_0\cdot\mathbf n)\mathbf n,\qquad
A=\frac{f'}r-g,\qquad C=-\frac{2f'}r.
$$

球面无滑移要求 $A(R)=C(R)=1$，故 $f'(R)=-R/2$、$g(R)=-3/2$。先由 $g(R)$ 求 $a$，再由 $f'(R)$ 求 $b$，得到

$$
a=-\frac{3R}{2ik}e^{-ikR},\qquad
b=-\frac{R^3}{2}\left(1-\frac{3}{ikR}-\frac{3}{k^2R^2}\right).
$$

### 压力与黏性牵引的球面积分

由动量方程，$\nabla p_\omega/\rho=(\nu\Delta+i\omega)\mathbf V$。令 $H=\nu g+i\omega f$，则 $\Delta H=0$。双旋度展开后只剩梯度项 $\nabla(\mathbf u_0\cdot\nabla H)$。把 $g$ 和 $f'$ 代入 $H'$，其中的指数项因 $i\omega=\nu k^2$ 相消，故

$$
H'=\frac{i\omega b}{r^2},\qquad
p_\omega(R)=\frac{\rho i\omega b}{R^2}(\mathbf u_0\cdot\mathbf n).
$$

在球面上，$f''=g-2f'/r=-1/2$，所以 $C'(R)=0$，法向黏性应力为零。切向牵引的系数为 $\eta[A'+(C-A)/R]$。其中 $(C-A)/R$ 来自球面上法向速度的切向梯度和切向速度的曲率项，在 $A=C=1$ 时相消。又因 $(f'/r)'(R)=0$，所以 $A'(R)=-g'(R)$。流体作用于球面单位面积的牵引为

$$
\mathbf t_\omega=-p_\omega\mathbf n-\eta g'(R)\mathbf u_{0t},
\qquad
g'(R)=-\frac32\left(ik-\frac1R\right).
$$

球面对称性给出 $\int \mathbf n(\mathbf u_0\cdot\mathbf n)\,dS=(4\pi R^2/3)\mathbf u_0$，从而 $\int\mathbf u_{0t}\,dS=(8\pi R^2/3)\mathbf u_0$。因此流体对球的总力复振幅为

$$
\begin{aligned}
\mathbf F_{\mathrm{流},\omega}
&=-\frac{4\pi}{3}\rho i\omega b\,\mathbf u_0
  -\frac{8\pi R^2}{3}\eta g'(R)\mathbf u_0\\
&=-\left[6\pi\eta R(1-ikR)-i\omega\frac{2\pi}{3}\rho R^3\right]\mathbf u_0.
\end{aligned}
$$

### 实时阻力及低频、高频极限

用 $\mathbf F=-\mathbf F_{\mathrm{流}}$ 表示阻力的反号量，即外力为抵消流体作用所需提供的部分。把 $-ik=(1-i)/\delta$ 代入，并用 $-i\omega\mathbf u_0$ 表示加速度的复振幅，得到

$$
\mathbf F
=6\pi\eta R\left(1+\frac{R}{\delta}\right)\mathbf u
+3\pi R^2\sqrt{\frac{2\eta\rho}{\omega}}
\left(1+\frac{2R}{9\delta}\right)\dot{\mathbf u}.
$$

当 $\omega\to0$ 时，对给定速度幅值有 $|\dot{\mathbf u}|$ 的幅值为 $\omega|\mathbf u_0|$，故频率相关的修正和惯性项均消失，留下斯托克斯阻力 $6\pi\eta R\mathbf u$。

当 $R/\delta\gg1$ 时，指数项以 $e^{ik(r-R)}$ 的形式局限在球面附近，$b$ 则趋于 $-R^3/2$，球外远离边界层处趋于势流。材料中的 $a\to0$ 与所写的 $a$ 公式不符，因为固定 $R$ 升高频率时 $|e^{-ikR}|=e^{R/\delta}$；趋于零的是把指数因子改写为 $e^{ik(r-R)}$ 后的系数 $a e^{ikR}=-3R/(2ik)$。

高频下的首要惯性项和首个黏性修正可直接写为

$$
\mathbf F\simeq
\frac{2\pi}{3}\rho R^3\dot{\mathbf u}
+3\pi R^2\sqrt{2\eta\rho\omega}
\left(\mathbf u+\frac{\dot{\mathbf u}}{\omega}\right).
$$

第一项的系数是势流附加质量，等于球所排开流体质量的一半。括号内与速度同相的分量产生耗散，其系数为 $3\pi R^2\sqrt{2\eta\rho\omega}$，可用周期平均耗散检验。中文材料的高频耗散项系数多了一倍，英文材料把 $u$ 放进了根号，与完整阻力式和力的量纲都不相容。括号内的 $\dot{\mathbf u}/\omega$ 分量与速度相差四分之一周期，周期平均功为零，但在瞬时力中与耗散分量同阶。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We write the velocity of the sphere in the form $\mathbf{u} = \mathbf{u}_0 e^{-i\omega t}$ . As in §20, we seek the fluid velocity in the form $\mathbf{v} = e^{-i\omega t} \operatorname{curl} \operatorname{curl} f\mathbf{u}_0$ , where $f$ is a function of $r$ only (the origin is taken at the instantaneous position of the centre of the sphere). Substituting in (24.9) and effecting transformations similar to those in §20, we obtain the equation

$$
\triangle^ {2} f + (i \omega / v) \triangle f = 0
$$

(instead of the equation $\triangle^2 f = 0$ in §20). Hence we have

$$
\triangle f = \text { constant } \times e ^ {i k r} / r,
$$

the solution being chosen which decreases exponentially with $r$ . Integrating, we have

$$
\mathrm{d} f / \mathrm{d} r = [ a e ^ {i k r} (r - 1 / i k) + b ] / \dot {r} ^ {2};\tag{1}
$$

the function $f$ itself is not needed, since only the derivatives $f'$ and $f''$ appear in the velocity. The constants $a$ and $b$ are determined from the condition that $\mathbf{v} = \mathbf{u}$ for $r = R$ , and are found to be

$$
a = - \frac {3 R}{2 i k} e ^ {- i k R}, \quad b = - \frac {1}{2} R ^ {3} \left(1 - \frac {3}{i k R} - \frac {3}{k ^ {2} R ^ {2}}\right).\tag{2}
$$

It may be pointed out that, at high frequencies $(R \gg \delta)$ , $a \to 0$ and $b \to -\frac{1}{2} R^3$ , the values for potential flow obtained in §10, Problem 2; this is in accordance with what was said in §24.

The drag is calculated from formula (20.13), in which the integration is over the surface of the sphere. The result is

$$
F = 6 \pi \eta R \left(1 + \frac {R}{\delta}\right) u + 3 \pi R ^ {2} \sqrt {(2 \eta \rho / \omega)} \left(1 + \frac {2 R}{9 \delta}\right) \frac {\mathrm{d} u}{\mathrm{d} t}.\tag{3}
$$

For $\omega = 0$ this becomes Stokes' formula, while for large frequencies we have

$$
F = \frac {2}{3} \pi \rho R ^ {3} \frac {\mathrm{d} u}{\mathrm{d} t} + 3 \pi R ^ {2} \sqrt {(2 \eta \rho \omega) u}.
$$

<!-- Source PDF p. 102 -->

The first term in this expression corresponds to the inertial force in potential flow past a sphere (see §11, Problem 1), while the second gives the limit of the dissipative force. This second term could also have been found by calculating the energy dissipation according to (24.14); see Problem 6.

<!-- Source footnote, PDF p. 100 -->
† In all the Problems to this section k and δ are defined as in (24.4).

---
