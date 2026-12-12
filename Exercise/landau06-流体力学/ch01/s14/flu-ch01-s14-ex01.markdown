## 题面

> [中文第 6 卷 · §14 · 第 1 题 · 原书 PDF 第 62 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s14-problems.tex) / [英文第 6 卷 · §14 · 第 1 题 · 原书 PDF 第 54 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s14-problems.tex)

设不可压缩流体以恒定角速度绕一根轴作整体转动，求沿该轴传播的轴对称波的流体运动（W. 汤姆孙，1880）。分别考虑无界流体和流体被半径为 $R$ 的同轴刚性圆柱壁所限制的情形。

## 解答

### 解题思路

在随流体转动的参考系中，科里奥利力把径向和方位向速度联系起来，而不可压缩条件把径向和轴向速度联系起来。因此可先消去其余未知量，求径向速度，再用轴线处的正则性和外边界条件筛选波形。

### 从线性方程得到径向方程

取柱坐标 $(r,\varphi,z)$，令 $\boldsymbol{\Omega}=\Omega\hat{\mathbf z}$，$\Omega>0$。在共转参考系中，记均匀密度为 $\rho$，速度扰动为 $\mathbf v$，相对于旋转平衡状态的压强扰动为 $p'$。忽略黏性时，线性方程为

$$
\partial_t\mathbf v+2\boldsymbol{\Omega}\times\mathbf v
=-\frac{1}{\rho}\nabla p',\qquad \nabla\cdot\mathbf v=0.
$$

轴对称扰动与方位角 $\varphi$ 无关。以下将各量写为径向复振幅乘以 $e^{i(kz-\omega t)}$，物理量取实部。取 $k>0$、$\omega>0$ 来描述沿 $+z$ 传播的相位。记径向、方位向和轴向速度的振幅分别为 $F,V_\varphi,V_z$，压强振幅为 $P$。动量方程与连续性方程给出

$$
\begin{aligned}
-i\omega F-2\Omega V_\varphi&=-\frac{1}{\rho}\frac{dP}{dr},\\
-i\omega V_\varphi+2\Omega F&=0,\\
-i\omega V_z&=-\frac{ik}{\rho}P,\\
\frac{1}{r}\frac{d(rF)}{dr}+ikV_z&=0.
\end{aligned}
$$

定义 $D=(1/r)d(rF)/dr=dF/dr+F/r$，后三式给出

$$
V_\varphi=-\frac{2i\Omega}{\omega}F,\qquad
V_z=\frac{i}{k}D,\qquad
P=\frac{i\rho\omega}{k^2}D.
$$

将它们代入径向动量方程，得到 $dD/dr=k^2(1-4\Omega^2/\omega^2)F$，即

$$
\frac{d^2F}{dr^2}+\frac{1}{r}\frac{dF}{dr}
+\left[k^2\left(\frac{4\Omega^2}{\omega^2}-1\right)-\frac{1}{r^2}\right]F=0.
$$

英文材料中径向速度的指数有一处写成 $e^{i(\omega t-kz)}$。两种写法互为共轭，若采用这一写法，所有复振幅也应一起取共轭，才能保持各速度分量的相位关系一致。

### 无界流体中的波形与频率范围

当 $0<\omega<2\Omega$ 时，定义径向波数

$$
\kappa=k\sqrt{\frac{4\Omega^2}{\omega^2}-1}.
$$

径向方程是一阶贝塞尔方程。$Y_1(\kappa r)$ 在轴线上发散，而 $J_1(\kappa r)$ 在轴线附近正比于 $r$，可使径向和方位向速度都平滑地趋于零。于是取 $F=A J_1(\kappa r)$，其中 $A$ 是任意复振幅。由 $\frac{1}{r}\frac{d}{dr}[rJ_1(\kappa r)]=\kappa J_0(\kappa r)$ 得

$$
\begin{aligned}
V_\varphi&=-\frac{2i\Omega}{\omega}A J_1(\kappa r),\\
V_z&=\frac{i\kappa}{k}A J_0(\kappa r),\\
P&=\frac{i\rho\omega\kappa}{k^2}A J_0(\kappa r).
\end{aligned}
$$

若 $x_n$ 是 $J_1$ 的第 $n$ 个正零点，则

