## 题面

> [中文第 6 卷 · §74 · 第 8 题 · 原书 PDF 第 341 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex) / [英文第 6 卷 · §74 · 第 8 题 · 原书 PDF 第 300 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex)

半径为 $R$ 的圆柱体沿垂直于轴线的方向作小幅简谐平动。求它发出的声辐射，包括辐射的方向分布和总强度。沿用第 7 题的无限长圆柱模型，强度按单位轴向长度计算。

## 解答

### 解题思路

横向平动在圆柱面上产生正比于 $\cos\theta$ 的径向速度，因此只需匹配一阶角向模式。用一阶出射柱面波求出远场，再对方位角积分即可得到单位长度的辐射功率。

### 柱面偶极波与方向分布

令 $\boldsymbol u_0$ 为柱体的速度复振幅，$r$ 为到轴线的距离，$\boldsymbol n$ 为横截面内的径向单位矢量，$\theta$ 为 $\boldsymbol n$ 与振动方向的夹角。令 $k=\omega/c$，采用 $\mathrm e^{-\mathrm i\omega t}$ 的时间因子。柱面上的法向速度振幅为 $\boldsymbol u_0\cdot\boldsymbol n$，故出射速度势可以写成
$$
\varphi=(\boldsymbol u_0\cdot\boldsymbol n)
\frac{H_1^{(1)}(kr)}{kH_1^{(1)\prime}(kR)}
\mathrm e^{-\mathrm i\omega t}.
$$
这里 $H_1^{(1)}$ 是第一类一阶汉克尔函数，撇号表示对其自变量求导。分母使 $\partial_r\varphi|_{r=R}=(\boldsymbol u_0\cdot\boldsymbol n)\mathrm e^{-\mathrm i\omega t}$。

在远区 $kr\gg1$，
$$
H_1^{(1)}(kr)\simeq
\sqrt{\frac{2}{\pi kr}}\,\mathrm e^{\mathrm i(kr-3\pi/4)}.
$$
径向速度振幅的主项为速度势振幅乘以 $\mathrm i k$，角向梯度则多衰减一个 $1/r$。于是，单位长度、单位方位角对应的平均功率为
$$
\frac{\mathrm dI}{\mathrm d\theta}
=r\,\frac{\rho c}{2}|V_r|^2
=\frac{\rho c|\boldsymbol u_0|^2}{\pi k|H_1^{(1)\prime}(kR)|^2}
\cos^2\theta.
$$
辐射在振动轴的两个方向上最强，垂直于振动方向时为零。英文转录中远区速度的矢量因子应为 $\boldsymbol n(\boldsymbol u\cdot\boldsymbol n)$，它同时体现了径向传播和柱面法向速度的角分布。

### 总功率与长波结果

由 $\int_0^{2\pi}\cos^2\theta\,\mathrm d\theta=\pi$，得到任意 $kR$ 下的单位长度辐射功率
$$
I=\frac{\rho c|\boldsymbol u_0|^2}
{k|H_1^{(1)\prime}(kR)|^2}.
$$
题面未重述波长条件。所给的幂律结果采用了 $kR\ll1$ 的长波近似，此时 $H_1^{(1)}(z)\simeq-2\mathrm i/(\pi z)$，所以 $H_1^{(1)\prime}(z)\simeq2\mathrm i/(\pi z^2)$。在 $R\le r\ll k^{-1}$ 的近区，同样的展开给出
$$
\varphi\simeq-\frac{R^2}{r}(\boldsymbol u\cdot\boldsymbol n)
=-\nabla\cdot\bigl(R^2\boldsymbol u\ln(kr)\bigr),
\qquad
\boldsymbol u=\boldsymbol u_0\mathrm e^{-\mathrm i\omega t}.
$$
将小自变量导数代入功率式，得到
$$
I\simeq \frac{\pi^2}{4}\rho c k^3R^4|\boldsymbol u_0|^2
=\frac{\pi^2}{4c^2}\rho\omega^3R^4|\boldsymbol u_0|^2.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. At distances $r \ll \lambda$ we have $\phi = -\operatorname{div}(R^2\mathbf{u}\log kr)$ ; cf. formula (74.18) and §10, Problem 3. Hence we conclude that at large distances

$$
\phi = R ^ {2} \sqrt {(i \pi / 2 k)} \operatorname{div} (e ^ {i k r} \mathbf {u} / \sqrt {r}) = - R ^ {2} \mathbf {u} \cdot \mathbf {n} \sqrt {(\pi k / 2 i r)} e ^ {i k r},
$$

whence the velocity is $\mathbf{v} = -kR^{2}\sqrt{(i\pi k/2r)}\mathbf{u}(\mathbf{u}\cdot\mathbf{u})e^{ikr}$ . The intensity is proportional to the squared cosine of the angle between the directions of oscillation and emission. The total intensity is $I = (\pi^{2}/4c^{2})\rho\omega^{3}R^{4}|\mathbf{u}_{0}|^{2}$ .

---
