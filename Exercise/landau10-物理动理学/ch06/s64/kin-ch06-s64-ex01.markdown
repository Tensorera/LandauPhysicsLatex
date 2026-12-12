## 题面

> [中文第 10 卷 · §64 · 第 1 题 · 原书 PDF 第 274 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch06-ex-s64-problems.tex) / [英文第 10 卷 · §64 · 第 1 题 · 原书 PDF 第 288 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch06-ex-s64-problems.tex)

在冷磁活性等离子体中，低频 $\omega\sim\omega_{Bi}$、相速满足 $|\omega/k|\ll c$ 的横向电磁波沿恒定磁场传播。一束低密度的冷电子沿同一方向通过等离子体。确定这种波的不稳定性的性质。两种圆偏振对应的色散分支见图24和图25。

## 解答

### 解题思路

分别求两种圆偏振的背景波分支与束回旋分支，并在线性交点附近展开色散方程。先由耦合项的符号判断实波数下是否产生增长，再由两支的群速度判断增长的局域扰动是否会留在原处。

### 两种圆偏振的色散方程

取磁场和束速度沿 $x$ 轴，束速为 $V>0$，允许波数 $k$ 带符号。记 $\omega_{Be},\omega_{Bi}>0$ 为电子和离子回旋频率的大小，$\Omega_e,\Omega_i,\Omega'_e$ 分别为背景电子、离子和束电子的等离子体频率。以下采用非相对论冷束响应。束系中的频率为 $\omega-kV$。在线性横向洛伦兹力中，束运动还产生 $\boldsymbol V\times\delta\boldsymbol B/c$。由法拉第定律，束电子所受横向力的电场因子为 $(1-kV/\omega)\delta\boldsymbol E$，因此束响应的分子和回旋共振分母都含有多普勒频率。两种圆偏振的色散方程为

$$
k^2c^2-\omega^2
=-\frac{\Omega_e^{\prime 2}(\omega-kV)}{\omega-kV\pm\omega_{Be}}
-\frac{\omega\Omega_e^2}{\omega\pm\omega_{Be}}
-\frac{\omega\Omega_i^2}{\omega\mp\omega_{Bi}}.
$$

用背景准中性关系 $\Omega_e^2/\omega_{Be}=\Omega_i^2/\omega_{Bi}$，并在背景响应中利用 $|\omega|\ll\omega_{Be}$、在真空项中利用 $|\omega|\ll |k|c$，得到

$$
F_\pm(\omega,k)(\omega-kV\pm\omega_{Be})
=-\Omega_e^{\prime 2}(\omega-kV),
\qquad
F_\pm(\omega,k)
=k^2c^2-\frac{\Omega_i^2\omega^2}
{\omega_{Bi}(\omega_{Bi}\mp\omega)} .
$$

令束密度趋于零，$F_\pm=0$ 给出背景分支，$\omega=kV\mp\omega_{Be}$ 给出待耦合的束分支。以下取 $\omega>0$，负频谱可由实场的共轭对称性得到。

### 图24所对应的上号偏振

上号的低频背景波满足 $0<\omega<\omega_{Bi}$。束分支 $\omega=kV-\omega_{Be}$ 在正频处要求 $k>0$，因此交点 $(\omega_0,k_0)$ 的背景波在正波数支上。由

$$
k=\frac{\Omega_i\omega}{c\sqrt{\omega_{Bi}(\omega_{Bi}-\omega)}}
$$

可见 $dk/d\omega>0$，故背景群速度 $u=d\omega/dk>0$。记 $W=\omega-\omega_0$、$K=k-k_0$，在交点附近有 $F_+\simeq2k_0c^2(K-W/u)$。束分支因子为 $W-VK$，而交点处 $\omega_0-k_0V=-\omega_{Be}$。于是

$$
(W-uK)(W-VK)=-G_+^2,
\qquad
G_+^2=\frac{u\,\Omega_e^{\prime 2}\omega_{Be}}{2k_0c^2}>0 .
$$

在 $K=0$ 处有 $W=\pm iG_+$，所以存在时间增长。两支的群速度 $u$ 和 $V$ 均为正。在局部耦合近似中，初始局域扰动沿这两个特征速度之间的区间传播，因而增长随波包向前移走。这就是**对流不稳定性**。

### 图25所对应的下号偏振

下号的束分支为 $\omega=kV+\omega_{Be}$。凡满足 $0<\omega_0\ll\omega_{Be}$ 的交点，必有 $k_0=(\omega_0-\omega_{Be})/V<0$，所以它在背景波的反向传播支上。该支满足

$$
k=-\frac{\Omega_i\omega}{c\sqrt{\omega_{Bi}(\omega_{Bi}+\omega)}}.
$$

因此 $dk/d\omega<0$，群速度 $u=d\omega/dk<0$。在交点处 $\omega_0-k_0V=+\omega_{Be}$，相同的线性展开给出

