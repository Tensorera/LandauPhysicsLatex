## 题面

> [中文第 7 卷 · §22 · 第 4 题 · 原书 PDF 第 119 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s22-problems.tex) / [英文第 7 卷 · §22 · 第 4 题 · 原书 PDF 第 116 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s22-problems.tex)

一个无限大的均匀各向同性弹性介质内有半径为 $R$ 的球形空腔，腔壁为自由表面。试确定空腔径向振动的频率。设介质的纵波波速 $c_l$ 远大于横波波速 $c_t$。

## 解答

### 解题思路

径向振动会向无限介质辐射纵波，因此球腔外应选用向外传播的球面波。把这个解代入腔壁的零径向应力条件，所得复频率的实部给出振动角频率，虚部给出辐射造成的衰减。

### 对腔外的出射波施加自由边界条件

以球腔中心为原点，写径向位移为 $u_r=\partial_r\varphi$。设时间因子为 $\mathrm e^{-\mathrm i\omega t}$。对于 $r\ge R$，球对称位移势满足

$$
(r\varphi)''+k^2(r\varphi)=0,
\qquad k=\frac{\omega}{c_l},
$$

其中撇号表示对 $r$ 求导。无穷远处没有入射波，所以取满足出射条件的解

$$
\varphi(r)=A\frac{\mathrm e^{\mathrm i kr}}{r}.
$$

对实正频率，$\mathrm e^{\mathrm i(kr-\omega t)}$ 的相位向外运动。复频率条件沿用这支出射解。

由 $\varepsilon_{rr}=\varphi''$、$\varepsilon_{ii}=\Delta\varphi=-k^2\varphi$，并利用 $\Delta\varphi=\varphi''+2\varphi'/r$，得到

$$
\frac{\sigma_{rr}}{\rho}
=-\omega^2\varphi-\frac{4c_t^2}{r}\varphi',
$$

其中 $\rho$ 为介质密度。腔壁满足 $\sigma_{rr}(R)=0$，而出射波有 $\varphi'(R)=(\mathrm i k-1/R)\varphi(R)$。代入即得

$$
\boxed{
\left(\frac{\omega R}{c_t}\right)^2
=4(1-\mathrm i kR).
}
$$

### 求振动角频率与衰减率

令 $\epsilon=c_t/c_l$，$\Omega=\omega R/(2c_t)$。由于 $kR=2\epsilon\Omega$，频率方程化为

$$
\Omega^2+2\mathrm i\epsilon\Omega-1=0.
$$

取实部为正的一支，得到

$$
\omega=\frac{2c_t}{R}
\left(\sqrt{1-\epsilon^2}-\mathrm i\epsilon\right).
$$

在题设的 $c_l\gg c_t$ 条件下，

$$
\boxed{
\omega=\frac{2c_t}{R}
\left[1-\mathrm i\frac{c_t}{c_l}
+O\left(\frac{c_t^2}{c_l^2}\right)\right].
}
$$

因此振动角频率约为 $2c_t/R$，振幅按 $\mathrm e^{-\gamma t}$ 衰减，其中

$$
\gamma=-\operatorname{Im}\omega=\frac{2c_t^2}{Rc_l}.
$$

这一负虚部与纵波向外带走能量相符。由于 $c_l^2=(K+4\mu/3)/\rho$、$c_t^2=\mu/\rho$，题设近似对应 $K\gg\mu$。在保持剪切模量 $\mu$ 不变的不可压缩极限 $c_l\to\infty$ 下，辐射衰减趋于零，振动仍由介质的剪切弹性提供恢复力。

此处 $|kR|\simeq2c_t/c_l\ll1$，所以辐射纵波的波长远大于腔半径。给定英文材料中重复出现的波速比较和波速之比，应分别据此读为 $c_l\gg c_t$ 和 $kR\simeq2c_t/c_l$。作为比较，同样在 $c_l\gg c_t$ 时，自由实心球的径向频率方程对有限的非零 $kR$ 趋于 $\sin kR=0$，其最低径向模态满足 $kR\simeq\pi$，角频率约为 $\pi c_l/R$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In an infinite medium, radial oscillations of the cavity are accompanied by the emission of longitudinal sound waves, leading to loss of energy and hence to damping of the oscillations. When $c_{t} \gg c_{t}$ (i.e. $K \gg \mu$ ), this emission is weak, and we can speak of the characteristic frequencies of oscillations with a small coefficient of damping.

We seek a solution of equation (1), Problem 3, in the form of an outgoing spherical wave $\phi = Ae^{ikr} / r$ , $k = \omega / c_l$ and, using (2), obtain from the boundary condition $\sigma_{rr}(R) = 0$ the result $(kRc_l / c_t)^2 = 4(1 - ikR)$ . Hence, when $c_l \gg c_t$ ,

$$
\omega = \frac {2 c _ {t}}{R} \left(1 - i \frac {c _ {t}}{c _ {l}}\right).
$$

The real part of $\omega$ gives the characteristic frequency of oscillation; the imaginary part gives the damping coefficient. In an incompressible medium $(c_{l}\to\infty)$ there would of course be no damping. These vibrations are specifically due to the shear resistance of the medium $(\mu\neq0)$ . It should be noticed that they have $kR=2c_{l}/c_{l}\ll1$ , i.e. the corresponding wavelength is large compared with R; it is interesting to compare this with the result for vibrations of an elastic sphere, where with $c_{l}\gg c_{t}$ the first characteristic frequency is given by (3): $kR=\pi$ .

---
