## 题面

> [中文第 8 卷 · §30 · 第 2 题 · 原书 PDF 第 161 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s30-problems.tex) / [英文第 8 卷 · §30 · 第 2 题 · 原书 PDF 第 126 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s30-problems.tex)

求半径为 $a$ 的圆形线电流所产生的磁场。本节第 1—4 题均假定处处 $\mu=1$，采用高斯单位制。

## 解答

### 解题思路

先把观察点放在一个便于投影的子午面内。圆周上成对线元对矢势的非方位分量相互抵消，因而只需求一个标量函数 $A_\varphi(r,z)$。圆周积分的分母可化成完全椭圆积分的标准形式，再对矢势取旋度。

### 将矢势化为完全椭圆积分

取圆心为原点，电流环位于 $z=0$ 平面。规定从 $+z$ 方向看，电流 $J$ 沿逆时针方向流动。由轴对称性，可取观察点为 $\boldsymbol x=(r,0,z)$，用 $\alpha$ 表示源点的方位角。源点到观察点的距离以及电流线元分别为

$$
R=\sqrt{a^2+r^2+z^2-2ar\cos\alpha},
\qquad
\mathrm d\boldsymbol l'
=a(-\sin\alpha,\cos\alpha,0)\,\mathrm d\alpha.
$$

在 $\mu=1$ 时，线电流的矢势为 $\boldsymbol A=(J/c)\oint \mathrm d\boldsymbol l'/R$，其中 $c$ 为光速。被积函数中的 $x$ 分量在 $\alpha\mapsto 2\pi-\alpha$ 时变号，$y$ 分量则不变。观察点的 $y$ 方向恰是方位方向，因此

$$
\boldsymbol A=A_\varphi(r,z)\,\boldsymbol e_\varphi,
\qquad
A_\varphi=\frac{2Ja}{c}\int_0^\pi
\frac{\cos\alpha\,\mathrm d\alpha}
{\sqrt{a^2+r^2+z^2-2ar\cos\alpha}}.
$$

记

$$
D=(a+r)^2+z^2,\qquad D_-=(a-r)^2+z^2,\qquad
m=k^2=\frac{4ar}{D},\qquad 1-m=\frac{D_-}{D}.
$$

令 $\theta=(\pi-\alpha)/2$，则 $\cos\alpha=2\sin^2\theta-1$，而 $R=\sqrt D\sqrt{1-m\sin^2\theta}$。定义以 $k$ 为模数的完全椭圆积分

$$
K(k)=\int_0^{\pi/2}\frac{\mathrm d\theta}{\sqrt{1-k^2\sin^2\theta}},
\qquad
E(k)=\int_0^{\pi/2}\sqrt{1-k^2\sin^2\theta}\,\mathrm d\theta.
$$

从两式相减可得

$$
\int_0^{\pi/2}\frac{\sin^2\theta\,\mathrm d\theta}
{\sqrt{1-m\sin^2\theta}}=\frac{K-E}{m}.
$$

代回矢势。对 $r>0$ 且位于电流环以外的观察点，结果为

$$
A_\varphi
=\frac{4Ja}{c\sqrt D}\left(\frac{2(K-E)}{m}-K\right)
=\frac{2J\sqrt D}{cr}\,F(m),
\qquad F(m)=\left(1-\frac m2\right)K-E.
$$

### 求磁感应强度的各分量

柱坐标中的旋度给出

$$
B_\varphi=0,\qquad
B_r=-\frac{\partial A_\varphi}{\partial z},\qquad
B_z=\frac1r\frac{\partial(rA_\varphi)}{\partial r}.
$$

把 $K$ 和 $E$ 视为 $m=k^2$ 的函数。对定义积分求导可得

$$
\frac{\mathrm dE}{\mathrm dm}=\frac{E-K}{2m},
\qquad
\frac{\mathrm dK}{\mathrm dm}=\frac{E/(1-m)-K}{2m}.
$$

第二式可通过在导数积分中加入一个积分为零的全导数来验证。令 $q=1-m\sin^2\theta$，则

$$
\frac{\sin^2\theta}{q^{3/2}}
-\frac{\cos^2\theta}{(1-m)\sqrt q}
=-\frac{1}{1-m}\frac{\mathrm d}{\mathrm d\theta}
\left(\frac{\sin\theta\cos\theta}{\sqrt q}\right),
$$

右端的原函数在两个积分端点都为零。使用这两个求导公式得到

$$
F'(m)=\frac14\left(\frac{E}{1-m}-K\right),
\qquad
2mF'-F=-K+\frac{a^2+r^2+z^2}{D_-}E.
$$

