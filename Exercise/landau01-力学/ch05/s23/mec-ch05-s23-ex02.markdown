## 题面

> [中文第 1 卷 · §23 · 第 2 题 · 原书 PDF 第 85 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s23-problems.tex) / [英文第 1 卷 · §23 · 第 2 题 · 原书 PDF 第 97 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s23-problems.tex)

求平面双摆在竖直下垂平衡位置附近的微振动（见 §5 图 1）。上、下两摆的长度分别为 $l_1,l_2$，端点质点的质量分别为 $m_1,m_2$，连杆的质量忽略，重力加速度为 $g$。

## 解答

### 解题思路

用两杆各自相对竖直线的偏角描述运动。下方质点的速度包含上方质点带来的速度，因此动能中出现交叉项。保留二次项后，让两个偏角以同一频率振动，就能求出固有频率和每个模的摆动比例。

### 建立微振动方程

设 $\varphi_1,\varphi_2$ 分别为两杆相对竖直向下方向的偏角，且 $|\varphi_i|\ll1$。两质点的一阶水平位移分别为 $l_1\varphi_1$ 和 $l_1\varphi_1+l_2\varphi_2$，竖直速度从二阶开始。记 $M=m_1+m_2$，则二次动能和势能为
$$
\begin{aligned}
K&=\frac12 M l_1^2\dot\varphi_1^2
+m_2l_1l_2\dot\varphi_1\dot\varphi_2
+\frac12m_2l_2^2\dot\varphi_2^2,\\
U&=\frac12 Mgl_1\varphi_1^2+\frac12m_2gl_2\varphi_2^2.
\end{aligned}
$$
势能中的第一项包含两质点随第一根杆抬高的贡献。由 $L=K-U$ 得
$$
\begin{aligned}
Ml_1\ddot\varphi_1+m_2l_2\ddot\varphi_2+Mg\varphi_1&=0,\\
l_1\ddot\varphi_1+l_2\ddot\varphi_2+g\varphi_2&=0.
\end{aligned}
$$
英文材料中第二式的第一项漏了下标 $1$。该项来自上方质点对下方质点加速度的贡献。

### 求固有频率和振型

令 $\varphi_j=A_je^{i\omega t}$ 并取实部，记 $\lambda=\omega^2$。振幅方程为
$$
\begin{pmatrix}
M(g-l_1\lambda)&-m_2l_2\lambda\\
-l_1\lambda&g-l_2\lambda
\end{pmatrix}
\begin{pmatrix}A_1\\ A_2\end{pmatrix}=0.
$$
令行列式为零，得到
$$
M(g-l_1\lambda)(g-l_2\lambda)-m_2l_1l_2\lambda^2
=m_1l_1l_2\lambda^2-Mg(l_1+l_2)\lambda+Mg^2=0.
$$
于是两种简正振动的角频率平方为
$$
\omega_\pm^2=
\frac{g}{2m_1l_1l_2}
\left[
M(l_1+l_2)\pm
\sqrt{M^2(l_1+l_2)^2-4m_1Ml_1l_2}
\right].
$$
振型由第二行给出。一般微振动可写为
$$
\begin{pmatrix}\varphi_1\\ \varphi_2\end{pmatrix}
=\sum_{\sigma=\pm}
C_\sigma
\begin{pmatrix}
1\\[2pt] l_1\omega_\sigma^2/(g-l_2\omega_\sigma^2)
\end{pmatrix}
\cos(\omega_\sigma t+\phi_\sigma).
$$
将 $\lambda=g/l_2$ 代入特征多项式的行列式形式，所得值为负，而多项式首项系数为正，故 $g/l_2$ 位于两根之间。低频模两杆同相，高频模两杆反相。

固定 $m_2,l_1,l_2$，令 $m_1\to\infty$，特征方程除以 $M$ 后趋于 $(g-l_1\lambda)(g-l_2\lambda)=0$，频率趋于 $\sqrt{g/l_1}$ 和 $\sqrt{g/l_2}$。这个极限消除了下摆对上摆的反馈。若上摆仍有有限的摆动，下摆的方程中仍有支点加速度项 $l_1\ddot\varphi_1$。特别是 $l_1=l_2$ 时，两频率趋于同一值。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For small oscillations $(\phi_1 \leqslant 1, \phi_2 \leqslant 1)$ , the Lagrangian derived in §5, Problem 1, becomes

$$
{\cal L} = \frac {1}{2} (m _ {1} + m _ {2}) l _ {1} ^ {2} \dot {\phi_ {1}} ^ {2} + \frac {1}{2} m _ {2} l _ {2} ^ {2} \dot {\phi_ {2}} ^ {2} + m _ {2} l _ {1} l _ {2} \dot {\phi_ {1}} \dot {\phi_ {2}} - \frac {1}{2} (m _ {1} + m _ {2}) g l _ {1} \phi_ {1} ^ {2} - \frac {1}{2} m _ {2} g l _ {2} \phi_ {2} ^ {2}.
$$

The equations of motion are

$$
(m _ {1} + m _ {2}) l _ {1} \ddot {\phi} _ {1} + m _ {2} l _ {2} \ddot {\phi} _ {2} + (m _ {1} + m _ {2}) g \phi_ {1} = 0, \qquad l _ {1} \ddot {\phi} + l _ {2} \ddot {\phi} _ {2} + g \phi_ {2} = 0.
$$

Substitution of (23.6) gives

$$
A _ {1} (m _ {1} + m _ {2}) (g - l _ {1} \omega^ {2}) - A _ {2} \omega^ {2} m _ {2} l _ {2} = 0, - A _ {1} l _ {1} \omega^ {2} + A _ {2} (g - l _ {2} \omega^ {2}) = 0.
$$

The roots of the characteristic equation are

$$
\omega_ {1, 2} ^ {2} = \frac {g}{2 m _ {1} l _ {1} l _ {2}} \{(m _ {1} + m _ {2}) (l _ {1} + l _ {2}) \pm \sqrt {(m _ {1} + m _ {2})} \sqrt {[ (m _ {1} + m _ {2}) (l _ {1} + l _ {2}) ^ {2} - 4 m _ {1} l _ {1} l _ {2} ]} \}.
$$

As $m_{1} \rightarrow \infty$ the frequencies tend to the values $\sqrt{(g/l_{1})}$ and $\sqrt{(g/l_{2})}$ , corresponding to independent oscillations of the two pendulums.

[Source: Mechanics, §23, Problem 2, English PDF p. 97.]

---
