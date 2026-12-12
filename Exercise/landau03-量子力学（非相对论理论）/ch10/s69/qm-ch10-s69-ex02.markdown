## 题面

> [中文第 3 卷 · §69 · 第 2 题 · 原书 PDF 第 253 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s69-problems.tex) / [英文第 3 卷 · §69 · 第 2 题 · 原书 PDF 第 274 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s69-problems.tex)

用变分法求氦原子和类氦离子的基态能量近似值。原子核的电荷为 $+Ze$，体系有两个电子，采用原子单位制并忽略原子核的运动。将双电子波函数的空间部分近似写成两个氢原子 $1s$ 波函数的乘积，两个轨道取相同的有效核电荷，并以此为变分参数。

## 解答

### 解题思路

把有效核电荷记为 $\zeta$，用归一化的轨道乘积计算真实哈密顿量的期望值，再对 $\zeta$ 取极小。电子间斥力含有两电子的夹角，先对夹角取平均，就能把这一项化为只含两个核—电子距离的积分。

### 试探波函数与动能

设 $r_i=|\mathbf r_i|$ 是第 $i$ 个电子到原子核的距离，$r_{12}=|\mathbf r_1-\mathbf r_2|$ 是两电子间距。在原子单位制下，哈密顿量为

$$
\hat H=-\frac12(\nabla_1^2+\nabla_2^2)
-Z\left(\frac1{r_1}+\frac1{r_2}\right)+\frac1{r_{12}}.
$$

取 $\zeta>0$，归一化的单电子轨道和双电子空间波函数分别为

$$
\phi_\zeta(r)=\left(\frac{\zeta^3}{\pi}\right)^{1/2}e^{-\zeta r},
\qquad
\Psi_\zeta(\mathbf r_1,\mathbf r_2)
=\phi_\zeta(r_1)\phi_\zeta(r_2)
=\frac{\zeta^3}{\pi}e^{-\zeta(r_1+r_2)}.
$$

空间部分在交换两个电子时对称，因此配上反对称的自旋单态。参数 $\zeta$ 只控制试探轨道的径向尺度，哈密顿量中的核电荷仍取真实值 $Z$。

对动能期望值分部积分，并利用 $\nabla_i\Psi_\zeta=-\zeta\hat{\mathbf r}_i\Psi_\zeta$，其中 $\hat{\mathbf r}_i$ 是径向单位矢量，得到

$$
\langle T\rangle_\zeta
=\frac12\int
\left(|\nabla_1\Psi_\zeta|^2+|\nabla_2\Psi_\zeta|^2\right)
\,\mathrm d^3r_1\,\mathrm d^3r_2
=\zeta^2.
$$

### 势能的角平均与径向积分

令 $u$ 为两电子位置矢量夹角的余弦。在 $r_1,r_2$ 固定时，波函数与角度无关，故电子间斥力的角平均为

$$
\overline{\frac1{r_{12}}}
=\frac12\int_{-1}^{1}
\frac{\mathrm du}{\sqrt{r_1^2+r_2^2-2r_1r_2u}}
=\frac{r_1+r_2-|r_1-r_2|}{2r_1r_2}
=\frac1{\max(r_1,r_2)}.
$$

再令 $s=r_1+r_2$、$r=r_1$，于是 $r_2=s-r$，且 $\mathrm dr_1\,\mathrm dr_2=\mathrm dr\,\mathrm ds$。在固定 $s$ 时，$|\Psi_\zeta|^2$ 为常数，径向积分的权重为 $r^2(s-r)^2$。其积分为

$$
W(s)=\int_0^s r^2(s-r)^2\,\mathrm dr=\frac{s^5}{30}.
$$

核吸引势中的两个倒数之和，在固定 $s$ 时的加权平均为

$$
\frac{1}{W(s)}
\int_0^s r^2(s-r)^2
\left(\frac1r+\frac1{s-r}\right)\mathrm dr
=\frac{s}{W(s)}\int_0^s r(s-r)\,\mathrm dr
=\frac5s.
$$

电子间斥力的被积函数关于 $r=s/2$ 对称。在 $0\le r\le s/2$ 时，$\max(r,s-r)=s-r$，所以

$$
\frac{1}{W(s)}
\int_0^s\frac{r^2(s-r)^2}{\max(r,s-r)}\,\mathrm dr
=\frac{2}{W(s)}\int_0^{s/2}r^2(s-r)\,\mathrm dr
=\frac{25}{16s}.
$$

对指数试探函数，$s$ 的概率密度正比于 $W(s)e^{-2\zeta s}$。用 $\int_0^\infty s^n e^{-as}\,\mathrm ds=n!/a^{n+1}$ 得

$$
\left\langle\frac1s\right\rangle_\zeta
=\frac{\displaystyle\int_0^\infty s^4e^{-2\zeta s}\,\mathrm ds}
{\displaystyle\int_0^\infty s^5e^{-2\zeta s}\,\mathrm ds}
=\frac{2\zeta}{5}.
$$

