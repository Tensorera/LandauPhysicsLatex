## 题面

> [中文第 10 卷 · §40 · 第 1 题 · 原书 PDF 第 166 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch03-ex-s40-problems.tex) / [英文第 10 卷 · §40 · 第 1 题 · 原书 PDF 第 175 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch03-ex-s40-problems.tex)

求温度 $T=0$ 的简并等离体在准经典波数范围 $\hbar k\ll p_{\mathrm F}$ 内的电子振荡谱。这里 $k$ 为波数，$p_{\mathrm F}$ 为电子的费米动量。

## 解答

### 解题思路

纵向电子振荡是没有外加电场时的自洽解，因此从纵向电容率为零出发。把频率写成 $\omega=kv_{\mathrm F}x$ 后，小波数解可用 $1/x$ 展开，大波数解则由 $x$ 接近 $1$ 时的对数发散决定。

### 确定谱支

设电子质量为 $m$，电子电荷为 $-e$，电子数密度为 $N_{\mathrm e}$。采用高斯单位制，定义 $v_{\mathrm F}=p_{\mathrm F}/m$ 和 $\Omega_{\mathrm e}^{2}=4\pi e^{2}N_{\mathrm e}/m$。在电子振荡的频率尺度上取离子背景静止。对正频率、相速高于 $v_{\mathrm F}$ 的纵向扰动，式（40.17）给出

$$
\varepsilon_1(\omega,k)
=1-\frac{3\Omega_{\mathrm e}^{2}}{k^{2}v_{\mathrm F}^{2}}
\left[\frac{x}{2}\ln\frac{x+1}{x-1}-1\right],
\qquad x=\frac{\omega}{kv_{\mathrm F}}>1.
$$

方括号来自费米面上的角积分 $\frac12\int_{-1}^{1}\mu\,d\mu/(x-\mu)$，其中 $\mu$ 为电子速度方向与波矢夹角的余弦。令 $\varepsilon_1=0$，得到整个正频率谱支的隐式方程

$$
\frac{x}{2}\ln\frac{x+1}{x-1}-1
=\frac{k^{2}v_{\mathrm F}^{2}}{3\Omega_{\mathrm e}^{2}}.
$$

左边在 $x>1$ 时可写为 $\sum_{n=1}^{\infty}x^{-2n}/(2n+1)$，因而随 $x$ 严格递减。它在 $x\to1^+$ 时趋于无穷，在 $x\to\infty$ 时趋于零。所以每个 $k>0$ 都有唯一的 $x>1$ 解，且 $k$ 越大，$x$ 越接近 $1$。

### 小波数极限

当 $kv_{\mathrm F}\ll\Omega_{\mathrm e}$ 时，方程右边很小，故 $x\gg1$。展开到足以求出首个色散修正的阶次，

$$
\frac{x}{2}\ln\frac{x+1}{x-1}-1
=\frac{1}{3x^2}+\frac{1}{5x^4}+O(x^{-6}).
$$

代回 $\varepsilon_1=0$ 得

$$
1=\frac{\Omega_{\mathrm e}^{2}}{\omega^2}
\left[1+\frac35\frac{k^2v_{\mathrm F}^2}{\omega^2}
+O\!\left(\frac{k^4v_{\mathrm F}^4}{\omega^4}\right)\right].
$$

修正项内可用零阶值 $\omega=\Omega_{\mathrm e}$。于是 $\omega^2=\Omega_{\mathrm e}^2+\frac35 k^2v_{\mathrm F}^2+O(k^4v_{\mathrm F}^4/\Omega_{\mathrm e}^2)$，取正平方根得到

$$
\omega=\Omega_{\mathrm e}
\left[1+\frac{3}{10}\left(\frac{kv_{\mathrm F}}{\Omega_{\mathrm e}}\right)^2
+O\!\left(\frac{k^4v_{\mathrm F}^4}{\Omega_{\mathrm e}^4}\right)\right].
$$

