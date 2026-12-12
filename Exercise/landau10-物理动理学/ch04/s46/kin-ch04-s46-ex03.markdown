## 题面

> [中文第 10 卷 · §46 · 第 3 题 · 原书 PDF 第 190 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch04-ex-s46-problems.tex) / [英文第 10 卷 · §46 · 第 3 题 · 原书 PDF 第 201 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch04-ex-s46-problems.tex)

对于单电荷、准中性的等离子体，电子和离子各自服从麦克斯韦分布，且温差很小，$\delta T=T_{\mathrm e}-T_{\mathrm i}$，$|\delta T|\ll T_{\mathrm e}$。求电子向离子传递能量的速率，达到改进的对数准确度，即保留库仑对数中的常数项。分别给出玻恩极限和准经典极限的结果。采用高斯单位制，温度以能量为单位。

## 解答

### 解题思路

一次电子—离子碰撞可以显著改变电子的运动方向，却只会小幅改变电子的能量。先用电子动量大小的扩散系数求能量交换率，再计算带有离子速度权重的输运截面，以确定库仑对数中的常数项。

### 取电子碰撞方程的能量矩

记 $m,M$ 为电子、离子质量，$N_{\mathrm e}=N_{\mathrm i}=N$ 为数密度，$T$ 为计算线性温差系数时采用的共同温度。令 $p=mv$，并用 $\int f_{\mathrm e}\,d^3p=N_{\mathrm e}$ 归一化。电子的各向同性分布满足径向福克尔–普朗克方程

$$
\frac{\partial f_{\mathrm e}}{\partial t}
=\frac{1}{p^2}\frac{\partial}{\partial p}
 \left\{p^2 B(p)\left[
 \frac{\partial f_{\mathrm e}}{\partial p}+\frac{v}{T_{\mathrm i}}f_{\mathrm e}
 \right]\right\}.
$$

$B$ 是动量**大小**的扩散系数。括号中的漂移项由详细平衡确定，因为温度为 $T_{\mathrm i}$ 的电子麦克斯韦分布必须使径向通量为零。乘以 $p^2/(2m)$，对 $4\pi p^2\,dp$ 积分，并利用 $\partial[p^2/(2m)]/\partial p=v$ 分部积分。两端的能量通量边界项为零，于是电子能量密度 $E_{\mathrm e}$ 满足

$$
\begin{aligned}
\frac{dE_{\mathrm e}}{dt}
&=-\int Bv\left(\frac{\partial f_{\mathrm e}}{\partial p}
                    +\frac{v}{T_{\mathrm i}}f_{\mathrm e}\right)d^3p\\
&=\left(\frac1{T_{\mathrm e}}-\frac1{T_{\mathrm i}}\right)
  N_{\mathrm e}\langle Bv^2\rangle_{\mathrm e}\\
&\simeq-\frac{\delta T}{T^2}N_{\mathrm e}\langle Bv^2\rangle_{\mathrm e}.
\end{aligned}
$$

在最后一步，已经乘上 $\delta T$ 的平均量可以在共同温度 $T$ 下计算。

设 $\boldsymbol q$ 是离子得到的动量。在 $m/M$ 的最低阶，电子的径向动量变化为 $\Delta p\simeq-\boldsymbol v_{\mathrm i}\cdot\boldsymbol q/v$。这来自碰撞中的能量守恒，计算扩散系数时只需保留离子能量变化中对 $\boldsymbol q$ 线性的部分。记 $v_{\mathrm{iq}}=\boldsymbol v_{\mathrm i}\cdot\hat{\boldsymbol q}$，则

$$
B(v)=\frac{N_{\mathrm i}v}{2}
\int\left\langle \frac{v_{\mathrm{iq}}^2q^2}{v^2}\,d\sigma\right\rangle_{\mathrm i}.
$$

这里离子平均也作用于依赖离子速度的屏蔽截面。利用 $q^2=2m^2v^2(1-\cos\chi)$ 和输运截面定义，得到

