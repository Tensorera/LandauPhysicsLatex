## 题面

> [中文第 3 卷 · §51 · 第 2 题 · 原书 PDF 第 188 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s51-problems.tex) / [英文第 3 卷 · §51 · 第 2 题 · 原书 PDF 第 204 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s51-problems.tex)

与第 1 题相同，只求跃迁矩阵元的准经典指数因子。势能改为库仑势 $U(r)=\alpha/r$，两态的轨道角动量均为 $l=0$。按排斥库仑场中的散射态计算，即取 $\alpha>0$，两态能量均为正。

## 解答

### 解题思路

$l=0$ 时约化径向方程没有离心势，库仑奇点 $r=0$ 是两态共同的禁区端点。分别算出从该点到各自转向点的作用量，再取差。

### 从库仑奇点积分至转向点

设 $0<E_1<E_2$。用约化径向波函数 $u(r)=r\psi(r)$，径向动量在禁区内的模为 $\sqrt{2m(\alpha/r-E)}$。能量为 $E$ 的转向点在 $r_t=\alpha/E$。所需作用量为
$$
\mathcal A(E)=\int_0^{\alpha/E}\sqrt{2m\left(\frac{\alpha}{r}-E\right)}\,\mathrm dr.
$$
虽然动量在原点发散，但被积式只按 $r^{-1/2}$ 发散，积分收敛。令 $r=(\alpha/E)\sin^2\theta$，则
$$
\begin{aligned}
\mathcal A(E)
&=\frac{2\alpha\sqrt{2mE}}{E}\int_0^{\pi/2}\cos^2\theta\,\mathrm d\theta\\
&=\frac{\pi\alpha}{v},\qquad v=\sqrt{\frac{2E}{m}}.
\end{aligned}
$$
$v$ 是 $r\to\infty$ 时的粒子速度。按准经典矩阵元公式，用较低能态的作用量减去较高能态的作用量，可得
$$
\boxed{
|f_{12}|\sim
\exp\left[\frac{\pi\alpha}{\hbar}
\left(\frac{1}{v_2}-\frac{1}{v_1}\right)\right]
}.
$$
因为 $v_2>v_1$，指数为负。这里求的是矩阵元的模，若求其模平方的指数，须将指数乘以 $2$。吸引库仑势没有这里使用的径向禁区。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The only singular point of the function $U(r)$ is $r = 0$ . The corresponding integral has been calculated in §50, Problem 2. As a result we have by formula (51.8)

$$
f _ {1 2} \sim \exp \left[ \frac {\pi \alpha}{\hbar} \left(\frac {1}{v _ {2}} - \frac {1}{v _ {1}}\right) \right].
$$

[Source: Quantum Mechanics, §51, Problem 2, English PDF p. 204.]

---
