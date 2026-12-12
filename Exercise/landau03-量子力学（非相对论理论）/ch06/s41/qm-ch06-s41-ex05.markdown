## 题面

> [中文第 3 卷 · §41 · 第 5 题 · 原书 PDF 第 152 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s41-problems.tex) / [英文第 3 卷 · §41 · 第 5 题 · 原书 PDF 第 164 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s41-problems.tex)

原子序数 $Z$ 很大的原子核发生 $\alpha$ 衰变。设 $\alpha$ 粒子的速度小于 K 层电子的速度，但它从原子核内逸出的时间远小于电子的运动周期。求 K 层电子逸出的概率（A. B. Migdal，1941；J. S. Levinger，1953）。

采用原子单位。若用 $A$ 表示母核的质量数，则当 $A-2Z$ 很小时，还需考虑多极展开的下一项，即四极项。

## 解答

### 解题思路

$\alpha$ 粒子穿过 K 层的过程较慢，但它离开核后，核与 $\alpha$ 粒子的总电偶极矩在很短时间内开始增长。先求这一起始变化产生的跃迁振幅，再利用电子的运动方程，把偶极势中的 $z/r^3$ 矩阵元化为较容易计算的 $z$ 矩阵元。

### 起始时刻的偶极微扰

设 $\boldsymbol v$ 是 $\alpha$ 粒子相对于子核的速度，取 $z$ 轴沿 $\boldsymbol v$，以核与 $\alpha$ 粒子的质心为原点。按题设将核内逸出过程近似为瞬时，并以此为 $t=0$。刚逸出后两者的间距为 $vt$。用质量数近似两者的质量比，有

$$
z_\alpha=\frac{A-4}{A}vt,
\qquad
z_{\rm d}=-\frac{4}{A}vt.
$$

两者的电荷分别为 $2$ 和 $Z-2$，所以沿 $z$ 轴的电偶极矩为

$$
p_z=2z_\alpha+(Z-2)z_{\rm d}
=\frac{2(A-2Z)}{A}vt.
$$

总电荷仍为 $Z$。当两者的间距远小于 K 层尺度时，联合场相对于原库仑场的首个修正为偶极电势 $p_z z/r^3$。电子带负电，故其势能修正为

$$
V(t)=-g t\frac{z}{r^3},
\qquad
g=\frac{2(A-2Z)}{A}v.
$$

若用 $V$ 表示正电荷的电势，则偶极项取正号。这个整体符号只改变一阶振幅的符号，所得概率相同。

K 层尺度约为 $1/Z$，束缚态到连续谱的能量差 $\Delta E$ 至少为 $Z^2/2$。在跃迁积分的特征时间 $1/\Delta E$ 内，粒子分离距离约为 $v/\Delta E$。在所用的慢速极限 $v/Z\ll1$ 下，这一距离远小于 $1/Z$。随后联合场在 K 层尺度上变化的时间约为 $1/(Zv)$，远大于 $1/\Delta E$，这部分缓慢演化可用绝热近似处理。领先的非绝热振幅由 $t=0$ 附近偶极场开始变化时的斜率决定。

### 时间积分与运动方程

用初始类氢哈密顿量 $H_0=\boldsymbol p^2/2-Z/r$ 计算矩阵元，取 $E_0=-Z^2/2$、$E=k^2/2$，于是 $\Delta E=E-E_0$。海森伯运动方程给出

$$
\ddot z=-[H_0,[H_0,z]]=-Z\frac{z}{r^3}.
$$

在初末定态之间取矩阵元时，每次与 $H_0$ 作对易都给出因子 $\Delta E$，因此

$$
\left\langle k\left|\frac{z}{r^3}\right|0\right\rangle
=\frac{(\Delta E)^2}{Z}\langle k|z|0\rangle.
$$

一阶跃迁振幅为 $-i\int_0^\infty e^{i\Delta E t}\langle k|V(t)|0\rangle\,\mathrm{d}t$。为提取起始线性项的贡献，保留题示的阻尼因子，得到

$$
\lim_{\lambda\to0^+}\int_0^\infty t e^{(i\Delta E-\lambda)t}\,\mathrm{d}t
=\lim_{\lambda\to0^+}\frac{1}{(\lambda-i\Delta E)^2}
=-\frac{1}{(\Delta E)^2}.
$$

