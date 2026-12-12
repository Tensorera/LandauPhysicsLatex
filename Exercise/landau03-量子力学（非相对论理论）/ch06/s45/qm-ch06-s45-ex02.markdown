## 题面

> [中文第 3 卷 · §45 · 第 2 题 · 原书 PDF 第 163 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s45-problems.tex) / [英文第 3 卷 · §45 · 第 2 题 · 原书 PDF 第 177 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s45-problems.tex)

求二维浅势阱 $U=U(r)$ 中的束缚能级，其中 $r$ 为平面极坐标中的径向坐标。假定积分 $\int_0^\infty rU(r)\,\mathrm{d}r$ 收敛。

## 解答

### 解题思路

取没有角向节点的束缚态。阱内近乎常数的波函数，其径向斜率可由势能积分求出。阱外的衰减解在小 $\kappa r$ 时随 $\ln(\kappa r)$ 变化，匹配对数导数会给出 $\ln\kappa$，因此束缚能对阱深呈指数依赖。

### 径向方程与对数导数的匹配

设粒子质量为 $m$，$a$ 为势阱的特征半径，并记

$$
I=\int_0^\infty rU(r)\,\mathrm{d}r<0,\qquad
E=-\frac{\hbar^2\kappa^2}{2m}.
$$

对角量子数为零的态，径向方程和原点处的正则条件为

$$
(r\psi')'=\frac{2m}{\hbar^2}r(U-E)\psi,
\qquad
\lim_{r\to0}r\psi'(r)=0 .
$$

先考虑有限程势阱。在阱外选定一个与 $a$ 同量级的固定半径 $R$，满足 $\kappa R\ll1$。将方程从 $0$ 积分到 $R$，并用浅阱内 $\psi(r)/\psi(R)\simeq1$ 的性质，有

$$
R\frac{\psi'(R)}{\psi(R)}
=\frac{2m}{\hbar^2}\int_0^R
r(U-E)\frac{\psi(r)}{\psi(R)}\,\mathrm{d}r
\simeq \frac{2m}{\hbar^2}I.
$$

省略的能量项量级为 $(\kappa R)^2$。阱外方程为 $(r\psi')'-\kappa^2r\psi=0$，其在无穷远衰减的解为 $\psi(r)=C K_0(\kappa r)$。这里 $K_0$ 是零阶第二类修正贝塞尔函数。当 $z\to0^+$ 时，

$$
K_0(z)=\ln\frac{2}{z}-\gamma+O(z^2|\ln z|),
\qquad
zK_0'(z)=-1+O(z^2|\ln z|),
$$

其中 $\gamma$ 为欧拉常数。因此匹配条件为

$$
-\frac{1}{\ln(2/\kappa R)-\gamma}
\simeq \frac{2m}{\hbar^2}I .
$$

两边均为负。由此得到 $\ln(1/\kappa a)$ 的首项为 $\hbar^2/(2m|I|)$。由于 $|E|\propto\kappa^2$，束缚能在对数精度下为

$$
|E|\sim \frac{\hbar^2}{ma^2}
\exp\left(-\frac{\hbar^2}{m|I|}\right),
\qquad E<0 .
$$

这里的能量尺度为 $\hbar^2/(ma^2)$。即使保留 $K_0$ 展开中的常数，阱内斜率的二阶修正也会在取倒数后改变指数中的常数项，所以首阶匹配只确定指数的主项。若阱深尺度为 $U_*$，则 $|I|$ 的量级为 $U_*a^2$，所得 $|E|$ 指数地小于 $U_*$，也验证了 $\kappa R\ll1$。

### 有尾部时指数主项的适用范围

积分收敛允许势阱延伸到无穷远。对固定形状、整体变弱的浅吸引势 $U=-\lambda V$，其中 $V\geq0$、在原点附近有界且 $\int_0^\infty rV\,\mathrm{d}r<\infty$，仍可得到同一指数主项。具体地，径向自由格林函数为 $I_0(\kappa r_<)K_0(\kappa r_>)$，其中 $I_0$ 为零阶第一类修正贝塞尔函数，$r_<$ 和 $r_>$ 分别为 $r,r'$ 中较小和较大的一个。用它解径向方程，可得

$$
\psi(r)=\frac{2m\lambda}{\hbar^2}
\int_0^\infty
I_0(\kappa r_<)K_0(\kappa r_>)V(r')\psi(r')\,r'\,\mathrm{d}r'.
$$

以 $rV(r)\,\mathrm{d}r$ 为积分测度，将核除以 $L=\ln(1/\kappa a)$。当 $\kappa\to0$ 时，所得核对固定的正 $r,r'$ 趋于 $1$。它可由常数乘以 $1+\max(0,\ln(a/r_>))$ 控制：小宗量时用 $K_0$ 的对数展开，大宗量时用 $I_0K_0$ 的有界性。这个上界对两份积分测度是平方可积的。因此除以 $L$ 后的算符趋于常数核算符，其最大本征值为 $\int_0^\infty rV(r)\,\mathrm{d}r$。束缚态条件随即给出

$$
\ln\frac{1}{\kappa a}
=\frac{\hbar^2}{2m|I|}\bigl(1+o(1)\bigr).
$$

这给出有限程以外的对数精度结果。若要将能量公式中的比例因子确定为某个与阱深无关的常数，还需要对尾部作更强的控制。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Proceeding as in the previous problem, we have in the region of the well the equation

$$
\frac {1}{r} \frac {\mathrm{d}}{\mathrm{d} r} \left(r \frac {\mathrm{d} \psi}{\mathrm{d} r}\right) = \frac {2 m}{\hbar^ {2}} U.
$$

Integrating this with respect to r from 0 to $r_{1}$ (where $a \ll r_{1} \ll 1/\kappa$ ), we find

$$
\left[ \frac {d \psi}{d r} \right] _ {r = r _ {1}} = \frac {2 m}{\hbar^ {2} r _ {1}} \int_ {0} ^ {\infty} r U (r) d r.\tag{1}
$$

At large distances from the well, the equation of free motion in two dimensions is

$$
\frac {1}{r} \frac {\mathrm{d}}{\mathrm{d} r} \left(\frac {\mathrm{d} \psi}{\mathrm{d} r}\right) + \frac {2 m}{\hbar^ {2}} E \psi = 0,
$$

and has a solution (vanishing at infinity) $\psi = \text{constant} \times H_0^{(1)}(i\kappa r)$ ; for small values of the argument, the leading term in this function is proportional to $\log \kappa r$ . Bearing this in mind, we equate the logarithmic derivatives of $\psi$ for $r \sim a$ inside the well (the right-hand side of (1)) and outside it, obtaining

$$
\frac {1}{a \log \kappa a} \approx \frac {2 m}{\hbar^ {2} a} \int_ {0} ^ {\infty} U ^ {\prime} (r) r d r,
$$

whence

$$
| E | \sim \frac {h ^ {2}}{m a ^ {2}} \exp \left\{- \frac {h ^ {2}}{m} \int_ {n} ^ {\infty} U r d r _ {|} ^ {- 1} \right\}.
$$

We see that the energy of the level is exponentially small compared with the depth of the well.

[Source: Quantum Mechanics, §45, Problem 2, English PDF p. 177.]

---