$$
\frac{dE_{\mathrm e}}{dt}
=-\frac{\delta T}{T^2}N_{\mathrm e}N_{\mathrm i}m^2
\left\langle v^3
\left\langle v_{\mathrm{iq}}^2\sigma_{\mathrm t}\right\rangle_{\mathrm i}
\right\rangle_{\mathrm e}.
$$

两个密度因子分别来自电子分布的归一化和单个电子的碰撞率。所给式（11）漏了其中一个因子。

### 玻恩极限的屏蔽常数

记 $e>0$ 为元电荷，$a_{\mathrm e}=(T/4\pi Ne^2)^{1/2}$ 为电子德拜长度，$K=q/\hbar$ 为动量转移对应的波数。在决定屏蔽修正的小动量转移区，电子响应可取静态值，离子响应则要保留相速度 $v_{\mathrm{iq}}$。令

$$
\xi=\frac{v_{\mathrm{iq}}}{\sqrt{2T/M}},\qquad
Z(\xi)=\frac{1}{\sqrt{\pi}}\int_{-\infty}^{\infty}
\frac{e^{-u^2}}{u-\xi-\mathrm i0}\,du.
$$

电子和离子在共同温度下具有相同的德拜长度，因而屏蔽后的库仑振幅正比于 $(K^2+D/a_{\mathrm e}^2)^{-1}$，其中 $D(\xi)=2+\xi Z(\xi)$。两个静态项各贡献一个 $1$，$\xi Z(\xi)$ 来自离子的动态响应。

玻恩输运积分在无屏蔽时为 $dK/K$。屏蔽使其变为 $K^3\,dK/|K^2+D/a_{\mathrm e}^2|^2$。用运动学上限 $q=2mv$，并令 $X=2mva_{\mathrm e}/\hbar$，便有

$$
\int_0^X\frac{x^3\,dx}{|x^2+D|^2}
=\ln X+\mathcal A(D)+O(X^{-2}).
$$

为写出常数项，令 $a=\operatorname{Re}D$、$b=|\operatorname{Im}D|$，再用 $t=x^2$ 积分，得到

$$
\mathcal A(D)
=-\frac12\ln|D|-\frac{a}{2b}
 \left(\frac{\pi}{2}-\arctan\frac{a}{b}\right).
$$

$b=0$ 时取连续极限。例如 $\mathcal A(1)=-1/2$。因为 $v_{\mathrm{iq}}^2=(T/M)\,2\xi^2$，离子平均的无量纲权重为 $2\xi^2e^{-\xi^2}/\sqrt{\pi}$，其积分为 $1$。于是

$$
\begin{aligned}
A_1&=\frac{1}{\sqrt{\pi}}\int_{-\infty}^{\infty}
       2\xi^2 e^{-\xi^2}\mathcal A(D(\xi))\,d\xi
       \simeq-0.52,\\
\left\langle v_{\mathrm{iq}}^2\sigma_{\mathrm t}\right\rangle_{\mathrm i}
&=\frac{4\pi e^4 T}{m^2Mv^4}
\left[\ln\frac{2mva_{\mathrm e}}{\hbar}+A_1\right].
\end{aligned}
$$

### 准经典极限的短程匹配

在准经典极限，用经典大角度散射确定对数的短程端。设 $b_0=e^2/(mv^2)$，选取满足 $b_0\ll b_*\ll a_{\mathrm e}$ 的匹配冲量参数 $b_*$。裸库仑轨道满足 $\tan(\chi/2)=b_0/b$，所以短程积分为

$$
2\pi\int_0^{b_*}(1-\cos\chi)b\,db
=2\pi b_0^2\ln\left(1+\frac{b_*^2}{b_0^2}\right)
\simeq4\pi b_0^2\ln\frac{b_*}{b_0}.
$$

长程部分先取静态屏蔽 $D=1$。沿直线轨道积分屏蔽库仑力，得到偏转角 $2b_0K_1(b/a_{\mathrm e})/a_{\mathrm e}$，其中 $K_1$ 为第二类修正贝塞尔函数。把偏转角平方的一半代入输运积分，长程部分除以 $4\pi b_0^2$ 后为

$$
\int_{b_*/a_{\mathrm e}}^\infty xK_1(x)^2\,dx
=\ln\frac{2a_{\mathrm e}}{b_*}-C-\frac12+o(1),
$$

