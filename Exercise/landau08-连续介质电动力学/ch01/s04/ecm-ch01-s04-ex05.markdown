## 题面

> [中文第 8 卷 · §4 · 第 5 题 · 原书 PDF 第 52 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex) / [英文第 8 卷 · §4 · 第 5 题 · 原书 PDF 第 41 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex)

一个未带电的导体旋转椭球置于均匀外电场中，椭球的对称轴与外场平行。分别求长旋转椭球和扁旋转椭球外部的电势。采用高斯单位制。

## 解答

### 解题思路

均匀外场的电势与沿场方向的笛卡儿坐标成正比。用同一个坐标乘以只依赖共焦椭球坐标 $\xi$ 的函数构造感应电势，再用导体表面等势和远处恢复均匀场的条件确定该函数。

### 建立椭球外部电势的积分公式

设椭球的半轴为 $a_1,a_2,a_3$，外场 $\mathcal E\hat{\mathbf e}_i$ 沿第 $i$ 条主轴。定义外部的共焦坐标 $\xi$ 为
$$
\sum_{j=1}^3\frac{x_j^2}{a_j^2+\xi}=1,\qquad \xi\ge0.
$$
椭球表面对应 $\xi=0$。电势取为 $\varphi=-\mathcal E x_i+\mathcal E x_i f(\xi)$，并令表面电势为零。于是所需的边界条件为 $f(0)=1$、$f(\infty)=0$。

为求 $f$，记 $A_j=a_j^2+\xi$、$S=\sum_j x_j^2/A_j^2$。对坐标定义式隐式求导，得到
$$
\partial_j\xi=\frac{2x_j}{A_jS},\qquad
|\nabla\xi|^2=\frac4S,\qquad
\nabla^2\xi=\frac2S\sum_j\frac1{A_j}.
$$
其中最后一式可由对定义式再取拉普拉斯算符得到，含 $\sum_j x_j^2/A_j^3$ 的两项相消。将这些关系代入
$$
\nabla^2(x_i f)
=x_i f''|\nabla\xi|^2+x_i f'\nabla^2\xi
+2f'\partial_i\xi=0
$$
可得
$$
f''+\left(\frac1{A_i}+\frac12\sum_j\frac1{A_j}\right)f'=0.
$$
积分并施加两个边界条件，得到
$$
\boxed{\varphi=-\mathcal E x_i
\left(1-\frac{I_i(\xi)}{I_i(0)}\right),\qquad
I_i(\xi)=\int_\xi^\infty
\frac{\mathrm ds}{(s+a_i^2)\sqrt{(s+a_1^2)(s+a_2^2)(s+a_3^2)}}.}
$$
感应电势对 $x_i$ 为奇函数，表面感应电荷在反射对应点异号，符合导体未带电的条件。又因为 $I_i(\xi)=O(\xi^{-3/2})$，远处的感应电势按距离的平方反比衰减。

### 长旋转椭球

取 $a>b=c$，对称轴及外场沿 $x$ 轴。令 $\rho=\sqrt{y^2+z^2}$，则
$$
\frac{x^2}{a^2+\xi}+\frac{\rho^2}{b^2+\xi}=1.
$$
记 $d=\sqrt{a^2-b^2}$、$u(\xi)=d/\sqrt{\xi+a^2}$。在 $I_x$ 中令 $t=d/\sqrt{s+a^2}$，有
$$
I_x(\xi)=
\int_\xi^\infty\frac{\mathrm ds}{(s+a^2)^{3/2}(s+b^2)}
=\frac2{d^3}\int_0^{u(\xi)}\frac{t^2}{1-t^2}\,\mathrm dt
=\frac2{d^3}\bigl(\operatorname{artanh}u(\xi)-u(\xi)\bigr).
$$
由此得到
$$
\boxed{\varphi=-\mathcal E x
\left(1-\frac{\operatorname{artanh}u(\xi)-u(\xi)}
{\operatorname{artanh}u(0)-u(0)}\right),
\qquad u(0)=\sqrt{1-\frac{b^2}{a^2}}.}
$$

### 扁旋转椭球

取 $a=b>c$，对称轴及外场沿 $z$ 轴。令 $\rho=\sqrt{x^2+y^2}$，则
$$
\frac{\rho^2}{a^2+\xi}+\frac{z^2}{c^2+\xi}=1.
$$
记 $d=\sqrt{a^2-c^2}$、$v(\xi)=d/\sqrt{\xi+c^2}$。在 $I_z$ 中令 $t=d/\sqrt{s+c^2}$，得
$$
I_z(\xi)=
\int_\xi^\infty\frac{\mathrm ds}{(s+a^2)(s+c^2)^{3/2}}
=\frac2{d^3}\int_0^{v(\xi)}\frac{t^2}{1+t^2}\,\mathrm dt
=\frac2{d^3}\bigl(v(\xi)-\arctan v(\xi)\bigr).
$$
于是
$$
\boxed{\varphi=-\mathcal E z
\left(1-\frac{v(\xi)-\arctan v(\xi)}
{v(0)-\arctan v(0)}\right),
\qquad v(0)=\sqrt{\frac{a^2}{c^2}-1}.}
$$
在半轴都趋于同一半径 $R$ 的极限下，$\operatorname{artanh}u-u\sim u^3/3$、$v-\arctan v\sim v^3/3$。两式的积分比值都趋于 $R^3/r^3$，其中 $r$ 为到球心的距离，因而恢复中性导体球的外部电势。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For a prolate spheroid $(a > b = c$ , with the field $\mathfrak{E}$ in the $x$ -direction) we find, on calculating the integral in formula (4.24),

$$
\phi = - \mathfrak {E} x \left\{1 - \frac {\tanh ^ {- 1} \sqrt {[ (a ^ {2} - b ^ {2}) / (\xi + a ^ {2}) ]} - \sqrt {[ (a ^ {2} - b ^ {2}) / (\xi + a ^ {2}) ]}}{\tanh ^ {- 1} \sqrt {(1 - b ^ {2} / a ^ {2})} - \sqrt {(1 - b ^ {2} / a ^ {2})}} \right\}.
$$

The coordinate $\xi$ is related to $x$ and $\rho = \sqrt{(y^2 + z^2)}$ by

$$
\frac {\rho^ {2}}{b ^ {2} + \xi} + \frac {x ^ {2}}{a ^ {2} + \xi} = 1,
$$

with $0 \leqslant \xi \leqslant \infty$ in the space outside the ellipsoid.

For an oblate spheroid $(a = b > c)$ the field $\mathfrak{E}$ is along the $z$ -axis. We must therefore replace $s + a^2$ by $s + c^2$ and put $\phi_0 = -\mathfrak{E}z$ in the integrals in (4.24). Then

$$
\phi = - \mathfrak {E} z \bigg \{1 - \frac {\sqrt {[ (a ^ {2} - c ^ {2}) / (\xi + c ^ {2}) ] - \tan^ {- 1} \sqrt {[ (a ^ {2} - c ^ {2}) / (\xi + c ^ {2}) ]}}}{\sqrt {(a ^ {2} / c ^ {2} - 1) - \tan^ {- 1} \sqrt {(a ^ {2} / c ^ {2} - 1)}}} \bigg \}.
$$

where the coordinate $\xi$ is related to z and $\rho = \sqrt{(x^{2} + y^{2})}$ by

$$
\frac {\rho^ {2}}{a ^ {2} + \xi} + \frac {z ^ {2}}{c ^ {2} + \xi} = 1.
$$

---
