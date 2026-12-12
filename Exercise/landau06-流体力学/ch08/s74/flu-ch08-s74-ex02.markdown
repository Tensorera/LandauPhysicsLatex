## 题面

> [中文第 6 卷 · §74 · 第 2 题 · 原书 PDF 第 338 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex) / [英文第 6 卷 · §74 · 第 2 题 · 原书 PDF 第 298 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex)

半径为 $R$ 的球体以角频率 $\omega$ 作小幅简谐平动。流体的运动黏度为 $\nu$，球半径与黏性扩散长度 $\sqrt{\nu/\omega}$ 大小相当，而声波波长 $\lambda$ 远大于 $R$。求总声辐射功率。

## 解答

### 解题思路

长波条件允许在球附近用不可压缩近似，但球半径与黏性扩散长度相当，球面无滑移会改变近场。解出近场后，找出穿过黏性涡动区仍然存在的势流偶极项，再用它确定远场辐射。

### 求黏性近场的偶极系数

设 $\rho$ 为平衡密度，$c$ 为声速。沿平动方向取极轴，球速复振幅为 $u_0$，各量的时间因子均为 $e^{-i\omega t}$。不可压缩的线性黏性方程为

$$
-i\omega\boldsymbol v=-\frac{1}{\rho}\nabla p'+\nu\nabla^2\boldsymbol v,\qquad
\nabla\cdot\boldsymbol v=0,
$$

这里 $\boldsymbol v,p'$ 表示复振幅。用径向函数 $g(r)$ 表示轴对称速度的两个分量

$$
v_r=\frac{2u_0g(r)}{r^2}\cos\theta,\qquad
v_\theta=-\frac{u_0g'(r)}{r}\sin\theta.
$$

这组表达式自动满足不可压缩条件。球面无滑移要求 $g(R)=R^2/2$、$g'(R)=R$。定义 $L=\mathrm d^2/\mathrm dr^2-2/r^2$，则涡量的方位分量为 $-u_0(Lg)\sin\theta/r$。对运动方程取旋度，得到

$$
(L-q^2)Lg=0,\qquad
q^2=-\frac{i\omega}{\nu},\qquad q=(1-i)\sqrt{\frac{\omega}{2\nu}}.
$$

在 $Lg=0$ 的两支解 $r^2,1/r$ 中，$r^2$ 对应无穷远处的均匀来流，故只保留 $1/r$。而 $(L-q^2)g=0$ 的衰减支为 $(1+1/(qr))e^{-q(r-R)}$，直接求两次导数即可验证。因而

$$
g(r)=\frac{B}{r}+C\left(1+\frac{1}{qr}\right)e^{-q(r-R)}.
$$

令 $z=qR$、$X=B/R^3$、$Y=C/R^2$。两个球面条件依次给出

$$
X+Y(1+1/z)=\frac12,\qquad
-X-Y(z+1+1/z)=1.
$$

两式相加得 $Y=-3/(2z)$，再代回第一式，得到

$$
B=\frac{R^3}{2}\left(1+\frac{3}{qR}+\frac{3}{(qR)^2}\right).
$$

### 与声场匹配并求功率

在 $r\gg R,\ |q|r\gg1$ 但 $kr\ll1$ 的重叠区，指数项已衰减，$g=B/r$ 给出的速度场具有势

$$
\Phi_{\mathrm{近}}=\boldsymbol A_0\cdot\nabla\frac1r,\qquad
\boldsymbol A_0=B\boldsymbol u_0.
$$

这里 $\boldsymbol u_0$ 是球速的矢量振幅。向外声波的势振幅为 $\Phi=\boldsymbol A_0\cdot\nabla(e^{ikr}/r)$，它在 $kr\ll1$ 时复现上述偶极势。远处则有 $\Phi\simeq ik(\boldsymbol A_0\cdot\boldsymbol n)e^{ikr}/r$。在忽略声波传播衰减的近似下，对 $\rho c|ik\Phi|^2/2$ 作球面积分，得到发射功率

$$
I=\frac{2\pi\rho\omega^4}{3c^3}|\boldsymbol A_0|^2.
$$

记 $\kappa=R\sqrt{\omega/(2\nu)}$，则 $qR=(1-i)\kappa$。将 $2B/R^3$ 化为实部和虚部之和

$$
\frac{2B}{R^3}
=1+\frac{3}{2\kappa}
+i\left(\frac{3}{2\kappa}+\frac{3}{2\kappa^2}\right).
$$

将实部与虚部分别平方后相加，得到

$$
\boxed{
I=\frac{\pi\rho R^6\omega^4}{6c^3}|\boldsymbol u_0|^2
\left(1+\frac{3}{\kappa}+\frac{9}{2\kappa^2}
+\frac{9}{2\kappa^3}+\frac{9}{4\kappa^4}\right).
}
$$

$\kappa\gg1$ 时，括号趋于 $1$，恢复第1题的长波极限。$\kappa\ll1$ 时，最高逆幂项占主导，代入 $\kappa^4=R^4\omega^2/(4\nu^2)$ 得

$$
I\simeq\frac{3\pi\rho R^2\nu^2}{2c^3}\omega^2|\boldsymbol u_0|^2.
$$

后一极限仍须满足匹配条件 $k/|q|\ll1$，即声波长度尺度远大于黏性扩散长度。在固定 $R,\nu$、降低 $\omega$ 的情况下，这个条件成立。若球速振幅保持固定，该极限的功率随 $\omega^2$ 变化。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If the dimension of the body is not large compared with $\sqrt{(v/o)}$ , then the emitted wave must be investigated not from the equation $\triangle\phi=0$ , but from the equation of motion of an incompressible viscous fluid. The appropriate solution of this equation for a sphere is given by formulae (1) and (2) in §24, Problem 5. At great distances the first term in (1), which diminishes exponentially with $r$ , may be omitted. The second term gives the velocity $\mathbf{v}=-b(\mathbf{u}\cdot\mathbf{grad})\mathbf{grad}(1/r)$ . Comparison with (74.6) shows that

$$
\mathbf {A} = - b \mathbf {u} = \frac {1}{2} R ^ {3} [ 1 - 3 / (i - 1) \kappa - 3 / 2 i \kappa^ {2} ] \mathbf {u},
$$

where $\kappa = R\sqrt{(\omega / 2\nu)}$ , i.e. A differs from the corresponding expression for an ideal fluid by the factor in brackets. The result is

$$
I = \frac {\pi \rho R ^ {6}}{6 c ^ {3}} \omega^ {4} \left(1 + \frac {3}{\kappa} + \frac {9}{2 \kappa^ {2}} + \frac {9}{2 \kappa^ {3}} + \frac {9}{4 \kappa^ {4}}\right) | \mathbf {u} _ {0} | ^ {2}.
$$

For $\kappa \gg 1$ this becomes the formula given in Problem 1, while for $\kappa \ll 1$ we obtain

$$
I = 3 \pi \rho R ^ {2} v ^ {2} \omega^ {2} | \mathbf {u} _ {0} | ^ {2} / 2 c ^ {3},
$$

i.e. the emission is proportional to the second, and not the fourth, power of the frequency.

---
