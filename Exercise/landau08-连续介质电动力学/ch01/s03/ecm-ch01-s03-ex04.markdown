## 题面

> [中文第 8 卷 · §3 · 第 4 题 · 原书 PDF 第 36 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex) / [英文第 8 卷 · §3 · 第 4 题 · 原书 PDF 第 29 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex)

求导体表面细圆锥形尖端附近的电场。设圆锥的全顶角为 $2\theta_0$，其中 $\theta_0\ll1$。

## 解答

### 解题思路

以锥顶为原点，将电势变化写成径向幂 $r^n$ 与角函数的乘积。径向幂次由锥面上的零电势条件确定。对于细尖锥，角函数在大部分场区内接近常量，但在小极角处积累的对数变化足以使它在锥面上降到零。

### 从锥面边界条件求指数

取圆锥轴为极轴，指向导体锥体内部，场区为 $\theta_0<\theta\le\pi$。令 $u=\varphi-\varphi_s$，其中 $\varphi_s$ 是导体电势。最低角向模式可取为轴对称模式。角向拉普拉斯算符在这一圆形边界下具有旋转对称性，其最低 Dirichlet 本征函数可取为处处同号，且在旋转下不变。若这一模式被外场激发，令 $u=A r^nf(\theta)$，代入拉普拉斯方程得

$$
\frac{1}{\sin\theta}\frac{d}{d\theta}
\left(\sin\theta\,f'(\theta)\right)+n(n+1)f(\theta)=0,
\qquad
f(\theta_0)=0.
$$

还要求 $f$ 在背向圆锥的轴 $\theta=\pi$ 上正则。把 $f(\pi)$ 归一化为 $1$，在远离小极角的区域取 $f=1+\psi$，并保留 $n$ 的一阶项，

$$
\frac{d}{d\theta}\left(\sin\theta\,\psi'\right)=-n\sin\theta.
$$

积分时利用 $\sin\theta\,\psi'\to0$ 于 $\theta=\pi$，得到

$$
\sin\theta\,\psi'=n(1+\cos\theta),
\qquad
\psi(\theta)=2n\ln\sin\frac{\theta}{2}.
$$

在 $\theta$ 接近 $\theta_0$ 时，$\psi$ 可以达到一阶大小。此时角向方程在小极角区的主部为 $(\theta f')'=0$，因为被略去的项在乘上 $\sin\theta$ 后约为 $n(n+1)\theta f$。这个主部仍给出对数形式，与外部近似的 $1+2n\ln\theta$ 相匹配。要求 $f(\theta_0)=0$，便有

$$
\boxed{n\sim \frac{1}{2\ln(1/\theta_0)}}.
$$

### 核对对数内的常数与场强

一阶匹配只确定大对数的领先贡献。要核对更精确写法中的因子 $2$，可利用正则角解 $f(\theta)=P_n(-\cos\theta)$，其中 $P_n$ 为第一类勒让德函数。设 $t=\sin^2(\theta/2)$，则

$$
P_n(-\cos\theta)={}_2F_1(-n,1+n;1;1-t).
$$

此超几何函数的前两个参数之和为 $1$，在 $t\to0$ 时具有对数项。它的展开中，乘去公共因子 $1/[\Gamma(-n)\Gamma(1+n)]$ 后，前两项为

$$
-\ln t+2\Psi(1)-\Psi(-n)-\Psi(1+n),
$$

其中 $\Psi$ 是伽马函数的对数导数。由 $\Psi(-n)=\Psi(1-n)+1/n$，以及 $\Psi(1-n)+\Psi(1+n)=2\Psi(1)+O(n^2)$，锥面上的零点满足 $1/n=\ln(1/t_0)+O(n^2)$，其中 $t_0=\sin^2(\theta_0/2)$，且此处省略了随 $t_0$ 更快趋于零的项。因此保留对数内常数时可写成

$$
n\simeq \frac{1}{2\ln(2/\theta_0)}.
$$

对固定的小开角，径向幂次以 $P_n(-\cos\theta_0)=0$ 的最小正根为准。电场的首项为

$$
E_r\simeq -Anr^{n-1}f(\theta),\qquad
E_\theta\simeq -Ar^{n-1}f'(\theta),\qquad E_\phi\simeq0.
$$

因 $0<n\ll1$，场强一般按 $r^{-(1-n)}$ 发散，指数接近 $-1$。振幅 $A$ 由全局场确定，若最低模式的振幅为零，则由实际被激发的最低模式决定近尖端行为。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take spherical polar coordinates, with the origin at the vertex of the cone and the polar axis along the axis of the cone. Let the angle of the cone be $2\theta_0 \ll 1$ , so that the region outside the conductor corresponds to polar angles in the range $\theta_0 \leqslant \theta \leqslant \pi$ . As in Problem 3, we seek a solution for the variable part of the potential, which is symmetrical about the axis, in the form

$$
\phi = r ^ {n} f (\theta),\tag{1}
$$

with the smallest possible value of $n$ . Laplace's equation

$$
\frac {1}{r ^ {2}} \frac {\partial}{\partial r} \left(r ^ {2} \frac {\partial \phi}{\partial r}\right) + \frac {1}{r ^ {2} \sin \theta} \frac {\partial}{\partial \theta} \left(\sin \theta \frac {\partial \phi}{\partial \theta}\right) = 0,
$$

after substitution of (1), gives

$$
\frac {1}{\sin \theta} \frac {\mathrm{d}}{\mathrm{d} \theta} \left(\sin \theta \frac {\mathrm{d} f}{\mathrm{d} \theta}\right) + n (n + 1) f = 0.\tag{2}
$$

The condition of constant potential on the surface of the cone means that we must have $f(\theta_0) = 0$ .

For small $\theta_0$ we seek a solution by assuming that $n \ll 1$ and $f(\theta)$ is of the form constant $\times [1 + \psi(\theta)]$ , where $\psi \ll 1$ . (For $\theta_0 \to 0$ , i.e. an infinitely sharp point, we should expect that $\phi$ tends to a constant almost everywhere near the cone.) The equation for $\psi$ is

$$
{\frac {1}{\sin \theta}} {\frac {\mathrm{d}}{\mathrm{d} \theta}} \biggl (\sin \theta {\frac {\mathrm{d} \psi}{\mathrm{d} \theta}} \biggr) = - n.\tag{3}
$$

The solution having no singularities outside the cone (in particular, at $\theta = \pi$ ) is $\psi (\theta) = 2n\log \sin \frac{1}{2}\theta$

For $\theta \sim \theta_0 \ll 1$ , $\psi$ is no longer small. Nevertheless, this expression remains valid, since the second term in equation (2) may be neglected because $\theta$ is small. To determine the constant $n$ in the first approximation we must require that the function $f = 1 + \psi$ vanish for $\theta = \theta_0$ . Thus $\dagger n = -1/2 \log \theta_0$ . The field increases to infinity as $r^{-(i-n)}$ in the neighbourhood of the vertex, i.e. essentially as $1/r$ .

<!-- Source footnote, PDF p. 29 -->
$\dagger$ A more exact formula $n = 1/2 \log(2/\theta_0)$ , containing a coefficient in the (large) logarithm, cannot really be obtained by the simple method given here. A more rigorous calculation, however, leads, as it happens, to this same formula.

---
