## 题面

> [中文第 4 卷 · §99 · 第 3 题 · 原书 PDF 第 452 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s99-problems.tex) / [英文第 4 卷 · §99 · 第 3 题 · 原书 PDF 第 457 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s99-problems.tex)

已知两个光子碰撞产生电子–正电子对的截面，求一个光子与原子核碰撞产生电子–正电子对的总截面。入射光子在原子核静止系中的能量为 $\omega\gg m$，其中 $m$ 是电子质量。采用 $\hbar=c=1$ 的高斯单位制，原子核电荷为 $Ze$，$\alpha=e^2$，经典电子半径为 $r_e=\alpha/m$。

## 解答

### 解题思路

选一个参考系，把入射光子的能量降到约 $m$，同时使原子核成为高速运动的等效光子源。将双光子产对截面乘以核场的等效光子谱，再对等效光子的能量积分。

### 选择参考系并写出等效光子谱

在原子核静止系中，沿入射光子的方向作速度为 $v_0$ 的洛伦兹变换。在新参考系 $K_0$ 中，原子核迎着入射光子运动，光子能量为

$$
\omega_0=\gamma_0(1-v_0)\omega
=\frac{\omega}{\gamma_0(1+v_0)},\qquad
\gamma_0=\frac{1}{\sqrt{1-v_0^2}}.
$$

取 $\gamma_0\simeq\omega/(2m)$，便有 $\omega_0\simeq m$。记核场的等效光子能量为 $\omega'$。设 $\ell_\perp$ 是该光子的横向动量，则它的虚度大小约为 $\ell_\perp^2+(\omega'/\gamma_0)^2$。等效光子谱的横动量积分含有

$$
\frac{Z^2\alpha}{\pi}\frac{\mathrm d\omega'}{\omega'}
\frac{\ell_\perp^2\,\mathrm d\ell_\perp^2}
{\bigl[\ell_\perp^2+(\omega'/\gamma_0)^2\bigr]^2}.
$$

对产生大对数的区域，横动量从约 $\omega'/\gamma_0$ 积分到产对过程给出的尺度。对主要贡献的 $\omega'\sim m$，这个上限是 $m$ 量级。保留大对数并略去对数宗量中的常数因子，得到

$$
n(\omega')\,\mathrm d\omega'
\simeq \frac{2Z^2\alpha}{\pi}
\ln\frac{\omega}{\omega'}\,\frac{\mathrm d\omega'}{\omega'}.
$$

谱中的 $Z^2$ 来自核场振幅正比于 $Z$。所给中英材料的中间积分均写成了 $Z$，与这个电荷依赖及其末式均不一致。

### 用双光子截面计算总截面

近似迎头碰撞的两个光子具有不变质量平方 $4\omega_0\omega'$。记 $v$ 为电子在两光子质心系中的速率，则

$$
v=\sqrt{1-\frac{m^2}{\omega_0\omega'}}
\simeq\sqrt{1-\frac{m}{\omega'}},
\qquad
\frac{\mathrm d\omega'}{\omega'}=\frac{2v\,\mathrm dv}{1-v^2}.
$$

双光子产对总截面为

$$
\sigma_{\gamma\gamma}
=\frac{\pi r_e^2}{2}(1-v^2)
\left[(3-v^4)\ln\frac{1+v}{1-v}-2v(2-v^2)\right].
$$

将它与等效光子谱相乘。设方括号内的函数为 $B(v)$，则核静止系所求截面的领先对数项为

$$
\sigma
\simeq 2Z^2\alpha r_e^2\ln\frac{\omega}{m}
\int_0^1 v B(v)\,\mathrm dv.
$$

这里把 $\ln(\omega/\omega')$ 分成 $\ln(\omega/m)+\ln(1-v^2)$。当 $v\to1$ 时，$B(v)$ 只按对数增长，所以 $v B(v)$ 和 $vB(v)\ln(1-v^2)$ 都可积。第二项不给出随 $\omega/m$ 增长的大对数，而第一项的积分上限可延至 $v=1$。这个延拓只用于计算领先对数的系数。

为算出系数，令

$$
J_{2n-1}=\int_0^1 v^{2n-1}\ln\frac{1+v}{1-v}\,\mathrm dv.
$$

以 $(v^{2n}-1)/(2n)$ 为 $v^{2n-1}$ 的原函数作分部积分，两端的边界项都为零，故

$$
J_{2n-1}
=\frac1n\int_0^1\frac{1-v^{2n}}{1-v^2}\,\mathrm dv
=\frac1n\sum_{j=0}^{n-1}\frac{1}{2j+1}.
$$

因此 $J_1=1$、$J_5=23/45$，从而

$$
\int_0^1 v B(v)\,\mathrm dv
=3J_1-J_5-\frac43+\frac25
=\frac{14}{9}.
$$

对无电子屏蔽的重核，在 $\ln(\omega/m)\gg1$ 的领先对数近似下，

$$
\boxed{\sigma=\frac{28}{9}Z^2\alpha r_e^2\ln\frac{\omega}{m}.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The energy of the photon in the rest frame K of the nucleus is $\omega \gg m$ . If we change to a frame $K_{0}$ in which the nucleus moves to meet the photon at a speed $v_{0}$ such that $1/\sqrt{(1 - v_{0}^{2})} = \frac{1}{2}\omega/m$ , then in this frame the photon energy is

$$
\omega_ {0} = \omega \frac {1 - v _ {0}}{\sqrt {(1 - v _ {0} ^ {2})}} \approx \frac {1}{2} \omega \sqrt {(1 - v _ {0} ^ {2})} = m.
$$

The required cross-section $\sigma$ is calculated in the frame $K_{0}$ as the pair production cross-section in collisions between an incident photon $\omega_{0}$ and the equivalent photons of the nucleus, whose energy we denote by $\omega'$ :

$$
\sigma = \int \sigma_ {\gamma \gamma} n (\omega^ {\prime}) d \omega^ {\prime},
$$

$\dagger$ This means that, by one integration by parts, the term containing the large logarithm is separated and the remaining terms then neglected. This operation is equivalent to taking the logarithm $\log(\varepsilon/\omega_{1})$ outside the integral, with $\omega_{1}=\omega_{1,\min}$ .

where $\sigma_{\gamma \gamma}$ is the cross-section for pair production by two photons and is given by §§88, Problem, formula (1), with

$$
v = \sqrt {(1 - m ^ {2} / \omega_ {0} \omega^ {\prime})} = \sqrt {(1 - m / \omega^ {\prime})}.
$$

Changing to the variable v instead of $\omega'$ , we have

$$
\sigma = 2 r _ {e} ^ {2} \alpha Z \int_ {0} ^ {1} v \log [ \omega (1 - v ^ {2}) / m ] \left\{(3 - v ^ {4}) \log \frac {1 + v}{1 - v} - 2 v (2 - v ^ {2}) \right\} d v.
$$

Because of the convergence at the upper limit, the integral may be taken over the whole range from the reaction threshold $\omega' = m$ ( $v = 0$ ) to $\omega' = \infty$ ( $v = 1$ ) and with logarithmic accuracy (replacing $\log[\omega(1 - v^2)/m]$ by its value for $v = 0$ and taking it outside the integral). The result is

$$
\sigma = \frac {2 8}{9} \alpha Z ^ {2} r _ {e} ^ {2} \log (\omega / m),
$$

in agreement with (94.6); this formula is valid when $\log(\omega/m) \gg 1$ .

---
