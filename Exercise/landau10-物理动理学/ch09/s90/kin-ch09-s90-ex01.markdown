## 题面

> [中文第 10 卷 · §90 · 第 1 题 · 原书 PDF 第 372 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch09-ex-s90-problems.tex) / [英文第 10 卷 · §90 · 第 1 题 · 原书 PDF 第 399 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch09-ex-s90-problems.tex)

对于具有二次色散关系 $\varepsilon=p^2/(2m)$ 的电子气，求垂直于磁场的电导率，包括平滑部分和量子振荡部分。电子在杂质原子上作各向同性的弹性散射，总散射截面与能量无关。沿用高斯单位制，取磁场 $\boldsymbol B=B\hat{\boldsymbol z}$，求 $\sigma_{yy}$。考虑本节的强场量子振荡情形，电子在两次散射之间转过许多回旋周期，且费米能以下有许多朗道能级。

## 解答

### 解题思路

先算一次杂质散射使回旋轨道中心沿 $y$ 跳多远，由跳跃的均方值求出横向扩散，进而得到平滑电导率。量子振荡来自朗道量子化对可用态数的调制，主导项由费米球在 $p_z=0$ 的最大截面贡献。

### 散射引起的轨道中心扩散

记电子电荷为 $-e$，$e>0$，$c$ 为光速，$\sigma_0$ 为总散射截面，$N_{\mathrm{imp}}$ 为杂质数密度。平均自由程为 $l=1/(N_{\mathrm{imp}}\sigma_0)$。在固定能量 $\varepsilon$ 上，$p=\sqrt{2m\varepsilon}$，速率 $v=p/m$，散射率为 $v/l$。无碰撞运动满足 $\dot p_x=-(eB/c)v_y$，所以回旋中心坐标为

$$
Y=y+\frac{cp_x}{eB}.
$$

