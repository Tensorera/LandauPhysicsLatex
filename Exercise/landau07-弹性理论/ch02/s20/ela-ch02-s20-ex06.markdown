## 题面

> [中文第 7 卷 · §20 · 第 6 题 · 原书 PDF 第 106 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex) / [英文第 7 卷 · §20 · 第 6 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex)

一根长为 $l$ 的圆截面杆，两端支承在球铰上。杆受轴向拉力 $T$，并在正中间受到横向集中力 $f$。求小挠度下杆的形状。若轴向拉力由横向弯曲使杆伸长而产生，求确定 $T$ 的方程。

## 解答

### 解题思路

横向力作用在中点，两端支承相同，因此只需解左半杆。先用左半杆的横向合力建立斜率方程，再用铰端弯矩为零和中点斜率为零确定积分常数。若 $T$ 未知，就把求得的斜率代入杆的伸长量。

### 已知轴向拉力时的挠曲线

取 $z$ 沿未变形的杆轴，左端为 $z=0$，挠度 $\zeta$ 以 $f$ 的方向为正。设 $E$ 为杨氏模量，$I$ 为截面对过形心直径的面积惯性矩，撇号表示对 $z$ 求导。

两端横向支反力的大小各为 $f/2$。按左半杆的截面横向合力取正，弯曲贡献为 $-EI\zeta'''$，轴向拉力沿倾斜截面的横向分量为 $T\zeta'$。因此

$$
-EI\zeta'''+T\zeta'=\frac f2,
\qquad 0<z<\frac l2.
$$

铰端固定横向位置而允许转动，故 $\zeta(0)=0$、$\zeta''(0)=0$。中点的集中力使截面横向合力发生跳变，斜率仍连续。由挠曲线关于中点对称，$\zeta'(l/2)=0$。

令 $k=\sqrt{T/(EI)}$、$u=\zeta'$。当 $T>0$ 时，斜率方程及其通解为

$$
u''-k^2u=-\frac{f}{2EI},
\qquad
u=\frac{f}{2T}+A\cosh(kz)+B\sinh(kz).
$$

由 $u'(0)=0$ 得 $B=0$，由 $u(l/2)=0$ 得 $A=-f/[2T\cosh(kl/2)]$。积分并用 $\zeta(0)=0$，得到全杆的挠曲线

$$
\boxed{
\zeta(z)=\frac{f}{2T}
\left[d-\frac{\sinh(kd)}{k\cosh(kl/2)}\right],
\qquad d=\min\{z,l-z\}.
}
$$

当 $kl\ll 1$ 时，括号内的首项为 $k^2d(l^2/8-d^2/6)$。用 $T=EI k^2$ 化简，得到无轴向拉力时两端铰支杆的结果

$$
\zeta(z)\longrightarrow \frac{fd}{48EI}(3l^2-4d^2),
\qquad
\zeta(l/2)\longrightarrow \frac{fl^3}{48EI}.
$$

当 $kl\gg 1$ 时，双曲函数修正主要集中在中点附近、宽度约为 $k^{-1}$ 的区域。此区域外，左半杆有 $\zeta\simeq fz/(2T)$，右半杆为其镜像。这是柔索近似中的两条直线段，英文大拉力公式中的 $\pi$ 应为左半杆的坐标 $z$。

### 拉力由弯曲伸长产生时

设杆原先无轴向预拉伸，两铰的间距固定为杆的自然长度 $l$，截面积为 $S$。在小斜率近似下，弧长增量和轴向伸长满足

$$
\Delta l\simeq \frac12\int_0^l(\zeta')^2\,\mathrm dz,
\qquad
T=ES\frac{\Delta l}{l}.
$$

令 $h=l/2$、$\lambda=kh$。利用两半杆的对称性，伸长条件成为

$$
T=\frac{ESf^2}{8T^2}\,
\frac1h\int_0^h
\left(1-\frac{\cosh(kz)}{\cosh\lambda}\right)^2\mathrm dz.
$$

展开平方，用 $\cosh^2(kz)=[1+\cosh(2kz)]/2$ 积分，得到

$$
\begin{aligned}
\frac1h\int_0^h
\left(1-\frac{\cosh(kz)}{\cosh\lambda}\right)^2\mathrm dz
&=1-\frac{2\tanh\lambda}{\lambda}
+\frac{1}{2\cosh^2\lambda}
+\frac{\tanh\lambda}{2\lambda}\\
&=\frac32-\frac12\tanh^2\lambda
-\frac{3}{2\lambda}\tanh\lambda .
\end{aligned}
$$

所以由 $T=EI k^2$ 得到确定拉力的隐式方程

$$
\boxed{
\frac{1}{k^6}
\left[
\frac32-\frac12\tanh^2\frac{kl}{2}
-\frac{3}{kl}\tanh\frac{kl}{2}
\right]
=\frac{8E^2I^3}{f^2S}.
}
$$

中英文所给方程的 $\tanh^2(kl/2)$ 项都写成了正号。平方积分中的 $1/(2\cosh^2\lambda)$ 化为 $(1-\tanh^2\lambda)/2$ 后，该项应取负号。作为检验，$\lambda\to 0$ 时斜率括号 $1-\cosh(kz)/\cosh\lambda$ 从二阶开始，其平方平均值应从四阶开始，修正后的方程满足这一点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. On the segment $0 \leqslant x \leqslant \frac{1}{2} l$ the shearing force is $\frac{1}{2} f$ , so that (20.15) gives the equation

$$
\zeta^ {\prime \prime \prime} - T \zeta^ {\prime} / E I = - f / 2 E I.
$$

The boundary conditions are $\zeta = \zeta'' = 0$ for $z = 0$ and $l$ ; $\zeta' = 0$ for $z = \frac{1}{2} l$ (since $\zeta'$ is continuous). The shape of the rod (in the segment $0 \leqslant z \leqslant \frac{1}{2} l$ ) is given by

$$
\zeta = \frac {f}{2 T} \left(z - \frac {\sinh k z}{k \cosh \frac {1}{2} k l}\right), \quad k = \sqrt {(T / E I)}.
$$

For small $k$ this gives the result obtained in Problem 2 (b). For large $k$ it becomes $\zeta = f\pi / 2T$ , i.e., in accordance with equations (20.17), a flexible wire under a force $f$ takes the form of two straight pieces intersecting at $z = \frac{1}{2} l$ .

If the force $T$ is due to the stretching of the rod by the transverse force, it must be determined by formula (20.16). Substituting the above result, we obtain the equation

$$
\frac {1}{k ^ {6}} \left[ \frac {3}{2} + \frac {1}{2} \tanh ^ {2} \frac {1}{2} k l - \frac {3}{k l} \tanh \frac {1}{2} k l \right] = \frac {8 E ^ {2} I ^ {3}}{f ^ {2} S},
$$

which determines T as an implicit function of f.

---
