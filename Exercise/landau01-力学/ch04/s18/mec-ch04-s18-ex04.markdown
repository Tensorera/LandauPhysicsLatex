## 题面

> [中文第 1 卷 · §18 · 第 4 题 · 原书 PDF 第 65 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex) / [英文第 1 卷 · §18 · 第 4 题 · 原书 PDF 第 78 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex)

求从无穷远入射的质点在吸引势场 $U(r)=-\alpha/r^2$ 中坠落到场中心的有效截面，其中 $\alpha>0$。

## 解答

### 解题思路

离心项与吸引势都正比于 $r^{-2}$，因此有效势的符号由一个系数决定。找出该系数变号时的瞄准距离，再用对应的圆盘面积求截面。

### 径向转向点与坠落截面

设质点质量为 $m$，无穷远入射速率为 $v_\infty$，瞄准距离为 $\rho$。能量 $E=mv_\infty^2/2$，角动量大小 $L=m\rho v_\infty$，径向方程为

$$
\frac12m\dot r^2+U_{\mathrm{eff}}(r)=E,
\qquad
U_{\mathrm{eff}}(r)=\frac{L^2/(2m)-\alpha}{r^2}.
$$

若 $L^2/(2m)>\alpha$，有效势随 $r$ 减小而升到 $E$，入射质点在有限半径处折返。若 $L^2/(2m)<\alpha$，径向速度始终非零，质点可以到达 $r=0$。在临界等号处，两项恰好抵消，入射支有 $\dot r=-v_\infty$，也会到达奇点。原解用严格不等式给出坠落区的内部，边界圆的纳入与否对面积没有影响。

临界瞄准距离和坠落截面为

$$
\rho_{\max}^2=\frac{2\alpha}{m v_\infty^2},
\qquad
\sigma=\pi\rho_{\max}^2
=\frac{2\pi\alpha}{m v_\infty^2}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The particles which “fall” to the centre are those for which $2\alpha > m\rho^{2}v_{\infty}^{2}$ (see (14.11)), i.e. for which the impact parameter does not exceed $\rho_{\max} = \sqrt{(2\alpha/mv_{\infty}^{2})}$ . The effective cross-section is therefore $\sigma = \pi\rho_{\max}^{2} = 2\pi\alpha/mv_{\infty}^{2}$ .

[Source: Mechanics, §18, Problem 4, English PDF p. 78.]

---
