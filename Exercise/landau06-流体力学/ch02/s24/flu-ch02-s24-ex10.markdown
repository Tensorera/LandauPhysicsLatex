## 题面

> [中文第 6 卷 · §24 · 第 10 题 · 原书 PDF 第 116 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex) / [英文第 6 卷 · §24 · 第 10 题 · 原书 PDF 第 103 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex)

半径为 $R$ 的球体在原先静止、向无穷远延伸的黏性流体中绕一直径作小振幅简谐旋转振动。求流体作用在球体上的力矩。

本节各题沿用式 (24.4) 的定义。设 $\omega>0$ 为角频率，$\rho$ 为流体密度，$\eta$ 为动力黏度，$\nu=\eta/\rho$ 为运动黏度。在时间因子取 $\mathrm e^{-\mathrm i\omega t}$ 的约定下，

$$
\delta=\sqrt{\frac{2\nu}{\omega}},
\qquad
k=\frac{1+\mathrm i}{\delta}.
$$

## 解答

### 解题思路

球面速度沿纬线方向，且与到转轴的距离成正比。可把流速写成刚体转动速度乘一个径向函数，用球面无滑移和远处静止确定该函数，再由球面切应力积分求力矩。

### 求球外流速

取转轴为极轴，令 $\boldsymbol\Omega(t)=\boldsymbol\Omega_0\mathrm e^{-\mathrm i\omega t}$ 为球体的复角速度。以下速度和力矩均取实部作为物理量。流动轴对称，在线性近似下只有方位速度。该方向没有压强梯度，产生离心效应的对流惯性项是二阶小量，因此速度满足 $\partial_t\boldsymbol v=\nu\nabla^2\boldsymbol v$。

令 $r=|\boldsymbol r|$，取径向标量函数 $f(r)$，写成

$$
\boldsymbol v=\nabla\times(f\boldsymbol\Omega)
=-\frac{f'(r)}{r}\,\boldsymbol\Omega\times\boldsymbol r.
$$

这个形式自动满足不可压缩条件。代入运动方程，利用 $k^2=\mathrm i\omega/\nu$，得到 $\nabla^2 f+k^2 f=\text{常数}$。给 $f$ 加一常数不改变流速，可将右端取为零。径向方程化为 $(rf)''+k^2(rf)=0$。由于 $\operatorname{Im}k>0$，在无穷远衰减的解为 $f=a\mathrm e^{\mathrm i kr}/r$，其中指数中的距离是 $r$。

记 $\boldsymbol v=H(r)\boldsymbol\Omega\times\boldsymbol r$。球面无滑移要求 $H(R)=1$。对 $f$ 求导并归一化，得

$$
H(r)=\left(\frac Rr\right)^3
\frac{1-\mathrm i kr}{1-\mathrm i kR}
\,\mathrm e^{\mathrm i k(r-R)}.
$$

### 由球面切应力求力矩

以 $\theta$ 表示从转轴量起的极角，以 $\Omega$ 表示角速度沿轴的有符号分量。方位速度为 $v_\varphi=\Omega r\sin\theta\,H(r)$。在球面上，外侧流体施于球体的方位牵引为

$$
\sigma_{r\varphi}(R)
=\eta\left(\frac{\partial v_\varphi}{\partial r}-\frac{v_\varphi}{r}\right)_{r=R}
=\eta\Omega R\sin\theta\,H'(R).
$$

切应力乘力臂 $R\sin\theta$ 后在球面上积分。用 $\int_0^\pi\sin^3\theta\,\mathrm d\theta=4/3$，得到沿转轴的复力矩

$$
M=\frac{8\pi}{3}\eta R^4\Omega H'(R),
\qquad
R H'(R)=-3+\frac{k^2R^2}{1-\mathrm i kR}.
$$

令 $q=R/\delta$，则 $k^2R^2=2\mathrm i q^2$，$1-\mathrm i kR=1+q-\mathrm i q$。分子、分母同乘 $1+q+\mathrm i q$，得

$$
M=-\frac{8\pi}{3}\eta R^3\Omega\,
\frac{3+6q+6q^2+2q^3-2\mathrm i q^2(1+q)}
     {1+2q+2q^2}.
$$

### 低频与高频极限

当 $q\to0$ 时，$H(r)\to (R/r)^3$，因而 $M\to-8\pi\eta R^3\Omega$，即匀速转动时的黏性阻力矩。当 $q\gg1$ 时，$R H'(R)\sim(-1+\mathrm i)q$，所以

$$
M\sim\frac{4\sqrt 2}{3}\pi R^4\sqrt{\eta\rho\omega}\,
(\mathrm i-1)\Omega.
$$

也可直接用平面振荡边界层核对。令 $y=r-R$ 为从球面指向外侧流体的距离。局部壁速为 $u=\Omega R\sin\theta$，边界层内的速度近似为 $u\mathrm e^{\mathrm i ky}$，流体施于壁面的牵引为 $\eta\mathrm i k u$。把它乘力臂并积分，得到 $M\sim(8\pi/3)\eta R^4\mathrm i k\Omega$。因此英文材料高频式中根号的范围有误。相位因子 $\mathrm i-1$ 来自 $\mathrm i k\delta$，应整个置于根号外。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For the same reasons as in §20, Problem 1, the pressure-gradient term can be omitted from the equation of motion, so that we have $\partial v / \partial t = v \triangle v$ . We seek a solution in the form $v = \text{curl} f \Omega_0 e^{-i\omega t}$ , where $\Omega = \Omega_0 e^{-i\omega t}$ is the angular velocity of rotation of the sphere. We then obtain for $f$ , instead of the equation $\triangle f = \text{constant}$ ,

$$
\widehat {\Delta} f + k ^ {2} f = \text { constant }.
$$

Omitting an unimportant constant term in the solution of this equation, we find $f = ae^{ikr}/r$ , taking the solution which vanishes at infinity. The constant a is determined from the boundary condition that $v = \Omega \times r$ at the surface of the sphere. The result is

$$
f = \frac {R ^ {3}}{r (1 - i k R)} e ^ {i k (r - R)}, \quad \mathbf {v} = (\boldsymbol {\Omega} \times \mathbf {r}) \left(\frac {R}{r}\right) ^ {3} \frac {1 - i k r}{1 - i k R} e ^ {i k (r - R)},
$$

where $R$ is the radius of the sphere. A calculation like that in §20, Problem 1, gives the following expression for the moment of the forces exerted on the sphere by the fluid:

$$
M = - \frac {8 \pi}{3} \eta R ^ {3} \Omega \frac {3 + 6 R / \delta + 6 (R / \delta) ^ {2} + 2 (R / \delta) ^ {3} - 2 i (R / \delta) ^ {2} (1 + R / \delta)}{1 + 2 R / \delta + 2 (R / \delta) ^ {2}}.
$$

For $\omega \to 0$ (i.e. $\delta \to \infty$ ), we obtain $M = -8\pi \eta R^3\Omega$ , corresponding to uniform rotation of the sphere (see §20, Problem 1). In the opposite limiting case $R / \delta \gg 1$ , we find

$$
M = \frac {4 \sqrt {2}}{3} \pi R ^ {4} \sqrt {(\eta \rho \omega) (i - 1)} \Omega .
$$

This expression can also be obtained directly: for $\delta \ll R$ each element of the surface of the sphere may be regarded as plane, and the frictional force acting on it is found by substituting $u = \Omega R \sin \theta$ in formula (24.6).

<!-- Source footnote, PDF p. 100 -->
† In all the Problems to this section k and δ are defined as in (24.4).

---
