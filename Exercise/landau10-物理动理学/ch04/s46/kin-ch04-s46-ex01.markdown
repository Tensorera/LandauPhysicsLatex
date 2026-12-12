## 题面

> [中文第 10 卷 · §46 · 第 1 题 · 原书 PDF 第 188 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch04-ex-s46-problems.tex) / [英文第 10 卷 · §46 · 第 1 题 · 原书 PDF 第 199 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch04-ex-s46-problems.tex)

在玻恩近似下，以改进的对数准确度，计算单电荷离子（$z=1$）与电子组成的平衡等离体在 $\omega\gg\nu_{\mathrm{ei}}$ 时的电容率虚部。电子和离子的温度相同，$T_{\mathrm e}=T_{\mathrm i}=T$。

## 解答

### 解题思路

高频下，碰撞虚部由电子–离子碰撞对电子电流的一阶修正给出。先用动态屏蔽求输运截面，保留库仑对数之外的有限常数，再对电子的麦克斯韦速度分布求平均。

### 把电容率虚部化为输运截面的平均

采用高斯单位制，时间因子取 $e^{-i\omega t}$，温度以能量为单位。记电子、离子质量为 $m$、$m_{\mathrm i}$，数密度为 $N_{\mathrm e}$、$N_{\mathrm i}$。单电荷等离体的电中性条件给出 $N_{\mathrm i}=N_{\mathrm e}$。记 $\langle\cdot\rangle_{\mathrm e}$ 和 $\langle\cdot\rangle_{\mathrm i}$ 分别为电子和离子的麦克斯韦平均。

电子–电子碰撞守恒电子总动量，故在长波电流矩的一阶碰撞修正中不作贡献。电子–离子碰撞对电子电流的弛豫率在给定电子速率下为 $N_{\mathrm i}v_{\mathrm e}\langle\sigma_{\mathrm t}\rangle_{\mathrm i}$，其中 $\sigma_{\mathrm t}$ 是输运截面。电场驱动的一阶角谐波给出电流矩的速度权重 $v_{\mathrm e}^2/(3T)$。对碰撞作一阶展开，并由电导率换算到电容率，得到式（44.8）的形式

$$
\varepsilon''(\omega)=
\frac{4\pi e^2N_{\mathrm i}N_{\mathrm e}}{3T\omega^3}
\left\langle v_{\mathrm e}^3
\left\langle\sigma_{\mathrm t}\right\rangle_{\mathrm i}\right\rangle_{\mathrm e}.
$$

在电子和重离子的相对运动中，可取电子动量大小为 $p_{\mathrm e}=mv_{\mathrm e}$。设 $\boldsymbol q$ 为动量转移，$q=|\boldsymbol q|$，$\chi$ 为散射角。玻恩碰撞积分相对于裸库仑截面多出屏蔽因子，故

$$
\sigma_{\mathrm t}=\int
(1-\cos\chi)
\left|\varepsilon\!\left(\frac{\boldsymbol q\cdot\boldsymbol v_{\mathrm i}}{\hbar},
\frac{q}{\hbar}\right)\right|^{-2}d\sigma_{\mathrm{Ru}}.
$$

这里用离子速度 $\boldsymbol v_{\mathrm i}$ 近似电子–离子对的质心速度。屏蔽函数中的频率 $\boldsymbol q\cdot\boldsymbol v_{\mathrm i}/\hbar$ 属于单次碰撞中的动量转移，外加电场的频率仍是上式中的 $\omega$。利用

$$
q=2p_{\mathrm e}\sin\frac{\chi}{2},
\qquad
1-\cos\chi=\frac{q^2}{2p_{\mathrm e}^2},
\qquad 0\le q\le2p_{\mathrm e},
$$

将卢瑟福截面换成 $q$ 积分。离子速度平均具有各向同性，平均后可取方位角积分为 $2\pi$，此时

$$
d\sigma_{\mathrm{Ru}}
=\frac{8\pi e^4m^2}{p_{\mathrm e}^2q^3}\,dq,
\qquad
(1-\cos\chi)d\sigma_{\mathrm{Ru}}
=\frac{4\pi e^4}{m^2v_{\mathrm e}^4}\frac{dq}{q}.
$$

