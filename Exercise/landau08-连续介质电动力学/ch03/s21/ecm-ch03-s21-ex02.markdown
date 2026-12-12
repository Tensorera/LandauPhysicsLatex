## 题面

> [中文第 8 卷 · §21 · 第 2 题 · 原书 PDF 第 133 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch03-ex-s21-problems.tex) / [英文第 8 卷 · §21 · 第 2 题 · 原书 PDF 第 102 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch03-ex-s21-problems.tex)

如图 15，电流 $J$ 从均匀导电球表面的一极 $O$ 流入，从直径另一端的极点 $O'$ 流出。除这两个点接触外，球面绝缘。求球内的稳恒电势分布。

## 解答

### 解题思路

先用两个反号的 $1/R$ 项提供正确的入流和出流，再添加一个在球内调和的修正项，使球面其余各点的法向电流为零。球面上 $1/R$ 的径向导数恰好与 $1/R$ 本身成正比，因此修正项可用径向积分构造。

### 点接触强度和球面条件

设球半径为 $a$，电导率为 $\sigma$，球坐标的极轴指向入流点 $O$。观察点为 $(r,\theta)$，它到 $O$ 和 $O'$ 的距离分别为

$$
R_1=\sqrt{a^2+r^2-2ar\cos\theta},\qquad
R_2=\sqrt{a^2+r^2+2ar\cos\theta}.
$$

两处交叉项的符号由两个极点的位置决定。英文 OCR 中把两式合写成了同一符号，无法区分两个距离。

球内满足 $\boldsymbol j=-\sigma\nabla\varphi$ 和 $\nabla\cdot\boldsymbol j=0$，所以 $\Delta\varphi=0$。在入流点附近，若 $\varphi\sim K/R_1$，则沿远离 $O$ 的方向 $j_R\sim\sigma K/R_1^2$。半径为 $R_1$ 的小球在导体内所截出的球冠面积趋近于 $2\pi R_1^2$，故流入球内的电流趋于 $2\pi\sigma K$。令其等于 $J$，并在出流点取相反的符号，写成

$$
\varphi=\frac{J}{2\pi\sigma}(f+\psi),\qquad
f=\frac{1}{R_1}-\frac{1}{R_2},
$$

其中 $\psi$ 在球内调和。对球面上的非接触点，有 $R_{1,2}^2=2a(a\mp a\cos\theta)$，从而

$$
\left.\partial_r\frac{1}{R_{1,2}}\right|_{r=a}
=-\left.\frac{r\mp a\cos\theta}{R_{1,2}^3}\right|_{r=a}
=-\frac{1}{2aR_{1,2}}.
$$

所以绝缘条件 $\partial_r\varphi=0$ 要求 $\partial_r\psi=f/(2a)$ 于 $r=a$ 成立。

### 构造调和修正项并积分

取

$$
\psi(r,\theta)=\frac12\int_0^r f(s,\theta)\frac{\mathrm ds}{s}.
$$

于是 $\partial_r\psi=f/(2r)$，正好满足所需的球面条件。为了验证它在球内调和，将积分变量改为 $t=s/r$，得 $\psi(\boldsymbol r)=\tfrac12\int_0^1 f(t\boldsymbol r)\,\mathrm dt/t$。对每个固定的 $t>0$，$\Delta_{\boldsymbol r}f(t\boldsymbol r)=t^2(\Delta f)(t\boldsymbol r)=0$。又因 $f(\boldsymbol 0)=0$，积分在 $t=0$ 收敛，在任一球内紧区域都可在积分号下求导。因此 $\Delta\psi=0$。

对 $0<\theta<\pi$，令 $t=a/s$，径向积分变为

$$
\psi
=\frac{1}{2a}\int_{a/r}^{\infty}
\left[
\frac{1}{\sqrt{(t-\cos\theta)^2+\sin^2\theta}}
-\frac{1}{\sqrt{(t+\cos\theta)^2+\sin^2\theta}}
\right]\mathrm dt.
$$

