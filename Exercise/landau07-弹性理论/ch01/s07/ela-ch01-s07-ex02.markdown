## 题面

> [中文第 7 卷 · §7 · 第 2 题 · 原书 PDF 第 33 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 2 题 · 原书 PDF 第 30 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

一均匀各向同性空心球的内、外半径分别为 $R_1$ 和 $R_2$。内表面承受均匀压强 $p_1$，外表面承受均匀压强 $p_2$。求空心球的形变。

## 解答

### 解题思路

球对称性把位移化为径向函数 $u(r)$。先用无体力平衡方程求出它的两个径向项，再用内、外表面的径向应力分别等于负压强来定出系数。

### 径向位移和应力

以球心为原点，写 $\mathbf u=u(r)\mathbf e_r$。设 $E$ 为杨氏模量，$\nu$ 为泊松比，$\lambda,\mu$ 为拉梅常数，$K$ 为体积模量，其中

$$
\mu=\frac{E}{2(1+\nu)},\qquad
K=\lambda+\frac{2}{3}\mu=\frac{E}{3(1-2\nu)}.
$$

均匀各向同性材料的无体力平衡方程为

$$
(\lambda+2\mu)\nabla(\nabla\cdot\mathbf u)
-\mu\nabla\times(\nabla\times\mathbf u)=0.
$$

径向位移的旋度为零，所以散度是常数。记该常数为 $3a$，则

$$
\frac{1}{r^2}\frac{\mathrm d}{\mathrm dr}(r^2u)=3a,\qquad
u(r)=ar+\frac{b}{r^2}.
$$

径向伸长率为 $u'$，两个切向伸长率均为 $u/r$，因此

$$
\varepsilon_{rr}=a-\frac{2b}{r^3},\qquad
\varepsilon_{\theta\theta}=\varepsilon_{\varphi\varphi}
=a+\frac{b}{r^3}.
$$

代入 $\sigma_{ij}=2\mu\varepsilon_{ij}+\lambda(\nabla\cdot\mathbf u)\delta_{ij}$，得到

$$
\sigma_{rr}=3Ka-\frac{4\mu b}{r^3},\qquad
\sigma_{\theta\theta}=\sigma_{\varphi\varphi}
=3Ka+\frac{2\mu b}{r^3}.
$$

压强施加的面力为 $-p\mathbf n$，其中 $\mathbf n$ 是材料表面的外法向。内表面的 $\mathbf n$ 指向球心，外表面的 $\mathbf n$ 指向球外，两处仍都满足 $\sigma_{rr}=-p$。令 $D=R_2^3-R_1^3$，联立两处的边界条件得

$$
4\mu b\left(\frac{1}{R_1^3}-\frac{1}{R_2^3}\right)=p_1-p_2,\qquad
3Ka=\frac{4\mu b}{R_2^3}-p_2.
$$

因此，所求位移 $u(r)=ar+b/r^2$ 的系数为

$$
a=\frac{1-2\nu}{E}\frac{p_1R_1^3-p_2R_2^3}{D},\qquad
b=\frac{1+\nu}{2E}\frac{R_1^3R_2^3(p_1-p_2)}{D}.
$$

当 $p_1=p_2=p$ 时，$b=0$，三个正应力都等于 $-p$，球壳作均匀的各向压缩。

### 内压与薄壳极限

当 $p_1=p$、$p_2=0$ 时，代入上式得到

$$
\sigma_{rr}=\frac{pR_1^3}{D}\left(1-\frac{R_2^3}{r^3}\right),\qquad
\sigma_{\theta\theta}=\sigma_{\varphi\varphi}
=\frac{pR_1^3}{D}\left(1+\frac{R_2^3}{2r^3}\right).
$$

切向式中的 $1/2$ 来自径向和切向胡克定律中分别出现的 $-4\mu b/r^3$ 与 $2\mu b/r^3$。给出的英文切向公式漏了这个因子。

若 $h=R_2-R_1\ll R$，取 $R$ 为球壳中面的半径，则 $D\simeq 3R^2h$。切向应力在整个厚度内的主项均为 $pR/(2h)$，而径向应力仅为 $p$ 的量级。由切向应变 $\varepsilon_{\theta\theta}=u/r$ 和逆胡克定律可得

$$
\sigma_{\theta\theta}=\sigma_{\varphi\varphi}\simeq\frac{pR}{2h},
\qquad
u\simeq\frac{pR^2(1-\nu)}{2Eh}.
$$

令 $s=r-R_1$，将径向应力中的 $1-R_2^3/r^3$ 展开到关于 $h/R$ 的一阶，得 $\sigma_{rr}\simeq-p(1-s/h)$。因此，径向应力沿厚度的平均值为

$$
\overline{\sigma}_{rr}
=\frac{1}{h}\int_{R_1}^{R_2}\sigma_{rr}\,\mathrm dr
=-\frac p2+O\!\left(\frac{ph}{R}\right).
$$

给出的中英文均写成 $+p/2$。在拉应力为正的约定下，从内表面的 $-p$ 到外表面的 $0$，径向应力始终为压应力，平均值的主项应为 $-p/2$。

### 无限介质中的球腔

令 $R_1=R$、$p_1=0$，并在 $p_2=p$ 下取 $R_2\to\infty$，得到

$$
u(r)=-\frac{p}{3K}r-\frac{pR^3}{4\mu r^2},
$$

$$
\sigma_{rr}=-p\left(1-\frac{R^3}{r^3}\right),\qquad
\sigma_{\theta\theta}=\sigma_{\varphi\varphi}
=-p\left(1+\frac{R^3}{2r^3}\right).
$$

球腔壁面上 $\sigma_{rr}=0$，两个切向压应力的大小均为 $3p/2$，是远处静水压强的 $1.5$ 倍。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We use spherical co-ordinates, with the origin at the centre of the sphere. The displacement vector $\mathbf{u}$ is everywhere radial, and is a function of $r$ alone. Hence $\operatorname{curl} \mathbf{u}=0$ , and equation (7.5) becomes $\operatorname{grad} \operatorname{div} \mathbf{u}=0$ . Hence

$$
\operatorname{div} \mathbf {u} = \frac {1}{r ^ {2}} \frac {\mathrm{d} (r ^ {2} u)}{\mathrm{d} r} = \text { constant } \equiv 3 a,
$$

or $u = ar + b / r^2$ . The components of the strain tensor are (see formulae (1.7)) $u_{rr} = a - 2b / r^3$ , $u_{\theta \theta} = u_{\phi \phi} = a + b / r^3$ . The radial stress is

$$
\sigma_ {r r} = \frac {E}{(1 + \sigma) (1 - 2 \sigma)} \{(1 - \sigma) u _ {r r} + 2 \sigma u _ {\theta \theta} \} = \frac {E}{1 - 2 \sigma} a - \frac {2 E}{1 + \sigma} \frac {b}{r ^ {3}}.
$$

The constants $a$ and $b$ are determined from the boundary conditions: $\sigma_{rr} = -p_1$ at $r = R_1$ , and $\sigma_{rr} = -p_2$ at $r = R_2$ . Hence we find

$$
a = \frac {p _ {1} R _ {1} ^ {3} - p _ {2} R _ {2} ^ {3}}{R _ {2} ^ {3} - R _ {1} ^ {3}}. \frac {1 - 2 \sigma}{E}, \quad b = \frac {R _ {1} ^ {3} R _ {2} ^ {3} (p _ {1} - p _ {2})}{R _ {2} ^ {3} - R _ {1} ^ {3}}. \frac {1 + \sigma}{2 E}.
$$

For example, the stress distribution in a spherical shell with a pressure $p_{1} = p$ inside and $p_{2} = 0$ outside is given by

$$
\sigma_ {r r} = \frac {p R _ {1} ^ {3}}{R _ {2} ^ {3} - R _ {1} ^ {3}} \left(1 - \frac {R _ {2} ^ {3}}{r ^ {3}}\right), \quad \sigma_ {\theta \theta} = \sigma_ {\phi \phi} = \frac {p R _ {1} ^ {3}}{R _ {2} ^ {3} - R _ {1} ^ {3}} \left(1 + \frac {R _ {2} ^ {3}}{r ^ {3}}\right).
$$

For a thin spherical shell of thickness $h = R_{2} - R_{1} \ll R$ we have approximately

$$
u = p R ^ {2} (1 - \sigma) / 2 E h, \quad \sigma_ {\theta \theta} = \sigma_ {\phi \phi} = \frac {1}{2} p R / h, \quad \bar {\sigma} _ {r r} = \frac {1}{2} p,
$$

where $\bar{\sigma}_{rr}$ is the mean value of the radial stress over the thickness of the shell.

The stress distribution in an infinite elastic medium with a spherical cavity (of radius R) subjected to hydrostatic compression is obtained by putting $R_{1}=R$ , $R_{2}=\infty$ , $p_{1}=0$ , $p_{2}=p$ :

$$
\sigma_ {r r} = - p \left(1 - \frac {R ^ {3}}{r ^ {3}}\right), \quad \sigma_ {\theta \theta} = \sigma_ {\phi \phi} = - p \left(1 + \frac {R ^ {3}}{2 r ^ {3}}\right).
$$

At the surface of the cavity the tangential stresses $\sigma_{\theta\theta} = \sigma_{\phi\phi} = -3p/2$ , i.e. they exceed the pressure at infinity.

---
