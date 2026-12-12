## 题面

> [中文第 4 卷 · §52 · 第 2 题 · 原书 PDF 第 214 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s52-problems.tex) / [英文第 4 卷 · §52 · 第 2 题 · 原书 PDF 第 209 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s52-problems.tex)

求氢原子在 $2s_{1/2}\to 1s_{1/2}$ 跃迁中发射一个光子的单位时间概率（G. Breit、E. Teller，1940）。计算中采用相对论单位 $\hbar=c=1$，最后用通常单位表示结果。

## 解答

### 解题思路

先用宇称和角动量确定允许的单光子多极辐射。磁偶极矩的最低阶矩阵元因 $1s$ 与 $2s$ 波函数正交而消失，因此要从狄拉克跃迁流出发，同时检查相对论波函数修正和光子波长有限所产生的修正。

### 选择定则与狄拉克跃迁流

初、末态都是偶宇称，且 $j_i=j_f=1/2$。单光子的多极阶数 $L$ 必须满足 $1\le L\le j_i+j_f=1$，因此 $E2$ 及更高多极均被角动量禁戒。$E1$ 要求宇称改变，$M1$ 则允许初、末态具有相同宇称。在非相对论磁偶极近似中，$s$ 态间的磁矩只作用于自旋，径向矩阵元正比于 $\langle 1s|2s\rangle=0$。

取原子核为静止的点电荷，令 $m$ 为电子质量，$e>0$ 为元电荷，$\alpha=e^2$。对 $\kappa=-1$ 的 $s_{1/2}$ 态，取狄拉克旋量

$$
\psi_a(\mathbf r)=\frac{1}{\sqrt{4\pi}}
\begin{pmatrix}
f_a(r)\,\xi_a\\
-i g_a(r)(\boldsymbol\sigma\cdot\mathbf n)\,\xi_a
\end{pmatrix},
\qquad
\mathbf n=\frac{\mathbf r}{r},
\qquad a=i,f.
$$

这里 $\xi_a$ 是归一化的二分量泡利旋量，$\boldsymbol\sigma$ 是泡利矩阵。径向函数取实数，归一化为 $\int_0^\infty(f_a^2+g_a^2)r^2\,dr=1$。用 $\boldsymbol\alpha_{\rm D}$ 表示狄拉克速度矩阵，跃迁流为

$$
\begin{aligned}
\mathbf j_{fi}
&=\psi_f^\dagger\boldsymbol\alpha_{\rm D}\psi_i\\
&=\frac{1}{4\pi i}\xi_f^\dagger
\bigl[
f_fg_i\,\boldsymbol\sigma(\boldsymbol\sigma\cdot\mathbf n)
-g_ff_i\,(\boldsymbol\sigma\cdot\mathbf n)\boldsymbol\sigma
\bigr]\xi_i .
\end{aligned}
$$

由泡利矩阵乘法，流中与 $\mathbf n$ 平行的部分在角积分后只给出沿光子波矢的分量，与横向光子偏振的点积为零。余下部分正比于 $(f_fg_i+f_ig_f)\,\mathbf n\times\boldsymbol\sigma$。对光子平面波作角积分时，

$$
\int \mathbf n\,e^{-i\mathbf k\cdot\mathbf r}\frac{d\Omega_{\mathbf n}}{4\pi}
=-i j_1(kr)\widehat{\mathbf k},
\qquad k=\omega=\varepsilon_i-\varepsilon_f,
$$

其中 $j_1$ 是一阶球贝塞尔函数。把长波极限 $j_1(kr)\sim kr/3$ 的因子提出，定义有效径向积分

$$
I(k)=\int_0^\infty (f_fg_i+f_ig_f)\,r^3
\frac{3j_1(kr)}{kr}\,dr.
$$

