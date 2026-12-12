## 题面

> [中文第 3 卷 · §41 · 第 4 题 · 原书 PDF 第 151 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s41-problems.tex) / [英文第 3 卷 · §41 · 第 4 题 · 原书 PDF 第 164 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s41-problems.tex)

原子序数 $Z$ 很大的原子核发生 $\beta$ 衰变。设 $\beta$ 粒子的速度远大于 K 层电子的速度，求 K 层电子逸出的概率（A. B. Migdal，1941；E. L. Feinberg，1939）。

本题与下一题均采用原子单位，即 $\hbar=m_e=|e|=1$。

## 解答

### 解题思路

$\beta$ 粒子很快离开 K 层，K 电子所受的核吸引势近似突然改变。核电荷只改变一个单位，可用势能变化的矩阵元除以束缚态与连续态的能量差，求出逸出振幅，再对连续谱积分。

### 突变势与连续谱概率

K 层的尺度约为 $1/Z$，电子速度约为 $Z$，所以 $\beta$ 粒子穿过 K 层的时间远小于电子的运动周期。以 $\beta^-$ 衰变为例，核电荷由 $Z$ 变为 $Z+1$，电子的势能变化为 $\Delta U=-1/r$。概率取矩阵元的模平方，以下用 $V=1/r$ 计算其大小。相对于原核势，势能的变化量约为 $1/Z$，可用一阶微扰论求振幅。

