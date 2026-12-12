## 题面

> [中文第 3 卷 · §50 · 第 4 题 · 原书 PDF 第 183 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s50-problems.tex) / [英文第 3 卷 · §50 · 第 4 题 · 原书 PDF 第 198 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s50-problems.tex)

粒子穿过抛物势垒 $U(x)=-\frac12kx^2$，其中 $k>0$。求透射系数 $D$ 的精确值，题设假定 $D$ 不很小。（E. C. Kemble，1935）

原注指出，任意光滑势垒在极大值附近若可用二次势近似，也可用本题结果描述能量足够接近垒顶时的透射。

## 解答

### 解题思路

在右侧只保留向右传播的波，再求这个解在左侧的反射波振幅。把薛定谔方程化为抛物柱方程后，可以在复坐标平面上比较两个精确解的渐近式，得到反射振幅与透射振幅的关系，再用概率流守恒求 $D$。

### 写出两侧的行波

设粒子质量为 $m$，能量 $E$ 从垒顶算起。引入无量纲变量
$$
\omega_b=\sqrt{\frac{k}{m}},\qquad
\xi=x\sqrt{\frac{m\omega_b}{\hbar}},\qquad
\varepsilon=\frac{E}{\hbar\omega_b}.
$$
定态薛定谔方程变为
$$
\frac{\mathrm d^2\psi}{\mathrm d\xi^2}
+(\xi^2+2\varepsilon)\psi=0.
$$
在两端，取正值的经典动量大小为
$$
p(x)=\sqrt{2m\left(E+\frac12kx^2\right)}
=\sqrt{mk}\,|x|+\frac{E}{|x|}\sqrt{\frac{m}{k}}
+O(|x|^{-3}).
$$
积分 $p(x)/\hbar$ 得到行波相位中的二次项和对数项，准经典振幅则正比于 $p^{-1/2}$。令入射波系数为 $1$，两端的渐近形式为
$$
\begin{aligned}
\xi\to+\infty:\qquad
\psi&\sim B\,e^{i\xi^2/2}\xi^{i\varepsilon-1/2},\\
\xi\to-\infty:\qquad
\psi&\sim e^{-i\xi^2/2}(-\xi)^{-i\varepsilon-1/2}
+A\,e^{i\xi^2/2}(-\xi)^{i\varepsilon-1/2}.
\end{aligned}
$$
左侧第一项的相位对 $x$ 的导数为正，表示向右的入射波。第二项的相位导数为负，表示向左的反射波。右侧的相位因子是 $e^{i\xi^2/2}$，由方程的大 $|\xi|$ 项确定，也据此可辨认 OCR 中错乱的幂次。

### 用精确解连接两侧振幅

令
$$
z=\sqrt2\,e^{-i\pi/4}\xi,\qquad
\nu=-\frac12+i\varepsilon.
$$
方程成为
$$
\frac{\mathrm d^2\psi}{\mathrm dz^2}
+\left(\nu+\frac12-\frac{z^2}{4}\right)\psi=0.
$$
抛物柱函数 $D_\nu(z)$ 在 $|\arg z|<3\pi/4$ 内有渐近式 $D_\nu(z)\sim z^\nu e^{-z^2/4}$。由于 $-z^2/4=i\xi^2/2$，右侧纯出射条件选定 $\psi=C D_\nu(z)$，其中 $C$ 为常数。

将 $\xi$ 沿上半平面转向左侧。在 $ \pi/2<\arg\xi<\pi $ 的扇区内，左侧反射波与入射波分别由精确解 $D_\nu(-z)$ 和 $D_{-\nu-1}(-iz)$ 延拓而来。前者含指数因子 $e^{i\xi^2/2}$，在该扇区内占优势，后者含指数因子 $e^{-i\xi^2/2}$，呈指数衰减。因此，$\psi$ 在这组解中乘于 $D_\nu(-z)$ 的系数，可由 $\psi/D_\nu(-z)$ 在扇区内的渐近极限求出。这里 $\arg z-\arg(-z)=\pi$，故
$$
\frac{\psi}{D_\nu(-z)}
\sim C\,\frac{z^\nu}{(-z)^\nu}
=C e^{i\pi\nu}.
$$
回到实轴，$D_\nu(z)$ 在右端与 $D_\nu(-z)$ 在左端具有相同的行波归一化常数，于是
$$
A=e^{i\pi\nu}B=-i\,e^{-\pi\varepsilon}B.
$$
这一比较只用到扇区内占优势的一项。沿下半平面接近左侧时，反射波反而是指数小项，无法用同样的主项比较读出 $A$。

### 由概率流求透射系数

