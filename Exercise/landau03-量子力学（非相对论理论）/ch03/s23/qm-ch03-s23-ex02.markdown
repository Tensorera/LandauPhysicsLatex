## 题面

> [中文第 3 卷 · §23 · 第 2 题 · 原书 PDF 第 77 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s23-problems.tex) / [英文第 3 卷 · §23 · 第 2 题 · 原书 PDF 第 85 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s23-problems.tex)

用不确定度关系式（16.7）$\delta x\,\delta p\geqslant\hbar/2$，求一维线性谐振子能量可能值的下限。

## 解答

### 解题思路

把平均能量拆成由波包中心贡献的部分和由方差贡献的部分。不确定度关系为两个方差的乘积设下下限，由此可求动能和势能两项所能达到的最小和。

### 推导

设振子的质量为 $m$，角频率为 $\omega$，$\bar x$ 和 $\bar p$ 分别为位置和动量的期望值。将 $\langle x^2\rangle=\bar x^2+(\delta x)^2$ 和 $\langle p^2\rangle=\bar p^2+(\delta p)^2$ 代入平均能量，得到

$$
\langle H\rangle
=\frac{\bar p^2}{2m}+\frac{m\omega^2\bar x^2}{2}
+\frac{(\delta p)^2}{2m}+\frac{m\omega^2(\delta x)^2}{2}.
$$

前两项非负。令 $z=(\delta p)^2$，由不确定度关系有 $(\delta x)^2\geqslant\hbar^2/(4z)$，所以

$$
\langle H\rangle
\geqslant\frac{z}{2m}+\frac{m\omega^2\hbar^2}{8z}
\geqslant 2\sqrt{\frac{z}{2m}\frac{m\omega^2\hbar^2}{8z}}
=\frac12\hbar\omega.
$$

第二个不等号来自算术平均与几何平均的关系。取等号要求两项相等，并同时有 $\bar x=\bar p=0$、$\delta x\,\delta p=\hbar/2$。因此取等时的方差应为

$$
(\delta p)^2=\frac{m\hbar\omega}{2},
\qquad
(\delta x)^2=\frac{\hbar}{2m\omega}.
$$

对于能量本征态，$\langle H\rangle$ 就等于相应的能量本征值，故所有可能的能量都满足 $E\geqslant\hbar\omega/2$。归一化高斯波函数 $\psi_0(x)=(m\omega/(\pi\hbar))^{1/4}e^{-m\omega x^2/(2\hbar)}$ 满足上述取等条件。直接代入哈密顿量可得 $\hat H\psi_0=(\hbar\omega/2)\psi_0$，所以英文材料末式中的严格大于号应改为大于等于号，且最低能量为

$$
\boxed{E_{\min}=\frac12\hbar\omega}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since $\overline{x}^{2}=\overline{x}^{2}+(\delta x)^{2},\overline{p}^{2}=\overline{p}^{2}+(\delta p)^{2},(16.7)$ gives for the mean value of the energy of the oscillator

$$
\begin{array}{r l} \overline {{E}} = & \frac {1}{2} m \omega^ {2} \overline {{x ^ {2}}} + \frac {1}{2} \overline {{p ^ {2}}} / m \geqslant \frac {1}{2} m \omega^ {2} (\delta x) ^ {2} + \frac {1}{2} (\delta p) ^ {2} / m \\ & \geqslant m \omega^ {2} \hbar^ {2} / 8 (\delta p) ^ {2} + (\delta p) ^ {2} / 2 m. \end{array}
$$

On determining the minimum value of this expression (regarded as a function of $\delta p$ ), we find the lower limit of the mean values of the energy, and therefore that of all possible values:

$$
E > \frac {1}{2} \hbar \omega .
$$

[Source: Quantum Mechanics, §23, Problem 2, English PDF p. 85.]

---