杂质散射前后电子的位置相同，故 $\Delta Y=c(p_x'-p_x)/(eB)$，其中撇号表示散射后的量。散射前，在固定 $p_z$ 的轨道上平均方位角 $\varphi$，由 $p_x=\sqrt{p^2-p_z^2}\cos\varphi$ 得 $\langle p_x^2\rangle=(p^2-p_z^2)/2$。散射后方向均匀分布在动量球面上，故 $\langle p_x'^2\rangle=p^2/3$，且因散射后 $p_x'$ 的平均值为零，交叉项消失。回旋中心的扩散系数为

$$
D_y(\varepsilon,p_z)
=\frac{v}{2l}\left\langle(\Delta Y)^2\right\rangle
=\frac{c^2v}{4e^2B^2l}\left(\frac53p^2-p_z^2\right).
$$

### 平滑电导率

由 $\mathrm d^3p=m\,\mathrm dp_z\,\mathrm d\varphi\,\mathrm d\varepsilon$，积分方位角后，单自旋每单位能量、每单位 $p_z$ 的态密度为 $g_z=m/(4\pi^2\hbar^3)$。电导率的扩散表达式把每个态的 $e^2D_y$ 按 $-\partial n_0/\partial\varepsilon$ 加权，其中 $n_0$ 是费米分布。定义单自旋的权重 $b=B^2e^2D_y g_z$，得到

$$
b(\varepsilon,p_z)=
\frac{c^2\sqrt{2m\varepsilon}}{16\pi^2\hbar^3l}
\left(\frac{10}{3}m\varepsilon-p_z^2\right),
\qquad |p_z|\leq\sqrt{2m\varepsilon}.
$$

低温下平滑部分可直接在费米能 $\varepsilon_{\mathrm F}=p_{\mathrm F}^2/(2m)$ 处取值。计入两个自旋态，

$$
\begin{aligned}
\overline{\sigma}_{yy}
&=\frac{2}{B^2}\int_{-p_{\mathrm F}}^{p_{\mathrm F}}
 b(\varepsilon_{\mathrm F},p_z)\,\mathrm dp_z\\
&=\frac{c^2p_{\mathrm F}^4}{3\pi^2\hbar^3B^2l}
=\boxed{\frac{c^2p_{\mathrm F}N}{B^2l}},
\qquad N=\frac{p_{\mathrm F}^3}{3\pi^2\hbar^3}.
\end{aligned}
$$

其中 $N$ 是电子数密度。用回旋频率 $\Omega_c=eB/(mc)$ 和费米面弛豫时间 $\tau=l/(p_{\mathrm F}/m)$，平滑项也可写成 $Ne^2/(m\Omega_c^2\tau)$，与强场条件 $\Omega_c\tau\gg1$ 下的经典横向电导率一致。

### 量子振荡部分

朗道能级间隔为 $\Delta=\hbar\Omega_c$。先取两个自旋态简并。每个朗道能级的单位横截面积简并度为 $eB/(2\pi\hbar c)$，再乘纵向的态数测度 $\mathrm dp_z/(2\pi\hbar)$。因此单自旋的量子态密度可写为 $g_z Q$，其中

$$
Q(\varepsilon,p_z)=
\Delta\sum_{n=0}^\infty
\delta\left(\varepsilon-\frac{p_z^2}{2m}-\Delta\left(n+\frac12\right)\right).
$$

$Q$ 的平滑部分是 $1$。对求和作泊松展开，第 $r$ 次谐波的相位为 $2\pi r(\varepsilon-p_z^2/(2m))/\Delta$，并带有半整数能级产生的因子 $(-1)^r$。相位在 $p_z=0$ 驻定，对应费米球最大截面 $S_{\mathrm{ex}}=\pi p_{\mathrm F}^2$。在 $\Delta\ll\varepsilon_{\mathrm F}$ 时，积分中光滑的散射权重可取驻相点的值

$$
b_{\mathrm{ex}}=b(\varepsilon_{\mathrm F},0)
=\frac{5c^2N}{16l}.
$$

于是电导率和单位体积态密度的振荡部分都含有同一个对 $Q-1$ 的驻相积分。分别乘上 $2b_{\mathrm{ex}}/B^2$ 和 $2g_z$，可得

$$
\widetilde{\sigma}_{yy}\simeq
\frac{b_{\mathrm{ex}}}{B^2g_z}\,\widetilde g,
$$

其中 $\widetilde g$ 是费米能附近的振荡态密度，有限温度时用 $-\partial n_0/\partial\varepsilon$ 对它作能量平均。

也可以用振荡磁化强度 $\widetilde M_z$ 表示这一结果。记 $\widetilde{\mathcal G}$ 为单位体积巨势的振荡部分，则振荡态密度的热平均为 $-\partial^2\widetilde{\mathcal G}/\partial\mu^2$，而 $\partial\widetilde M_z/\partial B=-\partial^2\widetilde{\mathcal G}/\partial B^2$。在许多朗道能级被占据时，求导的首项来自谐波相位 $\phi_r=2\pi r\mu/\Delta$。因 $\partial_B\phi_r=-(\mu/B)\partial_\mu\phi_r$，取 $\mu\simeq\varepsilon_{\mathrm F}$ 得

$$
\frac{\partial\widetilde M_z}{\partial B}
\simeq \frac{\varepsilon_{\mathrm F}^2}{B^2}\,\widetilde g .
$$

代入 $b_{\mathrm{ex}}$ 和 $g_z$，便得到总电导率 $\sigma_{yy}=\overline{\sigma}_{yy}+\widetilde{\sigma}_{yy}$ 的振荡项

$$
\boxed{
\widetilde{\sigma}_{yy}
\simeq B^2\overline{\sigma}_{yy}\,
\frac{5}{6N\varepsilon_{\mathrm F}}
\frac{\partial\widetilde M_z}{\partial B}.
}
$$

若在忽略自旋劈裂和能级展宽的近似下直接计算振荡项，第 $r$ 次谐波的纵向驻相积分为 $\sqrt{m\Delta/r}\,e^{-\mathrm i\pi/4}$。对费米分布导数作能量积分给出热衰减因子 $X_r/\sinh X_r$，其中 $X_r=2\pi^2rT/\Delta$，此处 $T$ 以能量计。于是

$$
\frac{\widetilde{\sigma}_{yy}}{\overline{\sigma}_{yy}}
\simeq
\frac54\sqrt{\frac{\Delta}{2\varepsilon_{\mathrm F}}}
\sum_{r=1}^{\infty}\frac{(-1)^r}{\sqrt r}\,
\frac{X_r}{\sinh X_r}
\cos\left(\frac{2\pi r\varepsilon_{\mathrm F}}{\Delta}-\frac{\pi}{4}\right).
$$

这个谐波式适用于能级展宽可忽略的情形。在严格零温、零展宽的模型中，朗道能级底穿过费米能时态密度有奇点，实际的温度和展宽会平滑峰值。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The problem amounts to the calculation of $b(p_{r})$ in (90.15) and (90.23). With a quadratic dispersion relation, $p = mv$ , and $\bar{p} = 0$ since the mean velocity along a closed trajectory is $\bar{v} = 0$ ; hence, by (90.12), $\kappa = cP_{\mathrm{e}} / e$ . According to the discussion in the text, when calculating the mean value of $(\kappa - \kappa)^{2}$ we can regard the scattering process as independent of the magnetic field. The difference between P and p is then unimportant: if the position of the scattering atom is taken as $r = 0$ . We have $P = p$ .

In the case under consideration, the scattering probability has the form $v_{\sigma do'} / 4\pi$ , where $do'$ is the solid-angle element for directions of the momentum $p'$ after scattering, and $\sigma_0$ is the constant total scattering cross-section. This expression may be put in the equivalent form

$$
(\sigma_ {0} / 4 \pi m) d \rho_ {\varepsilon} ^ {\prime} d \varphi^ {\prime} \delta (\epsilon - \epsilon^ {\prime}) d \epsilon^ {\prime},
$$

where $\varphi'$ is the azimuthal angle for the direction of $p'$ in the xy-plane, and it here replaces (90.11). Similarly, we write the volume element in p-space as $d^3 p \to m dp$ , $d\varphi$ de, and

$$
p _ {x} = (2 m \epsilon - p _ {x} ^ {2}) ^ {1 / 2} \cos \varphi .
$$

We then find

$$
a (\epsilon , p _ {2}, p _ {2} ^ {\prime}) = \frac {c ^ {2} \sigma_ {0}}{8 \pi e ^ {2}} \int (p _ {x} - p _ {x} ^ {\prime}) ^ {2} \frac {d \varphi d \varphi^ {\prime}}{2 \pi \hbar} = \frac {\sigma_ {0} c ^ {2}}{8 e ^ {2} \hbar} (4 m \epsilon - p _ {z} ^ {2} - p _ {z} ^ {2})
$$

and

$$
\begin{array}{r l} b (\epsilon , p _ {c}) & = e ^ {2} N _ {\mathrm{imp}} \int_ {\sqrt {(2 m \epsilon)}} ^ {\sqrt {(2 m \epsilon)}} a d p _ {b} ^ {\prime} / (2 \pi \hbar) ^ {2} \\ & = \frac {c ^ {2} \sqrt {(2 m \epsilon)}}{1 6 \pi^ {2} \hbar^ {2}} \left(\frac {1 0}{3} m \epsilon - p _ {z} ^ {2}\right), \end{array}
$$

where $1 = 1 / \sigma_0N_{imp}$ is the mean free path.

The averaged conductivity is calculated from (90.15):

$$
\bar {\sigma} _ {y y} = c ^ {2} p \mathrm{r} N / B ^ {2} \mathrm{l},
$$

where $N = p_{F}^{3} / 3\pi^{2}\hbar^{3}$ is the number density of electrons. The cross-sectional area of the Fermi sphere is greatest at $p_t = 0$ , and $S_{\mathrm{ex}} = \pi p_F^2$ . Hence

$$
b _ {\mathrm{ex}} = 5 c ^ {2} N / 1 6 l.
$$

The oscillatory part of the conductivity is, form (90.23),

$$
\hat {\sigma} _ {n} = B ^ {2} \bar {\sigma} _ {n} \frac {5}{6 N \epsilon_ {F}} \frac {\partial \hat {M} _ {z}}{\partial B},
$$

That of the magnetization, $\tilde{M}_{z}$ , for the model in question is given by SP 1 (60.6).

---
