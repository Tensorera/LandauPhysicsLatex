## 题面

> [中文第 8 卷 · §4 · 第 6 题 · 原书 PDF 第 52 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex) / [英文第 8 卷 · §4 · 第 6 题 · 原书 PDF 第 41 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex)

一个未带电的导体旋转椭球置于均匀外电场中，椭球的对称轴与外场垂直。分别求长旋转椭球和扁旋转椭球外部的电势。采用高斯单位制。

## 解答

### 解题思路

沿用中性导体椭球的共焦坐标解。转动外场后，积分中根号下的半轴乘积仍由椭球形状决定，而根号外的因子 $s+a_i^2$ 要选外场所沿的那条主轴。

### 长旋转椭球

设 $a>b=c$，对称轴沿 $x$ 轴，在垂直于它的平面内选外场沿 $z$ 轴。外部坐标 $\xi\ge0$ 由
$$
\frac{x^2}{a^2+\xi}+\frac{y^2+z^2}{b^2+\xi}=1
$$
确定。电势取 $\varphi=-\mathcal E z(1-I_z(\xi)/I_z(0))$。由上一题的积分公式，
$$
I_z(\xi)=\int_\xi^\infty\frac{\mathrm ds}{(s+b^2)^2\sqrt{s+a^2}}.
$$
记 $d=\sqrt{a^2-b^2}$，先令 $w=\sqrt{s+a^2}$，再令 $t=d/w$。写 $u(\xi)=d/\sqrt{\xi+a^2}$，则
$$
I_z(\xi)=2\int_{\sqrt{\xi+a^2}}^\infty
\frac{\mathrm dw}{(w^2-d^2)^2}
=\frac2{d^3}\int_0^{u(\xi)}\frac{t^2}{(1-t^2)^2}\,\mathrm dt.
$$
因为 $\mathrm d\bigl(t/(1-t^2)-\operatorname{artanh}t\bigr)/\mathrm dt=2t^2/(1-t^2)^2$，所以
$$
I_z(\xi)=\frac{1}{d^2}
\left(\frac{\sqrt{\xi+a^2}}{\xi+b^2}
-\frac1d\operatorname{artanh}u(\xi)\right).
$$
消去积分比值中的 $1/d^2$，得到
$$
\boxed{\varphi=-\mathcal E z\left(
1-\frac{\dfrac{\sqrt{\xi+a^2}}{\xi+b^2}
-\dfrac1d\operatorname{artanh}u(\xi)}
{\dfrac{a}{b^2}-\dfrac1d\operatorname{artanh}(d/a)}
\right).}
$$

### 扁旋转椭球

设 $a=b>c$，对称轴沿 $z$ 轴，选外场沿 $x$ 轴。坐标 $\xi\ge0$ 由
$$
\frac{x^2+y^2}{a^2+\xi}+\frac{z^2}{c^2+\xi}=1
$$
确定。此时 $\varphi=-\mathcal E x(1-I_x(\xi)/I_x(0))$，其中
$$
I_x(\xi)=\int_\xi^\infty\frac{\mathrm ds}{(s+a^2)^2\sqrt{s+c^2}}.
$$
记 $d=\sqrt{a^2-c^2}$，令 $w=\sqrt{s+c^2}$、$t=d/w$，并写 $v(\xi)=d/\sqrt{\xi+c^2}$，则
$$
I_x(\xi)=2\int_{\sqrt{\xi+c^2}}^\infty
\frac{\mathrm dw}{(w^2+d^2)^2}
=\frac2{d^3}\int_0^{v(\xi)}\frac{t^2}{(1+t^2)^2}\,\mathrm dt.
$$
利用 $\mathrm d\bigl(\arctan t-t/(1+t^2)\bigr)/\mathrm dt=2t^2/(1+t^2)^2$，得到
$$
I_x(\xi)=\frac1{d^2}\left(
\frac1d\arctan v(\xi)-\frac{\sqrt{\xi+c^2}}{\xi+a^2}\right).
$$
因此
$$
\boxed{\varphi=-\mathcal E x\left(
1-\frac{\dfrac1d\arctan v(\xi)
-\dfrac{\sqrt{\xi+c^2}}{\xi+a^2}}
{\dfrac1d\arctan(d/c)-\dfrac{c}{a^2}}
\right).}
$$

### 核对电势与根号范围

两式在 $\xi=0$ 都给出零电势，在 $\xi\to\infty$ 都恢复相应的均匀外场电势。英文 OCR 中有几处分数线和根号范围错位。积分结果表明，两式分子中的代数项都是一个平方根除以完整的二次长度因子，量纲为长度的倒数，与同一分子中的反双曲正切项或反正切项一致。扁球分母中的 $-c/a^2$ 来自代数项在 $\xi=0$ 的取值，位于反正切之外。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For a prolate spheroid (with the field along the z-axis)

$$
\phi = - \mathfrak {C} _ {Z} \left\{1 - \frac {\sqrt {(\xi + a ^ {2}) / (\xi + b ^ {2}) - (a ^ {2} - b ^ {2}) ^ {- \frac {1}{2}} \tanh^ {- 1} \sqrt {[ (a ^ {2} - b ^ {2}) / (\xi + a ^ {2}) ]}}}{a / b ^ {2} - (a ^ {2} - b ^ {2}) ^ {- \frac {1}{2}} \tanh^ {- 1} \sqrt {(1 - b ^ {2} / a ^ {2})}} \right\}.
$$

For an oblate spheroid (with the field along the x-axis)

$$
\phi = - \mathfrak {E} x \left\{1 - \frac {(a ^ {2} - c ^ {2}) ^ {- \frac {1}{2}} \tan^ {- 1} \sqrt {[ (a ^ {2} - c ^ {2}) / (\xi + c ^ {2}) ]} - \sqrt {(\xi + c ^ {2}) / (\xi + a ^ {2})}}{(a ^ {2} - c ^ {2}) ^ {- \frac {1}{2}} \tan^ {- 1} \sqrt {(a ^ {2} / c ^ {2} - 1) - c / a ^ {2}}} \right\}.
$$

---
