## 题面

> [中文第 6 卷 · §12 · 第 2 题 · 原书 PDF 第 54 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s12-problems.tex) / [英文第 6 卷 · §12 · 第 2 题 · 原书 PDF 第 48 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s12-problems.tex)

设有上下两层液体。上层的密度和深度分别为 $\rho'$ 和 $h'$，下层的密度和深度分别为 $\rho$ 和 $h$，且 $\rho>\rho'$。上层液体的顶部和下层液体的底部都是静止的水平刚性平板。求两层液体分界面上的小振幅重力波的频率与波长之间的关系。

## 解答

### 解题思路

先用两块平板上的无穿透条件确定各层速度势随深度的变化。再用界面位移表示两层液体在界面处的垂直速度，把所得速度势代入压强连续条件，就能消去振幅并求出频率。

### 速度势与界面的运动

取平衡界面为 $z=0$，$z$ 轴向上，底板在 $z=-h$，顶板在 $z=h'$。设 $k=2\pi/\lambda>0$，$\omega$ 为角频率，$g$ 为重力加速度。两层液体均按不可压缩势流处理，忽略界面张力。记下层和上层的速度势分别为 $\varphi$ 和 $\varphi'$，速度由各自速度势的梯度给出。

令 $\psi=kx-\omega t$。速度势满足拉普拉斯方程，所以提出水平因子 $\cos\psi$ 后，竖直因子 $F(z)$ 满足 $F''-k^2F=0$。在刚性板处要求 $\partial_z\varphi=0$ 或 $\partial_z\varphi'=0$，于是可取

$$
\varphi=A\cosh[k(z+h)]\cos\psi,\qquad
\varphi'=B\cosh[k(z-h')]\cos\psi.
$$

设界面位移为 $\zeta=Z\sin\psi$。界面随流体运动，因此两层在界面处的垂直速度都等于 $\partial_t\zeta$。在小振幅近似下，速度可在平衡位置 $z=0$ 取值。于是

$$
kA\sinh(kh)=-kB\sinh(kh')=-\omega Z,
$$

从而

$$
A=-\frac{\omega Z}{k\sinh(kh)},\qquad
B=\frac{\omega Z}{k\sinh(kh')}.
$$

### 压强连续与色散关系

界面升高 $\zeta$ 时，各层的静水压强分别改变 $-\rho g\zeta$ 和 $-\rho' g\zeta$。线性化伯努利方程还给出各自的运动压强变化 $-\rho\partial_t\varphi$ 和 $-\rho'\partial_t\varphi'$。在实际界面 $z=\zeta$ 上令总压强连续，并在一阶运动项中取 $z=0$，得到

$$
g(\rho-\rho')\zeta
=\rho'\partial_t\varphi'(0)-\rho\partial_t\varphi(0).
$$

代入速度势并比较 $\sin\psi$ 的系数，有

$$
g(\rho-\rho')Z
=\omega\bigl[\rho' B\cosh(kh')-\rho A\cosh(kh)\bigr]
=\frac{\omega^2 Z}{k}
 \bigl[\rho\coth(kh)+\rho'\coth(kh')\bigr].
$$

对于 $Z\ne0$ 的波，所求关系为

$$
\boxed{\omega^2=
\frac{gk(\rho-\rho')}{\rho\coth(kh)+\rho'\coth(kh')}},
\qquad k=\frac{2\pi}{\lambda}.
$$

普通频率为 $f=\omega/(2\pi)$。在 $\rho>\rho'$ 时，$\omega^2>0$，界面小扰动可作振荡。

### 深水、长波与只有上层很浅的情形

两层都很深时，$kh\gg1$、$kh'\gg1$，两个双曲余切都趋于 $1$，故

$$
\omega^2\simeq gk\frac{\rho-\rho'}{\rho+\rho'}.
$$

两层都满足长波条件时，$kh\ll1$、$kh'\ll1$，用 $\coth x\simeq 1/x$ 得

$$
\omega^2\simeq k^2\frac{g(\rho-\rho')hh'}{\rho h'+\rho'h}.
$$

当 $kh\gtrsim1$、$kh'\ll1$ 时，可以先只展开上层的双曲余切，得到

$$
\omega^2\simeq
\frac{gk(\rho-\rho')}{\rho\coth(kh)+\rho'/(kh')}.
$$

若进一步有 $\rho'/(kh')\gg\rho\coth(kh)$，则

$$
\omega^2\simeq k^2gh'\frac{\rho-\rho'}{\rho'}.
$$

在固定正密度比、$kh\gtrsim1$ 且 $kh'\to0$ 的极限下，上层项确实占优。中英文原解在这一极限的分母均写作 $\rho$，而精确色散关系中随 $1/(kh')$ 增长的项带有上层密度 $\rho'$。只有再采用 $\rho'\simeq\rho$ 的近等密度近似，才可在上述结果的分母中用 $\rho$ 代替 $\rho'$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the xy-plane as the equilibrium plane of separation of the two liquids. Let us seek a solution having in the two liquids the forms

$$
\left. \begin{array}{l} \phi = A \cosh k (z + h) \cos (k x - \omega t), \\ \phi^ {\prime} = B \cosh k (z - h ^ {\prime}) \cos (k x - \omega t), \end{array} \right\}\tag{1}
$$

so that the conditions at the upper and lower boundaries are satisfied; see the solution to Problem 1. At the surface of separation, the pressure must be continuous; by (12.2), this gives the condition

$$
\rho g \zeta + \rho \frac {\partial \phi}{\partial t} = \rho^ {\prime} g \zeta + \rho^ {\prime} \frac {\partial \phi^ {\prime}}{\partial t} \quad \text { for } \quad z = \zeta ,
$$

or

$$
\zeta = \frac {1}{g (\rho - \rho^ {\prime})} \left(\rho^ {\prime} \frac {\partial \phi^ {\prime}}{\partial t} - \rho \frac {\partial \phi}{\partial t}\right).\tag{2}
$$

Moreover, the velocity component $v_{z}$ must be the same for each liquid at the surface of separation. This gives the condition

$$
\partial \phi / \partial z = \partial \phi^ {\prime} / \partial z \quad \text { for } \quad z = 0.\tag{3}
$$

Now $v_{z} = \partial \phi / \partial z = \partial \zeta / \partial t$ and, substituting (2), we have

$$
g (\rho - \rho^ {\prime}) \frac {\partial \phi}{\partial z} = \rho^ {\prime} \frac {\partial^ {2} \phi^ {\prime}}{\partial t ^ {2}} - \rho \frac {\partial^ {2} \phi}{\partial t ^ {2}}.\tag{4}
$$

Substituting (1) in (3) and (4) gives two homogeneous linear equations for $A$ and $B$ , and the condition of compatibility gives

$$
\omega^ {2} = \frac {k g (\rho - \rho^ {\prime})}{\rho \coth k h + \rho^ {\prime} \coth k h ^ {\prime}}.
$$

For $kh \gg 1$ , $kh' \gg 1$ (both liquids very deep),

$$
\omega^ {2} = k g \frac {\rho - \rho^ {\prime}}{\rho + \rho^ {\prime}},
$$

while for $kh \ll 1$ , $kh' \ll 1$ (long waves),

$$
\omega = k \sqrt {\frac {g (\rho - \rho^ {\prime}) h h ^ {\prime}}{\rho h ^ {\prime} + \rho^ {\prime} h}}.
$$

Lastly, if $kh \gtrsim 1$ and $kh' \ll 1$ ,

$$
\omega^ {2} = k ^ {2} g h ^ {\prime} (\rho - \rho^ {\prime}) / \rho .
$$

---
