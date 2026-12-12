## 题面

> [中文第 4 卷 · §56 · 第 2 题 · 原书 PDF 第 229 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s56-problems.tex) / [英文第 4 卷 · §56 · 第 2 题 · 原书 PDF 第 225 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s56-problems.tex)

求快速但仍属非相对论的电子与原子核发生辐射复合的总截面。核电荷为 $Ze$，$Z\ll137$，入射速度 $v$ 满足 $I\ll mv^2\ll mc^2$，其中 $I$ 是该核的类氢基态电离能。忽略核反冲，并对所有束缚末态求和。

## 解答

### 解题思路

利用上一题的基态光电离截面，由同一跃迁矩阵元求出逆过程的基态俘获截面。快速电子对应束缚态波函数的高动量尾部，因此可用各束缚态在原点附近的展开确定它们对总截面的贡献。

### 俘获到基态

先用 $\hbar=c=1$。设入射电子动能为 $\varepsilon=p^2/(2m)$，发射光子能量为 $\omega=\varepsilon+I$。忽略自旋效应，电子自旋在跃迁中保持不变，对末态自旋求和与对初态自旋平均相互抵消。辐射复合与光电离的速度矩阵元互为复共轭。对复合过程，用光子态密度 $\omega^2 d\Omega_{\mathbf k}/(2\pi)^3$ 并除以电子通量，得

$$
\frac{d\sigma^{\rm rec}_1}{d\Omega_{\mathbf k}}
=\frac{\alpha\omega}{2\pi v}
\sum_{\lambda=1}^2|\mathbf e_\lambda^*\cdot\mathbf v_{fi}|^2 .
$$

基态矩阵元沿 $\mathbf p$。两个末态光子偏振求和，给出角因子 $1-(\widehat{\mathbf k}\cdot\widehat{\mathbf p})^2$，方向积分为 $8\pi/3$。光电离截面对应一个给定入射偏振，电子方向积分的因子为 $4\pi/3$。于是

$$
\frac{\sigma^{\rm rec}_1}{\sigma_{\rm ph}}
=\frac{\omega^2}{vmp}\frac{8\pi/3}{4\pi/3}
=\frac{2\omega^2}{p^2}.
$$

恢复单位，这个比值为 $2(\hbar\omega)^2/(p^2c^2)$。用 $\hbar\omega\simeq\varepsilon$，再代入上一题的光电离截面，得到

$$
\boxed{
\sigma^{\rm rec}_1
\simeq \frac{2^7\pi}{3}Z^5\alpha^3a_0^2
\left(\frac{I_0}{\varepsilon}\right)^{5/2}.
}
$$

### 对全部主量子数求和

记 $a=a_0/Z$。归一化的 $ns$ 波函数在原点附近为

$$
\psi_{ns}(r)=A_n\left(1-\frac{r}{a}+O(r^2/a^2)\right),
\qquad
A_n=\frac{1}{\sqrt{\pi}\,a^{3/2}n^{3/2}}.
$$

线性项的系数可直接由薛定谔方程核对。若 $\psi=A+Br+\cdots$，则 $\nabla^2\psi=2B/r+\cdots$。动能与库仑势中的 $1/r$ 项相消，要求 $B=-A/a$，所以各 $ns$ 态的相对斜率相同。对球对称态，令 $F(r)=r\psi_{ns}(r)$，则波函数的傅里叶变换为

$$
\widetilde\psi_{ns}(p)=\frac{4\pi}{p}\int_0^\infty F(r)\sin(pr)\,dr
\simeq -\frac{4\pi F''(0)}{p^4}
=\frac{8\pi A_n}{a p^4},
$$

其中暂取 $\hbar=1$，并用了 $F(0)=0$。这说明决定高动量尾部的是原点处线性项的系数。对 $l>0$，原点附近的展开始于 $r^lY_{lm}(\widehat{\mathbf r})$，它是齐次调和多项式。首个产生幂律尾部的项多含一个 $r$，即 $r^{l+1}Y_{lm}$，相应傅里叶尾部按 $p^{-4-l}$ 衰减。因此 $l>0$ 的俘获在 $pa\gg1$ 的展开中是次阶。

对于任意 $ns$ 末态，$\hbar\omega_n=\varepsilon+I/n^2\simeq\varepsilon$，所以光子相空间在所求阶数相同，矩阵元之比则为 $A_n/A_1=n^{-3/2}$。由此

$$
\sigma_n^{\rm rec}\simeq \frac{\sigma_1^{\rm rec}}{n^3},
\qquad
\boxed{
\sigma^{\rm rec}_{\rm tot}
\simeq \frac{2^7\pi}{3}\,\zeta(3)\,
Z^5\alpha^3a_0^2
\left(\frac{I_0}{\varepsilon}\right)^{5/2},
\qquad \zeta(3)\simeq 1.202 .
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The cross-section for capture to the K shell (principal quantum number n = 1) is obtained by substituting (56.14) in (56.15):

$$
\sigma_ {1} ^ {\text { rec }} = \frac {2 ^ {7} \pi}{3} Z ^ {5} \alpha^ {3} a _ {0} ^ {2} \left(\frac {I _ {0}}{\varepsilon}\right) ^ {5 / 2},
$$

where $\varepsilon=\frac{1}{2}mv^{2}$ is the energy of the incident electron, and $\hbar\omega\approx\varepsilon$ . Among the other states of the resulting atom, only s states are important: in the calculation of the matrix element in the Born approximation, the important values are those of the wave function of the bound state when r is small (as will be seen in §57), and when l>0 these values are small compared with those for l=0. It is sufficient to take the first two terms in the expansion of $\psi$ in powers of r. For states with l=0 and any n, these terms are

$$
\psi = \frac {1}{\sqrt {\left(\pi a ^ {3} n ^ {3}\right)}} \left(1 - \frac {r}{a}\right),
$$

i.e. they contain $n$ only as a common factor $n^{-3/2}$ ; this expression is obtained by expansion of $QM$ , (36.13). The total recombination cross-section is therefore

$$
\sigma^ {\text { rec }} = \sum_ {n = 1} ^ {\infty} \sigma_ {n} ^ {\text { rec }} = \sigma_ {1} ^ {\text { rec }} \sum_ {n = 1} ^ {\infty} \frac {1}{n ^ {3}} = \zeta (3) \sigma_ {1} ^ {\text { rec }}.
$$

The value of the zeta function is $\zeta(3) = 1.202$ .

---