$$
2k_0c^2(K-W/u)(W-VK)=-\Omega_e^{\prime 2}\omega_{Be}.
$$

将它化为两个频率差的乘积时，必须保留 $k_0$ 的负号：

$$
(W-uK)(W-VK)=G_-^2,
\qquad
G_-^2=\frac{u\,\Omega_e^{\prime 2}\omega_{Be}}{2k_0c^2}>0.
$$

对实 $K$，频率的判别式为 $(u-V)^2K^2+4G_-^2>0$，因而两支在交点附近分裂为两个实频分支。也可直接检验固定位置增长所需的空间重根。把上式视为关于 $K$ 的二次方程，其重根条件为

$$
(u-V)^2W^2+4uV G_-^2=0.
$$

由于 $uV<0$，重根的 $W$ 为实数，低频交点没有给出绝对增长。给定材料把图25的低频交点判作绝对不稳定，这与所列色散方程在有符号波数下的结果不一致。若严格限定波与束同向，即 $k>0$，则下号束分支在正频处要求 $\omega>\omega_{Be}$，其交点已超出题设的低频范围。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. To establish the dispersion relation, we first write it for the beam electrons only, in a frame of reference for which the beam is at rest. According to (56.9), we have in this frame

$$
k ^ {2} c ^ {2} - \omega^ {2} = - \Omega_e^{\prime 2} \omega / (\omega \pm \omega_{\mathrm{B}e}),
$$

where $\Omega_e^{\prime}$ is the plasma frequency corresponding to the beam density. On returning to the laboratory frame, in which the beam moves with velocity $\mathbf{V}$ (which we take to be in the $x$ -direction), we must replace $\omega$ by $\omega - kV$ on the right of the equation, the difference $k^{2}c^{2} - \omega^{2}$ is invariant with respect to a change in the frame of reference. Now adding, in the laboratory frame, the terms due to the plasma electrons and ions, we obtain

$$
k^2c^2-\omega^2=-\frac{\Omega_e^{\prime 2}(\omega-kV)}{\omega-kV\pm\omega_{\mathrm{B}e}}-\frac{\omega\Omega_e^2}{\omega\pm\omega_{\mathrm{B}e}}-\frac{\omega\Omega_i^2}{\omega\mp\omega_{\mathrm{B}i}}
$$

Neglecting here (in accordance with the conditions of the problem) $\omega$ in comparison with ck and $\omega_{\mathrm{B}e}$ , and noting also that $\Omega_e^2 / \omega_{\mathrm{B}e} = \Omega_i^2 / \omega_{\mathrm{B}i}$ , we bring the dispersion relation to the form

$$
\begin{aligned} [k^2c^2-\Omega_i^2\omega^2/\omega_{\mathrm{B}i}(\omega_{\mathrm{B}i}\mp\omega)](\omega-kV\pm\omega_{\mathrm{B}e}) \\ {}=-\Omega_e^{\prime 2}(\omega-kV). \end{aligned}\tag{1}
$$

The first factor on the left corresponds to the "principal" oscillation branch, and the second to the beam branch; the right-hand side describes the "interaction" of these branches.

With the upper signs in (1), the dispersion relations for the two independent branches are shown by the continuous curves in Fig. 24; it is, as always, sufficient to consider the branches with $\omega > 0$ . Near the point $\omega_{0}, k_{0}$ , where they intersect, the expansion of equation (1) is

$$
2 k _ {0} c ^ {2} [ k - k _ {0} - (\omega - \omega_ {0}) / v _ {1} ] [ \omega - \omega_ {0} - V (k - k _ {0}) ] = \Omega_e^{\prime 2} \omega_ {B e}
$$

with a positive coefficient $v_{1}$ (as is clear from the slope of the curves in Fig. 24). Comparison with (64.3) shows that we have case C, convective instability. The broken curves in Fig. 24 show the form of the branches when their interaction is taken into account.

Similar diagrams for the lower signs in (1) are given in Fig. 25. Near the point of intersection, the dispersion relation is

$$
2 k _ {0} c ^ {2} [ k - k _ {0} + (\omega - \omega_ {0}) / v _ {1} ] [ \omega - \omega_ {0} - V (k - k _ {0}) ] = - \Omega_e^{\prime 2} \omega_{\mathrm{B}e},
$$

where again $v_{1} > 0$ . We now have case D, absolute instability. The second intersection in this case is seen from the diagram to occur at $\omega \geq \omega_{\mathrm{B}e}$ , which contradicts the conditions of the problem.

<!-- Source figure: PDF p. 289, v10_0161_0320, block 2394, bbox [329, 668, 702, 879] -->
Fig. 24.

<!-- Source PDF p. 290 -->

<!-- Source figure: PDF p. 290, v10_0161_0320, block 2397, bbox [260, 47, 668, 244] -->
Fig. 25.

---
