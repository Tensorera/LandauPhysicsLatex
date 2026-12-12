## 题面

> [中文第 3 卷 · §52 · 第 2 题 · 原书 PDF 第 192 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s52-problems.tex) / [英文第 3 卷 · §52 · 第 2 题 · 原书 PDF 第 208 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s52-problems.tex)

粒子能量高于势垒顶，并满足微扰论的适用条件。求反射系数。

## 解答

### 解题思路

自由入射波的动量为 $p$，弹性反射波的动量为 $-p$。一阶微扰振幅因此只取决于势能在动量转移 $2p$ 处的傅里叶分量。

### 求一阶反射振幅

设势垒 $U(x)$ 局域在宽度约为 $a$ 的区域，两端势能取零。令 $p=\sqrt{2mE}$、$k=p/\hbar$，入射波取 $e^{ikx}$。薛定谔方程为
$$
(\partial_x^2+k^2)\psi(x)=\frac{2m}{\hbar^2}U(x)\psi(x).
$$
算符 $\partial_x^2+k^2$ 的出射格林函数是 $G(x-x')=e^{ik|x-x'|}/(2ik)$。它在 $x=x'$ 处的一阶导数跳变为 $1$。在积分方程的右端用入射波代替 $\psi(x')$，得到一阶散射波
$$
\psi_{\mathrm{sc}}^{(1)}(x)
=\frac{2m}{\hbar^2}\int_{-\infty}^{\infty}
\frac{e^{ik|x-x'|}}{2ik}\,U(x')e^{ikx'}\,\mathrm dx'.
$$
在势垒左侧远处，$|x-x'|=x'-x$，可提出反射波因子 $e^{-ikx}$。其系数为
$$
r^{(1)}=-\frac{im}{\hbar p}
\int_{-\infty}^{\infty}U(x')e^{2ipx'/\hbar}\,\mathrm dx'.
$$
入射波和反射波的速度大小相同，反射流与入射流之比即振幅的模平方。因此最低非零阶为
$$
\boxed{
R=\frac{m^2}{\hbar^2p^2}
\left|\int_{-\infty}^{\infty}U(x)e^{2ipx/\hbar}\,\mathrm dx\right|^2
}.
$$

### 说明微扰适用范围

若 $U_{\mathrm{typ}}$ 为势垒的典型高度，$v=p/m$，本题给出的微扰条件是 $U_{\mathrm{typ}}a/(\hbar v)\ll1$。在 $pa/\hbar\lesssim1$ 时，指数因子在势垒宽度上没有快速振荡，通常无需估计由快速振荡抵消造成的指数小量。若 $pa/\hbar\gg1$，光滑势垒的傅里叶分量可能已经指数小，需要进一步比较高阶贡献，才能判断一阶式能否给出实际的反射系数。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Formula (43.1) is used, the initial and final wave functions being plane waves propagated in opposite directions and normalized respectively by unit current density and the delta function of momentum divided by $2\pi h$ , with $\mathrm{d}v = \mathrm{d}p' / 2\pi h$ and $p'$ the momentum after reflection. Carrying out the integration with respect to $p'$ (taking account of the delta function), we obtain

$$
R = \frac {m ^ {2}}{\hbar^ {2} p ^ {2}} \bigg | \int_ {- \infty} ^ {\infty} U (x) e ^ {2 i p x / \hbar} d x \bigg | ^ {2}.\tag{1}
$$

This formula is valid if the conditions for perturbation theory to be applicable are satisfied: $Ua / hv \leqslant 1$ , where $a$ is the width of the barrier (see the third footnote to §45), and also $pa / h \leqslant 1$ . The latter condition ensures that the function $R(p)$ is not exponential; otherwise the question of the validity of formula (1) would require further investigation.

Original footnotes

† When $E_{n} = 0$ , the function im $S(E_{n})$ has a cusp from which it increases for both positive and negative $E_{n}$ (the negative values corresponding to the capture of the neutron by the nucleus).

[Source: Quantum Mechanics, §52, Problem 2, English PDF pp. 208–209.]

---
