## 题面

> [中文第 6 卷 · §74 · 第 7 题 · 原书 PDF 第 340 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex) / [英文第 6 卷 · §74 · 第 7 题 · 原书 PDF 第 300 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex)

半径为 $R$ 的无限长圆柱体作均匀的径向简谐脉动，辐射声波的波长满足 $\lambda\gg R$。求圆柱体单位长度的声辐射功率。

## 解答

### 解题思路

各点的径向运动同相，声场只随到轴线的距离 $r$ 变化。先用柱面的径向速度确定出射柱面波的振幅，再把远区平均能流乘以单位长度圆柱面的面积。

### 出射波与辐射功率

设表面径向速度为 $u=u_0\mathrm e^{-\mathrm i\omega t}$，物理量取实部，$u_0$ 为复振幅。令 $k=\omega/c=2\pi/\lambda$。轴对称且沿轴线不变的速度势满足径向亥姆霍兹方程，其出射解为
$$
\varphi=C H_0^{(1)}(kr)\mathrm e^{-\mathrm i\omega t},
$$
其中 $H_0^{(1)}$ 是第一类零阶汉克尔函数。$kr\ll1$ 时，它的对数项为 $(2\mathrm i/\pi)\ln(kr)$，径向导数的首项为 $2\mathrm i/(\pi r)$。由 $\partial_r\varphi|_{r=R}=u$ 得到长波近似下的系数
$$
C\simeq\frac{\pi R u_0}{2\mathrm i}.
$$
因此近区速度势的对数项为 $Ru\ln(kr)$。在远区 $kr\gg1$，利用 $H_0^{(1)}(kr)\simeq\sqrt{2/(\pi kr)}\,\mathrm e^{\mathrm i(kr-\pi/4)}$，得到
$$
\varphi\simeq-Ru\sqrt{\frac{\mathrm i\pi}{2kr}}\,\mathrm e^{\mathrm i kr},
\qquad
\boldsymbol v\simeq
Ru\sqrt{\frac{\pi k}{2\mathrm i r}}\,\boldsymbol n\,\mathrm e^{\mathrm i kr},
$$
其中 $\boldsymbol n$ 是垂直轴线、指向外侧的径向单位矢量。求导时，作用在相位因子上的 $\mathrm i k$ 给出远区主项。

设 $V_r$ 为径向速度的复振幅，则周期平均能流密度为 $\rho c|V_r|^2/2$。单位长度的圆柱面面积是 $2\pi r$，故
$$
I=2\pi r\,\frac{\rho c}{2}
\frac{\pi k R^2|u_0|^2}{2r}
=\frac{\pi^2}{2}\rho\omega R^2|u_0|^2.
$$
英文转录末式中的 $|\phi_0|^2$ 应为 $|u_0|^2$。这里由柱面边界条件指定的是速度振幅，结果的量纲为功率除以长度。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to formula (74.14), we find first of all that, at distances $r \ll \lambda$ (in Problems 7 and 8 $r$ is the distance from the axis of the cylinder), the potential is $\phi = Ru \log kr$ , where $u = u_0 e^{-i\omega t}$ is the velocity of points on the surface of the cylinder. From a comparison with formulae (71.7) and (71.8), we now find that at large distances the potential has the form $\phi = -Ru \sqrt{(in / 2kr)} e^{ikr}$ . The velocity is therefore

$$
\mathbf {v} = R u \sqrt {(\pi k / 2 i r) \mathbf {n} e ^ {i k r}},
$$

where n is a unit vector perpendicular to the axis of the cylinder, and the intensity per unit length of the cylinder is $I = \frac{1}{2}\pi^{2}\rho\omega R^{2}|\phi_{0}|^{2}$ .

---
