## 题面

> [中文第 8 卷 · §118 · 第 1 题 · 原书 PDF 第 534 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch15-ex-s118-problems.tex) / [英文第 8 卷 · §118 · 第 1 题 · 原书 PDF 第 435 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch15-ex-s118-problems.tex)

求受激拉曼散射强度（见 §112）与通常的自发拉曼散射强度之间的关系。

## 解答

### 解题思路

末态已有 $N_{\mathbf k}$ 个光子时，自发跃迁率乘以 $N_{\mathbf k}$ 就给出相应的受激跃迁率。先用散射波的能流密度表示其光子占据数，再用细致平衡把正、反两个受激过程合并为散射波的净增长率。

### 近单色波的光子占据数

设两束波的中心角频率为 $\omega_1,\omega_2$，取 $\Omega=\omega_2-\omega_1$。在本节采用的高斯单位制下，设介质透明、各向同性，且磁导率取为 $1$。记 $\varepsilon_j=\varepsilon(\omega_j)$，则波数、群速度和平均能流密度为

$$
k_j=\frac{\omega_j\sqrt{\varepsilon_j}}{c},
\qquad
v_{gj}=\left(\frac{\mathrm dk_j}{\mathrm d\omega_j}\right)^{-1},
\qquad
\overline S_j=\frac{c\sqrt{\varepsilon_j}}{8\pi}|\mathbf E_j|^2.
$$

以下逐个偏振通道计数。设波束 2 占据的光子态数为 $N_{\mathbf k}$，则其能量密度可分别用场和光子表示为

$$
\frac{\overline S_2}{v_{g2}}
=\int_{\text{波束 2}}\hbar\omega\,N_{\mathbf k}
  \frac{\mathrm d^3 k}{(2\pi)^3}.
$$

令 $\mathrm do$ 为立体角元。由 $\mathrm d^3k=k^2(\mathrm dk/\mathrm d\omega)\,\mathrm d\omega\,\mathrm do$，并把随频率缓慢变化的因子取在波束中心，得到

$$
\int_{\text{波束 2}}N_{\mathbf k}\,\mathrm d\omega\,\mathrm do
=\frac{(2\pi)^3\overline S_2}{\hbar\omega_2 k_2^2}
=\frac{\pi^2c^3}{\hbar\omega_2^3\sqrt{\varepsilon_2}}|\mathbf E_2|^2.
$$

群速度因子在能量密度和光子态密度中各出现一次，因而相消。这里用的是 $k_2^2=\varepsilon_2\omega_2^2/c^2$，状态计数中的介电因子为 $\varepsilon_2$。

### 正、反受激过程与细致平衡

记 $I_{21}=I(\omega_1,\Omega)=\mathrm dh_{21}/(\mathrm do_2\,\mathrm d\omega_2)$，即入射光子沿传播路径每单位长度、自发散入波束 2 所选方向与偏振的概率谱密度。反向过程的相应量为 $I_{12}=I(\omega_2,-\Omega)$。这两个系数均取在各自波束中心，并假定它们在所占频带和角域内变化很小。

光子从波束 1 转入波束 2 时，波束 2 获得 $\hbar\omega_2$。波束 1 的光子流密度为 $\overline S_1/(\hbar\omega_1)$，所以波束 2 单位体积、单位时间内的受激能量增益为

$$
P_{2,+}
=\hbar\omega_2\frac{\overline S_1}{\hbar\omega_1}
 I_{21}\int_{\text{波束 2}}N_{\mathbf k}\,\mathrm d\omega\,\mathrm do
=\frac{(2\pi)^3\overline S_1\overline S_2}
 {\hbar\omega_1 k_2^2} I_{21}.
$$

交换下标可得反向跃迁给波束 1 带来的增益。由于每次反向跃迁从波束 2 取走 $\hbar\omega_2$、给波束 1 增加 $\hbar\omega_1$，波束 2 的相应能量变化率为

$$
P_{2,-}
=-\frac{\omega_2}{\omega_1}
  \frac{(2\pi)^3\overline S_2\overline S_1}{\hbar\omega_2 k_1^2}I_{12}
=-\frac{(2\pi)^3\overline S_1\overline S_2}{\hbar\omega_1 k_1^2}I_{12}.
$$

