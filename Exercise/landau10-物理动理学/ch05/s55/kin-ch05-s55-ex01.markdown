## 题面

> [中文第 10 卷 · §55 · 第 1 题 · 原书 PDF 第 226 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch05-ex-s55-problems.tex) / [英文第 10 卷 · §55 · 第 1 题 · 原书 PDF 第 239 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch05-ex-s55-problems.tex)

在满足条件（55.4）的磁旋等离子体中，求 $\omega\lesssim |k_z|v_{T\mathrm e}$ 时的电容率张量。$z$ 轴沿背景磁场，$k_z$ 为波矢的平行分量，$v_{T\mathrm e}=\sqrt{T_{\mathrm e}/m}$。取 $k_\perp v_{T\mathrm e}/\omega_{B\mathrm e}$ 的零阶近似。给定题面仅保留了对（55.4）的引用，该式的具体不等式未列出。

## 解答

### 解题思路

对电子分布作回旋相位平均，零次谐波受到平行电场 $E_z$ 驱动。沿磁场的自由运动产生分母 $k_zv_z-\omega-\mathrm i0$，其实部和虚部分别由主值积分和共振速度处的电子给出。

### 平行电场与电容率积分

设扰动按 $\exp(\mathrm i\boldsymbol k\cdot\boldsymbol r-\mathrm i\omega t)$ 变化，电子电荷为 $-e$，平衡分布 $f_0$ 为麦克斯韦分布，$\int f_0\,d^3p=N_{\mathrm e}$。记 $\Omega_{\mathrm e}^2=4\pi e^2N_{\mathrm e}/m$。在只保留电子零次回旋谐波的近似中，$\boldsymbol E\cdot\boldsymbol v$ 的回旋相位平均为 $E_zv_z$，故线性动理方程给出

$$
\delta f_0
=-\frac{eE_zv_z f_0}
{\mathrm iT_{\mathrm e}(k_zv_z-\omega-\mathrm i0)}.
$$

横向速度矩在回旋相位积分中为零。由 $j_z=-e\int v_z\delta f_0\,d^3p$、$P_z=j_z/(-\mathrm i\omega)$ 和 $\varepsilon_{zz}-1=4\pi P_z/E_z$，得到

$$
\varepsilon_{zz}-1=\frac{4\pi e^2}{\omega T_{\mathrm e}}
\int\frac{v_z^2f_0}{k_zv_z-\omega-\mathrm i0}\,d^3p.
$$

先将 $v_z^2$ 写成 $v_z(k_zv_z-\omega)/k_z+\omega v_z/k_z$。第一项约去分母后关于 $v_z$ 为奇函数，积分为零。再对剩下的积分使用 $v_z=(k_zv_z-\omega)/k_z+\omega/k_z$，得

$$
\varepsilon_{zz}-1
=\frac{4\pi e^2}{k_z^2T_{\mathrm e}}
\left[N_{\mathrm e}+\omega\int
\frac{f_0}{k_zv_z-\omega-\mathrm i0}\,d^3p\right].
$$

### 麦克斯韦积分与朗道虚部

对横向动量积分后，令 $u=\operatorname{sgn}(k_z)v_z/(\sqrt{2}v_{T\mathrm e})$，并定义

$$
\zeta=\frac{\omega}{\sqrt{2}|k_z|v_{T\mathrm e}},\qquad
Z(\zeta)=\frac{1}{\sqrt{\pi}}\int_{-\infty}^{\infty}
\frac{e^{-u^2}}{u-\zeta-\mathrm i0}\,du,\qquad
F(\zeta)=\zeta Z(\zeta).
$$

电子零次回旋谐波给出的张量为

$$
\boxed{
\varepsilon_{\alpha\beta}
=\delta_{\alpha\beta}
+\delta_{\alpha z}\delta_{\beta z}
\frac{\Omega_{\mathrm e}^2}{k_z^2v_{T\mathrm e}^2}
[1+F(\zeta)]
}.
$$

因 $1/(u-\zeta-\mathrm i0)=\mathcal P[1/(u-\zeta)]+\mathrm i\pi\delta(u-\zeta)$，其唯一保留的虚部分量为

$$
\boxed{
\varepsilon_{zz}''
=\frac{\sqrt{\pi}\,\omega\Omega_{\mathrm e}^2}
{\sqrt{2}|k_z|^3v_{T\mathrm e}^3}
\exp\left(-\frac{\omega^2}{2k_z^2v_{T\mathrm e}^2}\right)
}.
$$

在所用的时间约定下，$\omega>0$ 时 $\varepsilon_{zz}''>0$，对应共振电子吸收波的能量。

### 张量近似的适用范围

上述积分确定的是电子平行响应。要把它作为整个张量的主项，还需在所考虑的频率和波数范围内略去离子响应以及电子的横向回旋响应。仅令 $k_\perp v_{T\mathrm e}/\omega_{B\mathrm e}$ 趋于零，横向电场仍可驱动 $s=\pm1$ 谐波。所给推导明确采用了仅保留 $s=0$ 的排序，缺失的（55.4）决定这种排序对完整张量的适用范围。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the zero-order approximation with respect to the small parameter $k_{\mathrm{L}}v_{\mathrm{Td}} / \omega_{\mathrm{Bt}}$ , the distribution function for this case (the $s = 0$ term in the Fourier series (53.14), (53.15)) is

$$
\delta f = Q _ {0} \omega_ {B e} / i (k _ {z} v _ {z} - \omega),
$$

where

$$
Q _ {0} = - \frac {e f _ {0}}{\omega_ {\mathrm{Be}} T} \frac {1}{2 \pi} \int_ {0} ^ {2 \pi} E. v d \tau = - \frac {e v _ {t} E _ {t}}{\omega_ {\mathrm{Be}} T} f _ {0}.
$$

$\dagger$ In the limit $B_{0}\rightarrow0$ , the damping of course reappears because of electrons that satisfy the condition $\omega=k_{1}v=k_{2}v_{1}$ .

<!-- Source PDF p. 240 -->

With this function $\delta f$ , the polarization vector $P$ is in the $z$ -direction, and the only non-zero component of the tensor $\epsilon_{op} - \delta_{op}$ is

$$
\epsilon_ {m} - 1 = \frac {4 \pi e ^ {2}}{\omega T} \int \frac {f _ {0} (p) v _ {z} ^ {2} d ^ {3} p}{k _ {z} v _ {z} - \omega - i 0}.
$$

After the identical transformation

$$
v _ {z} ^ {2} = \frac {1}{k _ {z}} (k _ {z} v _ {z} - \omega) v _ {z} + \frac {\omega}{k _ {z}} v _ {z},
$$

the integral of the first term over $dp_{2}$ gives zero, and the second term yields the result

$$
\epsilon_ {z} = 1 = \frac {\Omega_ {e} ^ {2}}{k _ {z} ^ {2} v _ {f e} ^ {2}} [ F (\omega / \sqrt {2} | k _ {z} | v _ {f e}) + 1 ],
$$

The imaginary part of this is

$$
\epsilon_ {x z} ^ {u} = \frac {\pi^ {1 / 2} \omega \Omega_ {e} ^ {2}}{2 ^ {1 / 2} | k _ {z} | ^ {3} v _ {T e} ^ {3}} \exp (- \omega^ {2} / 2 k _ {z} ^ {2} v _ {T e} ^ {2}).
$$

---
