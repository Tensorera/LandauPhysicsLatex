## 题面

> [中文第 6 卷 · §74 · 第 10 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex) / [英文第 6 卷 · §74 · 第 10 题 · 原书 PDF 第 300 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex)

流体占据以完全反射声波的刚性平壁为边界的半空间。流体中有一个发出球面声波的点源 $O$，距壁 $l$。图 49 中，$O'$ 为 $O$ 关于壁面的镜像点。求远离点源处辐射强度的方向分布，以及半空间内的总辐射功率与同一强度的点源在无限流体中所发出的总功率之比。

## 解答

### 解题思路

刚壁要求法向速度为零，所以在镜像位置放置一个同相点源。远区两列波的振幅几乎相等，方向分布由它们的程差决定，对流体一侧的半球积分即可求出总功率。

### 镜像声场与远区方向分布

令 $k=\omega/c$，$r$ 与 $r'$ 分别为观察点到 $O$ 与 $O'$ 的距离。取时间因子 $\mathrm e^{-\mathrm i\omega t}$，真实点源的速度势系数为 $C$。在壁面上，两列波到壁面任一点的距离相同，法向导数大小相等、符号相反。因此满足 $\partial_n\varphi=0$ 的声场为
$$
\varphi=C\left(\frac{\mathrm e^{\mathrm i kr}}{r}
+\frac{\mathrm e^{\mathrm i kr'}}{r'}\right)
\mathrm e^{-\mathrm i\omega t}.
$$

令 $\theta$ 为观察方向与指向流体内部的壁面法线之间的夹角。远区有 $r'=r+2l\cos\theta+O(l^2/r)$，于是
$$
\varphi\simeq\frac{C\,\mathrm e^{\mathrm i(kr-\omega t)}}{r}
\bigl(1+\mathrm e^{2\mathrm i kl\cos\theta}\bigr).
$$
若改用指向壁面的法线来量角，程差项的符号随之改变，所得强度相同。远区径向速度振幅等于速度势振幅乘以 $\mathrm i k$，故单位立体角的平均功率为
$$
\frac{\mathrm d I}{\mathrm d\Omega}
=\frac{\rho c k^2|C|^2}{2}
\bigl|1+\mathrm e^{2\mathrm i kl\cos\theta}\bigr|^2
=2\rho c k^2|C|^2\cos^2(kl\cos\theta).
$$

### 总辐射功率之比

无限流体中，同一个点源的单位立体角功率为 $W_0=\rho c k^2|C|^2/2$，所以 $I_\infty=4\pi W_0$。半空间中只对流体一侧积分，令 $\mu=\cos\theta$，则
$$
\begin{aligned}
\frac{I_{\mathrm{壁}}}{I_\infty}
&=\frac{2\pi W_0}{4\pi W_0}
\int_0^1\bigl[2+2\cos(2kl\mu)\bigr]\,\mathrm d\mu\\
&=1+\frac{\sin(2kl)}{2kl}.
\end{aligned}
$$
当 $kl\to0$ 时，两列波在整个辐射半球内近乎同相，总功率之比趋于 $2$。当 $kl\gg1$ 时，干涉项的角积分趋于零，比值趋于 $1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The sum of the direct and reflected waves is given by a solution of the wave equation such that the normal velocity component $v_{n} = \partial\phi/\partial n$ is zero at the wall. Such a solution is

$$
\phi = \left(\frac {e ^ {i k r}}{r} + \frac {e ^ {i k r ^ {\prime}}}{r ^ {\prime}}\right) e ^ {- i \omega t}
$$

(we omit the constant factor, for brevity), where $r$ is the distance from the source $O$ (Fig. 49), and $r'$ is the distance from a point $O'$ which is the image of $O$ in the wall. At large distances from the source we have $r' \cong r - 2l\cos \theta$ , so that

$$
\phi = \frac {e ^ {i (k r - \omega t)}}{r} (1 + e ^ {- 2 i k l \cos \theta}).
$$

The dependence of the intensity on direction is given by a factor $\cos^2 (kl\cos \theta)$ .

To determine the total intensity, we integrate the energy flux $\bar{\mathbf{q}} = p^{\prime}\mathbf{v} = -\rho \phi \mathrm{grad}\phi$ (sec (65.4)) over the surface of a sphere with arbitrarily small radius, centred at $O$ . This gives $2\pi \rho k\omega (1 + [1 / 2kl]\sin 2kl)$ . In an infinite medium, on the other hand, we should have simply a spherical wave $\phi = e^{j(ikr - \omega t)} / r$ , with a total energy flux $2\pi \rho k\omega$ . Thus the required ratio of intensities is $1 + (1 / 2kl)\sin 2kl$ .

<!-- Source PDF p. 301 -->

<!-- Source figure: PDF p. 301, v06_0161_0320, block 2630, bbox [375, 58, 596, 185] -->
FIG. 49

---