这一段是长波电子等离体振荡。要把 $k=0$ 的频率也视为准经典量，须有 $\hbar\Omega_{\mathrm e}\ll\varepsilon_{\mathrm F}$，其中 $\varepsilon_{\mathrm F}=p_{\mathrm F}^2/(2m)$。这也与本节所用理想简并等离体的条件相合。

### 大波数极限与朗道阻尼

当 $kv_{\mathrm F}\gg\Omega_{\mathrm e}$ 且仍有 $\hbar k\ll p_{\mathrm F}$ 时，令 $x=1+\delta$，则 $\delta\ll1$。色散方程化为

$$
\frac{1+\delta}{2}\ln\frac{2+\delta}{\delta}
=1+\frac{k^2v_{\mathrm F}^2}{3\Omega_{\mathrm e}^2}.
$$

左边的主项为 $\frac12\ln(2/\delta)$，被略去的项为 $O(\delta\ln(1/\delta))$。解得

$$
\omega\simeq kv_{\mathrm F}
\left[1+2\exp\!\left(-2-\frac{2k^2v_{\mathrm F}^2}{3\Omega_{\mathrm e}^2}\right)\right].
$$

图 12 示意的谱支从 $\omega=\Omega_{\mathrm e}$ 出发，在大波数端从上方趋近直线 $\omega=kv_{\mathrm F}$，这一段类似于不带电费米气体的零声。准经典方程的全支都满足 $\omega/k>v_{\mathrm F}$，而 $T=0$ 时有占据的电子速度沿波矢的分量至多为 $v_{\mathrm F}$，故没有满足 $\omega=\boldsymbol k\cdot\boldsymbol v$ 的共振电子，朗道阻尼严格为零。指数小的频率间隙和这一阻尼结论均针对所用的无反冲准经典电容率。若要分辨有限 $\hbar$ 时的连续谱边缘，当间隙 $\omega-kv_{\mathrm F}$ 与反冲频率 $\hbar k^2/(2m)$ 相当时，就须保留反冲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The function $\omega(k)$ is given by $\epsilon_{1}(\omega, k) = 0$ , with $\epsilon_{1}$ from (40.17). For small $k$ ( $k_{V_F} \ll \Omega_\epsilon$ ), it is found that $k_{V}/\omega \leqslant 1$ ; expanding $\epsilon_{1}(\omega, k)$ in powers of this ratio, we find

$$
\omega = \Omega_ {e} \left[ 1 + \frac {3}{1 0} \left(\frac {\hbar \iota_ {F}}{\Omega_ {e}}\right) ^ {2} \right]\tag{1}
$$

(A. A. Vlasov 1938).† This part of the spectrum corresponds to ordinary plasma oscillations; cf. (32,5). For large $k$ ( $k\varepsilon_F \gg \Omega_c$ , but still $h k \ll p_F$ ), we find that $\omega = k\nu_F$ . Solving the equation $\epsilon_f = 0$ by successive approximation, we find

$$
\omega = k v _ {F} [ 1 + 2 \exp (- 2 k ^ {2} v _ {F} ^ {2} / 3 \Omega_ {e} ^ {2} - 2) ]\tag{2}
$$

The condition $\hbar\Omega_{*}\ll\epsilon_{F}$ for the frequency $\Omega_{*}$ to be quasi-classical in a degenerate plasma is the same as the condition (40.4) for an ideal plasma.

<!-- Source PDF p. 176 -->

<!-- Source figure: PDF p. 176, v10_0161_0320, block 292, bbox [270, 54, 675, 235] -->
FIG. 12.

(I. I, Gol'dman, 1947). This part of the spectrum is analogous to zero sound in an uncharged Fermi gas; cf. SP 2 (4.16).

Figure 12 shows diagrammatically the form of the spectrum. We have everywhere $\omega / k > v_{F}$ : since $T = 0$ , there are no particles with $v > v_{F}$ , and the Landau damping is exactly zero.

---