由于 $\partial_zm=-2zm/D$，径向分量为

$$
B_r=\frac{2Jz}{cr\sqrt D}(2mF'-F)
=\frac{2Jz}{cr\sqrt D}
\left[-K+\frac{a^2+r^2+z^2}{D_-}E\right].
$$

对轴向分量，使用 $\partial_rm=m/r-2(a+r)m/D$ 和 $Dm=4ar$，得到

$$
\begin{aligned}
B_z
&=\frac{2J}{cr\sqrt D}
\left[(a+r)(F-2mF')+4aF'\right] \\
&=\frac{2J}{c\sqrt D}
\left[K+\frac{a^2-r^2-z^2}{D_-}E\right].
\end{aligned}
$$

### 轴线上的磁场

当 $r=0$ 时，轴对称性要求横向场为零。直接用毕奥–萨伐尔公式计算，所有源点到轴上观察点的距离都是 $\sqrt{a^2+z^2}$，且 $(\mathrm d\boldsymbol l'\times\boldsymbol R)_z=a^2\,\mathrm d\alpha$，其中 $\boldsymbol R$ 从源点指向观察点。因此

$$
\boldsymbol B(0,z)
=\frac{J}{c}\int_0^{2\pi}\frac{a^2\,\mathrm d\alpha}{(a^2+z^2)^{3/2}}\,
\boldsymbol e_z
=\frac{2\pi a^2J}{c(a^2+z^2)^{3/2}}\,\boldsymbol e_z.
$$

在圆心处，$B_z=2\pi J/(ca)$，方向与所规定电流的右手定则一致。理想线电流所在的圆周 $r=a,\ z=0$ 是磁场的奇点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the origin of cylindrical polar coordinates $r, \phi, z$ at the centre of the circle, with the angle $\phi$ measured from the plane which passes through the $z$ -axis and the point at which the field is calculated. The vector potential has only one component, $A_{\phi} = A(r,z)$ , and by formula (30.14) we have

$$
\begin{array}{l} A _ {\phi} = \frac {J}{c} \oint \frac {\cos \phi \mathrm{d} l}{R} \\ = \frac {2 J}{c} \int_ {0} ^ {n} \frac {a \cos \phi \mathrm{d} \phi}{\sqrt {(a ^ {2} + r ^ {2} + z ^ {2} - 2 a r \cos \phi)}}. \end{array}
$$

Putting $\theta = \frac{1}{2} (\phi -\pi)$ , we find

$$
A _ {\phi} = \frac {4 J}{c k} \sqrt {\frac {a}{r}} [ (1 - \frac {1}{2} k ^ {2}) K - E ],
$$

where $k^2 = 4ar / [(a + r)^2 + z^2]$ , and $K$ and $E$ are complete elliptic integrals of the first and second kinds:

$$
K = \int_ {0} ^ {\frac {1}{2} \pi} \frac {\mathrm{d} \theta}{\sqrt {(1 - k ^ {2} \sin^ {2} \theta)}}, E = \int_ {0} ^ {\frac {1}{2} \pi} \sqrt {(1 - k ^ {2} \sin^ {2} \theta) \mathrm{d} \theta}.
$$

The components of the induction are

$$
B _ {\phi} = 0,
$$

$$
B _ {r} = - \frac {\partial A _ {\phi}}{\partial z} = \frac {J}{c} \frac {2 z}{r \sqrt {[ (a + r) ^ {2} + z ^ {2} ]}} \left[ - K + \frac {a ^ {2} + r ^ {2} + z ^ {2}}{(a - r) ^ {2} + z ^ {2}} E \right],
$$

$$
B _ {\mathrm{g}} = \frac {1}{r} \frac {\partial}{\partial r} (r A _ {\phi}) = \frac {J}{c} \frac {2}{\sqrt {[ (a + r) ^ {2} + z ^ {2} ]}} \left[ K + \frac {a ^ {2} - r ^ {2} - z ^ {2}}{(a - r) ^ {2} + z ^ {2}} E \right].
$$

Here we have used the easily verified formulae

$$
\frac {\partial K}{\partial k} = \frac {E}{k (1 - k ^ {2})} - \frac {K}{k}, \quad \frac {\partial E}{\partial k} = \frac {E - K}{k}.
$$

On the axis $(r = 0)$ we have $B_{r} = 0$ , $B_{z} = 2\pi a^{2}J / c(a^{2} + z^{2})^{3 / 2}$ , as can also be found by a straightforward calculation.

<!-- Source footnote, PDF p. 125 -->
‡ In Problems 1–4, μ = 1.

---