这一做法给出慢速极限下的起始项。对实际缓慢变化的矩阵元分部积分两次，也得到与 $\dot V_{k0}(0)/(\Delta E)^2$ 成正比的边界项，因为 $V_{k0}(0)=0$。因此把线性项延伸到积分上限只是求这一边界贡献的办法。

时间积分中的 $(\Delta E)^{-2}$ 与运动方程给出的 $(\Delta E)^2$ 恰好抵消。延续上一题的 $\delta(k-k')$ 归一化，计入两个 K 电子，得

$$
\mathrm{d}w=\frac{2g^2}{Z^2}|\langle k|z|0\rangle|^2\,\mathrm{d}k.
$$

若用按 $\mathrm{d}k/(2\pi)$ 计数的连续态，矩阵元的模平方增大 $2\pi$，概率密度保持一致。

### 偶极矩阵元

由于 $z=r\cos\theta$ 且 $\cos\theta\,Y_{00}=Y_{10}/\sqrt{3}$，取 $z$ 轴沿 $\boldsymbol v$ 后，初态 $1s$ 只耦合到 $l=1,\ m_l=0$ 的连续态。于是

$$
|\langle k|z|0\rangle|^2=\frac{1}{3}|I_k|^2,
\qquad
I_k=\int_0^\infty r^3 R_{k1}(r)R_{10}(r)\,\mathrm{d}r.
$$

初态径向函数是 $1s$ 的 $R_{10}=2Z^{3/2}e^{-Zr}$，其中下标 $1$ 是主量子数。令 $\gamma=Z/k$、$D=1-e^{-2\pi\gamma}$。正则库仑 $p$ 波可写成

$$
R_{k1}(r)=N_1 r e^{-ikr}{}_1F_1(2+i\gamma;4;2ikr),
\qquad
N_1=\frac{2}{3}\sqrt{\frac{Zk}{D}}\sqrt{Z^2+k^2}.
$$

这里的归一化常数由上一题的 $s$ 波系数乘以 $k|1-i\gamma|/3$ 得到，来自 $\Gamma(2-i\gamma)=(1-i\gamma)\Gamma(1-i\gamma)$ 及 $l=1$ 正则库仑波的归一化系数。

设 $s=Z+ik$、$a_1=2+i\gamma$。径向积分含有 $r^4e^{-sr}{}_1F_1(a_1;4;2ikr)$。先用拉普拉斯变换计算少一个 $r$ 的积分，

$$
J(s)=\int_0^\infty r^3e^{-sr}{}_1F_1(a_1;4;2ikr)\,\mathrm{d}r
=6s^{a_1-4}(s-2ik)^{-a_1}.
$$

再对 $s$ 求负导数，求导时固定 $k$ 和 $a_1$，最后代入 $s=Z+ik$。令 $\theta_k=\arctan(k/Z)$，有

$$
\begin{aligned}
J(Z+ik)&=\frac{6e^{-2\gamma\theta_k}}{(Z^2+k^2)^2},\\
-J'(Z+ik)
&=J(Z+ik)
\left(\frac{4-a_1}{Z+ik}+\frac{a_1}{Z-ik}\right)
=\frac{12Z e^{-2\gamma\theta_k}}{(Z^2+k^2)^3}.
\end{aligned}
$$

故 $I_k=2Z^{3/2}N_1[-J'(Z+ik)]$，从而

$$
|I_k|^2
=\frac{2^8 Z^6 k}{(Z^2+k^2)^5} f(k/Z),
\qquad
f(\alpha)=
\frac{\exp\!\left(-4\frac{\arctan\alpha}{\alpha}\right)}
{1-e^{-2\pi/\alpha}}.
$$

### 逸出能谱与总概率

代入偶极角因子 $1/3$ 和 $g$，得到两个 K 电子中有一个逸出到动量区间 $\mathrm{d}k$ 的领先阶概率

$$
\boxed{
\mathrm{d}w
=\frac{2^{11}(A-2Z)^2v^2}
{3A^2 Z^6(1+k^2/Z^2)^5}f(k/Z)\,k\,\mathrm{d}k
}.
$$

再令 $\alpha=k/Z$，积分得到总逸出概率

$$
w=\frac{2^{11}(A-2Z)^2v^2}{3A^2 Z^4}
\int_0^\infty\frac{\alpha f(\alpha)}{(1+\alpha^2)^5}\,\mathrm{d}\alpha.
$$

用 $x=(1+\alpha^2)^{-1}$ 将积分化为 $\tfrac12\int_0^1 x^3 f(\sqrt{(1-x)/x})\,\mathrm{d}x$，其数值约为 $0.00332$。因此偶极近似给出

$$
\boxed{
w\simeq 2.27\,\frac{(A-2Z)^2}{A^2}\frac{v^2}{Z^4}
}.
$$

当 $A-2Z$ 很小时，偶极贡献受到抑制。特别在 $A=2Z$ 时，质心系中的电偶极矩恰好为零，此时需保留四极项才能求领先的逸出概率。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. After the emergence of the $\alpha$ -particle, the perturbation acting on the electron is adiabatic. The required effect is therefore determined essentially by the interval of time close to the "instant of application" of the perturbation which destroys the adiabaticity, when the $\alpha$ -particle, leaving the nucleus and moving freely, is still at a distance small compared with the radius of the $K$ -orbit. The perturbation $V$ which causes the ionization of the atom is much more sensitive than that of the combined field of the nucleus and the $\alpha$ -particle from the purely Coulomb field $Z/r$ . The dipole moment of two particles with atomic weights 4 and $A-4$ , and charges 2 and $Z-2$ , at a distance of apart (where $v$ is the relative velocity of the nucleus and the $\alpha$ -particle), is

$$
\frac {2 (A - 4) - (Z - 2) 4}{A} v t = \frac {2 (A - 2 Z)}{A} v t.
$$

Hence the dipole term in the field of the nucleus and the $\alpha$ -particle is†

$$
V = \frac {2 (A - 2 Z)}{A} v t \frac {z}{r ^ {3}}.
$$

where the z-axis is in the direction of the velocity v. The matrix element of this perturbation reduces to that of z: taking the matrix element of the equation of motion of the electron $\ddot{z} = -Zz/r^{3}$ , we obtain

$$
(z / r ^ {3}) _ {0 k} = (E - E _ {0}) ^ {2} z _ {0 k} / Z.
$$

The required transition probability for one of the two electrons in the K-shell is, by (41.2).

$$
\begin{array}{r l} \mathrm{d} \pi & = 2 | \int_ {0} ^ {\infty} I _ {0 k} e ^ {i t E _ {k} - E _ {k}} \mathrm{d} t | ^ {2} \mathrm{d} k \\ & = \frac {8 (A - 2 Z) ^ {2} v ^ {2}}{A ^ {2} Z ^ {2}} | z _ {0 k} | ^ {2} \frac {\mathrm{d} k}{2 \pi}; \end{array}
$$

to calculate the integral, we include in the integrand an additional damping factor $e^{-\lambda t}$ with $\lambda > 0$ , and then make $\lambda \to 0$ in the result. To calculate the matrix element of $z = r \cos \theta$ , we note that, since the orbital angular momentum in the initial state is $l = 0$ , $\cos \theta$ has a nonzero matrix element only for the transition to a state with $l = 1$ , and

and

$$
\begin{array}{r l} & {| (\cos \theta) _ {0 1} | ^ {2} = \frac {1}{3}} \\ & {| z _ {0 k} | ^ {2} = \cdot \frac {1}{3} | r _ {0 k} | ^ {2}.} \end{array}
$$

Calculating $r_{0k}$ by means of the radial functions $R_{00}$ and $R_{k1}$ , we find

$$
\mathrm{d} w = \frac {2 ^ {1 1} (A - 2 Z) ^ {2} v ^ {2}}{3 A ^ {2} Z ^ {6} (1 + k ^ {2} / Z ^ {-}) ^ {5}} f (k / Z) k \mathrm{d} k,
$$

the function f being as in Problem 4.

Original footnotes

† If the difference A-2Z is small, it may be necessary to take account of the next (quadrupole) term also.

[Source: Quantum Mechanics, §41, Problem 5, English PDF pp. 164–165.]

---
