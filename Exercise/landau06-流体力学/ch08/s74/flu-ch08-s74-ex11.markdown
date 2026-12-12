## 题面

> [中文第 6 卷 · §74 · 第 11 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex) / [英文第 6 卷 · §74 · 第 11 题 · 原书 PDF 第 301 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex)

流体占据以平坦自由面为边界的半空间。发出球面声波的点源 $O$ 距自由面 $l$，镜像点 $O'$ 的几何布置沿用图 49。在线性声学中取自由面处的声压扰动为零。求远区辐射强度的方向分布，以及半空间内的总辐射功率与同一强度的点源在无限流体中所发出的总功率之比。

## 解答

### 解题思路

自由面上的声压为零，两列球面波到达该面时必须相消，因此镜像源应取相反振幅。用远区程差求出相消和相长的方向，再把能流在流体一侧积分。

### 自由面条件与远场

令 $C$ 为真实点源的速度势系数，$r$、$r'$ 分别为观察点到真实点源和镜像点的距离。取 $k=\omega/c$，并用 $\mathrm e^{-\mathrm i\omega t}$ 表示单色振动。由 $p'=-\rho\partial_t\varphi=\mathrm i\rho\omega\varphi$，可把自由面上的条件写为 $\varphi=0$。由于自由面上 $r=r'$，满足条件的出射解为
$$
\varphi=C\left(\frac{\mathrm e^{\mathrm i kr}}{r}
-\frac{\mathrm e^{\mathrm i kr'}}{r'}\right)
\mathrm e^{-\mathrm i\omega t}.
$$
令 $\theta$ 为辐射方向与指向流体内部的自由面法线之间的夹角。远区 $r'\simeq r+2l\cos\theta$，因此干涉振幅因子为 $1-\mathrm e^{2\mathrm i kl\cos\theta}$。设 $W_0=\rho c k^2|C|^2/2$ 为无限流体中同一源的单位立体角功率，则
$$
\frac{\mathrm d I}{\mathrm d\Omega}
=W_0\bigl|1-\mathrm e^{2\mathrm i kl\cos\theta}\bigr|^2
=4W_0\sin^2(kl\cos\theta).
$$
沿自由面的方向有 $\cos\theta=0$，远场主项相消。

### 总辐射功率之比

取 $\mu=\cos\theta$。对流体一侧的半球积分，并除以无限流体中的功率 $4\pi W_0$，得到
$$
\frac{I_{\mathrm{自由面}}}{I_\infty}
=\frac{2\pi W_0}{4\pi W_0}
\int_0^1\bigl[2-2\cos(2kl\mu)\bigr]\,\mathrm d\mu
=1-\frac{\sin(2kl)}{2kl}.
$$
当 $kl\ll1$ 时，比值约为 $(2kl)^2/6$。这时真实源和反相镜像源相距远小于波长，远区只留下随源间距减小而减弱的偶极项。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. At the free surface the condition $p' = -\rho \dot{\phi} = 0$ must hold; in a monochromatic wave this is equivalent to $\phi = 0$ . The corresponding solution of the wave equation is

$$
\phi = \left(\frac {e ^ {i k r}}{r} - \frac {e ^ {i k r ^ {\prime}}}{r ^ {\prime}}\right) e ^ {- i \omega t}.
$$

At large distances from the source, the intensity is given by a factor $\sin^2 (kl\cos \theta)$ . The required ratio of intensities is $1 - (1 / 2kl)\sin 2kl$ .

---
