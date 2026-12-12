## 题面

> [中文第 10 卷 · §55 · 第 2 题 · 原书 PDF 第 227 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch05-ex-s55-problems.tex) / [英文第 10 卷 · §55 · 第 2 题 · 原书 PDF 第 240 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch05-ex-s55-problems.tex)

对于极端相对论性磁旋电子等离子体，求 $k\to0$ 时电容率张量的反厄米部分。电子温度满足 $T\gg mc^2$。背景磁场沿 $z$ 轴，采用高斯单位制，温度以能量为单位。

## 解答

### 解题思路

即使波矢趋于零，电子回旋频率仍随粒子能量变化，因此固定波频可以与某一能量的电子共振。先找出能驱动共振的圆偏振，再用共振极点的留数求吸收张量。

### 相对论性回旋共振与角积分

取时间因子 $e^{-\mathrm i\omega t}$，先考虑 $\omega>0$。记电子能量为 $\mathcal E=\sqrt{p^2c^2+m^2c^4}$，静止能量为 $\mathcal E_0=mc^2$，并记 $\omega_{B\mathrm e}=eB/(mc)>0$。由 $\boldsymbol v=\boldsymbol p c^2/\mathcal E$，电子的回旋角频率为

$$
\omega_{\mathrm g}(\mathcal E)=\frac{\omega_{B\mathrm e}\mathcal E_0}{\mathcal E}.
$$

设 $\varphi$ 为动量方位角，电子的回旋算子为 $\omega_{\mathrm g}\partial_\varphi$。横向电场的驱动项可按 $e^{\pm\mathrm i\varphi}$ 展开。正频率下，含 $\omega-\omega_{\mathrm g}$ 的一项给出共振

$$
\delta f_+
=-\frac{\mathrm i e\,v_\perp e^{\mathrm i\varphi} f_0}
{2T(\omega-\omega_{\mathrm g}+\mathrm i0)}(E_x-\mathrm i E_y),
\qquad
f_0\simeq \frac{N_{\mathrm e}c^3}{8\pi T^3}e^{-\mathcal E/T}.
$$

归一化因子取极端相对论性近似，回旋频率和动量积分的下限仍使用精确能量关系。另一圆偏振的分母为 $\omega+\omega_{\mathrm g}$，平行驱动的分母为 $\omega$，在有限正频率都没有共振极点。

用 $\boldsymbol P=e\int\boldsymbol v\,\delta f_+\,d^3p/(\mathrm i\omega)$ 计算极化。令 $\theta$ 为动量与磁场的夹角，有

$$
\int v_xv_\perp e^{\mathrm i\varphi}\,d\Omega_{\boldsymbol p}
=\frac{4\pi v^2}{3},\qquad
\int v_yv_\perp e^{\mathrm i\varphi}\,d\Omega_{\boldsymbol p}
=\mathrm i\,\frac{4\pi v^2}{3}.
$$

因此共振项对电容率的贡献具有矩阵形式

$$
\Delta\boldsymbol\varepsilon_+
=\chi_+
\begin{pmatrix}
1&-\mathrm i&0\\
\mathrm i&1&0\\
0&0&0
\end{pmatrix}.
$$

利用 $p^2dp=p\mathcal E\,d\mathcal E/c^2$ 和 $cp=\sqrt{\mathcal E^2-\mathcal E_0^2}$，角积分后的径向积分为

$$
\begin{aligned}
\chi_+
&=-\frac{8\pi^2e^2}{3\omega T}
\int_0^\infty\frac{p^2v^2 f_0}{\omega-\omega_{\mathrm g}+\mathrm i0}\,dp\\
&=-\frac{\Omega_{\mathrm e}^2\mathcal E_0}{12\omega^2T^4}
\int_{\mathcal E_0}^\infty
\frac{(\mathcal E^2-\mathcal E_0^2)^{3/2}e^{-\mathcal E/T}}
{\mathcal E-\mathcal E_*+\mathrm i0}\,d\mathcal E,
\qquad
\mathcal E_*=\frac{\omega_{B\mathrm e}\mathcal E_0}{\omega},
\end{aligned}
$$

其中 $\Omega_{\mathrm e}^2=4\pi e^2N_{\mathrm e}/m$。

### 提取反厄米部分

极点位于积分区间内部的条件是 $0<\omega<\omega_{B\mathrm e}$。由 $1/(x+\mathrm i0)=\mathcal P(1/x)-\mathrm i\pi\delta(x)$，得到

