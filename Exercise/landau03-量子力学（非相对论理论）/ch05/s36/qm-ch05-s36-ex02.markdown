## 题面

> [中文第 3 卷 · §36 · 第 2 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch05-ex-s36-problems.tex) / [英文第 3 卷 · §36 · 第 2 题 · 原书 PDF 第 141 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch05-ex-s36-problems.tex)

求氢原子处于基态时，电子和原子核共同产生的平均静电势。采用原子单位。

## 解答

### 解题思路

电子的平均电荷密度由基态概率密度乘以电子电荷得到。它具有球对称性，令 $u=r\varphi_e$ 可以把电子云的泊松方程化为两次直接积分，最后叠加点核的电势。

### 求电子云的电势

在原子单位下，电子云的平均电荷密度为

$$
\rho_e(r)=-|\psi_{100}(\mathbf r)|^2=-\frac{1}{\pi}e^{-2r}.
$$

设 $\varphi_e(r)$ 为电子云产生的电势。球对称泊松方程给出

$$
\frac{1}{r}\frac{d^2}{dr^2}(r\varphi_e)
=-4\pi\rho_e(r)=4e^{-2r}.
$$

这里指数函数来自基态概率密度，英文材料中的 $4r^{-2r}$ 应为 $4e^{-2r}$。令 $u=r\varphi_e$，则 $u''=4re^{-2r}$，积分得到

$$
u(r)=(r+1)e^{-2r}+C_1r+C_2.
$$

取无穷远电势为零，由 $\varphi_e=u/r$ 得 $C_1=0$。电子电荷密度在原点有限，电子云的电势也应有限，因此 $u(0)=0$，给出 $C_2=-1$。于是

$$
\varphi_e(r)=\frac{(r+1)e^{-2r}-1}{r}.
$$

### 叠加核电势并考察极限

位于原点的原子核带单位正电荷，故总平均静电势为

$$
\varphi(r)=\frac{1}{r}+\varphi_e(r)
=\left(\frac{1}{r}+1\right)e^{-2r}.
$$

当 $r\ll1$ 时，$\varphi(r)=1/r-1+O(r^2)$，主导项来自原子核，电子云在原点的电势为 $-1$。当 $r\gg1$ 时，电子云的 $-1/r$ 项与核电势抵消，剩下 $\varphi(r)\sim e^{-2r}$，体现了电子对核电荷的屏蔽。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The mean potential $\phi_{r}$ created by an "electron cloud" at an arbitrary point $r$ is most simply found as the spherically symmetric solution of Poisson's equation with charge density $\rho = -|\psi|^2$ :

$$
\frac {1}{r} \frac {\mathrm{d} ^ {2}}{\mathrm{d} r ^ {2}} (r \phi_ {r}) = 4 r ^ {- 2 r}
$$

Integrating this equation, and choosing the constants so that $\phi_{\varepsilon}(0)$ is finite and $\phi_{\varepsilon}(\infty)=0$ , and adding the potential of the field of the nucleus, we obtain

$$
\phi = \frac {1}{r} + \phi_ {e} (r) = \left(\frac {1}{r} + 1\right) e ^ {- 2 r}.
$$

For $r \ll 1$ we have $\phi \approx 1 / r$ (the field of the nucleus), and for $r \gg 1$ the potential $\phi \approx e^{-2r}$ (the nucleus is screened by the electron).

[Source: Quantum Mechanics, §36, Problem 2, English PDF p. 141.]

---
