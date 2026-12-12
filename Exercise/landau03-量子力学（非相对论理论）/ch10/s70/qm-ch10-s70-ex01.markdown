## 题面

> [中文第 3 卷 · §70 · 第 1 题 · 原书 PDF 第 258 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s70-problems.tex) / [英文第 3 卷 · §70 · 第 1 题 · 原书 PDF 第 279 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s70-problems.tex)

在托马斯–费米模型中，求中性原子的电子间静电相互作用能与电子–原子核相互作用能之间的关系。采用原子单位。

## 解答

### 解题思路

中性原子的托马斯–费米条件把局域费米动能 $p_0^2/2$ 与总静电势 $\varphi$ 联系起来，因此 $\int\varphi n\,\mathrm dV$ 可用总动能表示。再对平衡密度做一个保持电子数不变的尺度变换，就能用位力关系消去动能。

### 用局域费米动量表示相互作用能

记 $n(\mathbf r)$ 为电子数密度，$\varphi$ 为总静电势，取无穷远处为势的零点。电子的势能是 $-\varphi$，且

$$
\varphi=\frac Zr+\varphi_{\mathrm e},
$$

其中 $\varphi_{\mathrm e}$ 是电子所产生的负电势。中性原子的托马斯–费米化学势为零，故局域最大占据动量 $p_0$ 满足 $p_0^2/2=\varphi$。计入两种自旋，原子单位下每个相空间态所占的体积为 $(2\pi)^3$，于是

$$
n=\frac{2}{(2\pi)^3}\int_0^{p_0}4\pi p^2\,\mathrm dp
=\frac{p_0^3}{3\pi^2},
\qquad
\varphi=\frac{(3\pi^2)^{2/3}}{2}\,n^{2/3}.
$$

动能密度为

$$
t=\frac{2}{(2\pi)^3}\int_0^{p_0}\frac{p^2}{2}\,4\pi p^2\,\mathrm dp
=\frac{3}{10}(3\pi^2)^{2/3}n^{5/3}
=\frac35\varphi n.
$$

因此 $T=\int t\,\mathrm dV$ 满足 $\int\varphi n\,\mathrm dV=5T/3$。核吸引能和电子间排斥能分别为

$$
U_{\mathrm{en}}=-Z\int\frac{n}{r}\,\mathrm dV,\qquad
U_{\mathrm{ee}}=-\frac12\int\varphi_{\mathrm e}n\,\mathrm dV,
$$

其中 $1/2$ 用来避免把同一电子对计两次。代入 $\varphi_{\mathrm e}=\varphi-Z/r$ 得

$$
U_{\mathrm{ee}}=-\frac12 U_{\mathrm{en}}-\frac56T.
$$

### 用位力关系消去动能

对平衡密度作缩放 $n_\lambda(\mathbf r)=\lambda^3n(\lambda\mathbf r)$。它保持 $\int n\,\mathrm dV=Z$，使动能乘以 $\lambda^2$，使两项库仑能各乘以 $\lambda$。平衡时能量对这一变换在 $\lambda=1$ 处驻定，因此

$$
2T+U_{\mathrm{en}}+U_{\mathrm{ee}}=0.
$$

代回上式，得到

$$
U_{\mathrm{ee}}
=-\frac12 U_{\mathrm{en}}+\frac5{12}(U_{\mathrm{en}}+U_{\mathrm{ee}}),
\qquad
\boxed{U_{\mathrm{ee}}=-\frac17U_{\mathrm{en}}.}
$$

由于 $U_{\mathrm{en}}<0$，电子间排斥能为正，等于核吸引能绝对值的七分之一。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The potential $\phi_{e}$ of the field due to the electrons is found by subtracting the potential $Z_{r}$ of the nucleus from the total potential $\phi$ . The energy of the interaction between

the electrons is therefore

$$
\begin{array}{r l} U _ {e e} & = - \frac {1}{2} \int \phi_ {e} n d V \\ & = \frac {1}{2} Z \int \frac {n}{r} d V - \frac {1}{2} \int \phi n d V \\ & = \frac {1}{2} Z \int \frac {n}{r} d V - \frac {(3 \pi^ {2}) ^ {2 . 3}}{4} \int n ^ {5. 3} d V. \end{array}
$$

(where $\phi$ has been expressed in terms of $n$ by means of (70.3)). The energy $U_{en}$ of the interaction between the electrons and the nucleus and their kinetic energy $T$ are therefore

$$
U _ {e n} = - Z \int \frac {n}{r} \mathrm{d} V,
$$

$$
\begin{array}{r l} T & = 2 \int_ {0} ^ {\frac {p _ {1}}{2}} \frac {4 \pi p ^ {2} d p d V}{(2 \pi \hbar) ^ {3}} \\ & = 3 \frac {(3 \pi^ {2}) ^ {2 / 3}}{1 0} \int n ^ {5 / 3} d V. \end{array}
$$

Comparing these expressions with the previous equation, we find

$$
U _ {e r} = - \frac {1}{2} U _ {e n} - \frac {5}{6} T.
$$

According to the virial theorem (see Mechanics, §10), for a system of particles interacting according to Coulomb's law we have $2T = -U = -U_{en} - U_{ee}$ . Thus finally

$$
U _ {e e} = - \frac {1}{7} U _ {e n}.
$$

[Source: Quantum Mechanics, §70, Problem 1, English PDF pp. 279–280.]

---
