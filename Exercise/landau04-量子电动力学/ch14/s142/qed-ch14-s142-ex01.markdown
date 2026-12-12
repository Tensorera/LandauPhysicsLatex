## 题面

> [中文第 4 卷 · §142 · 第 1 题 · 原书 PDF 第 635 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch14-ex-s142-problems.tex) / [英文第 4 卷 · §142 · 第 1 题 · 原书 PDF 第 655 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch14-ex-s142-problems.tex)

求在磁 $l$ 极核跃迁（$Ml$，$l\geq1$）中，原子核将激发能 $\omega$ 传给原子 $K$ 壳层电子而使原子电离的概率。这一过程称为 $\gamma$ 射线内转换。图（1）表示原子核通过一条虚光子线把能量和动量传给电子。

忽略核反冲、电子束缚能，以及核库仑场对出射电子波函数的影响。中英材料题面均将最后一项写作对“核波函数”的影响，但计算中保留了原子核的跃迁流，将出射电子取为平面波，同时保留初态 $K$ 电子在核处的波函数。题给近似要求核电荷较小、激发能足够大，同时 $1/\omega$ 仍远大于核尺寸。更精确的计算需要考虑核库仑场。采用 $\hbar=c=1$ 的高斯单位制，$\alpha=e^2$。

## 解答

### 解题思路

先用核跃迁流和电子流的单虚光子交换振幅算出转换率。磁多极跃迁只有横向电流，同一横向电流也决定实光子发射率，因此取两种衰变率之比就能消去核矩阵元。

### 建立内转换率和辐射率的公式

在图（1）中，记原子核初、末态四动量为 $p_1,p_2$，电子初、末态四动量为 $p,p'$。核反冲动量可以传给原子核，在能量守恒中略去其反冲能。电子的运动学为

$$
p=(m,\mathbf 0),\qquad p'=(m+\omega,\mathbf k),\qquad
q=p'-p=(\omega,\mathbf k),\qquad
k=|\mathbf k|=\sqrt{\omega(\omega+2m)}.
$$

取度规 $(+,-,-,-)$，设 $a=-q^2=2m\omega>0$。记核跃迁流的傅里叶分量为 $J^\mu=(\rho,\mathbf J)$，其归一化中已提出基本电荷。守恒条件 $q\cdot J=0$ 给出

$$
J_L=\hat{\mathbf k}\cdot\mathbf J=\frac{\omega}{k}\rho,\qquad
\mathbf J_T=\mathbf J-\hat{\mathbf k}J_L.
$$

