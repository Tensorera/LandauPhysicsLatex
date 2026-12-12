## 题面

> [中文第 3 卷 · §36 · 第 1 题 · 原书 PDF 第 129 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch05-ex-s36-problems.tex) / [英文第 3 卷 · §36 · 第 1 题 · 原书 PDF 第 140 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch05-ex-s36-problems.tex)

求氢原子基态中动量的概率分布。本节第 1、2 题采用原子单位。

## 解答

### 解题思路

动量概率密度由基态波函数的傅里叶变换决定。基态具有球对称性，取球坐标的极轴沿 $\mathbf p$，即可先完成角积分，把问题化为一个径向积分。

### 计算动量表象振幅

在原子单位下，归一化的基态波函数为

$$
\psi_{100}(\mathbf r)=R_{10}(r)Y_{00}=\frac{e^{-r}}{\sqrt{\pi}}.
$$

采用傅里叶变换约定 $a(\mathbf p)=\int\psi_{100}(\mathbf r)e^{-i\mathbf p\cdot\mathbf r}\,d^3r$。设 $p=|\mathbf p|$，$\theta$ 为 $\mathbf r$ 与 $\mathbf p$ 的夹角，令 $u=\cos\theta$，则

$$
\int e^{-ipr\cos\theta}\,d\Omega
=2\pi\int_{-1}^{1}e^{-ipru}\,du
=4\pi\frac{\sin(pr)}{pr}.
$$

因此对 $p>0$，

$$
a(\mathbf p)=\frac{4\pi}{\sqrt{\pi}\,p}
\int_0^\infty r e^{-r}\sin(pr)\,dr.
$$

径向积分可由复指数积分取虚部得到：

$$
\int_0^\infty r e^{-r}\sin(pr)\,dr
=\operatorname{Im}\frac{1}{(1-ip)^2}
=\frac{2p}{(1+p^2)^2}.
$$

代回即得

$$
a(\mathbf p)=\frac{8\sqrt{\pi}}{(1+p^2)^2},
$$

其 $p\to0$ 的极限也给出 $a(\mathbf 0)$。

### 动量矢量与动量大小的分布

按上述傅里叶约定，反变换的积分测度为 $d^3p/(2\pi)^3$。由归一化可得动量矢量的概率密度

$$
\frac{dP}{d^3p}
=\frac{|a(\mathbf p)|^2}{(2\pi)^3}
=\frac{8}{\pi^2(1+p^2)^4}.
$$

英文材料末式的 $(2\pi)^2$ 和这里的三维傅里叶约定不相容。若只测动量大小，则对半径为 $p$ 的球壳积分，得到

$$
\frac{dP}{dp}
=4\pi p^2\frac{dP}{d^3p}
=\frac{32}{\pi}\frac{p^2}{(1+p^2)^4},
\qquad p\ge 0.
$$

令 $p=\tan t$，有 $\int_0^\infty p^2(1+p^2)^{-4}\,dp=\int_0^{\pi/2}\sin^2 t\cos^4 t\,dt=\pi/32$，故总概率为 $1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION.‡ The wave function of the ground state is $\psi = R_{10}Y_{00} = (1/\sqrt{\pi})e^{-r}$ . The wave function of this state in the p representation is then given by the integral

$$
a (\mathbf {p}) = \int \psi (\mathbf {r}) e ^ {- i \mathbf {p} \cdot \mathbf {r}} d V
$$

(see (15.10)). The integral is calculated by changing to spherical polar coordinates with the polar axis along p; the result is

$$
a (\mathbf {p}) = \frac {8 \sqrt {\pi}}{(1 + p ^ {2}) ^ {2}}.
$$

and the probability density in p-space is $|a(\mathbf{p})|^{2}/(2\pi)^{2}$ .

Original footnotes

‡ In Problems 1 and 2, atomic units are used.

[Source: Quantum Mechanics, §36, Problem 1, English PDF pp. 140–141.]

---
