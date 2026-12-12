## 题面

> [中文第 3 卷 · §90 · 第 3 题 · 原书 PDF 第 337 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s90-problems.tex) / [英文第 3 卷 · §90 · 第 3 题 · 原书 PDF 第 368 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s90-problems.tex)

在给定角动量量子数 $J$ 下，两个径向运动通道的有效势能曲线在 $r=r_0$ 处相交，交点处的共同势能值为 $U_J$。当能量 $E$ 接近 $U_J$ 时，求两通道之间的跃迁概率。

## 解答

### 解题思路

当 $E$ 接近 $U_J$ 时，径向转向点靠近交点，交点附近的核速度变化显著。把两条有效势能曲线在交点附近线性化，先求动量表象的径向波函数，再将弱耦合跃迁振幅化为艾里积分。

### 线性势中的径向波函数

记 $\xi=r-r_0$、$\Delta=E-U_J$，并令 $F_i=F_{Ji}=-U_{Ji}'(r_0)$。设 $F_1$、$F_2$ 均非零且互不相等。对跃迁主要发生的区域取

$$
U_{Ji}(r)\simeq U_J-F_i\xi,\qquad V(r)\simeq V(r_0)=V.
$$

这里 $V$ 为通道间的弱耦合矩阵元，$\mu$ 为折合质量。在动量表象中 $\xi=\mathrm i\hbar\,\partial_p$，各未耦合通道的方程为

$$
\left(\frac{p^2}{2\mu}-\mathrm i\hbar F_i\frac{\mathrm d}{\mathrm dp}\right)a_i(p)
=\Delta a_i(p).
$$

直接积分得到

$$
a_i(p)=C_i
\exp\left\{\frac{\mathrm i}{\hbar F_i}
\left(\Delta p-\frac{p^3}{6\mu}\right)\right\}.
$$

相位里的三次项来自对动能项 $p^2/(2\mu)$ 积分，所以英文材料中的 $p^2/(6\mu)$ 应为 $p^3/(6\mu)$。

