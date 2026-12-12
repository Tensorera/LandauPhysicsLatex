## 题面

> [中文第 4 卷 · §92 · 第 4 题 · 原书 PDF 第 411 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s92-problems.tex) / [英文第 4 卷 · §92 · 第 4 题 · 原书 PDF 第 413 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s92-problems.tex)

求非相对论电子从无穷高平面势垒反射一次所产生的辐射能量。采用高斯单位制，计算中取 $\hbar=c=1$。

## 解答

### 解题思路

从势垒处必须为零的半空间驻波出发，计算法向动量在两个不同能量的驻波间的矩阵元。求辐射能谱时，用末态动量的态密度计数，并除以初态驻波中朝向势垒的那一支波的流量。

### 半空间定态与动量矩阵元

设墙面为 $x=0$，电子在 $x>0$ 一侧。在沿墙面与入射电子切向速度共同运动的参考系中，电子沿法线入射。以下 $v$ 表示入射法向速率，$\varepsilon=mv^2/2$ 为入射法向动能。光子可向任意方向发射。由于 $v\ll1$，光子引起的末态切向反冲动能在所求阶次可略去。令 $p=mv>0$、$p'=mv'>0$ 分别为初、末态法向动量的大小，于是 $\omega=(p^2-p'^2)/(2m)$。

选用按 $2\pi\delta(p-p')$ 归一化的半空间定态 $\psi_p(x)=2\sin(px)$。其朝向墙的平面波分量振幅的模为 $1$，入射流大小为 $v$。末态测度为 $\mathrm dp'/(2\pi)$。法向动量矩阵元为

$$
p_{fi}
=-4\mathrm i p\lim_{\eta\to0^+}\int_0^\infty
e^{-\eta x}\sin(p'x)\cos(px)\,\mathrm dx.
$$

将正弦与余弦的乘积化为两个正弦之和，并利用 $\int_0^\infty e^{-\eta x}\sin(ax)\,\mathrm dx=a/(a^2+\eta^2)$，对 $p'<p$ 得到

$$
\lim_{\eta\to0^+}\int_0^\infty e^{-\eta x}\sin(p'x)\cos(px)\,\mathrm dx
=\frac12\left(\frac1{p'+p}+\frac1{p'-p}\right)
=\frac{p'}{p'^2-p^2}.
$$

因此，按这里的驻波相位和 $\widehat p_x=-\mathrm i\,\mathrm d/\mathrm dx$，

$$
p_{fi}=\frac{4\mathrm i pp'}{p^2-p'^2},
\qquad
|p_{fi}|^2=\frac{4m^2v^2v'^2}{\omega^2}.
$$

材料中的矩阵元整体符号与这组驻波的积分相反。改变任一驻波的整体符号即可得到另一种相位约定，辐射能量只取决于 $|p_{fi}|^2$。

### 一次反射的辐射能量

对光子方向和极化积分后，速度形式的偶极辐射给出每个电子末态的能量因子 $4e^2\omega^2|p_{fi}|^2/(3m^2)$。将它乘 $\mathrm dp'/(2\pi)$、除以入射流 $v$，再用 $|\mathrm dp'|=\mathrm d\omega/v'$，得到

$$
\boxed{
\mathrm dE_\omega=
\frac{4e^2\omega^2}{3m^2}|p_{fi}|^2
\frac{\mathrm d\omega}{2\pi vv'}
=\frac{8e^2}{3\pi}vv'\,\mathrm d\omega
},
\qquad
v'=v\sqrt{1-\frac{\omega}{\varepsilon}} .
$$

若采用按 $\delta(p-p')$ 归一化的驻波，则每个波函数都要除以 $\sqrt{2\pi}$。此时末态测度为 $\mathrm dp'$，入射流为 $v/(2\pi)$，动量矩阵元也要除以 $2\pi$。两套归一化给出同一能谱。

在低频极限，$v'\to v$。速度在反射时改变了 $|\Delta\boldsymbol v|=2v$，故能谱趋于 $2e^2|\Delta\boldsymbol v|^2/(3\pi)$，与瞬时反射的经典低频谱一致。对整个光子能量范围积分，有

$$
E=\frac{8e^2v^2}{3\pi}\int_0^\varepsilon
\sqrt{1-\frac{\omega}{\varepsilon}}\,\mathrm d\omega
=\frac{16e^2}{9\pi}v^2\varepsilon .
$$

恢复通常单位，一次反射的总辐射能量为

$$
\boxed{
E=\frac{16}{9\pi}\alpha\left(\frac vc\right)^2\varepsilon
},
\qquad \varepsilon=\frac12mv^2 .
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the electron be moving perpendicularly to the barrier. Although the photon may be emitted in any direction, in the non-relativistic case the photon momentum is small compared with the electron momentum, and we may therefore suppose that the reflected electron also is moving perpendicularly to the plane of the barrier. Let the barrier be at x = 0, and the electron be moving on the side where x > 0. The wave functions of the stationary states of one-dimensional motion, normalized by $\delta(p/2\pi)$ ( $p = p_{x}$ ), have the form of stationary waves (see QM, §21):

$$
\psi_ {i} = 2 \sin p x, \quad \psi_ {f} = 2 \sin p ^ {\prime} x.
$$

The matrix element of the operator $\hat{p} = \hat{p}_x$ is

$$
\begin{array}{r l} p _ {f i} & = - 4 i \int_ {0} ^ {\infty} \sin p ^ {\prime} x \frac {d}{d x} \sin p x d x \\ & = - 4 i \frac {p p ^ {\prime}}{p ^ {2} - p ^ {\prime 2}}; \end{array}
$$

integrals of this form are to be understood as the limit, as $\delta \rightarrow +0$ , of the values obtained by including a factor $e^{-\delta x}$ in the integrand.

The energy radiated in a single reflection of the electron is found from (45.8) by multiplying by $dp' = d\omega/v'$ and dividing by $v/2\pi$ (the flux density of the wave approaching the barrier in the initial function $\psi_{i}$ ):

$$
\begin{array}{r l} d E _ {\omega} & = \frac {4 \omega^ {2} e ^ {2}}{3 m ^ {2}} | p _ {f i} | ^ {2} \frac {2 \pi d \omega}{v v ^ {\prime}} \\ & = \frac {8}{3 \pi} e ^ {2} v v ^ {\prime} d \omega . \end{array}\tag{1}
$$

At low frequencies $(\omega \ll \varepsilon = \frac{1}{2}mv^{2})$ we have $v' \approx v$ , and formula (1) becomes the classical formula (Fields (69.5)), which has to be integrated over angles, using the fact that $v = \frac{1}{2}\Delta v$ , where $\Delta v$ is the change in velocity of the electron on reflection; this is as it should be, since the condition for the collision time to be small (Fields, (69.1)) is always satisfied in reflection from a barrier. The quantum formula (1), however, also gives the total emitted energy (in ordinary units):

$$
E = \int_ {0} ^ {\varepsilon} \frac {d E _ {\omega}}{d \omega} d \omega = \frac {1 6}{9 \pi} \alpha \varepsilon \frac {v ^ {2}}{c ^ {2}}.
$$

---
