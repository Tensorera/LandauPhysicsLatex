## 题面

> [中文第 3 卷 · §41 · 第 1 题 · 原书 PDF 第 150 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s41-problems.tex) / [英文第 3 卷 · §41 · 第 1 题 · 原书 PDF 第 163 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s41-problems.tex)

一个带电谐振子起初处于基态。突然加上一个均匀电场，求振子跃迁到各激发态的概率。

## 解答

### 解题思路

均匀电场给振子一个恒力，把势阱的中心平移。场刚加上时，波函数仍是原势阱的基态，因此所求概率由它在平移后各定态上的投影给出。

### 突然加场后的定态

设振子的质量为 $m$，角频率为 $\omega$，电场沿振动方向施加的力为 $F$。配方得

$$
U(x)=\frac12m\omega^2x^2-Fx
=\frac12m\omega^2(x-x_0)^2-\frac{F^2}{2m\omega^2},
\qquad x_0=\frac{F}{m\omega^2}.
$$

记原振子的归一化定态为 $\psi_k(x)$。加场后的第 $k$ 个定态为 $\psi_k(x-x_0)$，而加场瞬间的波函数为 $\psi_0(x)$。因此加场后测得第 $k$ 个能级的概率为 $w_{k0}=|c_k|^2$，其中

$$
c_k=\int_{-\infty}^{\infty}\psi_k^*(x-x_0)\psi_0(x)\,\mathrm{d}x.
$$

### 计算重叠积分

设 $\ell=\sqrt{\hbar/(m\omega)}$、$\xi=x/\ell$、$\xi_0=x_0/\ell$。采用实的振子波函数

$$
\psi_k(x)=\frac{H_k(\xi)e^{-\xi^2/2}}
{\sqrt{\ell\,2^k k!\sqrt{\pi}}}.
$$

由厄米多项式的 Rodrigues 公式 $H_k(y)=(-1)^k e^{y^2}\mathrm{d}^k(e^{-y^2})/\mathrm{d}y^k$，代入 $y=\xi-\xi_0$ 并合并指数，得到

$$
c_k=\frac{(-1)^k e^{-\xi_0^2/2}}{\sqrt{2^k\pi k!}}
\int_{-\infty}^{\infty}e^{-\xi\xi_0}
\frac{\mathrm{d}^k}{\mathrm{d}\xi^k}
 e^{-\xi^2+2\xi\xi_0}\,\mathrm{d}\xi.
$$

积分外的高斯因子含常数 $\xi_0^2$，因为 $\xi$ 是积分变量。分部积分 $k$ 次，边界项都因高斯衰减而消失。每次把导数移到 $e^{-\xi\xi_0}$ 上，连同分部积分的负号给出一个 $\xi_0$，于是积分化为

$$
\xi_0^k\int_{-\infty}^{\infty} e^{-\xi^2+\xi\xi_0}\,\mathrm{d}\xi
=\xi_0^k\sqrt{\pi}\,e^{\xi_0^2/4}.
$$

因此

$$
c_k=\frac{(-\xi_0/\sqrt{2})^k}{\sqrt{k!}}e^{-\xi_0^2/4},
\qquad
\boxed{w_{k0}=e^{-\bar k}\frac{\bar k^k}{k!}},
\qquad
\bar k=\frac{\xi_0^2}{2}=\frac{F^2}{2m\hbar\omega^3}.
$$

### 总激发概率与场强极限

$k$ 服从平均值为 $\bar k$ 的泊松分布。留在新基态的概率为 $w_{00}=e^{-\bar k}$，激发到任一 $k\ge1$ 能级的总概率为 $1-e^{-\bar k}$。弱场下 $\bar k\ll1$，激发主要集中在第一激发态，$w_{10}\simeq\bar k$，更高能级的概率含有 $\bar k$ 的更高次幂。强场下 $\bar k\gg1$，留在基态的概率指数减小，总激发概率趋于 $1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The potential energy of the oscillator in the uniform field (which exerts a force F on it) is

$$
\begin{array}{r l} {U (x) = \frac {1}{2} m \omega^ {2} x ^ {2} - F x} & \\ {= \frac {1}{2} m \omega^ {2} (x - x _ {0}) ^ {2} + \mathrm{constant}} & \end{array}
$$

(where $x_0 = F m\omega^2$ ), i.e. has still the pure oscillator form but with the equilibrium position shifted. Hence the wave functions of the stationary states of the perturbed oscillator are $\psi_h(x - x_0)$ , where $\psi_h(x)$ are the oscillator functions (23.12); the initial wave function is $\psi_0(x)$ (23.13). Using these functions and the expression (23.11) for the Hermite polynomials, we find

$$
\int_ {- \infty} ^ {\infty} \psi_ {0} ^ {(0)} \psi_ {k}   \mathrm{d} x = \frac {(- 1) ^ {k}}{(2 ^ {k} \pi k !)} e ^ {- i s t} \int_ {- \infty} ^ {\infty} e ^ {- \xi i s} \frac {\mathrm{d} ^ {k}}{\mathrm{d} _ {5} ^ {\xi k}} e ^ {- \xi t - 2 i s t} \mathrm{d} _ {5} ^ {\xi},
$$

with the notation $\xi_0 = x_0\sqrt{(m\omega h)}$ . On integrating $h$ times by parts, the integral on the right becomes

$$
\xi_ {0} ^ {k} \int_ {- \infty} ^ {\infty} e ^ {- \xi + \xi \xi_ {0}} d \xi = \xi_ {0} ^ {k} \chi \pi e ^ {\xi_ {0} x, 4},
$$

Thus the transition probability (41.6) is

$$
w _ {0 k} = \frac {\bar {k} ^ {k}}{k !} e ^ {- \bar {k}}, \bar {k} = \frac {1}{2} \xi_ {0} ^ {2} = F ^ {2} / 2 m \hbar \omega^ {3}.
$$

As a function of the number k it represents a Poisson distribution for which the mean value of k is k.

Perturbation theory is applicable when $F$ is small, so that $\bar{k} \ll 1$ . Then the excitation probabilities are small, and decrease rapidly with increasing $k$ . The largest is $w_{10} \approx \bar{k}$ .

In the opposite case of large $F(k \gg 1)$ , excitation of the oscillator occurs with very high probability: the probability that the oscillator will remain in the normal state is $w_{00} = e^{-k}$ .

[Source: Quantum Mechanics, §41, Problem 1, English PDF p. 163.]

---
