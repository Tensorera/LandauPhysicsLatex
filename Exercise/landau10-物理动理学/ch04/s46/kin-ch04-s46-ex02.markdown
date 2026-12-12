## 题面

> [中文第 10 卷 · §46 · 第 2 题 · 原书 PDF 第 190 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch04-ex-s46-problems.tex) / [英文第 10 卷 · §46 · 第 2 题 · 原书 PDF 第 200 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch04-ex-s46-problems.tex)

在准经典散射条件下重做第 1 题。等离体由单电荷离子（$z=1$）和电子组成，处于热平衡，$T_{\mathrm i}=T_{\mathrm e}=T$。求 $\omega\gg\nu_{\mathrm{ei}}$ 时电容率的虚部，保留库仑对数及其中的有限常数。

## 解答

### 解题思路

准经典散射改变的是库仑对数的短距离端，远距离的动态屏蔽和高频电流矩沿用第 1 题的计算。先按式（46.23）修正给定电子速率下的输运截面，再对新的速度对数作热平均。

### 修正输运截面的对数

采用高斯单位制。记 $e$ 为元电荷，$m$ 为电子质量，$a_{\mathrm e}=\sqrt{T/(4\pi e^2N_{\mathrm e})}$ 为电子德拜长度。对典型电子，准经典散射要求 $\eta=e^2/(\hbar v_{\mathrm e})\gg1$，同时弱耦合要求经典近碰撞尺度 $e^2/(mv_{\mathrm e}^2)$ 远小于 $a_{\mathrm e}$。在两种尺度之间，库仑小角散射给出相同的对数系数。远端动态屏蔽给出的常数仍为第 1 题的 $A\simeq-0.69$。

式（46.23）给出的短距离修正，是从玻恩结果的方括号里减去 $\ln(\gamma_{\mathrm E}\eta)$，其中 $\gamma_{\mathrm E}=e^C$，$C$ 是欧拉常数。这个减项可从库仑分波看出。相邻分波相移之差满足 $\tan(\delta_n-\delta_{n-1})=\eta/n$，其中 $n=1,2,\ldots$。输运截面中的分波权重为 $n\sin^2(\delta_n-\delta_{n-1})$。提取共同因子 $\eta^2$ 后，准经典计算中每项为 $n/(n^2+\eta^2)$，玻恩极限中为 $1/n$。在远端屏蔽尺度远大于近碰撞尺度时，两者的差可延伸求和到无穷，得到要减去的量

$$
\sum_{n=1}^{\infty}
\left(\frac1n-\frac{n}{n^2+\eta^2}\right)
=\operatorname{Re}\psi(1+i\eta)+C
\simeq\ln\eta+C.
$$

这里 $\psi$ 为狄伽马函数，最后一步取 $\eta\gg1$。因此

$$
\begin{aligned}
\left\langle\sigma_{\mathrm t}\right\rangle_{\mathrm i}
&\simeq
\frac{4\pi e^4}{m^2v_{\mathrm e}^4}
\left[\ln\frac{2mv_{\mathrm e}a_{\mathrm e}}{\hbar}
+A-\ln\frac{e^C e^2}{\hbar v_{\mathrm e}}\right]\\
&=
\frac{4\pi e^4}{m^2v_{\mathrm e}^4}
\left[\ln\frac{2mv_{\mathrm e}^2a_{\mathrm e}}{e^Ce^2}+A\right].
\end{aligned}
$$

修正只作用于方括号，因此系数仍为 $4\pi e^4/(m^2v_{\mathrm e}^4)$。给出的中英文式（7）均写成 $2\pi$，与这一减法及电容率的最终系数矛盾。英文 OCR 中的 $v_{\mathrm e}^{-2}$ 也使该式失去截面的量纲。

### 热平均与电容率虚部

高频电容率公式仍为

$$
\varepsilon''(\omega)=
\frac{4\pi e^2N_{\mathrm i}N_{\mathrm e}}{3T\omega^3}
\left\langle v_{\mathrm e}^3
\left\langle\sigma_{\mathrm t}\right\rangle_{\mathrm i}\right\rangle_{\mathrm e}.
$$

令 $x=mv_{\mathrm e}^2/(2T)$。提取公共因子 $\langle v_{\mathrm e}^{-1}\rangle_{\mathrm e}=\sqrt{2m/(\pi T)}$ 后，剩余平均以 $e^{-x}\,dx$ 为权重。截面方括号等于 $\ln(4Ta_{\mathrm e}/e^2)-C+A+\ln x$，而 $\int_0^\infty e^{-x}\ln x\,dx=-C$，故平均得到

$$
L_{\mathrm{cl}}=\ln\frac{\alpha_{\mathrm{cl}}Ta_{\mathrm e}}{e^2},
\qquad
\ln\alpha_{\mathrm{cl}}=2\ln2-2C+A,
\qquad
\alpha_{\mathrm{cl}}\simeq0.63.
$$

利用 $N_{\mathrm i}=N_{\mathrm e}$ 和 $\Omega_{\mathrm e}^2=4\pi e^2N_{\mathrm e}/m$，所求结果为

$$
\varepsilon''(\omega)=
\frac{4\sqrt{2\pi}}{3}\,
\frac{e^4N_{\mathrm e}}{m^{1/2}T^{3/2}}\,
\frac{\Omega_{\mathrm e}^2}{\omega^3}L_{\mathrm{cl}}.
$$

对数中的长度比由德拜长度 $a_{\mathrm e}$ 与经典近碰撞尺度 $e^2/T$ 决定，$\hbar$ 已在短距离修正中消去。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From (46.23) the expression for $\sigma_{t}$ in the quasi-classical case is found by subtracting $\log(\gamma e^{2}/kt)$ from the logarithm in (5):

$$
\left(\sigma_ {r}\right) _ {t} = \frac {2 \pi e ^ {4}}{m ^ {2} v _ {e} ^ {2}} \left[ \log \frac {2 m v _ {e} ^ {2} a _ {e}}{\gamma e ^ {2}} + A \right].\tag{7}
$$

For $\epsilon^{\prime}$ . $\lambda e$ get formula (6), with the logarithm $L_{B}$ replaced by

$$
L _ {c l} = \log (\Gamma a _ {e} \alpha_ {c l} / e ^ {2}), \quad \log \alpha_ {c l} = 2 \log 2 - 2 C + A = \log 0. 6 3.\tag{8}
$$

---
