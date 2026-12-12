## 题面

> [中文第 6 卷 · §93 · 第 1 题 · 原书 PDF 第 417 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch09-ex-s93-problems.tex) / [英文第 6 卷 · §93 · 第 1 题 · 原书 PDF 第 365 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch09-ex-s93-problems.tex)

对于在气体中传播的声波，求方程 (93.7) 中的非线性项系数 $\alpha_p$。取波沿 $x$ 轴负方向传播，方程写为

$$
\frac{\partial p'}{\partial t}
-c\frac{\partial p'}{\partial x}
+\alpha_p p'\frac{\partial p'}{\partial x}
=ac^3\frac{\partial^2p'}{\partial x^2},
$$

其中 $p'$ 是压强扰动，$c$ 是平衡声速，$ac^3$ 是该方程中的声扩散系数。

## 解答

### 解题思路

$\alpha_p$ 来自一维流体方程中振幅的二阶项，可以先略去耗散来求它。左行声波在线性近似下满足 $v=-p'/(\rho_0c)$ 和 $\partial_t p'=c\partial_xp'$，用这两条关系化简二阶乘积，再消去速度扰动。

### 将流体方程展开到二阶

记静止均匀平衡态的压强、密度和比体积为 $p_0$、$\rho_0$ 和 $V_0=1/\rho_0$，令 $P=p'=p-p_0$，$v$ 为流体速度。无耗散声波的运动取为等熵，记单位质量的熵为 $s$，并定义

$$
c^2=\left(\frac{\partial p}{\partial\rho}\right)_{s,0},\qquad
\rho_{pp}=\left(\frac{\partial^2\rho}{\partial p^2}\right)_{s,0},\qquad
V_{pp}=\left(\frac{\partial^2 V}{\partial p^2}\right)_{s,0}.
$$

一维欧拉方程和连续性方程为

$$
\partial_t v+v\partial_xv=-\frac{1}{\rho}\partial_xp,\qquad
\partial_t\rho+\partial_x(\rho v)=0.
$$

将等熵状态方程展开为 $\rho=\rho_0+P/c^2+\rho_{pp}P^2/2$，并保留二阶项，得到

$$
\begin{aligned}
\partial_t v+\frac{1}{\rho_0}\partial_xP
&=-v\partial_xv+\frac{P\,\partial_xP}{\rho_0^2c^2},\\
\partial_xv+\frac{1}{\rho_0c^2}\partial_tP
&=-\frac{\rho_{pp}}{\rho_0}P\partial_tP
-\frac{v\partial_xP+P\partial_xv}{\rho_0c^2}.
\end{aligned}
$$

在线性近似下，左行波依赖于 $x+ct$，且 $v=-P/(\rho_0c)$。把这两个关系仅用于右边的二阶乘积，第一式右边两项恰好相消，第二式右边化为

$$
\left(-\frac{c\rho_{pp}}{\rho_0}+\frac{2}{\rho_0^2c^3}\right)P\partial_xP.
$$

对 $\rho=1/V$ 作两次等熵压强微分，利用 $(\partial V/\partial p)_{s,0}=-V_0^2/c^2$，得

$$
\rho_{pp}=\frac{2}{\rho_0c^4}-\rho_0^2V_{pp}.
$$

于是保留到二阶的方程为

$$
\partial_t v+\frac{1}{\rho_0}\partial_xP=0,\qquad
\partial_xv+\frac{1}{\rho_0c^2}\partial_tP
=c\rho_0 V_{pp}P\partial_xP.
$$

### 消去速度并读出非线性系数

对含 $\partial_x v$ 的方程取时间导数，减去含 $\partial_t v$ 的方程的空间导数，以消去 $\partial_t\partial_x v$。再在右边的二阶项中用 $\partial_t=c\partial_x$，得

$$
\left(\frac{1}{c}\partial_t-\partial_x\right)
\left(\frac{1}{c}\partial_t+\partial_x\right)P
=c^2\rho_0^2 V_{pp}\,\partial_x(P\partial_xP).
$$

材料中“对式 (5) 取时间导数”的编号应为 (4)。需要微分的是含 $\partial_x v$ 的连续性方程，原编号 (5) 是热力学恒等式。

令 $L=c^{-1}\partial_t-\partial_x$。对左行波，$LP$ 从二阶起才出现，作用在随左行波变化的二阶量上的 $L$ 又提高一个近似阶次。因此左边的 $L(2\partial_x+L)P$ 在所求精度下等于 $2\partial_x LP$。对 $x$ 积分，将空间均匀分量并入参考态；例如局域扰动在远处回到平衡态时，积分常数为零。于是

$$
\partial_tP-c\partial_xP
-\frac{c^3\rho_0^2}{2}V_{pp}\,P\partial_xP=0.
$$

与 (93.7) 左边比较，得到

$$
\boxed{
\alpha_p=-\frac{c^3}{2V_0^2}
\left(\frac{\partial^2V}{\partial p^2}\right)_{s,0}
}.
$$

$\alpha_p$ 的量纲是速度除以压强。若等熵线向上凸，即 $V_{pp}>0$，则 $\alpha_p<0$，正压扰动的局部传播速度 $-c+\alpha_p P$ 更负，压缩部分向左传播得更快。

### 改用速度描述

在单向弱非线性、弱耗散近似下，可在 (93.7) 中用线性关系 $P=-\rho_0cv$。压强与速度线性关系的二阶修正随左行波传播，受 $\partial_t-c\partial_x$ 作用后只影响更高阶；它代入二阶乘积或弱扩散项也超出所求精度。除以 $-\rho_0c$，得

$$
\partial_t v-c\partial_xv+\alpha_v v\partial_xv
=ac^3\partial_x^2v,\qquad
\boxed{\alpha_v=-\rho_0c\alpha_p=\frac{c^4}{2V_0^3}V_{pp}}.
$$

这里 $\alpha_v$ 无量纲。对于多方气体，沿等熵线 $pV^\gamma=\text{常数}$，所以 $V_{pp}=(\gamma+1)V_0/(\gamma^2p_0^2)$。代入 $c^2=\gamma p_0V_0$，得 $\alpha_v=(\gamma+1)/2$，相应地 $\alpha_p=-(\gamma+1)/(2\rho_0c)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The exact equations of one-dimensional gas flow without dissipation are

$$
\frac {\partial v}{\partial t} + v \frac {\partial v}{\partial x} = - \frac {1}{\rho} \frac {\partial p}{\partial x}, \quad \frac {\partial \rho}{\partial t} + \frac {\partial}{\partial x} (\rho v) = 0.\tag{1}
$$

We expand these as far as second-order small terms, putting

$$
p = p _ {0} + p ^ {\prime}, \quad \rho = \rho_ {0} + p ^ {\prime} / c ^ {2} + \frac {1}{2} p ^ {\prime 2} (\partial^ {2} \rho / \partial p ^ {2}) _ {s}.\tag{2}
$$

<!-- Source PDF p. 366 -->

The second-order terms can be simplified by bringing all of them to a form containing the product $p' \partial p' / \partial x$ . To do so, we note that, for a wave propagated in the negative $x$ -direction with velocity $c$ , differentiations with respect to $t$ and $x / c$ are equivalent, and $v = -p' / c\rho_0$ . Then equations (1) and (2) become

$$
\frac {\partial v}{\partial t} + \frac {1}{\rho} \frac {\partial p ^ {\prime}}{\partial x} = 0,\tag{3}
$$

$$
\frac {\partial v}{\partial x} + \frac {1}{\rho c ^ {2}} \frac {\partial p ^ {\prime}}{\partial t} = c \rho \left(\frac {\partial^ {2} V}{\partial p ^ {2}}\right) _ {s} p ^ {\prime} \frac {\partial p ^ {\prime}}{\partial x};\tag{4}
$$

the suffix zero in the constant equilibrium values has been omitted. We have used also the relation

$$
\left(\frac {\partial^ {2} \rho}{\partial p ^ {2}}\right) _ {s} = \frac {2}{\rho c ^ {4}} - \rho^ {2} \left(\frac {\partial^ {2} V}{\partial p ^ {2}}\right) _ {s},\tag{5}
$$

where $V = 1 / \rho$ is the specific volume. Differentiation of (3) with respect to $x$ and (5) with respect to $t$ , followed by subtraction, gives

$$
\left(\frac {1}{c} \frac {\partial}{\partial t} - \frac {\partial}{\partial x}\right) \left(\frac {1}{c} \frac {\partial}{\partial t} + \frac {\partial}{\partial x}\right) p ^ {\prime} = c ^ {2} \rho^ {2} \left(\frac {\partial^ {2} V}{\partial p ^ {2}}\right) _ {s} \frac {\partial}{\partial x} \left(p ^ {\prime} \frac {\partial p ^ {\prime}}{\partial x}\right).
$$

To the same accuracy, we replace $\partial/\partial x + (1/c)\partial/\partial t$ on the left by $2\partial/\partial x$ . Lastly, cancelling $\partial/\partial x$ on each side and comparing the result with (93.7), we get $\alpha_{p}$ in accordance with (93.8).

An equation for $v$ can be obtained directly from (93.7) without repeating calculations similar to the above. The sum of the first-order terms on the left of (93.7) contains the operator $\partial/\partial t - c\partial/\partial x$ , which is to be regarded as a first-order term; it gives zero when applied to $p'(x,t)$ in the linear approximation. We thus obtain an equation for $v(x,t)$ in the required approximation on simply replacing $p'$ in (93.7) according to the linear relation $p' = -\rho cv$ .

where

$$
\begin{array}{c} \frac {\partial v}{\partial t} - c \frac {\partial v}{\partial x} + \alpha_ {v} v \frac {\partial v}{\partial x} = a c ^ {3} \frac {\partial^ {2} v}{\partial x ^ {2}}, \\ \alpha_ {v} = \frac {1}{2} (c ^ {4} / V ^ {3}) (\partial^ {2} V / \partial p ^ {2}) _ {s}. \end{array}\tag{6}
$$

This $\alpha_{v}$ is dimensionless; for a polytropic gas, $\alpha_{v} = \frac{1}{2} (\gamma + 1)$ .

---
