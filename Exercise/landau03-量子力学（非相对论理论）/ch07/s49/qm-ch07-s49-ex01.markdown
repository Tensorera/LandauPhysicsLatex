## 题面

> [中文第 3 卷 · §49 · 第 1 题 · 原书 PDF 第 178 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s49-problems.tex) / [英文第 3 卷 · §49 · 第 1 题 · 原书 PDF 第 192 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s49-problems.tex)

若 $r\to0$ 时有心势能按 $U(r)\sim\pm\alpha/r^s$ 的规律趋于无穷，其中 $\alpha>0$、$s>2$，求波函数在原点附近的行为。分别讨论吸引势和排斥势。

## 解答

### 解题思路

先比较发散势能和离心势，判断原点附近是经典允许区还是禁区。再对约化径向波函数使用准经典近似，最后除以 $r$ 得到通常的径向波函数。

### 径向方程与准经典条件

设粒子质量为 $m$，将定态波函数写成 $\Psi(\mathbf r)=R_l(r)Y_{l m_l}(\theta,\varphi)$，其中 $l$ 和 $m_l$ 是角量子数，$Y_{l m_l}$ 为球谐函数。令 $\chi(r)=rR_l(r)$，则

$$
-\frac{\hbar^2}{2m}\chi''+
\left(U(r)+\frac{\hbar^2l(l+1)}{2mr^2}\right)\chi=E\chi .
$$

固定 $l$ 和 $E$ 时，$s>2$ 保证 $|U|$ 在原点附近支配离心势和能量项。局域动量的大小为 $|p(r)|\sim\sqrt{2m\alpha}\,r^{-s/2}$。对于按该幂律平滑变化的势，准经典参数为

$$
\frac{\hbar |p'(r)|}{|p(r)|^2}
\sim\frac{s\hbar}{2\sqrt{2m\alpha}}\,r^{s/2-1}
\longrightarrow 0 .
$$

### 吸引势

当 $U\sim-\alpha/r^s$ 时，原点附近是经典允许区。令 $p(r)=\sqrt{2m(E-U_{\mathrm{eff}}(r))}$，则实的径向解可写为

$$
R_l(r)\simeq
\frac{C}{r\sqrt{p(r)}}
\sin\left(\frac{1}{\hbar}\int_r^{r_*}p(t)\,\mathrm{d}t+\delta\right),
$$

其中 $U_{\mathrm{eff}}=U+\hbar^2l(l+1)/(2mr^2)$，$r_*$ 是允许区内固定的参考半径，$C$ 为振幅，$\delta$ 为相位。振幅包络按 $r^{s/4-1}$ 变化，而相位积分的发散主项为

$$
\frac{1}{\hbar}\int_r^{r_*}p(t)\,\mathrm{d}t
\sim
\frac{2\sqrt{2m\alpha}}{(s-2)\hbar}\,r^{-(s/2-1)} .
$$

因此波函数在原点附近快速振荡。材料中的幂律对应振幅包络。两个独立振荡解的径向概率积分 $\int_0^\epsilon|\chi|^2\,\mathrm{d}r$ 都收敛，单靠局部可归一化性无法固定相位。若仅知势的首项，次领先项仍可能改变相位积分，故振荡式保留实际的 $p(r)$。

### 排斥势

当 $U\sim+\alpha/r^s$ 时，原点附近是禁区。令 $q(r)=\sqrt{2m(U_{\mathrm{eff}}(r)-E)}$。选取在原点衰减的分支，得到

$$
R_l(r)\simeq
\frac{C}{r\sqrt{q(r)}}
\exp\left(-\frac{1}{\hbar}\int_r^{r_*}q(t)\,\mathrm{d}t\right).
$$

增长分支在原点附近不可归一化。上式的代数因子仍按 $r^{s/4-1}$ 变化，衰减指数满足

$$
\ln|R_l(r)|
\sim -\frac{2\sqrt{2m\alpha}}{(s-2)\hbar}\,r^{-(s/2-1)}.
$$

幂次由积分 $\int_r^{r_*}t^{-s/2}\,\mathrm{d}t$ 决定。指数强于任何代数因子，所以波函数趋于零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For sufficiently small $r$ , the wavelength $\lambda \sim \hbar \sqrt{(m|U|)} \sim \hbar r^{1/2}; \sqrt{(ma)}$ , so that $d\lambda'dr \sim \hbar r^{1/2-1} \sqrt{(mx)} \ll 1$ ; thus the quasi-classical condition is satisfied. In an attractive field $U_l \to -\infty$ when $r \to 0$ . The region near the origin is in this case classically accessible, and the radial wave function $\chi \sim 1 \sqrt{p}$ , whence

$$
\psi \sim r ^ {1 - 1}.
$$

In a repulsive field, the region of small r is classically inaccessible. In this case the wave function tends exponentially to zero as $r \rightarrow 0$ . Omitting the coefficient of the exponential function, we have

$$
\psi \sim \exp \left[ - \frac {1}{\hbar} \int_ {r _ {*}} ^ {r} p d r \right], \text { or } \psi \sim \exp \left\{- \frac {2 \sqrt {(2 m _ {\alpha})}}{(s - 2) \hbar} r ^ {- (s / 2 - 1)} \right\}.
$$

[Source: Quantum Mechanics, §49, Problem 1, English PDF pp. 192–193.]

---
