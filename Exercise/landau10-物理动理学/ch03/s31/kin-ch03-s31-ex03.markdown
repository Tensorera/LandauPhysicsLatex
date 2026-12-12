## 题面

> [中文第 10 卷 · §31 · 第 3 题 · 原书 PDF 第 134 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch03-ex-s31-problems.tex) / [英文第 10 卷 · §31 · 第 3 题 · 原书 PDF 第 141 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch03-ex-s31-problems.tex)

在高斯单位制中，求极端相对论性电子等离体的纵向和横向电容率。电子温度满足 $T_{\mathrm e}\gg mc^2$，其中 $m$ 为电子质量，$c$ 为光速。

## 解答

### 解题思路

极端相对论近似下，所有参与响应的电子都取速率 $c$，因而共振分母只依赖速度方向。先用数密度完成动量大小的积分，再分别计算纵向和横向投影的角积分。

### 化为角积分

记 $e>0$ 为元电荷，$N_{\mathrm e}$ 为电子数密度。采用无碰撞、经典玻尔兹曼分布，只计电子响应。记 $E_p$ 为单粒子能量，极端相对论近似给出

$$
E_p=cp,\qquad \boldsymbol v=c\,\frac{\boldsymbol p}{p},\qquad
f(p)=\frac{N_{\mathrm e}c^3}{8\pi T_{\mathrm e}^3}\,
\mathrm{e}^{-cp/T_{\mathrm e}}.
$$

其中 $\int_0^\infty 2\pi p^2f(p)\,\mathrm{d}p=N_{\mathrm e}/2$。由于 $\partial f/\partial p_\beta=-fv_\beta/T_{\mathrm e}$，上一题的线性响应张量可写成

$$
\varepsilon_{\alpha\beta}-\delta_{\alpha\beta}
=\frac{4\pi e^2}{\omega T_{\mathrm e}}
\int\frac{fv_\alpha v_\beta}
{kv\cos\theta-\omega-\mathrm{i}0}\,\mathrm{d}^3p .
$$

设 $\mu=\cos\theta$，$x=\omega/(kc)$，$B=4\pi N_{\mathrm e}e^2/(k^2 T_{\mathrm e})$。纵向投影使用 $v_z^2=c^2\mu^2$，横向投影使用 $(v_x^2+v_y^2)/2=c^2(1-\mu^2)/2$，于是

$$
\begin{aligned}
\varepsilon_l-1
&=\frac{B}{2x}\int_{-1}^{1}\frac{\mu^2}{\mu-x-\mathrm{i}0}\,\mathrm{d}\mu
=\frac B2\int_{-1}^{1}\frac{\mu}{\mu-x-\mathrm{i}0}\,\mathrm{d}\mu,\\
\varepsilon_t-1
&=\frac{B}{4x}\int_{-1}^{1}\frac{1-\mu^2}{\mu-x-\mathrm{i}0}\,\mathrm{d}\mu .
\end{aligned}
$$

纵向等式用了 $\mu^2/(\mu-x-\mathrm{i}0)=\mu+x\mu/(\mu-x-\mathrm{i}0)$，其中第一项对称积分为零。材料中角积分的极点应为 $\mu=\omega/(kc)$，因为 $\mu$ 无量纲。

### 实部、虚部与共振条件

对正实频率，记 $L(x)=\ln\left|\frac{x-1}{x+1}\right|$。角积分的基本式为

$$
\int_{-1}^{1}\frac{\mathrm{d}\mu}{\mu-x-\mathrm{i}0}
=L(x)+
\begin{cases}
\mathrm{i}\pi,&0<x<1,\\
0,&x>1 .
\end{cases}
$$

将 $\mu=(\mu-x)+x$ 以及 $1-\mu^2=(1-x^2)-(\mu-x)(\mu+x)$ 分别代入，得到纵向结果

$$
\boxed{
\begin{aligned}
\operatorname{Re}\varepsilon_l-1
&=B\left[1+\frac{x}{2}L(x)\right],\\
\operatorname{Im}\varepsilon_l
&=
\begin{cases}
\displaystyle\frac{\pi Bx}{2},&0<x<1,\\
0,&x>1,
\end{cases}
\end{aligned}
}
$$

以及横向结果

$$
\boxed{
\begin{aligned}
\operatorname{Re}\varepsilon_t-1
&=\frac{B}{4x}\left[(1-x^2)L(x)-2x\right],\\
\operatorname{Im}\varepsilon_t
&=
\begin{cases}
\displaystyle\frac{\pi B}{4x}(1-x^2),&0<x<1,\\
0,&x>1 .
\end{cases}
\end{aligned}
}
$$

中英材料所列虚部均漏乘各自角积分前的因子，纵向为 $B$，横向为 $B/(4x)$。虚部来自满足 $v_z=\omega/k$ 的电子。趋近 $x=1$ 时，横向的共振权重 $1-x^2$ 趋于零，横向实部也有有限极限。纵向实部在严格取 $v=c$ 的近似中则有对数奇异性。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The transport equation retains its form (27.9) even in the relativistic case. Accordingly, such formulae as (29.9) and (2) in Problem 2 remain valid. In the ultra-relativistic case, the electron speed $v \approx c$ , the electron energy is $cp$ , and the equilibrium distribution function is

$$
f (p) = (N _ {e} c ^ {3} / 8 \pi T _ {e} ^ {3}) e ^ {- c p / T _ {e}}.
$$

The longitudinal permittivity is found to be

$$
\epsilon_l - 1 = \frac{4\pi e^2 c}{kT_e} \int_{-1}^{1} \int_0^\infty \frac{f(p)\cos\theta \cdot 2\pi p^2 dp\,d\cos\theta}{kc\cos\theta-\omega-i0},\tag{6}
$$

where $\theta$ is the angle between k and v. Integration of $f$ over $2\pi p^2 dp$ gives $\frac{1}{2}N_e$ , and then integration over $d$ cos $\theta$ , passing below the pole cos $\theta = \omega / k$ , leads to the result

$$
\left. \begin{array}{r l} \epsilon_ {l} ^ {\prime} (\omega , k) - 1 = \frac {4 \pi N _ {e} e ^ {2}}{k ^ {2} T _ {e}} \left[ 1 + \frac {\omega}{2 k c} \log \left| \frac {\omega - c k}{\omega + c k} \right| \right]. \\ \epsilon_ {l} ^ {\prime \prime} (\omega , k) = \pi \omega / 2 k c & \text { when } \quad \omega / k <   c, \\ = 0 & \text { when } \quad \omega / k > c, \end{array} \right\}\tag{7}
$$

Similarly, starting from (2), we find for the transverse permittivity

$$
\left. \begin{array}{r l} \epsilon_ {t} ^ {\prime} (\omega , k) - 1 = \frac {\pi e ^ {2} N _ {e} c}{\omega k T _ {e}} \left[ \left(1 - \frac {\omega^ {2}}{c ^ {2} k ^ {2}}\right) \log \left| \frac {\omega - c k}{\omega + c k} \right| - \frac {2 \omega}{c k} \right], \\ \epsilon_ {t} ^ {\prime \prime} (\omega , k) = \pi (1 - \omega^ {2} / c ^ {2} k ^ {2}) & \text {when} \quad \omega / k <   c, \\ = 0 & \text {when} \quad \omega / k > c. \end{array} \right\}\tag{8}
$$

---
