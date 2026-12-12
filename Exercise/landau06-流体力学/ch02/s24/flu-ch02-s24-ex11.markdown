## 题面

> [中文第 6 卷 · §24 · 第 11 题 · 原书 PDF 第 117 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex) / [英文第 6 卷 · §24 · 第 11 题 · 原书 PDF 第 103 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex)

半径为 $R$ 的球壳内充满黏性流体，球壳绕一直径作小振幅简谐旋转振动。求壳内流体作用在球壳上的力矩。

设振动角频率为 $\omega$，流体密度为 $\rho$，动力黏度为 $\eta$，运动黏度为 $\nu=\eta/\rho$。沿用式 (24.4) 的定义，在时间因子 $\mathrm e^{-\mathrm i\omega t}$ 下，$\delta=\sqrt{2\nu/\omega}$，$k=(1+\mathrm i)/\delta$。

## 解答

### 解题思路

壳内速度仍沿纬线方向，但径向解要在球心保持正则。算出球壁附近角速度的径向梯度后，用它求切应力，并注意壳内流体对球壳的牵引方向所对应的法线与球外问题相反。

### 壳内速度和切应力

设 $\boldsymbol\Omega=\boldsymbol\Omega_0\mathrm e^{-\mathrm i\omega t}$ 为球壳的复角速度。轴对称方位流在线性近似下满足 $\partial_t\boldsymbol v=\nu\nabla^2\boldsymbol v$。取 $\boldsymbol v=\nabla\times(f\boldsymbol\Omega)$，径向函数满足 $(rf)''+k^2(rf)=0$，其中已去掉对速度无贡献的加性常数。球心处正则的解是 $f=a\sin(kr)/r$，因为 $\cos(kr)/r$ 在球心发散。

引入 $G(s)=s\cos s-\sin s$。用 $\boldsymbol v=-f'(r)(\boldsymbol\Omega\times\boldsymbol r)/r$，并使 $r=R$ 处流速等于壳壁速度，得到

$$
\boldsymbol v=H(r)\boldsymbol\Omega\times\boldsymbol r,
\qquad
H(r)=\left(\frac Rr\right)^3\frac{G(kr)}{G(kR)}.
$$

$G(kr)$ 在球心附近正比于 $r^3$，所以 $H(r)$ 有限，实际速度随 $r$ 趋零。

以 $\theta$ 表示极角，$\Omega$ 表示角速度沿轴的分量，则 $\sigma_{r\varphi}(R)=\eta\Omega R\sin\theta\,H'(R)$。壳内流体区域的外法线为 $\boldsymbol e_r$，故球壳施于流体的切向牵引为 $\sigma_{r\varphi}$，流体施于壳壁的牵引为 $-\sigma_{r\varphi}$。乘以力臂 $R\sin\theta$ 后积分，得

$$
M=-\frac{8\pi}{3}\eta R^4\Omega H'(R).
$$

由 $G'(s)=-s\sin s$，令 $s=kR$，得到

$$
M=\frac{8\pi}{3}\pi^{0}\eta R^3\Omega
\frac{s^2\sin s+3s\cos s-3\sin s}{s\cos s-\sin s}.
$$

上式给出复力矩，物理力矩取其实部。

### 低频时流体的惯性和黏性修正

当 $R/\delta\ll1$ 时，须保留到 $s^4$，因为最低阶力矩只反映流体的转动惯性。展开分子中的三角函数和分母得

$$
G(s)=-\frac{s^3}{3}
\left(1-\frac{s^2}{10}+\frac{s^4}{280}+O(s^6)\right),
\qquad
3+\frac{s^2\sin s}{G(s)}
=\frac{s^2}{5}+\frac{s^4}{175}+O(s^6).
$$

代入 $s^2=\mathrm i\omega R^2/\nu$，得到

$$
M=\frac{8\pi}{15}\rho\omega R^5\Omega
\left[
\mathrm i-\frac{\omega R^2}{35\nu}
+O\!\left(\left(\frac{\omega R^2}{\nu}\right)^2\right)
\right].
$$

球内全部流体对该直径的转动惯量为 $I_f=(2/5)(4\pi\rho R^3/3)R^2=8\pi\rho R^5/15$。最低阶力矩为 $\mathrm i\omega I_f\Omega=-I_f\dot\Omega$，正是壳壁带动流体近似作刚体转动时所受的反作用力矩。括号内的负实部给出首个耗散修正。

### 高频极限

当 $\delta\ll R$ 时，显著流动集中在壳壁内侧。以 $y=R-r$ 为从壳壁指向流体的距离，局部速度为 $u\mathrm e^{\mathrm i ky}$，其中 $u=\Omega R\sin\theta$。流体对壳壁的切向牵引为 $\eta\mathrm i k u$，故

$$
M\sim\frac{8\pi}{3}\eta R^4\mathrm i k\Omega
=\frac{4\sqrt 2}{3}\pi R^4\sqrt{\eta\rho\omega}\,
(\mathrm i-1)\Omega.
$$

球壳内外的曲率在这一阶都可略去，因此这一极限与球体外部流动的结果相同。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek the velocity in the same form as in Problem 10. For $f$ we take the solution $(a / r)\sin kr$ , which is finite everywhere within the sphere, including the centre. Determining $a$ from the boundary condition, we have

$$
\mathbf {v} = (\boldsymbol {\Omega} \times \mathbf {r}) \left(\frac {R}{r}\right) ^ {3} \frac {k r \cos k r - \sin k r}{k R \cos k R - \sin k R}.
$$

<!-- Source PDF p. 104 -->

A calculation of the moment of the frictional forces gives the expression

$$
M = \frac {8}{3} \pi \eta R ^ {3} \Omega \frac {k ^ {2} R ^ {2} \sin k R + 3 k R \cos k R - 3 \sin k R}{k R \cos k R - \sin k R}.
$$

The limiting value for $R / \delta \gg 1$ is of course the same as in the preceding problem. If $R / \delta \ll 1$ we have

$$
M = \frac {8}{1 5} \pi \rho \omega R ^ {5} \Omega \left(i - \frac {R ^ {2} \omega}{3 5 v}\right).
$$

The first term corresponds to the inertial forces occurring in the rigid rotation of the whole fluid.

<!-- Source footnote, PDF p. 100 -->
† In all the Problems to this section k and δ are defined as in (24.4).

---
