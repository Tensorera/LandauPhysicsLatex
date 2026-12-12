## 题面

> [中文第 8 卷 · §79 · 第 2 题 · 原书 PDF 第 353 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s79-problems.tex) / [英文第 8 卷 · §79 · 第 2 题 · 原书 PDF 第 285 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s79-problems.tex)

铁磁椭球的一个主轴与易磁化轴重合，外加均匀磁场沿这一方向。假定材料是均匀磁化的单轴易轴型铁磁体，其磁导率由前题的无耗散朗道–栗弗席兹方程给出。采用高斯单位制，求椭球的均匀铁磁共振频率，并给出球和平面平行板两个极限。平板的板面垂直于易磁化轴。（基特尔，1947 年）

## 解答

### 解题思路

均匀共振时，磁化方向的微小偏转会改变椭球内部的退磁场。先用主轴退磁因子把两个横向场分量写成磁化扰动的函数，再求无外加交变场时能够自行维持的进动频率。

### 自洽退磁场与均匀进动

以三个主轴为坐标轴，令 $z$ 轴沿易轴和平衡磁化方向。设平衡磁化为 $M\hat{\mathbf z}$，外场为 $\mathfrak H\hat{\mathbf z}$。以 $n^{(x)},n^{(y)},n^{(z)}$ 表示三个主轴的退磁因子，归一化为 $n^{(x)}+n^{(y)}+n^{(z)}=1$，使退磁场的各分量为 $-4\pi n^{(i)}M_i$。于是平衡内场为

$$
H_0=\mathfrak H-4\pi n^{(z)}M.
$$

在均匀模式中，横向扰动也产生均匀退磁场。求自由振动时，外加交变场取零，因而

$$
H_x'=-4\pi n^{(x)}M_x',
\qquad
H_y'=-4\pi n^{(y)}M_y'.
$$

前题给出的线性进动方程为 $\dot M_x'=-\gamma(H_0+\beta M)M_y'+\gamma M H_y'$ 和 $\dot M_y'=\gamma(H_0+\beta M)M_x'-\gamma M H_x'$。代入退磁场，得到

$$
\begin{aligned}
\dot M_x'&=-\omega^{(y)}M_y',&
\omega^{(y)}&=\gamma\bigl[\beta M+\mathfrak H
+4\pi M(n^{(y)}-n^{(z)})\bigr],\\
\dot M_y'&=\omega^{(x)}M_x',&
\omega^{(x)}&=\gamma\bigl[\beta M+\mathfrak H
+4\pi M(n^{(x)}-n^{(z)})\bigr].
\end{aligned}
$$

对第一式再求一次时间导数，并用第二式消去 $\dot M_y'$，得到 $\ddot M_x'=-\omega^{(x)}\omega^{(y)}M_x'$。在所取平衡方向稳定、两个横向恢复系数均为正时，正频率为

$$
\boxed{\omega=\sqrt{\omega^{(x)}\omega^{(y)}}.}
$$

直接求进动方程的本征频率也涵盖某个退磁因子为零的情形。在这些情形中，先用磁化率消去磁化分量所得到的分式行列式，可能在共振处同时出现分子和分母为零。

### 球和平面平行板

球的三个方向等价，结合退磁因子之和为 $1$，得到 $n^{(x)}=n^{(y)}=n^{(z)}=1/3$。英文材料中的 $1/2$ 与这一归一化矛盾，应为 $1/3$。球的各方向退磁因子之差为零，所以

$$
\boxed{\omega_{\text{球}}=\gamma(\beta M+\mathfrak H).}
$$

对于板面垂直于 $z$ 轴的无限大平面平行板，$n^{(x)}=n^{(y)}=0$，$n^{(z)}=1$，故

$$
\boxed{\omega_{\text{平板}}=\gamma(\beta M+\mathfrak H-4\pi M),\qquad
\beta M+\mathfrak H>4\pi M.}
$$

这个不等式保证沿板法线均匀磁化的状态对小幅倾斜具有正的恢复系数。取等号时，均匀模式的频率降为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Within the ellipsoid there is a field $H_0 = \mathfrak{H} - 4\pi n^{(z)}M$ along the z-axis (the axis of easy magnetization); $n^{(x)}, n^{(y)}, n^{(z)}$ are the demagnetizing factors along the principal axes of the ellipsoid. A simple calculation of the determinant (79.8) gives

$$
\frac {\omega^ {(x)} \omega^ {(y)} - \omega^ {2}}{(\omega_ {M} + \omega_ {H}) ^ {2} - \omega^ {2}} = 0,
$$

where

$$
\begin{array}{r} \omega^ {(x)} = \gamma [ M \beta + \mathfrak {H} + 4 \pi M (n ^ {(x)} - n ^ {(z)}) ], \\ \omega^ {(y)} = \gamma [ M \beta + \mathfrak {H} + 4 \pi M (n ^ {(y)} - n ^ {(z)}) ]. \end{array}
$$

The homogeneous resonance frequency is therefore

$$
\omega = \sqrt {(\omega^ {(x)} \omega^ {(y)})}.
$$

For example, in the case of a sphere $n^{(x)} = n^{(y)} = n^{(z)} = \frac{1}{2}$ , and the resonance frequency is $\omega = \gamma (M\beta + \mathfrak{H})$ . For a plane-parallel slab whose surface is perpendicular to the easy-magnetization axis we have $n^{(x)} = n^{(y)} = 0$ , $n^{(z)} = 1$ , and the resonance frequency is $\omega = \gamma (M\beta + \mathfrak{H} - 4\pi M)$ ; the slab is magnetized if $M\beta + \mathfrak{H} > 4\pi M$ .

<!-- Source footnote, PDF p. 285 -->
† In Problems 2–4 the permeability of the substance is assumed to be given by the equations (1).

---