### 计算动态屏蔽给出的有限常数

定义电子德拜长度 $a_{\mathrm e}=\sqrt{T/(4\pi e^2N_{\mathrm e})}$、离子热速度 $v_{T\mathrm i}=\sqrt{T/m_{\mathrm i}}$，并令 $\xi=v_{\mathrm{iq}}/(\sqrt2\,v_{T\mathrm i})$，其中 $v_{\mathrm{iq}}=\boldsymbol v_{\mathrm i}\cdot\boldsymbol q/q$。同温且 $z=1$ 时，离子德拜长度等于 $a_{\mathrm e}$。在碰撞的频率参数下，电子响应可取静态极限，因为离子热速度远小于电子热速度。离子的响应须保留 $\xi$ 依赖。由式（31.11）的麦克斯韦响应，

$$
\varepsilon\!\left(\frac{\boldsymbol q\cdot\boldsymbol v_{\mathrm i}}{\hbar},
\frac{q}{\hbar}\right)
=1+\frac{\hbar^2}{q^2a_{\mathrm e}^2}[2+F(\xi)].
$$

写 $F=F'+iF''$，这里撇号表示实部和虚部。对所取的时间约定，

$$
F'(\xi)=-2\xi e^{-\xi^2}\int_0^\xi e^{u^2}\,du,
\qquad
F''(\xi)=\sqrt{\pi}\,\xi e^{-\xi^2}.
$$

因此 $F'$ 为偶函数，$F''$ 为奇函数。离子速度的这一分量给出权重 $e^{-\xi^2}\,d\xi/\sqrt\pi$。再令 $\zeta=q^2a_{\mathrm e}^2/\hbar^2$，其上限为 $\zeta_{\max}=4p_{\mathrm e}^2a_{\mathrm e}^2/\hbar^2$。由于 $dq/q=d\zeta/(2\zeta)$，输运截面的平均化为

