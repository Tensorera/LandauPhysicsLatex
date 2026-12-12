## 题面

> [中文第 6 卷 · §12 · 第 3 题 · 原书 PDF 第 55 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s12-problems.tex) / [英文第 6 卷 · §12 · 第 3 题 · 原书 PDF 第 48 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s12-problems.tex)

设有上下两层液体，下层密度为 $\rho$，深度无限，上层密度为 $\rho'$，深度为 $h'$，其上表面为自由面。沿用前一题的稳定分层条件 $\rho>\rho'$，两液分界面上的压强连续，且两侧的法向速度都等于界面的法向速度。求同时出现在两液分界面和上层自由面上的小振幅重力波的频率与波长之间的关系。

## 解答

### 解题思路

两液分界面和上方自由面可以同时起伏，因而同一波长下可能有两种振动模式。先用分界面两侧垂直速度相同这一条件消去下层的振幅，再用界面压强连续和自由面压强恒定这两个条件求允许的频率。

### 速度势与两个活动表面的条件

取两液平衡分界面为 $z=0$，向上为正，则上方自由面在 $z=h'$。设 $k=2\pi/\lambda>0$，$\omega$ 为角频率，$g$ 为重力加速度，$\psi=kx-\omega t$。在不可压缩势流近似下，速度势满足拉普拉斯方程，下层的速度扰动还应在 $z\to-\infty$ 时衰减。因此可写成

$$
\varphi=Ae^{kz}\cos\psi,\qquad
\varphi'=(Be^{-kz}+Ce^{kz})\cos\psi.
$$

记两液分界面的位移为 $\zeta$。界面随流体运动，且忽略界面张力时两侧压强相等。线性条件为

$$
\partial_z\varphi=\partial_z\varphi'=\partial_t\zeta,\qquad
g(\rho-\rho')\zeta=\rho'\partial_t\varphi'-\rho\partial_t\varphi
\qquad (z=0).
$$

将压强条件对时间求导，再用运动条件消去 $\partial_t\zeta$，得到

$$
g(\rho-\rho')\partial_z\varphi
=\rho'\partial_t^2\varphi'-\rho\partial_t^2\varphi
\qquad (z=0).
$$

记上方自由面的位移为 $\xi$。自由面随液体运动，外界压强恒定，并忽略表面张力，因此在 $z=h'$ 有 $\partial_t\xi=\partial_z\varphi'$ 和 $g\xi+\partial_t\varphi'=0$。消去 $\xi$ 后得到

$$
\partial_z\varphi'+\frac{1}{g}\partial_t^2\varphi'=0
\qquad (z=h').
$$

### 求两支色散关系

由 $z=0$ 处的垂直速度连续得到 $A=C-B$。记

$$
d=\rho-\rho',\qquad s=\frac{\omega^2}{gk},\qquad H=kh'.
$$

将速度势代入消去 $\zeta$ 后的界面条件，得到 $dA=s[\rho A-\rho'(B+C)]$。代入 $A=C-B$ 后，上式与自由面条件分别化为

$$
\begin{aligned}
\bigl[(\rho+\rho')s-d\bigr]B+d(1-s)C&=0,\\
-(1+s)e^{-2H}B+(1-s)C&=0.
\end{aligned}
$$

要有非零波动，这两个齐次方程的系数行列式必须为零，即

$$
(1-s)\bigl[(\rho+\rho')s-d+d(1+s)e^{-2H}\bigr]=0.
$$

因此，同一波长对应两支色散关系

$$
\boxed{
\omega_-^2=gk\,
\frac{(\rho-\rho')(1-e^{-2kh'})}
{\rho+\rho'+(\rho-\rho')e^{-2kh'}},
\qquad
\omega_+^2=gk,\qquad k=\frac{2\pi}{\lambda}.
}
$$

### 上层无限深的极限

固定 $k$，令 $h'\to\infty$，两支频率趋于

$$
\omega_-^2\longrightarrow gk\frac{\rho-\rho'}{\rho+\rho'},
\qquad
\omega_+^2=gk.
$$

在 $\omega_+$ 支，界面条件给出 $B=0$，上层速度势正比于 $e^{k(z-h')}$，所以分界面处的垂直速度是自由面处的 $e^{-kh'}$ 倍。在 $\omega_-$ 支，自由面条件给出 $C=(1+s)e^{-2H}B/(1-s)$，固定 $B$ 时，$Be^{-H}$ 和 $Ce^H$ 都随 $H\to\infty$ 而趋于零，自由面的运动也随之趋于零。因此两支分别趋于独立的界面重力波和自由面重力波。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the xy-plane as the equilibrium plane of separation of the two liquids. Let us seek a solution having in the two liquids the forms

$$
\left. \begin{array}{c} \phi = A e ^ {k z} \cos (k x - \omega t), \\ \phi^ {\prime} = [ B e ^ {- k z} + C e ^ {k z} ] \cos (k x - \omega t). \end{array} \right\}\tag{1}
$$

<!-- Source PDF p. 49 -->

At the surface of separation, i.e. for $z = 0$ , we have the conditions (see Problem 2)

$$
\frac {\partial \phi}{\partial z} = \frac {\partial \phi^ {\prime}}{\partial z}, \quad g (\rho - \rho^ {\prime}) \frac {\partial \phi}{\partial z} = \rho^ {\prime} \frac {\partial^ {2} \phi^ {\prime}}{\partial t ^ {2}} - \rho \frac {\partial^ {2} \phi}{\partial t ^ {2}},\tag{2}
$$

and at the upper surface, i.e. for $z = h'$ , the condition

$$
\frac {\partial \phi^ {\prime}}{\partial z} + \frac {1}{g} \frac {\partial^ {2} \phi^ {\prime}}{\partial t ^ {2}} = 0.\tag{3}
$$

The first equation (2), on substitution of (1), gives A = C - B, and the remaining two conditions then give two equations for B and C; from the condition of compatibility we obtain a quadratic equation for $\omega^{2}$ , whose roots are

$$
\omega^ {2} = k g \frac {\left(\rho - \rho^ {\prime}\right) \left(1 - e ^ {- 2 k h ^ {\prime}}\right)}{\rho + \rho^ {\prime} + \left(\rho - \rho^ {\prime}\right) e ^ {- 2 k h ^ {\prime}}}, \quad \omega^ {2} = k g.
$$

For $h' \to \infty$ these roots correspond to waves propagated independently on the surface of separation and on the upper surface.

---
