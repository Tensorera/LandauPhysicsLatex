## 题面

> [中文第 3 卷 · §23 · 第 1 题 · 原书 PDF 第 77 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s23-problems.tex) / [英文第 3 卷 · §23 · 第 1 题 · 原书 PDF 第 84 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s23-problems.tex)

求一维线性谐振子在各定态下的动量概率分布。

## 解答

### 解题思路

在动量表象中，动能是 $p^2$ 的乘法项，势能则成为对 $p$ 的二阶微分项。选取适当的动量尺度，就能把定态方程化成熟悉的无量纲谐振子方程。

### 动量表象中的定态方程

设粒子质量为 $m$，振子的角频率为 $\omega$。哈密顿量为 $\hat H=\hat p^2/(2m)+m\omega^2\hat x^2/2$。在动量表象中，$\hat p$ 乘以 $p$，$\hat x=i\hbar\,\mathrm d/\mathrm dp$。记用平面波 $e^{ipx/\hbar}$ 展开所得的系数为 $a_n(p)$，则定态方程为

$$
-\frac{m\omega^2\hbar^2}{2}\frac{\mathrm d^2a_n}{\mathrm dp^2}
+\frac{p^2}{2m}a_n=E_na_n.
$$

取动量尺度 $p_*=\sqrt{m\omega\hbar}$，令 $u=p/p_*$。将方程除以 $\hbar\omega/2$，得到

$$
-\frac{\mathrm d^2a_n}{\mathrm du^2}+u^2a_n
=\frac{2E_n}{\hbar\omega}a_n.
$$

取 $a_n=C_ne^{-u^2/2}f_n(u)$，则

$$
f_n''-2uf_n'+\left(\frac{2E_n}{\hbar\omega}-1\right)f_n=0.
$$

这就是坐标表象中得到的无量纲谐振子方程。代入定态能量 $E_n=(n+\tfrac12)\hbar\omega$，满足平方可积条件的解为 $f_n(u)=H_n(u)$，其中 $H_n$ 是物理学惯例下的厄米多项式，$n=0,1,2,\ldots$。

### 归一化与概率密度

由所选的平面波约定，动量概率为 $|a_n(p)|^2\,\mathrm dp/(2\pi\hbar)$。用 $\mathrm dp=p_*\,\mathrm du$ 以及厄米多项式的归一化积分

$$
\int_{-\infty}^{\infty}e^{-u^2}H_n(u)^2\,\mathrm du
=2^nn!\sqrt{\pi},
$$

可得 $|C_n|^2=2\pi\hbar/(2^nn!\sqrt{\pi}\,p_*)$。因此

$$
\boxed{
|a_n(p)|^2\frac{\mathrm dp}{2\pi\hbar}
=
\frac{\exp\!\left(-\dfrac{p^2}{m\omega\hbar}\right)}
{2^nn!\sqrt{\pi m\omega\hbar}}\,
H_n^2\!\left(\frac{p}{\sqrt{m\omega\hbar}}\right)\mathrm dp
}.
$$

高斯因子的指数为 $-u^2=-p^2/(m\omega\hbar)$，因此无量纲。取 $n=0$ 时 $H_0=1$，得到均值为零、方差为 $m\omega\hbar/2$ 的高斯分布。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Instead of expanding the wave function of the stationary state in terms of the eigenfunctions of momentum, it is simpler in the case of the oscillator to start directly from Schrödinger's equation in the momentum representation. Substituting in (23.1) the coordinate operator $\vec{x} = i\hbar d / dp$ (15.12), we obtain the Hamiltonian in the $p$ representation,

$$
\hat {H} = \frac {1}{2} p ^ {2}, m - \frac {1}{2} m \omega^ {2} \hbar^ {2} d ^ {2} / d p ^ {2}.
$$

The corresponding Schrödinger's equation $\hat{H}a(p) = Ea(p)$ for the wave function $a(p)$ in the momentum representation is

$$
\frac {\mathrm{d} ^ {2} a (p)}{\mathrm{d} p ^ {2}} + \frac {2}{m \omega^ {2} \hbar^ {2}} \left(E - \frac {p ^ {2}}{2 m}\right) a (p) = 0.
$$

This equation is of exactly the same form as (23.6); hence its solutions can be written down

at once by analogy with (23.12). Thus we find the required probability distribution to be

$$
| a _ {n} (p) | ^ {2} \frac {\mathrm{d} p}{2 \pi \hbar} = \frac {1}{2 ^ {n} n ! \sqrt {(\pi m \omega \hbar)}} e ^ {- p ^ {2} / m \omega \hbar} H _ {n} ^ {2} (p / \sqrt {[ m \omega \hbar ]})   \mathrm{d} p.
$$

[Source: Quantum Mechanics, §23, Problem 1, English PDF pp. 84–85.]

---