两项的反双曲正弦原函数之差在 $t\to\infty$ 时趋于零。用 $\operatorname{arsinh}z=\ln(z+\sqrt{1+z^2})$ 化简下限处的结果，得到

$$
\boxed{
\varphi(r,\theta)=\frac{J}{2\pi\sigma}
\left[
\frac{1}{R_1}-\frac{1}{R_2}
+\frac{1}{2a}
\ln\frac{a+r\cos\theta+R_2}{a-r\cos\theta+R_1}
\right]}.
$$

此式在球内的两条极轴上也直接适用，且取定了 $\varphi(0)=0$。交换两极时 $R_1$ 与 $R_2$ 互换，对数的分子与分母也互换，电势变号。修正项在接触点至多有对数奇性，其梯度为 $O(1/R_{1,2})$，在趋于零的小球冠上的电流通量也趋于零。因此两个接触点的净电流仍为 $J$ 和 $-J$。材料中所说的修正项“没有极点”，在这里指没有额外的 $1/R$ 型点源项，接触点处仍允许这一较弱的对数奇性。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Near $O$ and $O'$ (Fig. 15) the potential must be of the forms $\phi = J / 2\pi \sigma R_1$ and $\phi = -J / 2\pi \sigma R_2$ respectively, $R_1$ and $R_2$ being the distances from $O$ and $O'$ . These functions satisfy Laplace's equation, and the integrals $-\sigma \int \mathrm{grad}\phi \cdot \mathrm{d}f$ over infinitesimal caps about $O$ and $O^{\prime}$ are equal to $\pm J$ . We seek the potential at an arbitrary point $P$ in the sphere in the form

<!-- Source PDF p. 103 -->

<!-- Source figure: PDF p. 103, v08_0001_0160, block 1899, bbox [290, 69, 604, 313] -->
FIG. 15

$$
\phi = \frac {J}{2 \pi \sigma} \left\{\frac {1}{R _ {1}} - \frac {1}{R _ {2}} + \psi \right\},
$$

where $\psi$ is a solution of Laplace's equation having no poles in or on the sphere. It is evident from symmetry that $\psi$ , like $\phi$ , is a function of the spherical polar coordinates $r$ and $\theta$ only.

On the surface of the sphere $(r = a)$ we must have $\partial \phi / \partial r = 0$ . Differentiating, we find the boundary condition on $\psi$ :

$$
\frac {\partial \psi}{\partial r} = \frac {1}{2 a} \left(\frac {1}{R _ {1}} - \frac {1}{R _ {2}}\right) \text { for } r = a.
$$

If $f(r, \theta)$ is any solution of Laplace's equation, then the function

$$
\int_ {0} ^ {r} \frac {f (r , \theta)}{r} \mathrm{d} r
$$

is also a solution.† Comparing this with the above boundary condition, we see that the condition is met by the solution

$$
\psi = \frac {1}{2} \int_ {0} ^ {r} \left(\frac {1}{R _ {1}} - \frac {1}{R _ {2}}\right) \frac {\mathrm{d} r}{r}.
$$

Substituting $R_{1,2} = \sqrt{(a^2 + r^2 + 2ar\cos\theta)}$ and effecting the integration, we have finally

$$
\phi = \frac {J}{2 \pi \sigma} \left\{\frac {1}{R _ {1}} - \frac {1}{R _ {2}} + \frac {1}{2 a} \left(\sinh^ {- 1} \frac {a + r \cos \theta}{r \sin \theta} - \sinh^ {- 1} \frac {a - r \cos \theta}{r \sin \theta}\right) \right\},
$$

if $\phi = 0$ when $r = 0$ .

<!-- Source footnote, PDF p. 103 -->
$^{\dagger}$ This is easily seen either by direct calculation or from the fact that any solution $f(r, \theta)$ of Laplace's equation depending only on r and $\theta$ can be written $f = \Sigma c_{n} r^{n} P_{n} (\cos \theta)$ , where the $c_{n}$ are constants and the $P_{n}$ are Legendre polynomials.

---
