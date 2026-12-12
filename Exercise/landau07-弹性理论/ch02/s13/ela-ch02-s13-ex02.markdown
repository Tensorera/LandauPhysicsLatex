## 题面

> [中文第 7 卷 · §13 · 第 2 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s13-problems.tex) / [英文第 7 卷 · §13 · 第 2 题 · 原书 PDF 第 65 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s13-problems.tex)

半无限薄板有一条直线边界。在板边缘的一点施加一个位于板平面内的集中力，求板的形变。图 6 中，力的方向与板边缘的内法线成角 $\alpha$。

## 解答

### 解题思路

以加载点为极点。集中力须由任意小半圆弧上的应力合力来平衡，而弧长与半径 $r$ 成正比，因此可以从按 $1/r$ 变化的应力入手。先由自由边界和合力条件确定应力，再通过平面应力的胡克定律和极坐标应变关系求位移。

### 求应力并确定集中力的系数

设 $h$ 为板厚，$F$ 为总集中力除以 $h$，$E$ 为杨氏模量，$\nu$ 为泊松比。以力的方向为极角 $\varphi=0$，取有向角 $\alpha$ 使内法线位于 $\varphi=-\alpha$，则板占据的角域为

$$
-\frac{\pi}{2}-\alpha\leq \varphi\leq \frac{\pi}{2}-\alpha.
$$

引入艾里应力函数 $\chi$。极坐标下的应力分量为

$$
\sigma_{rr}=\frac{1}{r}\frac{\partial\chi}{\partial r}
+\frac{1}{r^2}\frac{\partial^2\chi}{\partial\varphi^2},
\qquad
\sigma_{\varphi\varphi}=\frac{\partial^2\chi}{\partial r^2},
\qquad
\sigma_{r\varphi}=-\frac{\partial}{\partial r}
\left(\frac{1}{r}\frac{\partial\chi}{\partial\varphi}\right).
$$

两条边界射线的法向沿 $\mathbf e_\varphi$ 或其反向，所以在加载点以外有 $\sigma_{\varphi\varphi}=\sigma_{r\varphi}=0$。取 $\chi=rf(\varphi)$ 时，这两个应力分量处处为零，而 $\sigma_{rr}=(f+f'')/r$。

无体力、均匀各向同性薄板中的应力函数满足 $\Delta^2\chi=0$。极坐标拉普拉斯算符的角向项须带有 $1/r^2$，给定英文材料在这一项漏了该因子。将 $\chi=rf$ 代入，得到

