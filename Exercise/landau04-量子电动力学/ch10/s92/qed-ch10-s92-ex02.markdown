## 题面

> [中文第 4 卷 · §92 · 第 2 题 · 原书 PDF 第 409 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s92-problems.tex) / [英文第 4 卷 · §92 · 第 2 题 · 原书 PDF 第 411 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s92-problems.tex)

在玻恩近似下，求两个电子作非相对论碰撞时的轫致辐射截面。相对碰撞速度 $v$ 满足 $\alpha\ll e^2/(\hbar v)\ll1$，其中 $e$ 为元电荷的大小，$\alpha=e^2/(\hbar c)$。经典情形 $e^2/(\hbar v)\gg1$ 见第二卷 §71 的习题。采用高斯单位制，计算中取 $\hbar=c=1$。

## 解答

### 解题思路

两个电子的荷质比相同，质心系内电偶极矩为零。应从电四极矩的三阶时间导数求辐射振幅，再按单态和三重态分别组合直接、交换振幅，最后对未极化初态取平均。

### 四极辐射与截面的归一化

记电子质量为 $m$，相对坐标为 $\boldsymbol r$，其分量为 $x_i$。两个电子在质心系中的位置为 $\pm\boldsymbol r/2$。以下把两个电子的共同电荷都写成 $e$ 来计算四极矩，取实际电荷 $-e$ 只会使辐射振幅整体变号。四极矩和相对运动哈密顿量为

$$
D_{ik}=\frac e2(3x_i x_k-r^2\delta_{ik}),
\qquad
H=\frac{\widehat{\boldsymbol p}^{\,2}}m+\frac{e^2}r.
$$

在所取的非相对论阶次，磁偶极矩正比于守恒的轨道角动量和总自旋，其有限频率跃迁矩阵元为零。电四极耦合为 $-D_{ik}\partial_k E_i/6$，其中 $\boldsymbol E$ 是辐射电场。它的单光子矩阵元含有 $\omega\sqrt{2\pi\omega}\,e_i^* n_k(D_{ik})_{fi}/6$，其中 $\boldsymbol n$ 为光子方向。对光子极化和方向积分时，对称无迹张量 $D_{ik}$ 满足

$$
\int\mathrm d\Omega_{\boldsymbol n}\,
(\delta_{ij}-n_i n_j)n_k n_l D_{ik}D_{jl}^*
=\frac{4\pi}{5}D_{ik}D_{ik}^* .
$$

这里及以下对重复的笛卡儿指标求和。乘光子态密度和黄金律因子，积分能量 $\delta$ 函数，再除以入射相对流 $v=2p/m$，可得