因此核吸引能为 $-2Z\zeta$，电子间斥力能为 $5\zeta/8$。

### 能量极小值

将动能和势能相加并配方，得到

$$
E(\zeta)=\zeta^2-2Z\zeta+\frac58\zeta
=\left[\zeta-\left(Z-\frac5{16}\right)\right]^2
-\left(Z-\frac5{16}\right)^2.
$$

对题中的 $Z\ge 2$，极小点位于允许范围 $\zeta>0$ 内。最佳有效核电荷和相应的变分能量为

$$
\boxed{Z_{\mathrm{eff}}=Z-\frac5{16}},
\qquad
\boxed{E_{\mathrm{var}}=-\left(Z-\frac5{16}\right)^2}.
$$

对氦原子，$Z=2$，故 $Z_{\mathrm{eff}}=27/16$，$E_{\mathrm{var}}=-729/256\approx-2.85$ 原子单位。这个结果高于题给的基态能量约 $-2.90$ 原子单位，符合变分原理给出能量上界的要求。英文材料中的斥力系数 $1/2$、极小点处无法辨读的分母以及末式中的 $5/18$ 彼此不一致。斥力积分给出的系数是 $5/8$，配方确定能量式中的减量为 $5/16$。

### 在所有只依赖 $r_1+r_2$ 的波函数中取极小

设一般的空间波函数为 $F(s)$，其中 $s=r_1+r_2$。由于两个梯度的模均为 $|F'(s)|$，动能积分化为带权重 $s^5$ 的一维积分。上面的固定 $s$ 势能平均对任意 $F(s)$ 都适用。记 $\eta=Z-5/16$，则平均势能为 $-5\eta/s$，从而

$$
E[F]=
\frac{\displaystyle\int_0^\infty
s^5\left(|F'(s)|^2-\frac{5\eta}{s}|F(s)|^2\right)\mathrm ds}
{\displaystyle\int_0^\infty s^5|F(s)|^2\,\mathrm ds}.
$$

展开 $|F'+\eta F|^2$，其交叉项为 $\eta\,\mathrm d|F|^2/\mathrm ds$。乘上 $s^5$ 后分部积分，交叉项恰好给出 $-5\eta\int_0^\infty s^4|F|^2\,\mathrm ds$。这一恒等式可先对光滑且在无穷远截断的函数建立，再推广到可归一化且动能有限的试探函数。因此

$$
E[F]=-\eta^2+
\frac{\displaystyle\int_0^\infty s^5|F'(s)+\eta F(s)|^2\,\mathrm ds}
{\displaystyle\int_0^\infty s^5|F(s)|^2\,\mathrm ds}
\ge -\eta^2.
$$

等号要求 $F'+\eta F=0$，即 $F(s)\propto e^{-\eta s}$。这正是取 $Z_{\mathrm{eff}}=\eta$ 的轨道乘积，所以它也在整个只依赖 $r_1+r_2$ 的试探函数类中达到最低能量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We calculate the integral

$$
\iint \psi \hat {H} \psi \mathrm{d} V _ {1} \mathrm{d} V _ {2}, \quad \hat {H} = - \frac {1}{2} (\triangle 1 + \triangle 2) - \frac {Z}{r _ {1}} - \frac {Z}{r _ {2}} + \frac {1}{r _ {1 2}}
$$

with the function $\psi$ given by (1), Problem 1, but with $Z_{\mathrm{eff}}$ instead of $Z$ . The integral of $\psi^2 / r_{12}$ is calculated as in Problem 1; the integral of $\psi \triangle_1 \psi$ can be reduced to that of $\psi^2 / r_1$ , since, by Schrödinger's equation,

$$
(- \frac {1}{2} \triangle_ {1} - \frac {Z _ {\mathrm{eff}}}{r _ {1}}) \psi_ {1} = - \frac {1}{2} Z _ {\mathrm{eff}} ^ {2} \psi_ {1}.
$$

The result is

$$
\iint \psi \hat {H} \psi \mathrm{d} V _ {1} \mathrm{d} V _ {2} = Z _ {\mathrm{eff}} ^ {2} - 2 Z Z _ {\mathrm{eff}} + \frac {1}{2} Z _ {\mathrm{eff}}.
$$

This expression as a function of $Z_{\mathrm{eff}}$ has a minimum at $Z_{\mathrm{eff}} = Z - \frac{1}{\mathrm{ft}}$ . The corresponding value of the energy is

$$
E = - (Z - \frac {5}{1 8}) ^ {2}.
$$

For the helium atom this gives $-E = 2.85$ .

It may be noted that the wave function (1) with the above value of $Z_{\text{eff}}$ is in fact the best not only of all functions of the form (1) but of all functions which depend only on the sum $r_1 + r_2$ .

[Source: Quantum Mechanics, §69, Problem 2, English PDF p. 274.]

---
