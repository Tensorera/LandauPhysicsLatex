## 题面

> [中文第 7 卷 · §7 · 第 3 题 · 原书 PDF 第 34 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 3 题 · 原书 PDF 第 31 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

求半径为 $R$ 的均匀各向同性实心球在自身引力作用下的形变。球面无外加面力，在线弹性小变形近似下，以未变形球的质量分布计算自引力。

## 解答

### 解题思路

先用球对称性求球内半径 $r$ 处的引力，它正比于 $r$。这使径向位移方程可以直接积分，球心的正则性和自由球面的零径向应力分别给出两个积分条件。

### 引力与径向位移

设 $\rho$ 为球的初始密度，$G$ 为引力常数。半径 $r$ 以内的质量为 $4\pi\rho r^3/3$，外部球层对该处的合引力为零。故球内引力加速度为

$$
\mathbf g(r)=-\frac{4\pi G\rho}{3}r\,\mathbf e_r
=-g\frac{r}{R}\mathbf e_r,\qquad
g=\frac{4\pi G\rho R}{3}.
$$

设 $E,\nu$ 分别为杨氏模量和泊松比，$\lambda,\mu$ 为拉梅常数，记

$$
M=\lambda+2\mu=\frac{E(1-\nu)}{(1+\nu)(1-2\nu)}.
$$

位移 $\mathbf u=u(r)\mathbf e_r$ 的旋度为零。弹性力密度 $M\nabla(\nabla\cdot\mathbf u)$ 与向内的引力密度平衡，所以

$$
M\frac{\mathrm d}{\mathrm dr}
\left(\frac{1}{r^2}\frac{\mathrm d(r^2u)}{\mathrm dr}\right)
=\frac{\rho g}{R}r.
$$

第一次积分得到 $\nabla\cdot\mathbf u=3a+\rho g r^2/(2MR)$，第二次积分给出

$$
u(r)=ar+br^3+\frac{c}{r^2},\qquad b=\frac{\rho g}{10MR}.
$$

球心处位移有限，故 $c=0$。此时 $\varepsilon_{rr}=a+3br^2$，$\varepsilon_{\theta\theta}=\varepsilon_{\varphi\varphi}=a+br^2$。径向应力为

$$
\sigma_{rr}
=2\mu(a+3br^2)+\lambda(3a+5br^2)
=(3\lambda+2\mu)a+(5\lambda+6\mu)br^2.
$$

由 $\sigma_{rr}(R)=0$，得 $a=-bR^2(3-\nu)/(1+\nu)$。于是

$$
u(r)=
-\frac{\rho g R(1+\nu)(1-2\nu)}{10E(1-\nu)}
\,r\left(\frac{3-\nu}{1+\nu}-\frac{r^2}{R^2}\right).
$$

### 径向应变与球心压强

径向应变为

$$
\varepsilon_{rr}
=b\left(3r^2-\frac{3-\nu}{1+\nu}R^2\right).
$$

对 $0<\nu<1/2$，它在球内的 $r_*=R\sqrt{(3-\nu)/[3(1+\nu)]}$ 处变号。内侧沿径向压缩，外侧沿径向伸长。这里的伸长指 $\mathrm du/\mathrm dr>0$，尽管各点的位移仍然朝向球心。若 $\nu=0$，径向应变只在表面达到零。若 $-1<\nu<0$，变号半径位于球外，整个球内的径向应变都为负。

球心处三个正应变都等于 $a$，三个正应力都等于 $(3\lambda+2\mu)a$。取压强为压应力的大小，用 $3\lambda+2\mu=E/(1-2\nu)$ 得

$$
p_{\mathrm c}=-(3\lambda+2\mu)a
=\frac{3-\nu}{10(1-\nu)}\,\rho gR.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The force of gravity on unit mass in a spherical body is $-\mathbf{gr} / R$ . Substituting this expression in place of $\mathbf{g}$ in equation (7.3), we obtain the following equation for the radial displacement:

$$
\frac {E (1 - \sigma)}{(1 + \sigma) (1 - 2 \sigma)} \frac {\mathrm{d}}{\mathrm{d} r} \left(\frac {1}{r ^ {2}} \frac {\mathrm{d} (r ^ {2} u)}{\mathrm{d} r}\right) = \rho g \frac {r}{R}.
$$

The solution finite for $r = 0$ which satisfies the condition $\sigma_{rr} = 0$ for $r = R$ is

$$
u = - \frac {g \rho R (1 - 2 \sigma) (1 + \sigma)}{1 0 E (1 - \sigma)} r \left(\frac {3 - \sigma}{1 + \sigma} - \frac {r ^ {2}}{R ^ {2}}\right).
$$

It should be noticed that the substance is compressed $(u_{rr} < 0)$ inside a spherical surface of radius $R\sqrt{\{(3-\sigma)/3(1+\sigma)\}}$ and stretched outside it $(u_{rr} > 0)$ . The pressure at the centre of the sphere is $(3-\sigma)g\rho R/10(1-\sigma)$ .

---