虚光子交换振幅为 $\mathcal M=-(4\pi\alpha/q^2)\bar u(p')\gamma^\mu u(p)J_\mu$。对电子末态自旋求和、对初态自旋平均，利用 $J\cdot p'=J\cdot p=m\rho$，得到

$$
\begin{aligned}
\overline{|\mathcal M|^2}
&=\frac{16\pi^2\alpha^2}{(q^2)^2}
\left[q^2 J\cdot J^*+4m^2|\rho|^2\right]\\
&=\frac{16\pi^2\alpha^2}{a}
\left[|\mathbf J_T|^2+\frac{4m^2}{k^2}|\rho|^2\right].
\end{aligned}
$$

第二步用到 $J\cdot J^*=(a/k^2)|\rho|^2-|\mathbf J_T|^2$ 及 $a=2m\omega$。对一个满占的 $K$ 壳层，两个电子各有核处密度 $|\psi_K(0)|^2=(Z\alpha m)^3/\pi$。设初态自由电子动量的大小为 $p_{\mathrm{in}}$。将自由电子的截面乘以入射速度 $p_{\mathrm{in}}/m$，再取 $p_{\mathrm{in}}\to0$ 并乘以两电子的密度，得

$$
\begin{aligned}
\mathrm dw_{\mathrm{conv}}
&=2|\psi_K(0)|^2
\left(\frac{p_{\mathrm{in}}}{m}\,\mathrm d\sigma\right)_{p_{\mathrm{in}}\to0}\\
&=2|\psi_K(0)|^2
\frac{2\pi\,\delta(m+\omega-\varepsilon')}{4m\varepsilon'}
\overline{|\mathcal M|^2}
\frac{\mathrm d^3p'}{(2\pi)^3}.
\end{aligned}
$$

这里的能量 $\delta$ 函数保留了重核极限下的能量守恒，三动量差由原子核吸收。用 $\mathrm d^3p'=k\varepsilon'\,\mathrm d\varepsilon'\,\mathrm d\Omega$ 作径向积分，得到总转换率

$$
w_{\mathrm{conv}}
=\frac{\alpha^2|\psi_K(0)|^2 k}{m^2\omega}
\int\left[|\mathbf J_T(k\hat{\mathbf k})|^2+
\frac{4m^2}{k^2}|\rho(k\hat{\mathbf k})|^2\right]\mathrm d\Omega.
$$

对同一核跃迁的单光子发射，光子动量大小为 $\omega$。对两个横向偏振求和，并用光子相空间 $\mathrm d^3k_\gamma/[2k_\gamma(2\pi)^3]$ 和能量因子 $2\pi\delta(\omega-k_\gamma)$ 积分，得到

$$
w_\gamma=\frac{\alpha\omega}{2\pi}
\int|\mathbf J_T(\omega\hat{\mathbf k})|^2\,\mathrm d\Omega.
$$

### 代入磁多极跃迁流

磁 $l$ 极跃迁的电荷分量为零。其空间流为横向的磁型矢量球谐，长波展开的首项正比于 $k^l$。这是因为磁型矢量球谐的轨道阶数为 $l$，傅里叶展开的相应球贝塞尔函数从 $j_l(kr)\propto(kr)^l$ 开始。写成

$$
\rho=0,\qquad \mathbf J_T(k\hat{\mathbf k})=k^l\mathbf A_{Ml}(\hat{\mathbf k}),
$$

其中 $\mathbf A_{Ml}$ 包含核矩阵元。这个展开要求 $kR\ll1$，其中 $R$ 为核尺寸。内转换与实光子发射的角积分含有相同的 $\int|\mathbf A_{Ml}|^2\,\mathrm d\Omega$，故

$$
\frac{w_{\mathrm{conv}}}{w_\gamma}
=\frac{2\pi\alpha|\psi_K(0)|^2 k}{m^2\omega^2}
\left(\frac{k}{\omega}\right)^{2l}
=\boxed{2\alpha(Z\alpha)^3\frac{m}{\omega}
\left(1+\frac{2m}{\omega}\right)^{l+1/2}.}
$$

该比值称为 $K$ 壳层内转换系数。将它乘以同一核跃迁的单光子发射率 $w_\gamma$，即得内转换率。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The process is described by the diagram

![Diagram (1)](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/images/p0656-0268.jpg)

(1)

where $p_1$ and $p_2$ pertain to the nucleus at rest in different states, and $p = (m, 0)$ and $p' = (m + \omega, \mathbf{p}')$ are the 4-momenta of the initial and final electrons. This diagram corresponds to the amplitude

$$
\boldsymbol {M} _ {f i} = - e ^ {2} \frac {4 \pi}{q ^ {2}} \bar {u} (p ^ {\prime}) (\gamma J _ {f i}) u (p),
$$

where $J_{fi}$ is the transition current of the nucleus. After summation over the final polarizations of the electron, and averaging over its initial polarizations, we get

$$
\frac {1}{2} \sum_ {\text { p   e   l   a   r   . }} \left| M _ {f i} \right| ^ {2} = e ^ {4} \frac {1 6 \pi^ {2}}{\left(q ^ {2}\right) ^ {2}} \left\{q ^ {2} (J _ {f i} J _ {f i} ^ {*}) + 4 (J _ {f i} p) (J _ {f i} ^ {*} p) \right\},
$$

using the fact that $J_{fi}q = 0$ and therefore $J_{fi}p = J_{fi}p'$ . The conversion probability is calculated from

$$
d w _ {\text { conv }} = 2 | \psi_ {i} (0) | ^ {2} \left(\frac {| \mathbf {p} |}{m} d \sigma\right) _ {\mathbf {p} \rightarrow 0},
$$

where $d\sigma$ is the cross-section for the scattering process represented by the diagram (1) with $p = (\varepsilon, \mathbf{p})$ , and $\psi_{i}$ is the wave function of the atomic electron; for a K electron $|\psi_{i}(0)|^{2} = (Z\alpha m)^{3}/\pi$ . The factor 2 takes account of the two electrons in the K shell of the atom. The cross-section $d\sigma$ is

$$
d \sigma = 2 \pi \delta (\varepsilon + \omega - \varepsilon^ {\prime}) | M _ {f i} | ^ {2} \frac {d ^ {3} p ^ {\prime}}{2 | \mathbf {p} | \cdot 2 \varepsilon^ {\prime} (2 \pi) ^ {3}};
$$

cf. the last footnote.

For $Ml$ transitions, the current $J_{fi}$ must be taken from (142.9). The integration of $dw_{\mathrm{conv}}$ over $d\varepsilon'$ removes the delta function, and the integration over $do'$ replaces $\left|\mathbf{Y}_{lm}^{(m)}\right|^2$ by unity. The conversion probability is thus expressed in terms of $\left|Q_{[-m]}^{(m)}\right|^2$ . But, according to (46.9), the probability $w_{\gamma}$ for the spontaneous emission of a photon in the same nuclear transition can be expressed in terms of the same quantity. The final result is

$$
\frac {w _ {\text { conv }}}{w _ {\gamma}} = 2 \alpha (Z \alpha) ^ {3} \frac {m}{\omega} \left(1 + \frac {2 m}{\omega}\right) ^ {l + \frac {1}{2}},
$$

this ratio being called the conversion coefficient.

$\dagger$ This approximation implies that the nuclear charge is small and the excitation energies $\omega$ are sufficiently large (but $1/\omega$ is assumed large compared with the dimensions of the nucleus). In practice, the approximation is somewhat unsatisfactory, and a more precise calculation has to take into account the Coulomb field of the nucleus.

$\dagger$ The factor $2\pi\delta$ in this formula, replacing $(2\pi)^{4}\delta^{(4)}$ in (64.11), arises because momentum is not conserved when the recoil of the nucleus is neglected, and so only the conservation of energy remains.

---