$$
\begin{aligned}
D(\omega)=\operatorname{Im}\chi_+
&=\frac{\pi\Omega_{\mathrm e}^2\mathcal E_0}{12\omega^2T^4}
 (\mathcal E_*^2-\mathcal E_0^2)^{3/2}e^{-\mathcal E_*/T}\\
&=\frac{\pi\Omega_{\mathrm e}^2\omega_{B\mathrm e}^3}{12\omega^5}
\left(\frac{mc^2}{T}\right)^4
\left(1-\frac{\omega^2}{\omega_{B\mathrm e}^2}\right)^{3/2}
\exp\left(-\frac{mc^2\omega_{B\mathrm e}}{\omega T}\right).
\end{aligned}
$$

在 $\omega\geq\omega_{B\mathrm e}$ 时取 $D=0$，其中等号处的相空间权重为零。由于上面的圆偏振矩阵是厄米矩阵，所求反厄米部分为

$$
\boxed{
\frac{\boldsymbol\varepsilon-\boldsymbol\varepsilon^\dagger}{2}
=\mathrm iD(\omega)
\begin{pmatrix}
1&-\mathrm i&0\\
\mathrm i&1&0\\
0&0&0
\end{pmatrix}
}.
$$

按分量写就是 $\operatorname{Im}\varepsilon_{xx}=\operatorname{Im}\varepsilon_{yy}=\operatorname{Re}\varepsilon_{xy}=D$，且 $\operatorname{Re}\varepsilon_{yx}=-D$。负频率由实场条件 $\boldsymbol\varepsilon(-\omega)=\boldsymbol\varepsilon(\omega)^*$ 得到。所给末式漏掉了 $(mc^2/T)^4$，它由径向积分前的 $\mathcal E_0/T^4$ 和极点处相空间权重的 $\mathcal E_0^3$ 共同产生。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the relativistic case, the transport equation (53.5) remains unchanged, but in the transformation to (53.6) the relativistic relation $p = \epsilon v / c^2$ (where $\epsilon$ is the electron energy) in place of $p = mv$ replaces $e_{\alpha \beta}$ , by $e_{\alpha \beta} m c^1 / c$ ; the subsequent formulae in §53, with this change, then remain valid. When $k = 0$ , damping arises only from the simple cyclotron resonance. Hence, to calculate the anti-Hermitian part of $e_{\alpha \beta}$ , it is sufficient to take the term with $s = 1$ in (53.14) and (53.15). Analogously to (55.5) and (55.6), we find

$$
\delta f = - \frac {i e p _ {1} c ^ {2} e ^ {n} f _ {0}}{2 T \epsilon (\omega - \omega_ {\mathrm{Br}} m c ^ {2} / \epsilon)} (E _ {x} - i E _ {y}).
$$

The ultra-relativistic $(T \gg mc^2)$ function $f_0$ is†

$$
f _ {0} = (N _ {e} c ^ {3} / 8 \pi T ^ {3}) e ^ {- a / T}.
$$

The polarization vector is calculated as

$$
P = \frac {e}{i \omega} \int (p c ^ {2} / \epsilon) \delta f d ^ {\prime} p,
$$

where $d^3 p$ is to be expressed as $p^2 dp do = p\epsilon d\epsilon do / c^2$ . The integration over $do$ , with $cp = (\epsilon^2 - m^2 c^4)^{10}$ , gives

$$
\begin{array}{r l} \epsilon_ {i 1} - 1 & = \epsilon_ {j j} - 1 = i \epsilon_ {i j} \\ & = - \frac {\Omega_ {e} ^ {2} m c ^ {2}}{1 2 \omega^ {2} T ^ {2}} \int_ {m ^ {2}} ^ {\infty} \frac {(\epsilon^ {2} - m ^ {2} c ^ {4}) ^ {3 / 2} e ^ {- \alpha T} d \epsilon}{\epsilon - \omega_ {0} m c ^ {2} / \omega + i 0}. \end{array}
$$

The integral has an imaginary part if the pole $\epsilon = \omega n, mc^2 l_{\omega}$ lies in the range of integration, i.e. if $\omega < \omega_{\mathrm{B}}$ . In this case the final result is

$$
\epsilon_ {x x} ^ {\prime \prime} = \epsilon_ {y y} ^ {\prime \prime} = \epsilon_ {x y} ^ {\prime} = \frac {\pi \Omega_ {e} ^ {2} \omega^ {3}}{1 2 \omega^ {3}} \left(1 - \frac {\omega^ {2}}{\omega_ {B e} ^ {2}}\right) ^ {3 / 2} \exp \left(- \frac {m c ^ {2} \omega_ {B e}}{\omega T}\right).
$$

---
