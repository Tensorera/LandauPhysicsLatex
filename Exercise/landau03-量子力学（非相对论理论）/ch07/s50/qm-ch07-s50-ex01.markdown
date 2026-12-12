## 题面

> [中文第 3 卷 · §50 · 第 1 题 · 原书 PDF 第 181 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s50-problems.tex) / [英文第 3 卷 · §50 · 第 1 题 · 原书 PDF 第 196 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s50-problems.tex)

求图 14 所示势垒的透射系数。势能在 $x<0$ 时为 $U(x)=0$，在 $x>0$ 时为 $U(x)=U_0-Fx$，其中 $F>0$。只需求出指数因子。

![原书图 14](<../../../../ConvertedLatex(CN)/03Quantum Mechanics/images/p0181-0403.jpg>)

## 解答

### 解题思路

先用 $U(x)=E$ 找到斜坡上的经典回点，再计算从势能台阶到回点的禁区作用量。波振幅的衰减指数在求透射概率时要乘以 $2$。

### 三角势垒的贯穿指数

设质量为 $m$ 的粒子从左侧入射，能量处于 $0<E<U_0$。禁区从台阶 $x=0$ 延伸到回点 $x_t=(U_0-E)/F$。准经典透射系数的指数因子为

$$
D\sim\exp\left(
-\frac{2}{\hbar}\int_0^{x_t}\sqrt{2m(U_0-E-Fx)}\,\mathrm{d}x
\right).
$$

作代换 $y=U_0-E-Fx$，禁区作用量为

$$
\int_0^{x_t}\sqrt{2m(U_0-E-Fx)}\,\mathrm{d}x
=\frac{\sqrt{2m}}{F}\int_0^{U_0-E}\sqrt y\,\mathrm{d}y
=\frac{2\sqrt{2m}}{3F}(U_0-E)^{3/2}.
$$

所以

$$
D\sim\exp\left[-\frac{4\sqrt{2m}}{3\hbar F}(U_0-E)^{3/2}\right].
$$

左端的势能突变需要通过波函数及其导数连续来匹配，该匹配影响透射系数的前因子。当 $E$ 达到 $U_0$ 时，禁区消失，指数趋于零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. A simple calculation gives the result

$$
D \sim \exp \left\{- \frac {4 \sqrt {(2 m)}}{3 \hbar F} (U _ {0} - E) ^ {3 / 2} \right\}.
$$

[Source: Quantum Mechanics, §50, Problem 1, English PDF p. 196.]

---