正向跃迁使介质能量改变 $-\hbar\Omega$。因此，热平衡时反向跃迁的介质初态与正向跃迁的介质初态，其玻尔兹曼权重之比为 $\exp(\hbar\Omega/T)$，其中 $T$ 以能量为单位。互逆微观跃迁的矩阵元模平方相等。把微观跃迁率换成每单位路径的概率谱密度，还要乘末态光子的态密度并除以入射群速度。正向的相应因子正比于 $k_2^2/(v_{g1}v_{g2})$，反向的则正比于 $k_1^2/(v_{g2}v_{g1})$。于是

$$
\frac{I_{12}}{k_1^2}
=\exp\left(\frac{\hbar\Omega}{T}\right)\frac{I_{21}}{k_2^2}.
$$

### 用自发散射谱表示净增益

将 $P_{2,+}$ 与 $P_{2,-}$ 相加，得到波束 2 的净受激能量变化率

$$
\frac{\mathrm d\overline U_2}{\mathrm dt}
=\frac{(2\pi)^3\overline S_1\overline S_2}{\hbar\omega_1 k_2^2}
 \left(1-e^{\hbar\Omega/T}\right)
 \frac{\mathrm dh_{21}}{\mathrm do_2\,\mathrm d\omega_2}.
$$

在稳态传播中，此量等于沿波束 2 路径的能流密度变化率。因此散射波强度每单位路径的相对增长率为

$$
\boxed{
q_2=\frac{1}{\overline S_2}\frac{\mathrm d\overline U_2}{\mathrm dt}
=\frac{(2\pi)^3}{k_2^2\hbar\omega_1}
 \left(1-e^{\hbar\Omega/T}\right)
 \overline S_1\frac{\mathrm dh_{21}}{\mathrm do_2\,\mathrm d\omega_2}
}.
$$

$q_2$ 的量纲为长度的倒数。斯托克斯散射满足 $\omega_2<\omega_1$，所以 $\Omega<0$，此时 $q_2>0$。反斯托克斯一侧有 $q_2<0$。这也核对了中英材料的指数符号分歧。在同样采用 $\Omega=\omega_2-\omega_1$ 的约定下，指数应为 $+\hbar\Omega/T$。英文材料中正向功率若改用场振幅表示，其分母还应含 $\omega_2^2$，因为占据数积分带来 $\omega_2^{-3}$，而每次跃迁只乘回一个 $\omega_2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The probability of stimulated scattering is found from that of spontaneous scattering by multiplying by $N_{\mathbf{k}_2}$ , the number of photons in the quantum state with wave vector $\mathbf{k}_2$ . In order to relate this number to the field $\mathbf{E}_2$ of the scattered wave, we must regard the latter as almost monochromatic, and equate the expressions for the field energy (per unit volume) in terms of the number of quanta and in terms of the field:

$$
\int \hbar \omega_ {2} N _ {\mathbf {k} _ {2}} \frac {\mathrm{d} ^ {3} k _ {2}}{(2 \pi) ^ {3}} = \frac {c \sqrt {\varepsilon_ {2}}}{8 \pi} \frac {\mathrm{d} k _ {2}}{\mathrm{d} \omega_ {2}} | \mathbb {E} _ {2} | ^ {2},\tag{1}
$$

the right-hand side being written in accordance with (83.9). On the left-hand side, the factors which vary only slightly over a narrow frequency range can be taken outside the integral after substituting

$$
\mathrm{d} ^ {3} k _ {2} = k _ {2} ^ {2} (\mathrm{d} k _ {2} / \mathrm{d} \omega_ {2}) \mathrm{d} o _ {2} \mathrm{d} \omega_ {2} = (\varepsilon^ {2} \omega_ {2} ^ {2} / c ^ {2}) (\mathrm{d} k _ {2} / \mathrm{d} \omega_ {2}) \mathrm{d} o _ {2} \mathrm{d} \omega_ {2}.
$$

Then

$$
\int \hbar \omega_ {2} N _ {\mathbf {k} _ {2}} \frac {\mathrm{d} ^ {3} k _ {2}}{(2 \pi) ^ {3}} = \frac {\hbar \omega_ {2} {} ^ {3} \sqrt {\varepsilon_ {2}}}{8 \pi^ {3} c ^ {2}} \frac {\mathrm{d} k _ {2}}{\mathrm{d} \omega_ {2}} \int N _ {\mathbf {k} _ {2}} \mathrm{d} \omega_ {2} \mathrm{d} o _ {2},
$$

