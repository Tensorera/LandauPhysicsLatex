## 题面

> [中文第 10 卷 · §31 · 第 4 题 · 原书 PDF 第 135 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch03-ex-s31-problems.tex) / [英文第 10 卷 · §31 · 第 4 题 · 原书 PDF 第 141 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch03-ex-s31-problems.tex)

对于温度满足 $T_{\mathrm e}\ll mc^2$ 的非相对论性电子等离体，在相速度满足 $\omega/k\sim c\gg v_{T\mathrm e}$ 时，求纵向电容率 $\varepsilon_l$ 的虚部。这里 $v_{T\mathrm e}=\sqrt{T_{\mathrm e}/m}$，采用高斯单位制。

## 解答

### 解题思路

纵向虚部来自满足 $v_z=\omega/k$ 的共振电子。当相速度接近光速时，共振只涉及分布的高能尾部，因此用相对论能量确定最低共振动量，再计算该动量附近对积分的贡献。

### 从角积分确定共振动量

设 $u=\omega/k>0$，$\mu=\cos\theta$，并保留精确的能量和速率关系

$$
E_p=\sqrt{m^2c^4+p^2c^2},
\qquad
v(p)=\frac{\mathrm{d}E_p}{\mathrm{d}p}=\frac{pc^2}{E_p}.
$$

对各向同性玻尔兹曼分布，有 $\partial f/\partial p_z=-fv\mu/T_{\mathrm e}$。纵向动理响应可写为

$$
\varepsilon_l-1=
\frac{4\pi e^2}{kT_{\mathrm e}}
\int\frac{fv\mu}{kv\mu-\omega-\mathrm{i}0}\,\mathrm{d}^3p .
$$

取虚部时，$\operatorname{Im}(kv\mu-\omega-\mathrm{i}0)^{-1}=\pi\delta(kv\mu-\omega)$。角积分给出雅可比因子 $1/(kv)$，并把 $\mu$ 取为 $\omega/(kv)$。所以只有 $v\ge u$ 的粒子有贡献。对 $0<u<c$，令 $\gamma_u=(1-u^2/c^2)^{-1/2}$，则

$$
p_m=m\gamma_u u,\qquad E_{p_m}=mc^2\gamma_u,\qquad
\varepsilon_l''=
\frac{8\pi^3e^2\omega}{k^3T_{\mathrm e}}
\int_{p_m}^{\infty}\frac{f(p)p^2}{v(p)}\,\mathrm{d}p .
$$

若 $u\ge c$，任何有限动量的电子都无法满足共振条件，因而 $\varepsilon_l''=0$。

### 计算高能尾部的积分

归一化由 $p^2/(2m)\sim T_{\mathrm e}$ 的主体电子决定，故归一化因子可以取非相对论近似。对共振尾部的指数仍保留精确能量，得到

$$
f(p)\simeq \frac{N_{\mathrm e}}{(2\pi m T_{\mathrm e})^{3/2}}
\exp\left[-\frac{E_p-mc^2}{T_{\mathrm e}}\right].
$$

下限附近有 $E_p\simeq E_{p_m}+u(p-p_m)$，于是主要积分区间的宽度为 $T_{\mathrm e}/u$。它与 $p_m$ 的比值是 $T_{\mathrm e}/(m\gamma_u u^2)\ll1$，故指数外可令 $p=p_m$、$v=u$。由此

$$
\int_{p_m}^{\infty}\frac{f(p)p^2}{v(p)}\,\mathrm{d}p
\simeq f(p_m)\frac{p_m^2}{u}
\int_0^\infty \mathrm{e}^{-us/T_{\mathrm e}}\,\mathrm{d}s
=f(p_m)m^2\gamma_u^2T_{\mathrm e}.
$$

代入 $\Omega_{\mathrm e}^2=4\pi N_{\mathrm e}e^2/m$，得到从光速以下接近时的结果

$$
\boxed{
\varepsilon_l''\simeq
\sqrt{\frac{\pi}{2}}\,
\frac{\omega\Omega_{\mathrm e}^2}{(k v_{T\mathrm e})^3}\,
\gamma_u^2
\exp\left[-\frac{mc^2}{T_{\mathrm e}}(\gamma_u-1)\right],
\qquad u=\frac{\omega}{k}<c.
}
$$

当 $u\to c^-$ 时，最低共振能量发散，指数衰减压过 $\gamma_u^2$ 的增长，故虚部趋于零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From (29.9), which is valid for any electron speeds, we find by integration over $d\cos \theta$

$$
\epsilon^{\prime\prime} (\omega , k) = \frac {8 \pi^ {3} e ^ {2} \omega}{k ^ {3} T _ {e}} \int_ {p _ {m}} ^ {\infty} \frac {f (p) p ^ {2}}{v} d p, \quad p _ {m} = \frac {m c \omega}{\sqrt {(c ^ {2} k ^ {2} - \omega^ {2})}}\tag{9}
$$

(the pole $\cos \theta = \omega / kv$ lies on the contour of integration with respect to $\cos \theta$ only if $\omega / kv < 1$ ; the lower limit of integration over $dp$ therefore corresponds to $v = \omega / k$ ). The distribution function for $T_{e} \ll m c^{2}$ , valid for all electron speeds, is

$$
\begin{array}{c} f(p)=\frac{N_e}{(2\pi m T_e)^{3/2}}\exp\left(\frac{mc^2}{T_e}-\frac{\epsilon(p)}{T_e}\right), \\ \epsilon=c(p^2+m^2c^2)^{1/2}, \end{array}
$$

the value of the normalization integral being governed by the range $\epsilon - mc^2 \approx p^2 / 2m \sim T_e \ll mc^2$ . In the integral (9), with $\omega / k \sim c \gg v_{Te}$ , the important range of values of $p$ is that near the lower limit. Putting in

<!-- Source PDF p. 142 -->

the exponential

$$
\begin{array}{r l} \epsilon (p) & = \epsilon (p _ {m}) + [ d \epsilon / d p ] _ {p - p _ {m}} (p - p _ {m}) \\ & = \epsilon (p _ {m}) + (\omega / k) (p - p _ {m}), \end{array}
$$

and in the coefficient of the exponential $p \approx p_m, v \approx \omega / k$ , and integrating with respect to $p - p_m$ from 0 to $x$ , we obtain

$$
\epsilon_ {i} ^ {*} = \sqrt {\frac {\pi}{2}} \frac {\omega \Omega_ {e} ^ {2}}{(k r _ {t}) ^ {3}} \frac {1}{1 - (\omega / k c) ^ {2}} \exp \left\{- \frac {m c ^ {2}}{T _ {e}} \left[ \frac {1}{\sqrt {[ 1 - (\omega / k c) ^ {2} ]}} - 1 \right] \right\}.
$$

This gives the form in which $\epsilon_{i}^{*}$ tends to zero as $\omega / kc\to 1$ .

---
