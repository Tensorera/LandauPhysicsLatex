## 题面

> [中文第 6 卷 · §20 · 第 2 题 · 原书 PDF 第 88 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s20-problems.tex) / [英文第 6 卷 · §20 · 第 2 题 · 原书 PDF 第 77 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s20-problems.tex)

求动力黏度为 $\eta'$ 的球形液滴在重力作用下，在动力黏度为 $\eta$ 的流体中运动的终端速度（W. 鲁布钦斯基，1911）。考虑低雷诺数下、远处外部流体静止的情形。

## 解答

### 解题思路

终端速度由计入浮力后的重力与黏性阻力平衡决定。先在液滴静止系中，用界面处的法向速度、切向速度和切应力条件求出内外流动，再从外部应力算出阻力。

### 液滴内外的斯托克斯流

记液滴半径为 $R$，外部流体和液滴的密度分别为 $\rho$ 和 $\rho'$。在液滴静止系中，令远处外部流体速度为 $U\boldsymbol e_z$，其中 $U$ 是液滴相对远处流体的速率。取球坐标的极轴沿 $\boldsymbol e_z$。由于流动绕此轴对称且无方位速度，可引入流函数 $\psi$，令

$$
\psi=\frac{U}{2}S(r)\sin^2\theta,\qquad
v_r=\frac{1}{r^2\sin\theta}\frac{\partial\psi}{\partial\theta}
=U\frac{S}{r^2}\cos\theta,\qquad
v_\theta=-\frac{1}{r\sin\theta}\frac{\partial\psi}{\partial r}
=-U\frac{S'}{2r}\sin\theta.
$$

这样自动满足不可压缩条件。对斯托克斯方程取旋度可消去压强和恒定重力，得到 $\Delta\boldsymbol\omega=0$，其中 $\boldsymbol\omega=\nabla\times\boldsymbol v$。若记 $\mathcal L=\mathrm d^2/\mathrm dr^2-2/r^2$，则涡量只有方位分量 $\omega_\varphi=-U(\mathcal L S)\sin\theta/(2r)$。对形如 $q(r)\sin\theta\,\boldsymbol e_\varphi/r$ 的矢量作用拉普拉斯算子，得到 $(\mathcal L q)\sin\theta\,\boldsymbol e_\varphi/r$，所以 $\mathcal L(\mathcal L S)=0$。代入 $S=r^n$ 得

$$
\bigl(n(n-1)-2\bigr)\bigl((n-2)(n-3)-2\bigr)=0,
$$

四个径向幂次为 $-1,1,2,4$。在外部，$r^2$ 项给出规定的均匀来流，$r^4$ 项使远处速度发散。在内部，$r^{-1}$ 和 $r$ 项都会使速度在球心发散。于是可写成

$$
S_{\rm e}=r^2-2ar+\frac{2b}{r},
\qquad
S_{\rm i}=-Ar^2-Br^4.
$$

下标 $\rm e$ 和 $\rm i$ 分别表示液滴外部和内部。写 $v_r=Uf(r)\cos\theta$、$v_\theta=Ug(r)\sin\theta$，两侧的系数为

$$
\begin{aligned}
f_{\rm e}&=1-\frac{2a}{r}+\frac{2b}{r^3},
&g_{\rm e}&=-1+\frac{a}{r}+\frac{b}{r^3},\\
f_{\rm i}&=-A-Br^2,
&g_{\rm i}&=A+2Br^2.
\end{aligned}
$$

### 界面条件

在液滴静止系中，球形界面两侧的法向速度均为零。对表面张力均匀的洁净界面，切向速度与切应力连续。设某一侧的动力黏度为 $\mu$，球坐标中的切应力为

$$
\sigma_{r\theta}
=\mu\left(\frac{\partial v_\theta}{\partial r}
-\frac{v_\theta}{r}+\frac{1}{r}\frac{\partial v_r}{\partial\theta}\right)
=\mu U\left(g'-\frac{g+f}{r}\right)\sin\theta.
$$

代入两侧的 $f,g$，得到 $\sigma_{{\rm e},r\theta}=-6\eta Ub\sin\theta/r^4$ 和 $\sigma_{{\rm i},r\theta}=3\eta' UBr\sin\theta$。令 $X=a/R$、$Y=b/R^3$，在 $r=R$ 应有

$$
X-Y=\frac12,\qquad
A=-BR^2,\qquad
-1+X+Y=-A,\qquad
-6\eta Y=3\eta' BR^2.
$$

前两项来自法向速度条件，后两项依次来自切向速度和切应力连续。由此得到 $A=1/2-2Y$、$2\eta Y=\eta'A$，所以

$$
a=R\frac{2\eta+3\eta'}{4(\eta+\eta')},\qquad
b=R^3\frac{\eta'}{4(\eta+\eta')},\qquad
A=-BR^2=\frac{\eta}{2(\eta+\eta')}.
$$

法向应力平衡还包含表面张力造成的压强跃变。以下用整体受力平衡确定 $U$。

### 阻力与终端速度

把外部压强分成静水压和流动产生的压强 $p_{\rm d}$。外部径向斯托克斯方程给出

$$
\frac{\partial p_{\rm d}}{\partial r}
=\eta U\left(f_{\rm e}''+\frac{4}{r}f_{\rm e}'\right)\cos\theta
=\frac{4\eta Ua}{r^3}\cos\theta.
$$

取 $p_{\rm d}$ 在无穷远为零，得到 $p_{\rm d}=-2\eta Ua\cos\theta/r^2$。外部流动在球面上产生的法向应力为

$$
\sigma_{rr}^{\rm d}=-p_{\rm d}+2\eta\frac{\partial v_r}{\partial r}
=\eta U\left(\frac{6a}{R^2}-\frac{12b}{R^4}\right)\cos\theta.
$$

外部流体对液滴的作用力沿来流方向，因而与液滴在实验室系中的运动方向相反。将外侧应力投影到来流方向，积分得到阻力大小

$$
\begin{aligned}
F
&=2\pi R^2\int_0^\pi
\left(\sigma_{rr}^{\rm d}\cos\theta-\sigma_{{\rm e},r\theta}\sin\theta\right)
\sin\theta\,\mathrm d\theta\\
&=2\pi R^2\eta U
\left[\left(\frac{6a}{R^2}-\frac{12b}{R^4}\right)\frac{2}{3}
+\frac{6b}{R^4}\frac{4}{3}\right]\\
&=8\pi\eta Ua
=2\pi\eta UR\,\frac{2\eta+3\eta'}{\eta+\eta'}.
\end{aligned}
$$

设 $\boldsymbol g$ 为指向下方的重力加速度。液滴重力与静水浮力的合力是 $(4\pi R^3/3)(\rho'-\rho)\boldsymbol g$。令该合力与阻力平衡，终端速度矢量为

$$
\boxed{
\boldsymbol u_{\rm t}
=\frac{2R^2(\eta+\eta')(\rho'-\rho)}
{3\eta(2\eta+3\eta')}\,\boldsymbol g
}.
$$

液滴比外部流体重时下沉，比外部流体轻时上浮。按这里的密度记号，原解中含 $\rho-\rho'$ 的标量式对应取竖直向上为正。速率由上式取绝对值得到。

当 $\eta'\to\infty$ 时，阻力趋于刚性球的斯托克斯阻力 $6\pi\eta RU$。当 $\eta'\to 0$ 时，阻力趋于 $4\pi\eta RU$，为同半径、同速率刚性球阻力的 $2/3$。

### 球形近似的适用条件

设表面张力系数为 $\alpha$。要把运动引起的形变视为小量，流动应力尺度 $\eta U/R$ 应远小于毛细压强尺度 $\alpha/R$。代入终端速率的量级 $U\sim R^2|\rho'-\rho|g/\eta$，得到

$$
R^2|\rho'-\rho|g\ll\alpha.
$$

若密度差与外部流体的密度 $\rho$ 同量级，这就给出原脚注中的估计 $R\ll\sqrt{\alpha/(\rho g)}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We use a system of coordinates in which the drop is at rest. For the fluid outside the drop we again seek a solution of equation (20.5) in the form (20.6), so that the velocity has the form (20.7). For the fluid inside the drop, we have to find a solution which does not have a singularity at r = 0 (and the second derivatives of f, which determine the velocity, must also remain finite). This solution is

$$
f = \frac {1}{4} A r ^ {2} + \frac {1}{8} B r ^ {4},
$$

and the corresponding velocity is

$$
\mathbf {v} = - A \mathbf {u} + B r ^ {2} [ \mathbf {n} (\mathbf {u} \cdot \mathbf {n}) - 2 \mathbf {u} ].
$$

At the surface of the sphere† the following conditions must be satisfied. The normal velocity components outside $(\mathbf{v}_{e})$ and inside $(\mathbf{v}_{i})$ the drop must be zero:

$$
v _ {i, r} = v _ {e, r} = 0.
$$

The tangential velocity component must be continuous:

$$
v _ {i, \theta} = v _ {e, \theta},
$$

as must be the component $\sigma_{r\theta}$ of the stress tensor:

$$
\sigma_ {i, r \theta} = \sigma_ {\epsilon , r \theta^ {*}}
$$

The condition that the stress tensor components $\sigma_{rr}$ be equal need not be written down; it would determine the required velocity $u$ , which is more simply found in the manner shown below. From the above four conditions we obtain four equations for the constants $a, b, A, B$ , whose solutions are

$$
a = R \frac {2 \eta + 3 \eta^ {\prime}}{4 (\eta + \eta^ {\prime})}, \quad b = R ^ {3} \frac {\eta^ {\prime}}{4 (\eta + \eta^ {\prime})}, \quad A = - B R ^ {2} = \frac {\eta}{2 (\eta + \eta^ {\prime})}.
$$

By (20.14a), we have for the drag

$$
F = 2 \pi u \eta R (2 \eta + 3 \eta^ {\prime}) / (\eta + \eta^ {\prime}).
$$

As $\eta' \to \infty$ (corresponding to a solid sphere) this formula becomes Stokes' formula. In the limit $\eta' \to 0$ (corresponding to a gas bubble) we have $F = 4\pi u\eta R$ , i.e the drag is two-thirds of that on a solid sphere.

Equating $F$ to the force of gravity on the drop, $\frac{4}{3}\pi R^3 (\rho -\rho ')\mathbf{g}$ , we find

$$
u = \frac {2 R ^ {2} g (\rho - \rho^ {\prime}) (\eta + \eta^ {\prime})}{3 \eta (2 \eta + 3 \eta^ {\prime})}.
$$

<!-- Source footnote, PDF p. 78 -->
† We may neglect the change of shape of the drop in its motion, since this change is of a higher order of smallness. However, it must be borne in mind that, in order that the moving drop should in fact be spherical, the forces due to surface tension at its boundary must exceed the forces due to pressure differences, which tend to make the drop non-spherical. This means that we must have $\eta u / R \ll \alpha / R$ , where $\alpha$ is the surface-tension coefficient, or, substituting $u \sim R^2 g \rho / \eta$ .

<!-- Source footnote, PDF p. 78 -->
$R \ll \sqrt{(\alpha / \rho g)}$ .

---