and (1) gives

$$
\int N _ {\mathbf {k} _ {2}} \mathrm{d} \omega_ {2} \mathrm{d} o _ {2} = | \mathbf {E} _ {2} | ^ {2} \frac {\pi^ {2} c ^ {3}}{\hbar \omega_ {2} ^ {3} \sqrt {\varepsilon_ {2}}}.
$$

The incident photon flux density is, from (83.11),

$$
\frac {1}{\hbar \omega_ {1}} \overline {{S}} _ {1} = \frac {c \sqrt {\varepsilon_ {1}}}{8 \pi \hbar \omega_ {1}} | \mathbb {E} _ {1} | ^ {2}.
$$

Thus the energy transferred to the field $E_{2}$ by stimulated scattering of photons $\hbar\omega_{1}$ is, with the notation (118.3),

$$
\begin{array}{r} \frac {\mathrm{d} \overline {{U}} _ {2}}{\mathrm{d} t} = \hbar \omega_ {2} \frac {\overline {{S}} _ {1}}{\hbar \omega_ {1}} I (\omega_ {1}, \Omega) \int N _ {\mathbf {k} _ {2}} \mathrm{d} \omega_ {2} \mathrm{d} o _ {2} \\ = \frac {\pi c ^ {4}}{8 \hbar \omega_ {1} \omega_ {2}} \sqrt {\frac {\varepsilon_ {1}}{\varepsilon_ {2}}} | \mathbb {E} _ {1} | ^ {2} | \mathbb {E} _ {2} | ^ {2} I (\omega_ {1}, \Omega) \end{array}\tag{2}
$$

with $\Omega = \omega_{2} - \omega_{1}$ . The field $\mathbf{E}_2$ also loses energy by the stimulated scattering of photons $\hbar\omega_{2}$ with their conversion into photons $\hbar\omega_{1}$ . The energy thus gained by the field $\mathbf{E}_1$ is expressed by formula (2) with the suffixes 1 and 2 interchanged. The energy lost by the field $\mathbf{E}_2$ is then found by multiplying by $-\omega_{2}/\omega_{1}$ ; see (112.8). It is

$$
- \frac {\pi c ^ {4} \sqrt {\varepsilon_ {2}}}{8 \hbar \omega_ {1} {} ^ {3} \sqrt {\varepsilon_ {1}}} | \mathbf {E} _ {1} | ^ {2} | \mathbf {E} _ {2} | ^ {2} I (\omega_ {2}, - \Omega),\tag{3}
$$

Adding the two expressions, and expressing $I(\omega_2, -\Omega)$ in terms of $I(\omega_1, \Omega)$ by means of (118.2), we find the total energy change of the field with frequency $\omega_2$ :

$$
\frac {\mathrm{d} \overline {{U}} _ {2}}{\mathrm{d} t} = \frac {\pi c ^ {4}}{8 \hbar \omega_ {1} \omega_ {2} {} ^ {2}} \sqrt {\frac {\varepsilon_ {1}}{\varepsilon_ {2}}} \bigg (1 - e ^ {- h \Omega / T} \bigg) I (\omega_ {1}, \Omega) | \mathbb {E} _ {1} | ^ {2} | \mathbb {E} _ {2} | ^ {2}.\tag{4}
$$

The growth rate (when $\omega_{2} < \omega_{1}$ ) of the scattered radiation intensity at frequency $\omega_{2}$ , per unit path, is

<!-- Source PDF p. 436 -->

$q_{2} = (1 / \overline{S}_{2})\mathrm{d}\overline{U}_{2} / \mathrm{d}t$ , with dimensions $1 / \mathrm{cm}$ . The final form of the relation is then

$$
q _ {2} = \frac {(2 \pi) ^ {3}}{k _ {2} {} ^ {2} \hbar \omega_ {1}} \left(1 - e ^ {- \hbar \Omega / T}\right) \overline {{{S}}} _ {1} \frac {\mathrm{d} h _ {2 1}}{\mathrm{d} o _ {2} \mathrm{d} \omega_ {2}},\tag{5}
$$

where $k_{2}=\omega_{2}\sqrt{\varepsilon_{2}/c}$ , and $\overline{S}_{1}$ is the energy flux density of the incident light at frequency $\omega_{1}$ .

---
