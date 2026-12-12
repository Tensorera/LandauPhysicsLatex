## 题面

> [中文第 6 卷 · §12 · 第 1 题 · 原书 PDF 第 54 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s12-problems.tex) / [英文第 6 卷 · §12 · 第 1 题 · 原书 PDF 第 47 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s12-problems.tex)

设液体深度为 $h$，底部为水平刚性边界，自由表面在水平方向无限延伸。求小振幅表面重力波的传播速度。忽略表面张力。

## 解答

### 解题思路

底部不透流的条件决定速度势如何随深度变化。再把自由表面随液体运动的条件与恒定表面压强的条件联立，求出色散关系，并由它计算波包的群速度和波峰的相速度。

### 由底部和自由表面条件求色散关系

取 $z$ 轴竖直向上，静止液面在 $z=0$，底部在 $z=-h$。设波沿 $x$ 方向传播，波数 $k>0$，角频率为 $\omega$。对小振幅不可压缩势流，设

$$
\varphi=F(z)\cos(kx-\omega t).
$$

拉普拉斯方程给出 $F''-k^2F=0$。底部法向速度为零，即 $F'(-h)=0$，故

$$
F(z)=A\cosh\bigl(k(z+h)\bigr).
$$

设自由面位移为 $\eta(x,t)$，重力加速度的大小为 $g$。运动学条件和由伯努利方程得到的恒压条件，线性化后都在 $z=0$ 处施加，

$$
\partial_t\eta=\partial_z\varphi,
\qquad
\partial_t\varphi+g\eta=0.
$$

对第二式求时间导数并代入第一式，得 $\partial_t^2\varphi+g\partial_z\varphi=0$。代入速度势并约去公共因子，得到

$$
\omega^2\cosh(kh)=gk\sinh(kh),
\qquad
\omega^2=gk\tanh(kh).
$$

### 群速度、相速度与深浅水极限

原解以 $U$ 表示波包的群速度。对色散关系求导，得到

$$
U=\frac{\mathrm d\omega}{\mathrm dk}
=\frac12\sqrt{\frac{g}{k\tanh(kh)}}\left[
\tanh(kh)+\frac{kh}{\cosh^2(kh)}\right].
$$

若跟踪单个波峰，其相速度为

$$
c_{\rm p}=\frac{\omega}{k}=\sqrt{\frac{g}{k}\tanh(kh)}.
$$

深水极限 $kh\gg 1$ 下，$\tanh(kh)\to 1$，故 $c_{\rm p}\simeq\sqrt{g/k}$，$U\simeq\tfrac12\sqrt{g/k}$。浅水极限 $kh\ll 1$ 下，$\tanh(kh)\simeq kh$，于是 $\omega\simeq k\sqrt{gh}$，相速度与群速度都趋于 $\sqrt{gh}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. At the bottom of the liquid, the normal velocity component must be zero, i.e. $v_{z} = \partial \phi / \partial z = 0$ for z = -h. From this condition we find the ratio of the constants A and B in the general solution

$$
\phi = \left[ A e ^ {k z} + B e ^ {- k z} \right] \cos (k x - \omega t).
$$

The result is

$$
\phi = A \cos (k x - \omega t) \cosh k (z + h).
$$

From the boundary condition (12.5) we find the relation between $k$ and $\omega$ to be

$$
\omega^ {2} = g k \tanh k h.
$$

<!-- Source PDF p. 48 -->

The velocity of propagation of the wave is

$$
U = \frac {1}{2} \sqrt {\frac {g}{k \tanh k h}} \left[ \tanh k h + \frac {k h}{\cosh^ {2} k h} \right].
$$

For $kh \gg 1$ we have the result (12.10), and for $kh \ll 1$ the result (12.20).

---