$$
r_n=\frac{x_n}{\kappa},\qquad n=1,2,\ldots
$$

在这些同轴圆柱面上，径向速度在所有时刻均为零，流体在此线性波动中没有穿过圆柱面的运动。

当 $\omega>2\Omega$ 时，径向方程的两支解为修正贝塞尔函数。轴线上正则的一支在径向无穷远处增长，远处衰减的一支在轴线上发散。当 $\omega=2\Omega$ 时，径向解为 $ar+b/r$，要求轴线上正则且在径向无穷远有界，只能取零解，其余振幅也随之为零。故无界流体中，这类有界的轴对称传播波满足 $0<\omega<2\Omega$。对任一给定的 $k>0$，整个频率区间都可实现，径向结构由相应的 $\kappa$ 决定。

### 刚性圆柱壁内的色散关系

在半径 $R$ 的刚性壁处要求 $F(R)=0$，所以 $\kappa R=x_n$。英文末式中的半径符号 $a$ 应为同段定义的 $R$。将径向波数代回即可得到

$$
\boxed{
\omega_n(k)=\frac{2\Omega k}{\sqrt{k^2+(x_n/R)^2}},
\qquad n=1,2,\ldots
}
$$

第 $n$ 个模式在壁内有 $n-1$ 个径向速度为零的圆柱面，连同外壁将截面划分为 $n$ 个区域。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take cylindrical polar coordinates $r, \phi, z$ , with the $z$ -axis parallel to $\Omega$ . In an axially symmetrical wave, all quantities are independent of the angle variable $\phi$ . The dependence on time and on the coordinate $z$ is given by a factor $\exp[i(kz - \omega t)]$ . Taking components in (14.3), we get

$$
- i \omega v _ {r} - 2 \Omega v _ {\phi} = - (1 / \rho) \partial p ^ {\prime} / \partial r,\tag{1}
$$

$$
- i \omega v _ {\phi} + 2 \Omega v _ {r} = 0, \quad - i \omega v _ {z} = - (i k / \rho) p ^ {\prime}.\tag{2}
$$

These are to be combined with the equation of continuity

$$
\frac {1}{r} \frac {\partial}{\partial r} (r v _ {r}) + i k v _ {z} = 0.\tag{3}
$$

Expressing $v_{\phi}$ and $p'$ in terms of $v_r$ by means of (2) and (3) and substituting in (1), we find the equation

$$
\frac {\mathrm{d} ^ {2} F}{\mathrm{d} r ^ {2}} + \frac {1}{r} \frac {\mathrm{d} F}{\mathrm{d} r} + \left[ \frac {4 \Omega^ {2} k ^ {2}}{\omega^ {2}} - k ^ {2} - \frac {1}{r ^ {2}} \right] F = 0\tag{4}
$$

for the function $F(r)$ which determines the radial dependence of $v_{r}$ :

$$
v _ {r} = F (r) e ^ {i (\omega t - k z)}.
$$

The solution that vanishes for $r = 0$ is

$$
F = \text { constant } \times J _ {1} [ k r \sqrt {\{(4 \Omega^ {2} / \omega^ {2}) - 1 \}} ],\tag{5}
$$

where $J_{1}$ is a Bessel function of order 1.

The motion comprises regions between coaxial cylinders with radius $r_{n}$ such that

$$
k r _ {n} \sqrt {\left\{\left(4 \Omega^ {2} / \omega^ {2}\right) - 1 \right\}} = x _ {n},
$$

where $x_{1}, x_{2}, \ldots$ are the successive zeros of $J_{1}(x)$ . On these cylindrical surfaces $v_{r} = 0$ , and the fluid therefore does not cross them.

For these waves in an infinite fluid, $\omega$ is independent of k. The possible values of the frequency are, however, restricted by the condition $\omega < 2\Omega$ ; if this is not satisfied, (4) has no solution satisfying the necessary conditions of finiteness.

If the rotating fluid is bounded by a cylindrical wall with radius R, we have to use the condition $v_{r}=0$ at the wall. This gives the relation

$$
k a \sqrt {\left\{(4 \Omega^ {2} / \omega^ {2}) - 1 \right\}} = x _ {n}
$$

between $\omega$ and $k$ for a wave with a given $n$ (the number of coaxial regions in it).

---