$$
\mathrm d\sigma_{\boldsymbol p'}
=\frac{1}{90\omega}\sum_{ik}|(\dddot D_{ik})_{fi}|^2
\frac{\mathrm d^3p'}{v(2\pi)^3},
\qquad
\omega=\frac{p^2-p'^2}{m}.
$$

这里用了 $(\dddot D_{ik})_{fi}=(-\mathrm i\omega)^3(D_{ik})_{fi}$。材料中强度式及对易公式有几处把三阶导数写成了较少的点。四极耦合带来的频率因子使辐射能量正比于 $\omega^6|D_{ik}|^2$，对应的正是三阶导数。

### 三阶导数与直接振幅

令 $f_i=e^2x_i/r^3$，用 $\{A,B\}=AB+BA$ 表示反对易子。海森堡方程给出

$$
\dot x_i=\frac{2\widehat p_i}{m},\qquad
\dot{\widehat p}_i=f_i,\qquad
\dot f_i=\frac1m\{\widehat p_l,\partial_l f_i\}.
$$

对 $\{x_i,x_k\}/2$ 作三次乘积微分，得到

$$
\frac{\mathrm d^3(x_i x_k)}{\mathrm dt^3}
=
\frac{2}{m^2}
\left\{\widehat p_l,\,
x_k\partial_l f_i+x_i\partial_l f_k
+3(f_i\delta_{kl}+f_k\delta_{il})\right\}.
$$

代入 $\partial_l f_i=e^2(\delta_{il}/r^3-3x_i x_l/r^5)$，再用这一式计算 $r^2$ 的三阶导数，得到

$$
\dddot D_{ik}=\frac{2e^3}{m^2}
\left[
6\left\{\frac{x_i}{r^3},\widehat p_k\right\}
+6\left\{\frac{x_k}{r^3},\widehat p_i\right\}
-9\left\{\frac{x_i x_k x_l}{r^5},\widehat p_l\right\}
-\delta_{ik}\left\{\frac{x_l}{r^3},\widehat p_l\right\}
\right].
$$

两个含 $x_i x_k x_l$ 的项都带 $r^{-5}$，如反对易子所示。经典式可由 $\tfrac m2\ddot{\boldsymbol r}=e^2\boldsymbol r/r^3$ 对四极矩微分三次得到，对应于这里把每个反对易子换成普通乘积的两倍。量子式中的共同系数含 $m^{-2}$，与该经典运动方程一致。

令 $\boldsymbol q=\boldsymbol p'-\boldsymbol p$、$\boldsymbol s=\boldsymbol p'+\boldsymbol p$、$Q=q^2$、$S=s^2$、$d=\boldsymbol q\cdot\boldsymbol s=p'^2-p^2$。三阶导数算符已经含有一次库仑力，其最低阶矩阵元可在平面波间计算。反对易子中的动量在左、右态分别给出 $p'_l$ 和 $p_l$，故 $\langle\boldsymbol p'|\{F,\widehat p_l\}|\boldsymbol p\rangle=s_l\widetilde F(\boldsymbol q)$。采用核 $e^{-\mathrm i\boldsymbol q\cdot\boldsymbol r}$，有

$$
\widetilde{\frac{x_i}{r^3}}=-\frac{4\pi\mathrm i q_i}{Q},\qquad
\widetilde{\frac{x_i x_k}{r^3}}
=4\pi\left(\frac{\delta_{ik}}Q-\frac{2q_iq_k}{Q^2}\right).
$$

这两式分别来自 $x_i/r^3=-\partial_i(1/r)$ 和 $x_i x_k/r^3=\delta_{ik}/r-\partial_i(x_k/r)$。再将 $\partial_l(x_i x_k/r^3)$ 展开，可得

$$
\widetilde{\frac{x_i x_k x_l}{r^5}}
=-\frac{4\pi\mathrm i}{3Q}
\left(\delta_{il}q_k+\delta_{kl}q_i+\delta_{ik}q_l
-\frac{2q_iq_kq_l}{Q}\right).
$$

代回三阶导数，直接振幅写成 $-8\pi\mathrm i e^3 A_{ik}/m^2$，其中

$$
A_{ik}=\frac{3(q_i s_k+q_k s_i)-4d\delta_{ik}+6d q_iq_k/Q}{Q}.
$$

### 交换、自旋平均与散射角积分

交换两个末态电子相当于 $\boldsymbol p'\to-\boldsymbol p'$，即 $(\boldsymbol q,\boldsymbol s)\to(-\boldsymbol s,-\boldsymbol q)$。把该变换作用于 $A_{ik}$，所得张量记为 $B_{ik}$。由于辐射算符在 $\boldsymbol r\to-\boldsymbol r$ 下为偶，空间对称态的振幅正比于 $A+B$，空间反对称态的振幅正比于 $A-B$。总自旋为 $0$ 的单态取加号，总自旋为 $1$ 的三重态取减号。未极化初态按 $1/4$ 和 $3/4$ 加权，得到

$$
\frac14|A+B|^2+\frac34|A-B|^2=A^2+B^2-A:B,
$$

其中 $A:B=\sum_{ik}A_{ik}B_{ik}$，$A^2=A:A$。积分时只计一个末态半球，或者对全空间积分后除以 $2$，因为 $\boldsymbol p'$ 与 $-\boldsymbol p'$ 给出同一对末态电子。将张量缩并，利用 $(q_i s_k+q_k s_i)(q_i s_k+q_k s_i)=2QS+2d^2$，得到

$$
\begin{aligned}
A^2&=18\frac{S}{Q}+78\frac{d^2}{Q^2},&
B^2&=18\frac{Q}{S}+78\frac{d^2}{S^2},\\
A:B&=18+42\frac{d^2}{QS}+36\frac{d^4}{Q^2S^2}.
\end{aligned}
$$

定义初始相对动能 $\varepsilon=p^2/m$、光子能量分数 $x=\omega/\varepsilon$ 及 $t=p'/p=\sqrt{1-x}$。以 $z$ 表示相对动量散射角的余弦，并令

$$
T=p^2+p'^2,\qquad w=\frac{2pp'}T,\qquad
\kappa=1-w^2=\frac{x^2}{(2-x)^2}.
$$

于是 $Q=T(1-wz)$、$S=T(1+wz)$、$d^2=T^2\kappa$。用 $p'^2|\mathrm dp'|=(mp'/2)\mathrm d\omega$，并计入方位角积分及全同粒子的因子 $1/2$，频谱为

$$
\mathrm d\sigma_\omega
=\frac{\alpha r_e^2}{45}\frac{t}{x}\,\mathrm dx
\int_{-1}^1(A^2+B^2-A:B)\,\mathrm dz,
\qquad r_e=\frac{e^2}{mc^2}.
$$

令 $J=\operatorname{artanh}(w)/w$。积分所需的三个基本结果为

$$
\int_{-1}^1\frac{\mathrm dz}{1-wz}=2J,\qquad
\int_{-1}^1\frac{\mathrm dz}{(1-wz)^2}=\frac2\kappa,\qquad
\int_{-1}^1\frac{\mathrm dz}{(1-w^2z^2)^2}=\frac1\kappa+J.
$$

由此 $\int(A^2+B^2)\,\mathrm dz=240+144J$，而 $\int A:B\,\mathrm dz=36+36\kappa+(84\kappa+36\kappa^2)J$。两者相减，得到 $12[17-3\kappa+(12-7\kappa-3\kappa^2)J]$。

### 光子频谱与辐射能量损失

利用 $w=2t/(1+t^2)$，有 $\operatorname{artanh}(w)=2\operatorname{artanh}(t)$，且 $\operatorname{artanh}(t)=\operatorname{arcosh}(1/\sqrt{x})$。所以未极化电子的频谱为

$$
\boxed{
\begin{aligned}
\mathrm d\sigma_\omega
={}&\frac4{15}\alpha r_e^2
\left[
17-\frac{3x^2}{(2-x)^2}
+\frac{12(2-x)^4-7(2-x)^2x^2-3x^4}
{(2-x)^3\sqrt{1-x}}\,
\operatorname{arcosh}\frac1{\sqrt{x}}
\right]\frac{\sqrt{1-x}}{x}\,\mathrm dx ,
\qquad 0<x<1 .
\end{aligned}
}
$$

能量损失截面按每次碰撞中辐射掉的能量比例 $x$ 加权。用 $\kappa=x^2/(2-x)^2$ 写出积分，得

$$
\begin{aligned}
\frac1\varepsilon\int_0^\varepsilon\omega\,\mathrm d\sigma_\omega
&=\frac4{15}\alpha r_e^2\int_0^1
\left[
\sqrt{1-x}(17-3\kappa)
+(2-x)(12-7\kappa-3\kappa^2)
\operatorname{arcosh}\frac1{\sqrt{x}}
\right]\mathrm dx\\
&\simeq 8.1\,\alpha r_e^2 .
\end{aligned}
$$

积分在 $x\to0$ 时只有可积的对数发散。玻恩频谱适用于库仑畸变可忽略的能区。若 $x$ 极接近 $1$，末态相对速度 $v'=v\sqrt{1-x}$ 很低，还需考虑末态库仑畸变。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case there is no dipole radiation, and we must therefore consider quadrupole radiation. In the classical theory, the spectral distribution of the total intensity of quadrupole radiation is given by

$$
I _ {\omega} = \frac {1}{9 0} | (\ddot {D} _ {i k}) _ {\omega} | ^ {2},
$$

where $D_{ik} = \Sigma e(3x_i x_k - r^2 \delta_{ik})$ is the quadrupole moment tensor of a system of charges. For two electrons we have, in their centre-of-mass system,

$$
D _ {i k} = \frac {1}{2} e (3 x _ {i} x _ {k} - r ^ {2} \delta_ {i k}), \quad \mathbf {r} = \mathbf {r} _ {1} - \mathbf {r} _ {2}.
$$

In the quantum theory, the Fourier components must be replaced by the matrix elements (cf. the discussion of dipole radiation in §45), and, with appropriate normalization of the wave functions (plane waves) and division by the photon energy $\omega$ , we obtain the cross-section for emission of radiation with scattering of the electrons into the range of states $d^{3}p'$ :

$$
d \sigma_ {\mathbf {p} ^ {\prime}} = \frac {1}{9 0 \omega} \left| (\dddot {D} _ {i k}) _ {\mathbf {p} ^ {\prime} \mathbf {p}} \right| ^ {2} \frac {d ^ {3} p ^ {\prime}}{v (2 \pi) ^ {3}},
$$

where $v = 2p / m$ is the initial velocity of relative motion; the emitted frequency $\omega = (p^2 - p'^2) / m$ .

The operator $\ddot{D}_{ik}$ is calculated by threefold commutation of the operator $\hat{D}_{ik}$ with the Hamiltonian

$$
\hat {H} = \frac {\hat {\mathbf {p}} ^ {2}}{m} + \frac {e ^ {2}}{r},
$$

and is§

$$
\hat {\tilde {D}} _ {i k} = \frac {2 e ^ {3}}{m} \left[ 6 \left(\frac {x _ {i}}{r ^ {3}} \hat {p} _ {k} + \hat {p} _ {k} \frac {x _ {i}}{r ^ {3}}\right) + 6 \left(\frac {x _ {k}}{r ^ {3}} \hat {p} _ {i} + \hat {p} _ {i} \frac {x _ {k}}{r ^ {3}}\right) - 9 \left(\frac {x _ {i} x _ {k} x _ {l}}{r ^ {5}} \hat {p} _ {l} + \hat {p} _ {l} \frac {x _ {i} x _ {k} x _ {l}}{r ^ {5}}\right) - \delta_ {i k} \left(\frac {x _ {l}}{r ^ {3}} \hat {p} _ {l} + \hat {p} _ {l} \frac {x _ {l}}{r ^ {3}}\right) \right].
$$

† The collision velocity $v$ satisfies the conditions $\alpha \ll e^2 / \hbar v \ll 1$ . The classical case $(e^2 / \hbar v \gg 1)$ is discussed in Fields, §71, Problem.

$\ddagger$ This formula is obtained from Fields (71.5) in the same way as (67.11) in that book is derived from (67.8).

§ This expression is analogous to the classical form

$$
\ddot {D} _ {i k} = \frac {4 e ^ {3}}{m ^ {2}} \left[ 6 \frac {x _ {i}}{r ^ {3}} p _ {k} + 6 \frac {x _ {k}}{r ^ {3}} p _ {i} - 9 \frac {x _ {i} x _ {k}}{r ^ {5}} \mathbf {p} \cdot \mathbf {r} - \frac {1}{r ^ {3}} \delta_ {i k} \mathbf {p} \cdot \mathbf {r} \right],
$$

which would be obtained on differentiating $D_{ik}$ and using the classical equation of motion:

$$
\frac {1}{2} m \ddot {\mathbf {r}} = e ^ {2} \mathbf {r} / r ^ {3}.
$$

Since the two particles (electrons) are identical, the matrix elements are calculated from the wave functions

$$
\psi_ {\mathbf {p}} = \frac {1}{\sqrt {2}} (e ^ {i \mathbf {p} \cdot \mathbf {r}} \pm e ^ {- i \mathbf {p} \cdot \mathbf {r}}), \quad \psi_ {\mathbf {p} ^ {\prime}} = \frac {1}{\sqrt {2}} (e ^ {i \mathbf {p} ^ {\prime} \cdot \mathbf {r}} \pm e ^ {- i \mathbf {p} ^ {\prime} \cdot \mathbf {r}}),
$$

where the signs + and - correspond to total spins 0 and 1 of the electrons (interchange of the electrons corresponds to changing the sign of r).

The lengthy calculations lead to the following formula for the spectral distribution of the radiation:

$$
d \sigma_ {\omega} = \frac {4}{1 5} \alpha r _ {e} ^ {2} \left\{1 7 - \frac {3 x ^ {2}}{(2 - x) ^ {2}} + \frac {1 2 (2 - x) ^ {4} - 7 (2 - x) ^ {2} x ^ {2} - 3 x ^ {4}}{(2 - x) ^ {3} \sqrt {(1 - x)}} \cosh^ {- 1} \frac {1}{\sqrt {x}} \right\} \frac {\sqrt {(1 - x)}}{x} d x,
$$

where $x = \omega / \varepsilon$ and $\varepsilon = p^2 / m$ is the initial energy of relative motion of the electrons; the cross-section is averaged over values of the total spin of the electrons. The cross-section for energy loss by radiation is

$$
\frac {1}{\varepsilon} \int_ {0} ^ {\varepsilon} \omega d \sigma_ {\omega} = 8. 1 \alpha r _ {e} ^ {2}
$$

(B. K. Fedyushin, 1952).

---