$$
\left\langle\sigma_{\mathrm t}\right\rangle_{\mathrm i}
=\frac{2\sqrt\pi e^4}{m^2v_{\mathrm e}^4}
\int_{-\infty}^{\infty}e^{-\xi^2}\,d\xi
\int_0^{\zeta_{\max}}
\frac{\zeta\,d\zeta}{[\zeta+2+F'(\xi)]^2+[F''(\xi)]^2}.
$$

对 $\xi>0$，记 $B=2+F'(\xi)$、$D=F''(\xi)>0$。将分子写成 $(\zeta+B)-B$，内层积分的原函数为

$$
\frac12\ln[(\zeta+B)^2+D^2]
-\frac{B}{D}\arctan\frac{\zeta+B}{D}.
$$

典型电子满足 $\zeta_{\max}\gg1$。上限保留 $\ln\zeta_{\max}-\pi B/(2D)$，下限保留完整有限项，丢弃随 $\zeta_{\max}^{-1}$ 消失的修正。于是

$$
\left\langle\sigma_{\mathrm t}\right\rangle_{\mathrm i}
\simeq\frac{4\pi e^4}{m^2v_{\mathrm e}^4}
\left[\ln\frac{2mv_{\mathrm e}a_{\mathrm e}}{\hbar}+A\right],
$$

其中利用了被积函数的偶性，且

$$
A=\frac1{\sqrt\pi}\int_0^\infty e^{-\xi^2}
\left[
\frac{B}{D}\left(\arctan\frac{B}{D}-\frac\pi2\right)
-\frac12\ln(B^2+D^2)
\right]d\xi
\simeq -0.69.
$$

在 $\xi=0$ 处取连续极限即可作数值积分。由原函数也可直接核对，对数中的平方项应为 $[F''(\xi)]^2$，给出的 OCR 在这里漏掉了一个撇号。低速端若有 $p_{\mathrm e}a_{\mathrm e}\lesssim\hbar$，须用未展开的截面。该区间在最终速度平均中的权重随 $\hbar/(a_{\mathrm e}\sqrt{mT})$ 的平方缩小，不影响这里保留的有限常数。

### 完成电子速度平均

令 $x=mv_{\mathrm e}^2/(2T)$。麦克斯韦速率分布乘以 $v_{\mathrm e}^{-1}$ 后，平均的权重正比于 $e^{-x}\,dx$。用 $\int_0^\infty e^{-x}\,dx=1$ 和 $\int_0^\infty e^{-x}\ln x\,dx=-C$，其中 $C$ 是欧拉常数，得到

$$
\left\langle v_{\mathrm e}^{-1}\right\rangle_{\mathrm e}
=\sqrt{\frac{2m}{\pi T}},
\qquad
\frac{\left\langle v_{\mathrm e}^{-1}
[\ln(2mv_{\mathrm e}a_{\mathrm e}/\hbar)+A]\right\rangle_{\mathrm e}}
{\left\langle v_{\mathrm e}^{-1}\right\rangle_{\mathrm e}}
=\ln\frac{\sqrt{mT}\,a_{\mathrm e}}{\hbar}
+\frac32\ln2-\frac C2+A.
$$

代回电容率，记 $\Omega_{\mathrm e}^2=4\pi e^2N_{\mathrm e}/m$，最终得到

$$
\varepsilon''(\omega)=
\frac{4\sqrt{2\pi}}{3}\,
\frac{e^4N_{\mathrm e}}{m^{1/2}T^{3/2}}\,
\frac{\Omega_{\mathrm e}^2}{\omega^3}L_{\mathrm B},
\qquad
L_{\mathrm B}=\ln\frac{\alpha_{\mathrm B}\sqrt{mT}\,a_{\mathrm e}}{\hbar},
$$

$$
\ln\alpha_{\mathrm B}=\frac32\ln2-\frac C2+A,
\qquad \alpha_{\mathrm B}\simeq1.06.
$$

其中 $\frac32\ln2$ 来自截面上限中的因子 $2$ 和热速度中的因子 $\sqrt2$。英文 OCR 的 $\frac12\ln2$ 与速度平均及给出的数值均不符。$L_{\mathrm B}$ 的自变量无量纲，在弱屏蔽截断的适用范围内 $L_{\mathrm B}>0$，所以正频率时 $\varepsilon''>0$，对应碰撞耗散。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In calculating $\epsilon^{\prime \prime}$ when $\omega \gg \nu$ , we need consider only $\epsilon$ collisions, as explained in connection with the derivation of (44.8). Since the collision integral (46.7) differs from the usual Boltzmann integral only by the factor $|\epsilon|^{-2}$ in front of $d\sigma_{\mathrm{Ru}}$ , the required $\epsilon^{\prime \prime}$ can be calculated by means of the same formula (44.8):

$$
\epsilon^ {n} (\omega) = \frac {4 \pi e ^ {2} N _ {a} N _ {e}}{3 T \omega^ {3}} (v _ {e} ^ {3} (\sigma_ {t}) _ {t}) _ {e},\tag{1}
$$

where $(\ldots)$ , and $(\ldots)$ , denote averaging over the equilibrium distribution of electron velocities $v_{i}$ and ion velocities $v_{i}$ respectively. The only difference from the calculations in §44 is that $\sigma_{i}$ is now defined as

$$
\sigma_ {t} = \int (1 - \cos \chi) | \epsilon (\mathbf {q}, \mathbf {v} _ {i} / \hbar , q / \hbar) | ^ {- 2} d \sigma_ {\text {loc}},\tag{2}
$$

and that $\sigma_{i}$ has to be averaged over the ion velocities (which of course are not negligible here); in the argument $\omega = q\cdot V / h$ of the function $\epsilon$ , the velocity of the centre of mass of the electron and the ion has been replaced, as an approximation, by the velocity of the ion. The Rutherford cross-section is written as

$$
d \sigma_ {\mathrm{Rm}} = \frac {(z e ^ {2}) ^ {2} m ^ {2}}{4 p _ {e} ^ {4}} \cdot \frac {2 \pi \sin \chi d \chi}{\sin^ {4} \frac {1}{2} \chi} = \frac {8 \pi (z e ^ {2}) ^ {2} m ^ {2}}{p _ {e} ^ {2} q ^ {3}} d q,\tag{3}
$$

where

$$
q = 2 p _ {e} \sin \frac {1}{2} \chi , \quad 1 - \cos \chi = q ^ {2} / 2 p _ {e} ^ {2}, \quad 0 \leq q \leq 2 p _ {e}.
$$

and $p_{e}=mv_{e}$ is the electron momentum.

The function $\epsilon (\omega ,q / \hbar) - 1$ is determined by (31.11), and consists of electronic and ionic parts. Since its argument in (2) $\hbar \omega = q\cdot v_{t}\ll qv_{t}$ , the electronic part may be taken with $\omega = 0$ . Then

$$
\epsilon (q. v _ {i} / \hbar , q / \hbar) - 1 = (\hbar^ {2} / q ^ {2} a _ {e} ^ {2}) [ 2 + F (v _ {u i} / \sqrt {2 v _ {n}}) ],\tag{4}
$$

where $\alpha_{0}$ is the component of $v_{i}$ along q, and we have used the fact that $a_{i}=a_{e}$ if z=1.
Substitution of (3) and (4) in (2) and an obvious change of variables gives

$$
(\sigma) _ {i} = \frac {2 \sqrt {\pi} e ^ {4}}{p _ {e} ^ {4}} \int_ {0} ^ {4 \pi e ^ {2} a _ {e} ^ {2 i n t}} \int_ {0} ^ {\infty} \frac {\zeta e ^ {- \xi^ {2}} d \xi d \zeta}{[ \zeta + 2 + F ^ {\prime} (\xi) ] ^ {2} + [ F ^ {\prime \prime} (\xi) ] ^ {2}},
$$

where $F = F' + iF''$ . The integration-over $d\ell$ is elementary; in substituting the limits, we must note that $h^2 / p_r^2 a_e^2 \leqslant 1$ , and reject all terms $-h^2 / p_r^2 a_e^2$ and those of higher orders. The result is

$$
(\sigma_ {i}) _ {i} = (4 \pi e ^ {4} / m ^ {2} v _ {e} ^ {4}) [ \log (2 m v _ {e} a _ {e} / \hbar + A) ],\tag{5}
$$

where

$$
A = \frac {1}{\sqrt {\pi}} \int_ {0} ^ {\pi} e ^ {- t ^ {2}} \left\{\frac {2 + F ^ {\prime}}{F ^ {\prime \prime}} \left[ \tan^ {- 1} \frac {2 + F ^ {\prime}}{F ^ {\prime \prime}} - \frac {1}{2} \pi \right] - \frac {1}{2} \log [ (2 + F ^ {\prime}) ^ {2} + F ^ {\prime 2} ] \right\} d \xi .
$$

Here we have used the fact that $F'$ and $F^n$ are respectively even and odd functions. A numerical calculation gives $A = -0.69$ .

The averaging in (1) is carried out by means of the formulae

$$
\begin{array}{l} (v ^ {- 1}) = (2 m / \pi T) ^ {1 / 2}, \\ \left\langle \frac {\log v}{v} \right\rangle = \left(\frac {m}{2 \pi T}\right) ^ {1 / 2} \left[ \log \frac {2 T}{m} - C \right], \end{array}
$$

C being Euler's constant. The final result is

$$
\begin{array}{r l} \epsilon^ {n} = & \frac {4 \sqrt {(2 \pi)}}{3} \frac {\epsilon^ {4} N _ {e}}{T ^ {3 / 2} m ^ {1 / 2}} \frac {\Omega_ {e} ^ {2}}{\omega^ {3}} L _ {B}, L _ {B} = \log \frac {\alpha_ {B} (m T) ^ {1 / 2} a _ {e}}{\hbar}, \\ & \log \alpha_ {B} = \frac {1}{2} \log 2 - \frac {1}{2} C + A = \log 1. 0 6 \end{array}\tag{6}
$$

(V. I. Perel' and G. M. Éliashberg 1961).

---
