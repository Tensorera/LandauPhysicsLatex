## 题面

> [中文第 8 卷 · §63 · 第 3 题 · 原书 PDF 第 293 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s63-problems.tex) / [英文第 8 卷 · §63 · 第 3 题 · 原书 PDF 第 235 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s63-problems.tex)

通过一个闭合线性电路的磁通量，由任意原因从恒定值 $\Phi_1$ 变为另一个恒定值 $\Phi_2$。求从变化开始到感应电流完全衰减期间，通过电路任一截面的总电荷。采用高斯单位制。

## 解答

### 解题思路

总电荷是感应电流 $J(t)$ 对全时间的积分，正好等于电流的零频傅里叶分量。把电路关系取在零频，再对法拉第定律积分，就能用磁通的两个端值求出结果。

### 电路的零频响应

规定电流的正向，并按右手规则选取磁通的正法向。设 $Z(\omega)$ 为线性电路的阻抗，$\mathcal E(t)$ 为驱动电路的感应电动势。频域中的电路关系为 $\widetilde{\mathcal E}(\omega)=Z(\omega)\widetilde J(\omega)$。在 $\omega=0$ 时，傅里叶变换的指数因子等于 $1$，所以

$$
\int_{-\infty}^{+\infty}\mathcal E(t)\,\mathrm dt
=Z(0)\int_{-\infty}^{+\infty}J(t)\,\mathrm dt
=RQ,
$$

其中 $R=Z(0)>0$ 是直流电阻，$Q$ 是沿所选正向通过截面的净电荷。若把自感计入阻抗，$\Phi$ 就取驱动感应的外部磁通。感应电流在初末均为零，因此自感磁通在两端的变化为零。

### 对感应电动势积分

法拉第定律给出 $\mathcal E=-(1/c)\,\mathrm d\Phi/\mathrm dt$。于是

$$
RQ=-\frac1c\int_{-\infty}^{+\infty}
\frac{\mathrm d\Phi}{\mathrm dt}\,\mathrm dt
=\frac{\Phi_1-\Phi_2}{c},
\qquad
\boxed{Q=\frac{\Phi_1-\Phi_2}{cR}}.
$$

若磁通沿正法向增加，则 $Q<0$，净电荷沿所选正向的反向通过截面。磁通变化的历程会影响瞬时电流，但在上述条件下，净电荷只由磁通的端值和直流电阻决定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required total charge is the integral

$$
\int_ {- \infty} ^ {\infty} J   \mathrm{d} t,
$$

where $J(t)$ is the induction current in the circuit. Mathematically, this integral is the Fourier component of the induction $J(t)$ that has the frequency $\omega = 0$ . It is therefore related to the corresponding component of the e.m.f. by

$$
\int_ {- \infty} ^ {\infty} \mathcal {E} \mathrm{d} t = Z (0) \int_ {- \infty} ^ {\infty} J \mathrm{d} t;
$$

<!-- Source PDF p. 236 -->

see (61.3). Putting $Z(0) = R$ , where $R$ is the resistance of the circuit to a steady current and $\mathcal{S} = -(1 / c)\mathrm{d}\Phi /\mathrm{d}\Omega$ we have

$$
\int_ {- \infty} ^ {\infty} J   \mathrm{d} t = \frac {1}{c R} (\Phi_ {1} - \Phi_ {2}).
$$

---