其中 $C$ 为欧拉常数。恢复动态屏蔽时，长程修正可在横向波数空间计算。沿直线得到的冲量在离子速度方向上的投影，傅里叶变换后带有因子 $\boldsymbol v_{\mathrm i}\cdot\boldsymbol K$。由帕塞瓦尔等式，动态与静态屏蔽的冲量平方积分之差，就是前面带 $v_{\mathrm{iq}}^2$ 权重的波数积分之差。两者在大波数处的库仑项相消，因此这一步增加 $A_1-(-1/2)$，与短程匹配无关。合并两段后，$b_*$ 消去，得到

$$
\left\langle v_{\mathrm{iq}}^2\sigma_{\mathrm t}\right\rangle_{\mathrm i}
=\frac{4\pi e^4 T}{m^2Mv^4}
\left[\ln\frac{2mv^2a_{\mathrm e}}{e^2}-C+A_1\right].
$$

### 电子速度平均与净传热率

输运截面中的 $v^{-4}$ 与能量交换式中的 $v^3$ 合成 $v^{-1}$。以 $x=mv^2/(2T)$ 换元，麦克斯韦速率分布给出

$$
\left\langle \frac{g(v)}{v}\right\rangle_{\mathrm e}
=\sqrt{\frac{2m}{\pi T}}\int_0^\infty e^{-x}
g\left(\sqrt{\frac{2Tx}{m}}\right)dx.
$$

利用 $\int_0^\infty e^{-x}\ln x\,dx=-C$，得到单位体积内电子向离子的净传热率

$$
\boxed{
Q_{\mathrm e\to\mathrm i}
=\frac{dE_{\mathrm i}}{dt}
=-\frac{dE_{\mathrm e}}{dt}
=\frac{4\sqrt{2\pi m}\,N^2e^4}{MT^{3/2}}\,L\,\delta T
}.
$$

两个极限的库仑对数分别为

$$
\begin{aligned}
L_{\mathrm B}
&=\ln\frac{\beta_{\mathrm B}\sqrt{mT}\,a_{\mathrm e}}{\hbar},
&\ln\beta_{\mathrm B}
&=\frac32\ln2-\frac C2+A_1,
&\beta_{\mathrm B}&\simeq1.26,\\
L_{\mathrm{cl}}
&=\ln\frac{\beta_{\mathrm{cl}}Ta_{\mathrm e}}{e^2},
&\ln\beta_{\mathrm{cl}}
&=2\ln2-2C+A_1,
&\beta_{\mathrm{cl}}&\simeq0.75.
\end{aligned}
$$

两式分别适用于热速处 $e^2/(\hbar v)\ll1$ 和 $e^2/(\hbar v)\gg1$，并要求屏蔽尺度远大于相应的短程尺度。碰撞截面含 $e^4$，故式（12）的前因子也含 $e^4$。玻恩对数中的 $\frac32\ln2$ 来自散射上限中的 $2$ 和热速换元中的 $\sqrt{2}$。电子较热时 $Q_{\mathrm e\to\mathrm i}>0$，而两组分的能量变化等大反号。

## 原始解答

> 英文版未辨出独立解答标记，保留该题原段。 公式和符号可对照上方原页链接核查。

<!-- Source: Vol 10 - Landau, Lifshitz - Physical Kinetics (1ed., 1981).pdf | §46, problem 3 | PDF p. 201 -->

PROBLEM 3. Determine with improved logarithmic accuracy the rate of energy transfer from electrons to ions in a singly charged (z = 1) plasma, assuming the temperature difference between the electrons and the ions to be small ( $\delta T = T_{e} - T_{i} \leqslant T_{e}$ ).†

SOLUTION Since the ratio $m / M$ is small (and therefore so is the energy transfer per event), it is clear from the start that the equation for the electron distribution function reduces to one of the Fokker-Planck type. It is (see §21)

$$
\frac {\partial f _ {r}}{\partial t} = \frac {1}{p _ {r}} \frac {\partial}{\partial p _ {r}} \left\{p _ {r} ^ {2} B (p _ {r}) \left[ \frac {\partial f _ {r}}{\partial p _ {r}} + \frac {v _ {r}}{T _ {r}} f _ {r} \right] \right\}.
$$