三支行波的振幅模都含 $|\xi|^{-1/2}$，相位梯度的大小都渐近正比于 $|\xi|$。代入概率流 $j=(\hbar/m)\operatorname{Im}(\psi^*\partial_x\psi)$，可知它们以相同的比例常数把振幅模方换为流量。因此 $1=|A|^2+|B|^2$，得到
$$
\boxed{
D=|B|^2=\frac{1}{1+\exp[-2\pi E/(\hbar\omega_b)]}
}.
$$
对于整个抛物势，结果对任意 $E$ 成立。垒顶 $E=0$ 时 $D=1/2$。当 $E<0$ 且 $|E|\gg\hbar\omega_b$ 时，$D\simeq e^{-2\pi|E|/(\hbar\omega_b)}$。此时两转向点为 $\pm\sqrt{2|E|/k}$，禁区作用量为 $\pi|E|/\omega_b$，与准经典穿透指数一致。当 $E>0$ 时，垒上反射系数为 $R=1-D=1/(1+e^{2\pi\varepsilon})$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Whatever the values of k and E, the motion is quasi-classical at sufficiently large distances $|x|$ , with

$$
p = \sqrt {[ 2 m (E + \frac {1}{2} k x ^ {2}) ]} \approx x \sqrt {(m k)} + E \sqrt {(m / k) / x},
$$

and the asymptotic form of the solutions of Schrödinger's equation is

$$
\psi = \text { constant } \times e ^ {\pm i \xi^ {1 / 2}} \xi^ {\pm i \epsilon - 1 / 2},
$$

where we have introduced the notation

$$
\xi = x (m k / \hbar^ {2}) ^ {1 / 4}, \quad \epsilon = (E / \hbar) \sqrt {(m / k)}
$$

We are interested in the solution which, as $x \rightarrow +\infty$ , contains only a wave which has passed the barrier, i.e. is propagated from left to right. We put

$$
\text { as } x \rightarrow \infty , \quad \psi = B e ^ {\prime} \xi^ {1 / 2} \xi^ {1 / 2}\tag{1}
$$

$$
\text { as } x \rightarrow - \infty , \psi = e ^ {- i \xi^ {\prime} / 2} (- \xi) ^ {1 2} + 4 e ^ {i \xi^ {\prime} / 2} (- \xi) ^ {n - 1 2}\tag{2}
$$

In the expression (2), the first term represents the incident wave, and the second the reflected wave (the direction of propagation of a wave is that in which its phase increases). The relation between $A$ and $B$ can be found by using the fact that in this case the asymptotic expression for $\psi$ is valid in the whole of a sufficiently distant region of the plane of the complex variable $\xi$ . Let us follow the variation of the function (1) as we go round a semicircle of large radius $\rho$ in the upper half-plane of $\xi$ :

$$
\xi = \rho e ^ {i \phi}, i \xi^ {2} = \rho^ {2} (- \sin 2 \phi + i \cos 2 \phi),
$$

with $\phi$ varying from 0 to $\pi$ . As a result of traversing this semicircle, the function (1) becomes the second term in (2), with coefficient

$$
A = B (e ^ {i \pi}) ^ {1 6 - 1 / 2} = - i B ^ {- n \epsilon};\tag{3}
$$

in the part of the path $(\frac{1}{2}\pi < \phi < \pi)$ where the modulus $[e^{i\mathbf{x}^{\mathbf{t}} / 2}]$ is exponentially large, the exponentially small quantity which should give the first term in (2) is lost.†

With the normalization of the incident wave chosen in (2), the condition of conservation of number of particles is

$$
| A | ^ {2} + | B | ^ {2} = 1.\tag{4}
$$

From (3) and (4) we find the required transmission coefficient:

$$
D = | B | ^ {2} = 1 / (1 + e ^ {- 2 \pi \epsilon}).
$$

This formula holds for any $E$ . If the energy is large and negative, it gives $D \approx e^{-2\pi i\epsilon_1}$ in accordance with formula (50.5). For $E > 0$ , the quantity

$$
R = 1 - D = 1 / (1 + e ^ {2 m \epsilon})
$$

is the coefficient of reflection above the barrier.

Original footnotes

† The solution of this problem can also be applied to penetration sufficiently near the top of any barrier $U(x)$ whose dependence on $x$ near the maximum is quadratic.

† The passage through the lower half-plane to determine $A$ would be unsuitable, since on the part of the path $(- \pi < \phi < -\frac{1}{2} \pi)$ that adjoins its left-hand end (where $\psi$ is given by (2)), the term in $e^{i\xi + 2}$ is exponentially small in comparison with $e^{-i\xi^2 / 2}$ .

[Source: Quantum Mechanics, §50, Problem 4, English PDF pp. 198–199.]

---
