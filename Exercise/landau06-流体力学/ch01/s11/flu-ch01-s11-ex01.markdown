## 题面

> [中文第 6 卷 · §11 · 第 1 题 · 原书 PDF 第 49 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s11-problems.tex) / [英文第 6 卷 · §11 · 第 1 题 · 原书 PDF 第 42 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s11-problems.tex)

写出球在理想流体中振动时的运动方程，以及球在振动流体带动下的运动方程。设球的半径为 $R$，密度为 $\rho_0$，周围流体不可压缩，密度为 $\rho$，绕球流动为势流。第一种情形中流体在远处静止，第二种情形中远处流体以空间均匀的速度 $\boldsymbol v(t)$ 振动。

## 解答

### 解题思路

球面压强中，只有对径相反的两点之间的压强差才贡献合力。利用绕球偶极势，可求出球加速所产生的附加质量力；若远处流体也在加速，还须计入背景压强梯度的作用。

### 求球所受的流体合力

设球心为 $\boldsymbol X(t)$，球速为 $\boldsymbol u=\dot{\boldsymbol X}$，$\boldsymbol r=\boldsymbol x-\boldsymbol X(t)$，$r=|\boldsymbol r|$，$\boldsymbol n=\boldsymbol r/r$。在远处速度为 $\boldsymbol v(t)$ 时，速度势可写成

$$
\varphi(\boldsymbol x,t)=\boldsymbol v(t)\cdot\boldsymbol x
-\frac{R^3}{2r^2}(\boldsymbol u-\boldsymbol v)\cdot\boldsymbol n.
$$

背景势给出球面法向速度 $\boldsymbol v\cdot\boldsymbol n$。偶极项对 $r$ 求导后，在球面补上 $(\boldsymbol u-\boldsymbol v)\cdot\boldsymbol n$，使流体法向速度等于球面法向速度。取 $\boldsymbol v=0$ 即得到 §10 第 2 题的绕球势。

由非定常伯努利方程，压强为 $p=C(t)-\rho(\partial_t\varphi+|\nabla\varphi|^2/2)$。求 $\partial_t\varphi$ 时固定实验室坐标 $\boldsymbol x$。球面上随 $\boldsymbol n\mapsto-\boldsymbol n$ 变号的部分为

$$
(\partial_t\varphi)_{\mathrm{奇}}
=R\dot{\boldsymbol v}\cdot\boldsymbol n
-\frac R2(\dot{\boldsymbol u}-\dot{\boldsymbol v})\cdot\boldsymbol n.
$$

其中球心平移产生的导数是偶极势的空间梯度与 $-\boldsymbol u$ 的点积，在球面上是偶函数。球面速度也是偶函数，所以 $|\nabla\varphi|^2$ 对压强合力没有贡献。于是用 $\boldsymbol F=-\int p\boldsymbol n\,\mathrm dS$ 和 $\int n_i n_j\,\mathrm dS=(4\pi R^2/3)\delta_{ij}$，得到

$$
\boldsymbol F
=\rho\mathcal V\,\dot{\boldsymbol v}
-\frac{\rho\mathcal V}{2}(\dot{\boldsymbol u}-\dot{\boldsymbol v}),
\qquad
\mathcal V=\frac{4\pi R^3}{3}.
$$

第一项来自加速背景流的压强梯度，第二项对应相对加速度。球的附加质量为 $m_{\rm a}=\rho\mathcal V/2$，即排开流体质量的一半；附加质量张量为 $m_{ij}=m_{\rm a}\delta_{ij}$。

### 两种振动的运动方程

记球质量为 $m_0=\rho_0\mathcal V$，外力为 $\boldsymbol f$。若远处流体静止，合力方程为

$$
(m_0+m_{\rm a})\dot{\boldsymbol u}=\boldsymbol f,
\qquad
\frac{4\pi R^3}{3}\left(\rho_0+\frac{\rho}{2}\right)
\dot{\boldsymbol u}=\boldsymbol f.
$$

若球仅由流体带动，取 $\boldsymbol f=0$，得到

$$
(m_0+m_{\rm a})\dot{\boldsymbol u}
=(\rho\mathcal V+m_{\rm a})\dot{\boldsymbol v}.
$$

因此球速与流速满足

$$
\boldsymbol u(t)=\frac{3\rho}{2\rho_0+\rho}\,\boldsymbol v(t)
+\boldsymbol C,
$$

其中常矢量 $\boldsymbol C$ 由初始速度决定。若球与流体从静止一同起振，或只取振动分量，就有 $\boldsymbol C=0$。此时球比流体密时，球的速度振幅较小；球比流体轻时，振幅较大；密度相等时，振幅相同。原解所谓“滞后”和“超前”对应这些振幅差异，比例系数为实正数，两者的振动同相。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Comparing (11.1) with the expression for $\phi$ for flow past a sphere obtained in §10, Problem 2, we see that

$$
\mathbf {A} = \frac {1}{2} R ^ {3} \mathbf {u},
$$

where R is the radius of the sphere. The total momentum transmitted to the fluid by the sphere is, according to (11.6), $P = \frac{2}{3}\pi\rho R^{3}u$ , so that the tensor $m_{ik}$ is

$$
m _ {i k} = \frac {2}{3} \pi \rho R ^ {3} \delta_ {i k}.
$$

<!-- Source PDF p. 43 -->

The drag on the moving sphere is

$$
\mathbf {F} = - \frac {2}{3} \pi \rho R ^ {3} d u / d t,
$$

and the equation of motion of the sphere oscillating in the fluid is

$$
\frac {4}{3} \pi R ^ {3} (\rho_ {0} + \frac {1}{2} \rho) \frac {\mathrm{d} \mathbf {u}}{\mathrm{d} t} = \mathbf {f},
$$

where $\rho_{0}$ is the density of the sphere. The coefficient of du/dt is the virtual mass of the sphere; it consists of the actual mass of the sphere and the induced mass, which in this case is half the mass of the fluid displaced by the sphere.

If the sphere is set in motion by the fluid, we have for its velocity, from (11.9),

$$
\mathbf {u} = \frac {3 \rho}{\rho + 2 \rho_ {0}} \mathbf {v}.
$$

If the density of the sphere exceeds that of the fluid $(\rho_{0} > \rho)$ , u < v, i.e. the sphere “lags behind” the fluid; if $\rho_{0} < \rho$ , on the other hand, the sphere “goes ahead”.

---