在大 $Z$ 的类氢近似下，取初态 $1s$ 的能量 $E_0=-Z^2/2$，连续谱能量为 $E=k^2/2$，其中 $k>0$，$\mathrm{d}E=k\,\mathrm{d}k$。初始波函数在突变瞬间保持不变。将它投影到新哈密顿量的连续态上，一阶定态微扰论给出的振幅大小为 $|V_{k0}|/(E-E_0)$，其中 $V_{k0}=\langle k|1/r|0\rangle$ 用同一核电荷 $Z$ 的库仑态计算。球对称算符 $1/r$ 保持角动量，故末态只有 $l=0$。若连续径向函数按 $\delta(k-k')$ 归一化，计入两个不同自旋的 K 电子，领先阶概率为

$$
\mathrm{d}w
=2\frac{|V_{k0}|^2}{(E-E_0)^2}\,\mathrm{d}k
=\frac{8|V_{k0}|^2}{(k^2+Z^2)^2}\,\mathrm{d}k.
$$

### 计算库仑矩阵元

令 $\gamma=Z/k$、$D=1-e^{-2\pi\gamma}$。初态径向函数为 $R_{10}(r)=2Z^{3/2}e^{-Zr}$，连续 $s$ 波径向函数可写成

$$
R_{k0}(r)=N_0 e^{-ikr}{}_1F_1(1+i\gamma;2;2ikr),
\qquad
N_0=2\sqrt{\frac{Zk}{D}}.
$$

这里选取实的正则库仑波。对 $u_{k0}=rR_{k0}$，其无穷远正弦波的振幅按 $\delta(k-k')$ 归一化取为 $\sqrt{2/\pi}$。相应的原点系数为 $N_0=k\sqrt{2/\pi}\,e^{\pi\gamma/2}|\Gamma(1-i\gamma)|$，用 $|\Gamma(1-i\gamma)|^2=\pi\gamma/\sinh(\pi\gamma)$ 即得上式。类氢近似用于矩阵元的主要积分区 $r\sim1/Z$，这一带由初态径向函数的指数衰减确定。

角积分为 $1$，故

$$
V_{k0}=2Z^{3/2}N_0\int_0^\infty
r e^{-sr}{}_1F_1(1+i\gamma;2;2ikr)\,\mathrm{d}r,
\qquad s=Z+ik.
$$

用合流超几何函数的拉普拉斯变换

$$
\int_0^\infty r^{b-1}e^{-sr}{}_1F_1(a;b;yr)\,\mathrm{d}r
=\Gamma(b)s^{-b}(1-y/s)^{-a},
$$

它可在 $|y/s|<1$ 时由逐项积分得到，再延拓到这里的 $s=Z+ik$、$y=2ik$。取 $\theta=\arctan(k/Z)$，则 $1-y/s=(Z-ik)/(Z+ik)=e^{-2i\theta}$。对 $b=2$、$a=1+i\gamma$，积分结果为

$$
s^{-2}\left(\frac{Z-ik}{Z+ik}\right)^{-(1+i\gamma)}
=\frac{e^{-2\gamma\theta}}{Z^2+k^2}.
$$

因此在本文采用的归一化下，

$$
V_{k0}=\frac{4\sqrt{k/D}}{1+k^2/Z^2}\,e^{-2\gamma\theta}.
$$

若连续态改用 $\mathrm{d}k/(2\pi)$ 作谱测度，矩阵元乘 $\sqrt{2\pi}$，两种约定给出相同的概率。矩阵元中出现的是 $D^{-1/2}$，其模平方才给出 $D^{-1}$。

### 逸出能谱与总概率

代入矩阵元，并定义 $\alpha=k/Z$，得

$$
\mathrm{d}w
=\frac{2^7}{Z^4(1+k^2/Z^2)^4} f(k/Z)\,k\,\mathrm{d}k,
\qquad
f(\alpha)=
\frac{\exp\!\left(-4\frac{\arctan\alpha}{\alpha}\right)}
{1-e^{-2\pi/\alpha}}.
$$

当 $\alpha\ll1$ 时，$\arctan\alpha/\alpha\to1$，故 $f(\alpha)\to e^{-4}$。当 $\alpha\gg1$ 时，指数因子趋于 $1$，分母约为 $2\pi/\alpha$，故 $f(\alpha)\sim\alpha/(2\pi)$。

用 $k\,\mathrm{d}k=Z^2\alpha\,\mathrm{d}\alpha$ 对所有逸出动量积分，得到

$$
w=\frac{128}{Z^2}\int_0^\infty
\frac{\alpha f(\alpha)}{(1+\alpha^2)^4}\,\mathrm{d}\alpha
=\frac{64}{Z^2}\int_0^1 x^2 f\!\left(\sqrt{\frac{1-x}{x}}\right)\mathrm{d}x,
\qquad x=\frac{1}{1+\alpha^2}.
$$

数值积分给出

$$
\boxed{w\simeq\frac{0.65}{Z^2}}.
$$

$Z$ 的幂次由积分换元直接确定为 $-2$，也与振幅正比于核电荷相对变化量 $1/Z$ 一致。

**版本核对。** 中文版 PDF 第 152 页印作 $0.65 Z^{2}$，英文版 PDF 第 164 页印作 $0.65 Z^{-2}$。把上式在 $[0,1]$ 上按中点法积分，分别取一万、十万、一百万个小区间，所得系数都约为 $0.652494$。若采用正二次幂，在题设的大 $Z$ 条件下会得到大于 $1$ 的概率。这里据换元结果和英文版采用负二次幂。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION.† In the conditions stated the time taken by the $\beta$ -particle to pass through the $K$ -shell is small compared with the period of revolution of the electron, so that the change in the nuclear charge can be regarded as instantaneous. The perturbation is here represented by the change $V = 1/r$ in the field of the nucleus when the change in its charge is small (1 compared with Z). According to (41.5) the transition probability for one of the two $K$ -shell electrons with energy $E_0 = -\frac{1}{2}Z^2$ (here and below we use the fact that the state of the $K$ -electrons is hydrogen-like; see §74) to a state of the continuous spectrum with energy $E = \frac{1}{2}k^2$ in the range $\mathrm{d}E = k\mathrm{d}k$ is

$$
\mathrm{d} w = 2 \frac {4 | V _ {0 k} | ^ {2}}{(k ^ {2} + Z ^ {2}) ^ {2}} \mathrm{d} k.
$$

In the range which determines the matrix element $V_{0k}$ , the important part is that of short distances ( $\sim 1/Z$ ) from the nucleus, in which the hydrogen-like expression can again be used for the wave function of a state of the continuous spectrum. The final state of the electron must have angular momentum $l = 0$ (the same as that of the initial state). By means of the functions $R_{10}$ , and $R_{k0}$ (normalized on the $k/2\pi$ scale), derived in §36 and formula (f.3) in the Mathematical Appendices we find‡

$$
\left(\frac{1}{r}\right)_{0k} = \frac {4 \sqrt {(2 \pi k)}}{\sqrt {(1 - e ^ {- 2 \pi Z / k})}} \frac {(1 + i k / Z) ^ {i Z / k} (1 - i k / Z) ^ {- i Z / k}}{1 + k ^ {2} / Z ^ {2}}
$$

and, since

$$
| (1 + i \alpha) ^ {i / \alpha} | ^ {2} = \exp [ - (2 / \alpha) \tan^ {- 1} \alpha ],
$$

we obtain finally

$$
\mathrm{d} w = \frac {2 ^ {7}}{Z ^ {4} (1 + k ^ {2} / Z ^ {2}) ^ {4}} f (k / Z) k \mathrm{d} k,
$$

with

$$
f (\alpha) = \frac {1}{1 - e ^ {- 2 \pi / \alpha}} \exp [ - (4 / \alpha) \tan^ {- 1} \alpha ]
$$

The limiting values of the function $f(\alpha)$ are $e^{-4}$ for $\alpha \ll 1$ and $\alpha / 2\pi$ for $\alpha \gg 1$ .

The total probability of ionization of the $K$ -shell is obtained by integration of $dw$ over all energies of the emergent electron. A numerical evaluation gives $w = 0.65Z^{-2}$ .

Original footnotes

‡ In the calculation it is convenient to use Coulomb units and then return to atomic units in the final result.

[Source: Quantum Mechanics, §41, Problem 4, English PDF p. 164.]

---
