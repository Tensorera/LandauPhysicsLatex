## 题面

> [中文第 3 卷 · §41 · 第 2 题 · 原书 PDF 第 151 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s41-problems.tex) / [英文第 3 卷 · §41 · 第 2 题 · 原书 PDF 第 163 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s41-problems.tex)

一个原子起初处于基态。它的原子核受到急剧撞击后获得速度 $\boldsymbol v$。撞击时间 $\tau$ 远小于电子运动的周期，也远小于 $a/v$，其中 $a$ 是原子的尺度，$v=|\boldsymbol v|$。求原子在这种突然“冲击”下的激发概率（A. B. Migdal，1939）。

## 解答

### 解题思路

冲击时间很短，电子波函数在原参考系中来不及改变。冲击结束后，电子的定态应在随原子核运动的参考系中定义，因此先对原基态波函数作伽利略变换，再投影到该参考系的激发态上。

### 随核运动参考系中的波函数

设原子有 $Z$ 个电子，$m$ 为电子质量，$\boldsymbol r_j$ 为第 $j$ 个电子相对于核的位置。取冲击结束为 $t=0$。由 $\tau\ll a/v$，冲击期间核的位移可以忽略，两参考系的坐标原点在 $t=0$ 可取为重合。由 $\tau$ 远小于电子周期，原参考系中的电子波函数此刻仍可取为初始基态 $\psi_0$。

在以 $\boldsymbol v$ 运动的参考系中，每个电子的动量由 $\boldsymbol p_j$ 变为 $\boldsymbol p_j-m\boldsymbol v$。在坐标表象中，乘上 $e^{-im\boldsymbol v\cdot\boldsymbol r_j/\hbar}$ 正好实现这个动量平移。于是随核参考系中的波函数为

$$
\psi_0'
=e^{-i\boldsymbol q\cdot\boldsymbol D}\psi_0,
\qquad
\boldsymbol q=\frac{m\boldsymbol v}{\hbar},
\qquad
\boldsymbol D=\sum_{j=1}^{Z}\boldsymbol r_j.
$$

这里的负号对应于换到运动参考系后电子动量减少 $m\boldsymbol v$，而 $\boldsymbol q$ 的量纲为长度的倒数。

### 激发概率与小冲量极限

以 $|k\rangle$ 表示核静止时的第 $k$ 个电子定态，$|0\rangle$ 表示基态。进入指定激发态的概率为

$$
\boxed{
w_{k0}=\left|\langle k|e^{-i\boldsymbol q\cdot\boldsymbol D}|0\rangle\right|^2
}.
$$

束缚激发的总概率由各束缚激发态的 $w_{k0}$ 相加得到。若连续谱末态也计入，则另对连续谱作积分。对于单一初始基态，由完备性可将离开该态的总概率写成 $1-|\langle0|e^{-i\boldsymbol q\cdot\boldsymbol D}|0\rangle|^2$。

当 $qa\ll1$，其中 $q=|\boldsymbol q|$，展开指数。对 $k\ne0$，常数项因 $\langle k|0\rangle=0$ 而消失，故

$$
\langle k|e^{-i\boldsymbol q\cdot\boldsymbol D}|0\rangle
=-i\langle k|\boldsymbol q\cdot\boldsymbol D|0\rangle+\cdots.
$$

所以在偶极矩阵元非零时，概率的最低阶为

$$
w_{k0}\simeq
\left|\left\langle k\left|\boldsymbol q\cdot
\sum_{j=1}^{Z}\boldsymbol r_j\right|0\right\rangle\right|^2.
$$

若偶极矩阵元为零，该阶概率为零，需继续展开到首个非零的振幅项。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We use a frame of reference $K'$ moving with the nucleus after the impact. By virtue of the condition $r \ll q / v$ , the nucleus may be regarded as practically stationary during the impact, so that the coordinates of the electrons in $K'$ and in the original frame $K$ immediately after the perturbation are the same. The initial wave function in $K'$ is

$$
\psi_ {0} ^ {\prime} = \psi_ {0} \exp (- i \mathbf {q} \cdot \sum_ {a} \mathbf {r} _ {a}), \quad \mathbf {q} = m \mathbf {v} _ {j} h,
$$

where $\psi_0$ is the wave function of the normal state with the nucleus at rest, and the summation in the exponent is over all $Z$ electrons in the atom. The required probability of transition to the $k$ th excited state is now given, according to (41.6), by

$$
w _ {k 0} = | \langle k | \exp (- i \mathbf {q}. \sum_ {a} \mathbf {r} _ {a}) | 0 \rangle | ^ {2}.
$$

In particular, if $qa \ll 1$ , then by expanding the exponential factor in the integrand and noting that the integral of $\psi_k * \psi_0$ is zero because the functions $\psi_0$ and $\psi_k$ are orthogonal, we obtain

$$
w _ {k 0} = | \langle k | (\mathbf {q} \cdot \sum_ {a} r _ {a}) | 0 \rangle | ^ {2}.
$$

[Source: Quantum Mechanics, §41, Problem 2, English PDF p. 163.]

---