We multiply by $p_r^2 / 2m$ and integrate over $4\pi_r^2 dp_r$ . After integrating by parts, we find as the rate of change of the electron energy

$$
\frac {d E _ {e}}{d t} = - \int B v _ {e} \left[ \frac {\partial f _ {e}}{\partial p _ {e}} + \frac {v _ {e}}{T _ {i}} f _ {e} \right] d ^ {3} p _ {e}.
$$

Assuming the electron distribution function Maxwellian, and the temperature difference small, we have

$$
\begin{array}{r l} \frac {d E _ {e}}{d t} & = \left(\frac {1}{T _ {e}} - \frac {1}{T _ {i}}\right) \int B v _ {e} ^ {2} f _ {e} d ^ {3} p _ {e} \\ & = - (\delta T / T ^ {2}) N _ {e} (B v _ {e} ^ {2}) e. \end{array}\tag{9}
$$

The coefficient $B$ , as in (21.11), is expressed in terms of the mean square of the change in the electron momentum in a collision with an ion:

$$
B = \frac {\Sigma (\Delta p _ {r}) ^ {2}}{2 \delta 1} = \frac {1}{2} N _ {r} v _ {r} \int ((\Delta p _ {r}) ^ {2}) _ {t} d \sigma .\tag{10}
$$

The value of $\Delta p_{e}$ is given by (46.5):

$$
\Delta p _ {e} = - \mathbf {V}, \mathrm{q} / \mathrm{r} _ {e} = - \mathbf {v}, \mathrm{q} / v _ {e} = v _ {\mathrm{eq}} q / v _ {e}.
$$

Substituting in (10) and thence in (9), and using the relation between $q$ and the scattering angle $\chi$ from Problem 1, we get

$$
d E _ {e} / d \mathbf {l} = - (\delta T / T ^ {2}) N m ^ {2} (\varepsilon_ {e} ^ {3} (v _ {\mathrm{eq}} ^ {2} \sigma_ {t}) _ {t}), (N _ {t} = N _ {e} \equiv N).\tag{11}
$$

Formula (11) is exactly analogous to (1) in Problem 1, and the subsequent calculations are therefore practically identical. In the Born case,

$$
(v _ {u} ^ {2} \sigma_ {t}) _ {1} = \frac {4 \pi e ^ {2} T}{m ^ {2} M v _ {e} ^ {2}} \left[ \log \frac {2 m v _ {e} a _ {e}}{\hbar} + A _ {1} \right],
$$

where $A_{1}$ is an integral which differs from $A$ in Problem 1 by having an additional factor $2\xi^{2}$ in the integrand, a numerical calculation gives $A_{1} = -0.52$ . The averaging over electron velocities is as in Problem 1. The final result is

$$
\frac {d E _ {s}}{d t} = - \frac {4 \sqrt {(2 \pi m) N ^ {2} e ^ {2}}}{M T ^ {1 / 2}} L _ {B} \delta T, \quad L _ {B} = \log (\beta_ {B} (m T) ^ {1 / 2} a _ {s} / \hbar),\tag{12}
$$

<!-- Source PDF p. 202 -->

where

$$
\log \beta_ {B} = \frac {1}{2} \log 2 - \frac {1}{2} C + A _ {1} = \log 1. 2 6.
$$

Similarly, in the quasi-classical case, we obtain an expression in the same form (12) but with $L_{B}$ replaced by

$$
L _ {i 1} = \log (T a _ {i} \beta_ {i 1} / e ^ {2}), \quad \log \beta_ {i 1} = 2 \log 2 - 2 C + A _ {1} = \log 0. 7 5.\tag{13}
$$

Formulae (12) and (13) refine the results of §42 by determining (for the case of a small temperature difference) the numerical factor in the argument of the logarithm in (42.6).

<!-- Source footnote, PDF p. 201 -->
$^{†}$ This problem was discussed by R. R. Ramazashvili, A. A. Rukhadze and V. P. Silin (1962).

---