对末通道采用能量 $\delta$ 函数归一化。两个能量的波函数相乘时，三次相位相消，而对剩下的相位积分给出 $2\pi\hbar |F_2|\delta(E-E')$，故 $C_2=(2\pi\hbar |F_2|)^{-1/2}$。对入射通道采用单位入射流归一化。能量归一化的反射态中，入射支和反射支的流密度大小各为 $1/(2\pi\hbar)$，所以把相应的能量归一化波函数乘以 $\sqrt{2\pi\hbar}$，得到 $C_1=|F_1|^{-1/2}$。在这两种归一化下，最低阶的跃迁概率为

$$
w=\frac{2\pi}{\hbar}|V|^2
\left|\int_{-\infty}^{\infty}a_2^*(p)a_1(p)\,\mathrm dp\right|^2.
$$

### 艾里积分与准经典极限

令

$$
B=\frac1{F_2}-\frac1{F_1},\qquad
p_*=\left(\frac{2\mu\hbar}{|B|}\right)^{1/3},\qquad
x=-\Delta\left(\frac{2\mu}{\hbar^2}\right)^{1/3}|B|^{2/3}.
$$

代入 $p=p_*s$，$a_2^*a_1$ 中的相位成为 $\mathrm i\,\operatorname{sgn}(B)(s^3/3+xs)$。利用标准归一化的艾里函数

$$
\operatorname{Ai}(x)=\frac1\pi\int_0^\infty
\cos\left(\frac{s^3}{3}+xs\right)\mathrm ds,
$$

以及相位对 $s$ 为奇函数，全轴积分为

$$
\int_{-\infty}^{\infty}a_2^*a_1\,\mathrm dp
=\frac{2\pi p_*}{\sqrt{2\pi\hbar |F_1F_2|}}\operatorname{Ai}(x).
$$

按本题公式所用的归一化记 $\Phi(x)=\sqrt{\pi}\operatorname{Ai}(x)$。整理 $p_*^2$，并用 $|B|=|F_2-F_1|/|F_1F_2|$，得

$$
\boxed{
w=\frac{4\pi|V|^2(2\mu)^{2/3}}
{\hbar^{4/3}|F_1F_2|^{1/3}|F_2-F_1|^{2/3}}\,
\Phi^2\left(
-(E-U_J)\left(\frac{2\mu}{\hbar^2}\right)^{1/3}
\left|\frac1{F_2}-\frac1{F_1}\right|^{2/3}
\right)
}.
$$

质量的 $2/3$ 次幂来自 $p_*^2$，斜率差的 $2/3$ 次幂来自 $|B|^{2/3}$。这也确定了英文材料中这两处有误的指数。当 $E=U_J$ 时，$\Phi(0)$ 有限，因此结果在阈值处有限。当 $E<U_J$ 时，艾里函数的自变量为正，越过阈值向下时跃迁受到指数抑制。

当 $\Delta>0$ 且 $X=-x\gg 1$ 时，

$$
\Phi(-X)\simeq X^{-1/4}\sin\left(\frac23X^{3/2}+\frac{\pi}{4}\right).
$$

代入概率式，令 $v_r=\sqrt{2\Delta/\mu}$，得到

$$
w\simeq \frac{8\pi |V|^2}{\hbar |F_2-F_1|v_r}
\sin^2\left(\frac23X^{3/2}+\frac{\pi}{4}\right).
$$

若对快速变化的相位取平均，正弦平方平均为 $1/2$，于是恢复式（90.7）的 $4\pi|V|^2/(\hbar |F_2-F_1|v_r)$。这一衔接要求势能线性化和弱耦合近似在所用能量范围内仍然成立。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For small values of $E - U_{J}$ , formula (90.7) is inapplicable, since the velocity $v$ of the nuclei cannot be regarded as constant near the point of intersection, and hence it cannot be taken outside the integral as it was in deriving (90.7).

Near the point of intersection we replace the curves of $U_{J_{1}}$ , $U_{J_{2}}$ by the straight lines

$$
U _ {J 1} = U _ {J} - F _ {J 1} \xi , \quad U _ {J 2} = U _ {J} - F _ {J 2} \xi , \quad \xi = r - r _ {0}.
$$

The wave functions $\chi_{\mathrm{sec},1}$ and $\chi_{\mathrm{sec},2}$ in this region are wave functions of one-dimensional motion in a homogeneous field (§24). The calculations are conveniently effected by means of wave functions in the momentum representation. The wave function normalized by the delta function of energy is of the form (see §24, Problem)

$$
a _ {2} = \frac {1}{\sqrt {(2 \pi \hbar | F _ {J _ {2}} |)}} \exp \left[ \frac {i}{\hbar F _ {J _ {2}}} [ (E - U _ {J}) p - p ^ {2} / 6 \mu ] \right],
$$

while the wave function normalized to unit current density in the incident and reflected waves is obtained by multiplying by $\sqrt{(2\pi\hbar)}$ :

$$
a _ {1} = \frac {1}{\sqrt {| F _ {J _ {1}} |}} \exp \left\{\frac {i}{(\hbar F _ {J _ {1}}} [ (E - U _ {J}) p - p ^ {3} / 6 \mu ] \right\}
$$

On integrating, the perturbing energy (matrix element) V may again be taken outside the integral, replacing it by its value at the point of intersection;

$$
w = \frac {2 \pi}{\hbar} \left| V \int_ {- \infty} ^ {\infty} a _ {1} a _ {2} * d p \right| ^ {2}.
$$

As a result we obtain

$$
w = \frac {4 \pi V ^ {2} (2 \mu) ^ {1 / 3}}{\hbar^ {4 / 3} (F _ {J _ {1}} F _ {J _ {2}}) ^ {1 / 3} (F _ {J _ {2}} - F _ {J _ {1}}) ^ {1 / 3}} \Phi^ {2} \bigg [ - (E - U _ {J}) \bigg (\frac {2 \mu}{\hbar^ {2}} \bigg) ^ {1 / 3} \bigg (\frac {1}{F _ {J _ {2}}} - \frac {1}{F _ {J _ {1}}} \bigg) ^ {2 / 3} \bigg ],
$$

where $\Phi(\xi)$ is the Airy function (see §b of the Mathematical Appendices). For large $E-U_{J}$ , this formula reduces to (90.7).

[Source: Quantum Mechanics, §90, Problem 3, English PDF p. 368.]

---
