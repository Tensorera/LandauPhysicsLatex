## 题面

> [中文第 3 卷 · §41 · 第 3 题 · 原书 PDF 第 151 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s41-problems.tex) / [英文第 3 卷 · §41 · 第 3 题 · 原书 PDF 第 164 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s41-problems.tex)

一个基态氢原子的原子核受到突然“冲击”后获得速度 $\boldsymbol v$。与上一题相同，冲击时间远小于电子的运动周期，也远小于 $a/v$，其中 $a$ 为玻尔半径。求氢原子受冲击后激发和电离的总概率。

## 解答

### 解题思路

所有束缚激发态和电离态合在一起，正好构成基态以外的末态。因而只需求冲击后的波函数在基态上的投影，这个投影是球对称的基态概率密度对冲击相位的积分。

### 求基态存留振幅

记 $m$ 为电子质量，$\boldsymbol q=m\boldsymbol v/\hbar$，$q=|\boldsymbol q|$。冲击后在随核参考系中，波函数为 $e^{-i\boldsymbol q\cdot\boldsymbol r}\psi_0(\boldsymbol r)$。氢原子的归一化基态为

$$
\psi_0(\boldsymbol r)=\frac{1}{\sqrt{\pi a^3}}e^{-r/a}.
$$

取极轴沿 $\boldsymbol q$，令 $u=\cos\theta$。角积分为 $2\pi\int_{-1}^{1}e^{-iqru}\,\mathrm{d}u=4\pi\sin(qr)/(qr)$。因此基态存留振幅为

$$
c_0=\int |\psi_0(\boldsymbol r)|^2e^{-i\boldsymbol q\cdot\boldsymbol r}\,\mathrm{d}^3r
=\frac{4}{a^3q}\int_0^\infty r e^{-2r/a}\sin(qr)\,\mathrm{d}r.
$$

设 $b=2/a$。把径向积分写成复指数积分的虚部，有

$$
\int_0^\infty r e^{-br}\sin(qr)\,\mathrm{d}r
=\operatorname{Im}\frac{1}{(b-iq)^2}
=\frac{2bq}{(b^2+q^2)^2}.
$$

代回得 $c_0=(1+q^2a^2/4)^{-2}$，在 $q=0$ 时连续地取值 $1$。

### 总概率与极限

对束缚态和连续谱使用完备性，所求总概率为

$$
\boxed{
P_{\mathrm{激发或电离}}=1-|c_0|^2
=1-\frac{1}{\left(1+\frac14q^2a^2\right)^4}
}.
$$

当 $qa\ll1$ 时，展开分母可得 $P_{\mathrm{激发或电离}}=q^2a^2+O((qa)^4)$。当 $qa\gg1$ 且突然近似仍成立时，基态存留概率的首项为 $(2/qa)^8$，所以总概率以 $1-(2/qa)^8$ 趋近于 $1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required probability can be calculated as the difference

$$
1 - t v _ {0 0} = 1 - \left| \int \psi_ {0} ^ {2} e ^ {- i q. r} d V \right| ^ {2},
$$

where $w_{00}$ is the probability that the atom will remain in the ground state ( $\psi_0 = (\pi a^2)^{-1/2} e^{-r/\theta}$ being the wave function of the ground state of the hydrogen atom, with $a$ the Bohr radius) Calculation of the integral gives

$$
1 - w _ {0 0} = 1 - 1 / (1 + \frac {1}{4} q ^ {2} a ^ {2}) ^ {4},
$$

In the limiting case $qa \ll 1$ this probability tends to zero as $q^2 a^2$ , while for $qa \gg 1$ it tends to unity as $1 - (2 / qa)^8$ .

[Source: Quantum Mechanics, §41, Problem 3, English PDF p. 164.]

---