$$
\Delta\chi=\frac{f+f''}{r},
\qquad
\Delta^2\chi=\frac{f''''+2f''+f}{r^3}=0.
$$

因此 $f$ 是 $\cos\varphi$、$\sin\varphi$、$\varphi\sin\varphi$、$\varphi\cos\varphi$ 的线性组合。前两项满足 $f+f''=0$，对应零应力。后两项分别给出与 $\cos\varphi$、$\sin\varphi$ 成正比的径向应力，故可写为

$$
\sigma_{rr}=\frac{C\cos\varphi+D\sin\varphi}{r}.
$$

截取以加载点为圆心的小半圆。圆弧上的外法向沿 $\mathbf e_r$，单位厚度弧元所受的力为 $\sigma_{rr}\mathbf e_r\,r\,\mathrm d\varphi$。在长度为 $\pi$ 的角区间上，$\cos^2\varphi$ 和 $\sin^2\varphi$ 的积分均为 $\pi/2$，而 $\sin\varphi\cos\varphi$ 的积分为零。于是圆弧合力沿加载方向和垂直于加载方向的分量分别为 $\pi C/2$ 和 $\pi D/2$。它们必须等于 $-F$ 和 $0$，从而

$$
\chi=-\frac{F}{\pi}r\varphi\sin\varphi,
\qquad
\sigma_{rr}=-\frac{2F}{\pi r}\cos\varphi,
\qquad
\sigma_{r\varphi}=\sigma_{\varphi\varphi}=0.
$$

应力是纯径向的。在 $\cos\varphi>0$ 的区域为压应力，在 $\cos\varphi<0$ 的区域为拉应力，因此斜向加载时不能笼统称为径向压力。非零等应力线满足 $r=d\cos\varphi$，其中 $d$ 是由应力值决定的常数。其位于板内的部分是过加载点、圆心在力的作用线上的圆弧，如图 6 所示。

### 由应变积分求位移

记 $k=2F/(\pi E)$。平面应力的胡克定律给出

$$
\varepsilon_{rr}=-\frac{k}{r}\cos\varphi,
\qquad
\varepsilon_{\varphi\varphi}=\frac{\nu k}{r}\cos\varphi,
\qquad
\varepsilon_{r\varphi}=0.
$$

由 $\varepsilon_{rr}=\partial_r u_r$，引入任意参考长度 $a$，得到 $u_r=-k\cos\varphi\ln(r/a)+A(\varphi)$。再用剪应变关系积分，其中撇号表示对 $\varphi$ 求导，

$$
\begin{aligned}
0=2\varepsilon_{r\varphi}
&=\frac{\partial u_\varphi}{\partial r}
-\frac{u_\varphi}{r}
+\frac{1}{r}\frac{\partial u_r}{\partial\varphi},\\
u_\varphi
&=k\sin\varphi\ln\frac{r}{a}+A'(\varphi)+k\sin\varphi+rB(\varphi).
\end{aligned}
$$

代入 $\varepsilon_{\varphi\varphi}=(\partial_\varphi u_\varphi+u_r)/r$，分别比较 $1/r$ 项和常数项，得

$$
A''+A=-(1-\nu)k\cos\varphi,
\qquad B'=0.
$$

$A$ 的齐次解对应两个刚体平移分量，常数 $B$ 对应刚体转动。选取 $A=-(1-\nu)k\varphi\sin\varphi/2$ 和 $B=0$，得到

$$
\begin{aligned}
u_r&=-k\cos\varphi\ln\frac{r}{a}
-\frac{(1-\nu)k}{2}\varphi\sin\varphi,\\
u_\varphi&=k\sin\varphi\ln\frac{r}{a}
+\nu k\sin\varphi
+\frac{(1-\nu)k}{2}\bigl(\sin\varphi-\varphi\cos\varphi\bigr).
\end{aligned}
$$

当力的正向射线位于板内或板边时，这组位移在 $(r,\varphi)=(a,0)$ 为零。固定这一个点仍允许绕该点作刚体转动，所以上式还采用了 $B=0$ 的转动约定。理想点载荷在 $r=0$ 产生应力和位移奇异性，线弹性位移公式适用于加载点之外的小应变区域。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take polar co-ordinates, with the angle $\phi$ measured from the direction of the applied force; it takes values from $-( \frac{1}{2} \pi + \alpha)$ to $\frac{1}{2} \pi - \alpha$ , where $\alpha$ is the angle between the direction of the force and the normal to the edge of the plate (Fig. 6). At every point of the edge except that where the force is applied (the origin) we must have $\sigma_{\phi \phi} = \sigma_{r \phi} = 0$ . Using the expressions for $\sigma_{\phi \phi}$ and $\sigma_{r \phi}$ obtained in §7, Problem 11, we find that the stress function must therefore satisfy the conditions

$$
\frac {\partial \chi}{\partial r} = \text { constant }, \quad \frac {1}{r} \frac {\partial \chi}{\partial \phi} = \text { constant }, \text { for } \phi = - (\frac {1}{2} \pi + \alpha), (\frac {1}{2} \pi - \alpha).
$$

Both conditions are satisfied if $\chi = rf(\phi)$ . With this substitution, the biharmonic equation

$$
\left\{\frac {1}{r} \frac {\partial}{\partial r} \left(r \frac {\partial}{\partial r}\right) + \frac {\partial^ {2}}{\partial \phi^ {2}} \right\} ^ {2} \chi = 0
$$

gives solutions for $f(\phi)$ of the forms $\sin\phi$ , $\cos\phi$ , $\phi\sin\phi$ , $\phi\cos\phi$ . The first two of these lead to stresses which are zero identically. The solution which gives the correct value for the force applied at the origin is

$$
\chi = - (F / \pi) r \phi \sin \phi , \quad \sigma_ {r r} = - (2 F / \pi r) \cos \phi , \quad \sigma_ {r \phi} = \sigma_ {\phi \phi} = 0,\tag{1}
$$

where F is the force per unit thickness of the plate. For, projecting the internal stresses on directions parallel and perpendicular to the force F, and integrating over a small semicircle centred at the origin (whose radius then tends to zero), we obtain

$$
\int \sigma_ {r r} r \cos \phi d \phi = - F,
$$

$$
\int \sigma_ {r r} r \sin \phi \mathrm{d} \phi = 0,
$$

i.e. the values required to balance the external force applied at the origin.

Formulae (1) determine the required stress distribution. It is purely radial: only a radial compression force acts on any area perpendicular to the radius. The lines of equal stress are the circles $r = d \cos \phi$ , which pass through the origin and whose centres lie on the line of action of the force F (Fig. 6).

The components of the strain tensor are $u_{rr} = \sigma_{rr}/E$ , $u_{\phi\phi} = -\sigma\sigma_{rr}/E$ , $u_{r\phi} = 0$ . From these we find by integration (using the expressions (1.8) for the components $u_{ik}$ in polar coordinates) the displacement vector:

$$
u _ {r} = - \frac {2 F}{\pi E} \log (r / a) \cos \phi - \frac {(1 - \sigma) F}{\pi E} \phi \sin \phi ,
$$

$$
u _ {\phi} = \frac {2 \sigma F}{\pi E} \sin \phi + \frac {2 F}{\pi E} \log (r / a) \sin \phi + \frac {(1 - \sigma) F}{\pi E} (\sin \phi - \phi \cos \phi).
$$

Here the constants of integration have been chosen so as to give zero displacement (translation and rotation) of the plate as a whole: an arbitrarily chosen point at a distance a from the origin on the line of action of the force is assumed to remain fixed.

Using the solution obtained above, we can obtain the solution for any distribution of forces acting on the edge of the plate (cf. §8). It is, of course, inapplicable in the immediate neighbourhood of the origin.

---
