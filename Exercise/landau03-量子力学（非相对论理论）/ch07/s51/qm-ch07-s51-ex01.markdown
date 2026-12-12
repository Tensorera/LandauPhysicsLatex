## 题面

> [中文第 3 卷 · §51 · 第 1 题 · 原书 PDF 第 187 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s51-problems.tex) / [英文第 3 卷 · §51 · 第 1 题 · 原书 PDF 第 204 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s51-problems.tex)

在一维指数势 $U(x)=U_0e^{-\alpha x}$ 中，计算两个能量态之间的准经典矩阵元，只求指数因子。取 $U_0>0$、$\alpha>0$，粒子在 $x\to+\infty$ 处自由运动。

## 解答

### 解题思路

指数势的禁区延伸到 $x\to-\infty$，两个能量态各自的禁区作用量都发散。矩阵元的指数取决于这两个作用量的差，因此应先在同一位置截断，再取极限。

### 计算共同截断下的作用量差

设 $0<E_1<E_2$，$f_{12}$ 是算符 $f(x)$ 在这两个态之间的矩阵元。记 $a(E)$ 为转向点，满足 $U(a(E))=E$。本节的准经典矩阵元公式把指数写成两个态延拓至同一禁区端点时的作用量差。振荡波相乘时，相关支的相位是两态作用量之差，延拓至禁区后的衰减量也取这两个作用量之差。沿禁区取正长度，定义
$$
\mathcal A(E;L)=\int_{-L}^{a(E)}\sqrt{2m[U(x)-E]}\,\mathrm dx.
$$
在矩阵元公式适用的条件下，只取指数有
$$
|f_{12}|\sim
\exp\left[-\frac{1}{\hbar}
\lim_{L\to\infty}\bigl(\mathcal A(E_1;L)-\mathcal A(E_2;L)\bigr)\right].
$$
令 $u=U(x)$，$U_L=U_0e^{\alpha L}$。因为 $\mathrm dx=-\mathrm du/(\alpha u)$，
$$
\mathcal A(E;L)
=\frac{\sqrt{2m}}{\alpha}\int_E^{U_L}\frac{\sqrt{u-E}}{u}\,\mathrm du.
$$
再令 $y=\sqrt{u-E}$，被积式化为 $2y^2/(y^2+E)\,\mathrm dy$，所以
$$
\mathcal A(E;L)=\frac{2\sqrt{2m}}{\alpha}
\left[
\sqrt{U_L-E}
-\sqrt E\,\arctan\sqrt{\frac{U_L-E}{E}}
\right].
$$
取差后，两个平方根的差随 $L\to\infty$ 趋于零，两个反正切均趋于 $\pi/2$。以 $v_i=\sqrt{2E_i/m}$ 表示右端自由运动的速度，有
$$
\lim_{L\to\infty}\bigl(\mathcal A(E_1;L)-\mathcal A(E_2;L)\bigr)
=\frac{\pi m}{\alpha}(v_2-v_1).
$$
因此
$$
\boxed{|f_{12}|\sim
\exp\left[-\frac{\pi m}{\alpha\hbar}(v_2-v_1)\right]}.
$$
$\alpha^{-1}$ 是势能变化的长度尺度，$m(v_2-v_1)/\alpha$ 具有作用量量纲。若交换两态的能量次序，衰减指数中应使用速度差的绝对值。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. $U(x)$ becomes infinite only for $x \to -\infty$ . Accordingly, we put $x_0 = -\infty$ in (51.6). We can extend the integration to $+\infty$ .

Each of the integrals diverges at the lower limit. Hence we first calculate them from $-x$ to $\infty$ , and then pass to the limit $x \to \infty$ . We find

$$
f _ {1 2} \sim e ^ {- (\pi m / a N) (v _ {3} - v _ {4})},
$$

where $v_{1} = \sqrt{(2E_{1}/m)}$ , $v_{2} = \sqrt{(2E_{2}/m)}$ are the velocities of the particle at infinity ( $x \to \infty$ ), where the motion is free.

[Source: Quantum Mechanics, §51, Problem 1, English PDF p. 204.]

---