在长波极限，电子电荷为 $-e$，由 $\boldsymbol\mu_{fi}=-(e/2)\int\mathbf r\times\mathbf j_{fi}\,d^3r$ 得到 $\boldsymbol\mu_{fi}=(e/3)\xi_f^\dagger\boldsymbol\sigma\xi_i I(0)$。有限波长下用 $I(k)$ 代替 $I(0)$，角结构相同。对所有光子方向、偏振以及末态自旋求和，利用 $\sum_{\xi_f}|\xi_f^\dagger\boldsymbol\sigma\xi_i|^2=3$，得到

$$
w=\frac{4e^2\omega^3}{9}|I(k)|^2.
$$

### 长波磁偶极矩的首个非零项

狄拉克径向方程给出

$$
g_a=\frac{f_a'}{\varepsilon_a+m+\alpha/r}
\simeq \frac{f_a'}{2m}
-\frac{\varepsilon_a-m+\alpha/r}{4m^2}R_a',
$$

其中 $R_a$ 是非相对论径向函数，撇号表示对 $r$ 求导。把 $f_a$ 和 $g_a$ 分别取成 $R_a$ 和 $R_a'/2m$，所得积分为

$$
\frac{1}{2m}\int_0^\infty (R_fR_i)'r^3\,dr
=-\frac{3}{2m}\int_0^\infty R_f R_i r^2\,dr=0.
$$

为求下一阶，利用完整狄拉克态的正交性 $\int_0^\infty(f_ff_i+g_fg_i)r^2\,dr=0$。它把仅含大分量的积分化为小分量的重叠，因而无需求出 $f_a$ 的显式修正。分部积分后，

$$
\frac{1}{2m}\int_0^\infty(f_ff_i)'r^3\,dr
=\frac{3}{2m}\int_0^\infty g_fg_i r^2\,dr
\simeq \frac{3}{8m^3}\int_0^\infty R_f'R_i' r^2\,dr.
$$

在分母展开产生的项中，可以利用 $\int(R_fR_i)'r^3\,dr=0$ 把两项能量系数合并成 $\omega$。于是保留到 $O(\alpha^2/m)$ 有

$$
I(0)=
\frac{3}{8m^3}\int_0^\infty R_f'R_i' r^2\,dr
+\frac{\omega}{4m^2}\int_0^\infty R_f'R_i r^3\,dr
-\frac{\alpha}{4m^2}\int_0^\infty(R_fR_i)'r^2\,dr.
$$

令 $a=(m\alpha)^{-1}$、$x=r/a$。归一化径向函数和最低阶能量差为

$$
R_f=2a^{-3/2}e^{-x},
\qquad
R_i=\frac{a^{-3/2}}{\sqrt{2}}(1-x/2)e^{-x/2},
\qquad
\omega=\frac{3}{8}m\alpha^2.
$$

径向函数的归一化要求前因子为 $a^{-3/2}$。将乘积展开并积分，所需三项分别为

$$
\begin{aligned}
\int_0^\infty R_f'R_i' r^2\,dr
&=\frac{\sqrt 2}{a^2}\int_0^\infty x^2(1-x/4)e^{-3x/2}\,dx
=\frac{8\sqrt 2}{27a^2},\\
\int_0^\infty R_f'R_i r^3\,dr
&=-\sqrt 2\int_0^\infty x^3(1-x/2)e^{-3x/2}\,dx
=\frac{32\sqrt 2}{81},\\
\int_0^\infty (R_fR_i)'r^2\,dr
&=-\frac{2\sqrt 2}{a}\int_0^\infty x(1-x/2)e^{-3x/2}\,dx
=-\frac{8\sqrt 2}{27a}.
\end{aligned}
$$

三项相加给出 $I(0)=2\sqrt 2\,\alpha^2/(9m)$。若在辐射算符中采用长波磁偶极近似，恢复单位后得到

$$
w_{\rm LW}
=\frac{2^5\alpha^5\hbar^2\omega^3}{3^6m^2c^4}
=\frac{mc^2\alpha^{11}}{2^4\,3^3\hbar}
\simeq 5.6\times10^{-6}\ {\rm s}^{-1}.
$$

这里恢复单位后的 $\omega$ 是光子角频率，满足 $\hbar\omega\simeq 3mc^2\alpha^2/8$。

### 有限波长修正与单光子跃迁率

长波结果还需补入一个同阶项。由于 $ka=3\alpha/8$，在本来为零的最低阶径向重叠中，$3j_1(kr)/(kr)=1-(kr)^2/10+\cdots$ 的第二项也给出 $O(\alpha^2/m)$ 的振幅。回到相对论单位，用最低阶大、小分量计算此项，

$$
\delta I=-\frac{k^2}{20m}\int_0^\infty(R_fR_i)'r^5\,dr
=\frac{k^2}{4m}\int_0^\infty R_fR_i r^4\,dr.
$$

径向矩为

$$
\int_0^\infty R_fR_i r^4\,dr
=\sqrt 2\,a^2\int_0^\infty x^4(1-x/2)e^{-3x/2}\,dx
=-\frac{512\sqrt 2}{243}a^2,
$$

故 $\delta I=-2\sqrt 2\,\alpha^2/(27m)$，与长波磁偶极矩的贡献部分抵消。完整的最低阶单光子结果为

$$
I(k)=\frac{4\sqrt 2\,\alpha^2}{27m},
\qquad
\boxed{
w_{M1}=\frac{4}{9}w_{\rm LW}
=\frac{mc^2\alpha^{11}}{4\,3^5\hbar}
\simeq 2.5\times10^{-6}\ {\rm s}^{-1}.
}
$$

因此 $5.6\times10^{-6}\ {\rm s}^{-1}$ 对应长波磁偶极算符的结果。实际 $2s$ 态的衰变由同时发射两个光子的通道主导。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The process is strictly forbidden by parity for an $E1$ transition, and by the rule (46.15) for an $E2$ transition. We have therefore to calculate the probability of an $M1$ transition, given by (47.5).

† These formulae and the corresponding numerical tabulations are to be found in the work by Bethe and Salpeter cited above.

In the present case $(l=0)$ , however, the magnetic moment is a purely spin quantity, and its matrix element is zero if the spin-orbit interaction is neglected, because of the mutual orthogonality of the orbital wave functions with different principal quantum numbers. This means that, to obtain a result other than zero, the Pauli's equation approximation is insufficient, and we must start from the complete Dirac's equation.

In the standard representation of the wave functions, the transition current is†

$$
j _ {f i} = \psi^ {*} \alpha \psi_ {i} = \phi^ {*} \sigma \chi_ {i} + \chi^ {*} \sigma \phi_ {i}.
$$

According to (35.1), (24.2) and (24.8), the wave functions of the states with $l = 0$ , $j = \frac{1}{2}$ are

$$
\psi = \binom{\phi}{\chi} = \frac {1}{4 \pi} \binom{f (r) w (m)}{- i g (r) (\boldsymbol {\sigma} \cdot \mathbf {n}) w (m)},
$$

where $\mathbf{n} = \mathbf{r} / r$ , and $w(m)$ is a real three-dimensional unit spinor corresponding to the spin projection value $m$ . Thus

$$
\mathbf {j} _ {f i} = \frac {1}{4 \pi i} \left\{f _ {f} g _ {i} w _ {f} \boldsymbol {\sigma} (\boldsymbol {\sigma} \cdot \mathbf {n}) w _ {i} - g _ {f} f _ {i} w _ {f} (\boldsymbol {\sigma} \cdot \mathbf {n}) \boldsymbol {\sigma} w _ {i} \right\}.
$$

Substituting this in (47.4) and carrying out the integration over the directions of $n$ , we find

$$
\mu_ {f i} = - (e / 6 i) w _ {f} \boldsymbol {\sigma} \times \boldsymbol {\sigma} w _ {i} I = - \frac {1}{3} e w _ {f} \boldsymbol {\sigma} w _ {i} I
$$

(from the Pauli matrix commutation rules, $\sigma \times \sigma = 2i\sigma$ ); here

$$
I = \int_ {0} ^ {\infty} (f _ {f} g _ {i} + f _ {i} g _ {f}) r ^ {3} d r.\tag{1}
$$

The photon emission probability (47.5), summed over the values of $m_{f}$ , is

$$
w = (4 e ^ {2} \omega^ {3} / 2 7) w _ {i} \sigma^ {2} w _ {i} I ^ {2} = 4 e ^ {2} \omega^ {3} I ^ {2} / 9.\tag{2}
$$

From (35.4) we have, with $\kappa = -1$ .

$$
g = \frac {f ^ {\prime}}{\varepsilon + m + \alpha / r} \approx \frac {f ^ {\prime}}{2 m} - \left(\varepsilon - m + \frac {\alpha}{r}\right) \frac {R ^ {\prime}}{4 m ^ {2}};
$$

in the second term, the exact function $f$ is replaced by the non-relativistic radial function $R$ . With the approximation $g = R' / 2m$ , the integral

$$
I = \frac {1}{2 m} \int_ {0} ^ {\infty} (R _ {f} R _ {i}) ^ {\prime} r ^ {3} d r = - \frac {3}{2 m} \int_ {0} ^ {\infty} R _ {f} R _ {i} r ^ {2} d r = 0,\tag{3}
$$

since $R_{f}$ and $R_{i}$ are orthogonal. In the next approximation, using (3), we find

$$
I = \frac {1}{2 m} \int_ {0} ^ {\infty} (f _ {f} f _ {i}) ^ {\prime} r ^ {3} d r + \frac {1}{4 m ^ {2}} \int \{R _ {f} ^ {\prime} R _ {i} (\varepsilon_ {i} - \varepsilon_ {f}) - \frac {\alpha}{r} (R _ {f} R _ {i}) ^ {\prime} \} r ^ {3} d r.\tag{4}
$$

Since, from the orthogonality of the exact functions $\psi_{i}$ and $\psi_{f}$ , when $\kappa_{i} = \kappa_{f}$ ,

$$
\int_ {0} ^ {\infty} (f _ {i} f _ {f} + g _ {i} g _ {f}) r ^ {2} d r = 0,
$$

† In this Problem, relativistic units are used.

the first term in (4) may be written, after integration by parts, as

$$
- \frac {3}{2 m} \int_ {0} ^ {\infty} f _ {f} f _ {i} r ^ {2} d r = \frac {3}{2 m} \int_ {0} ^ {\infty} g _ {f} g _ {i} r ^ {2} d r \approx \frac {3}{8 m ^ {3}} \int_ {0} ^ {\infty} R _ {f} ^ {\prime} R _ {i} ^ {\prime} r ^ {2} d r.
$$

A calculation of the integral, with the functions

$$
R _ {f} = 2 (m \alpha) ^ {3} e ^ {- m \alpha r}, \quad R _ {i} = (1 / \sqrt {2}) (m \alpha) ^ {3} (1 - \frac {1}{2} m \alpha r) e ^ {- \frac {1}{2} m \alpha r}
$$

(see QM, §36) and the energy difference

$$
\omega = \varepsilon_ {i} - \varepsilon_ {f} = \frac {1}{2} m \alpha^ {2} (1 - 1 / 2 ^ {2}) = \frac {3}{8} m \alpha^ {2},
$$

gives $I = 2^{3/2}\alpha^2 /9m$ . Hence the transition probability is (in ordinary units)

$$
w = \frac {2 ^ {5} \alpha^ {5} \hbar^ {2} \omega^ {3}}{3 ^ {6} m ^ {2} c ^ {4}} = \frac {m c ^ {2} \alpha^ {1 1}}{2 ^ {4} \times 3 ^ {3} \hbar} = 5. 6 \times 1 0 ^ {- 6} \sec^ {- 1}.
$$

The corresponding lifetime of the $2s_{\frac{1}{2}}$ state is very long, and in practice it is much more likely that de-excitation will occur by the simultaneous emission of two photons; see the next-to-last footnote to §59.

---
