## 题面

> [中文第 7 卷 · §34 · 第 5 题 · 原书 PDF 第 173 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch05-ex-s34-problems.tex) / [英文第 7 卷 · §35 · 第 5 题 · 原书 PDF 第 170 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch05-ex-s35-problems.tex)

求非绝热效应引起的杆的横向固有频率变化。杆呈厚度为 $h$ 的长板形，表面绝热。

## 解答

### 解题思路

以完全绝热时的线性温度分布为基准，求热扩散和绝热边界共同决定的实际温度分布。温度对应力的贡献须按距中性面的距离取矩，由此得到复弯曲模量，其实部改变频率，虚部给出阻尼。

### 厚度方向的热扩散

取杆轴为 $z$ 轴，$x\in[-h/2,h/2]$ 为厚度坐标，弯曲发生在 $xz$ 平面。设 $T$ 为平衡温度，$\tau$ 和 $\tau_{\mathrm{ad}}$ 分别为实际温度扰动和完全绝热时的温度扰动。忽略沿板面缓慢的温度变化。线性热方程与绝热边界条件为

$$
\partial_t(\tau-\tau_{\mathrm{ad}})=\chi\,\partial_x^2\tau,
\qquad
\partial_x\tau\big|_{x=\pm h/2}=0.
$$

左边扣除了同一弯曲应变在无热交换时产生的温度变化。由于弯曲应变正比于 $x$，绝热温度的复振幅可写成 $\tau_{\mathrm{ad}}=Ax$。这里的 $A$ 可以随沿杆位置变化，在求解给定截面的温度时与 $x$ 无关。取时间因子 $\mathrm e^{-\mathrm i\omega t}$，定义 $k^2=\mathrm i\omega/\chi$，则实际温度振幅满足

$$
\tau''+k^2\tau=k^2Ax,\qquad
k=(1+\mathrm i)\sqrt{\frac{\omega}{2\chi}},
$$

其中撇号表示对 $x$ 求导。$Ax$ 是特解，奇对称的齐次解正比于 $\sin(kx)$。由两侧热流为零得到

$$
\tau=A\left(x-\frac{\sin(kx)}{k\cos(kh/2)}\right).
$$

### 温度力矩与复杨氏模量

给定曲率时，热应力所产生的弯矩正比于 $\int x\tau\,\mathrm dx$，力臂是厚度坐标 $x$。令 $1+f$ 为实际热弯矩与绝热热弯矩之比，令 $u=kh/2$，则

$$
1+f(\omega)=
\frac{\int_{-h/2}^{h/2}x\tau\,\mathrm dx}
{\int_{-h/2}^{h/2}x\tau_{\mathrm{ad}}\,\mathrm dx}.
$$

分母为 $Ah^3/12$，而修正项中的积分为

$$
\int_{-h/2}^{h/2}x\sin(kx)\,\mathrm dx
=-\frac{h\cos u}{k}+\frac{2\sin u}{k^2}.
$$

所以

$$
\boxed{f(\omega)=\frac{24}{k^3h^3}(u-\tan u).}
$$

令 $E$ 和 $E_{\mathrm{ad}}$ 分别为等温和绝热杨氏模量。用 $C_p$ 表示单位体积的定压热容，$\alpha$ 表示体膨胀系数。在线性单轴热弹性中，轴向应变满足 $\varepsilon=\sigma/E+\alpha\tau/3$，绝热温度扰动满足 $\tau_{\mathrm{ad}}=-T\alpha\sigma/(3C_p)$。于是 $1/E_{\mathrm{ad}}=1/E-T\alpha^2/(9C_p)$。保留热弹性耦合的一阶项，

$$
E_{\mathrm{ad}}-E\simeq\frac{E^2T\alpha^2}{9C_p},
\qquad
E_\omega=E+(1+f)(E_{\mathrm{ad}}-E)
=E_{\mathrm{ad}}+f(E_{\mathrm{ad}}-E).
$$

由 $\tan u=u+u^3/3+\cdots$ 得 $f(0)=-1$。在高频下 $f\to0$。因此低频时 $E_\omega\to E$，高频时 $E_\omega\to E_{\mathrm{ad}}$。给定文字中的低频值 $0$ 和高频值 $1$ 对应的是 $1+f$。

### 频移、阻尼及其极限

对同一个弯曲模态，边界条件和几何不变时，固有频率的平方正比于弯曲模量。设 $\omega_0$ 为完全绝热时的固有角频率，则 $\omega^2/\omega_0^2=E_\omega/E_{\mathrm{ad}}$。在一阶修正中，可在 $f$ 的自变量中用 $\omega_0$ 代替 $\omega$，得到

$$
\omega\simeq\omega_0\left[1+\frac{ET\alpha^2}{18C_p}f(\omega_0)\right].
$$

定义 $\xi=h\sqrt{\omega_0/(2\chi)}$，此时 $u=(1+\mathrm i)\xi/2$。利用

$$
\tan u=\frac{\sin\xi+\mathrm i\sinh\xi}{\cosh\xi+\cos\xi},
\qquad
f(\omega_0)=-\frac{6\mathrm i}{\xi^2}
+\frac{6(1+\mathrm i)}{\xi^3}\tan u,
$$

取实部并将负虚部定义为 $\beta$。由于时间因子为 $\mathrm e^{-\mathrm i\omega t}$，衰减对应 $\omega=\omega'-\mathrm i\beta$。由此得到

$$
\boxed{\omega'=\omega_0\left[
1-\frac{ET\alpha^2}{3C_p\xi^3}
\frac{\sinh\xi-\sin\xi}{\cosh\xi+\cos\xi}
\right],}
$$

$$
\boxed{\beta=
\frac{2ET\alpha^2\chi}{3C_ph^2}
\left[1-\frac{1}{\xi}
\frac{\sinh\xi+\sin\xi}{\cosh\xi+\cos\xi}\right].}
$$

当 $\xi\gg1$，实频率趋近 $\omega_0$，阻尼趋于 $2ET\alpha^2\chi/(3C_ph^2)$。矩形截面有 $I_y=Sh^2/12$，在同一阶近似中取 $\varkappa=\chi C_p$、$E_{\mathrm{ad}}\simeq E$，第 3 题的结果即化为此式。

当 $\xi\ll1$，展开正切得到 $f=-1-\mathrm i\xi^2/5+O(\xi^4)$。因此主项为

$$
\omega'\simeq\omega_0\left(1-\frac{ET\alpha^2}{18C_p}\right)
\simeq\omega_0\sqrt{\frac{E}{E_{\mathrm{ad}}}},
\qquad
\beta\simeq\frac{ET\alpha^2h^2}{180C_p\chi}\omega_0^2.
$$

频率趋于等温值，振幅衰减率随 $\omega_0^2$ 趋于零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $T_{\mathrm{ad}}(x,t)$ be the temperature distribution in the rod for adiabatic vibrations, and $T(x,t)$ the actual temperature distribution; x is a co-ordinate across the thickness of the rod, and the temperature variation in the yz-plane is neglected. Since, for $T = T_{ad}$ , there is no heat exchange between various parts of the body, it is clear that the thermal conduction equation must be

$$
\frac {\partial}{\partial t} (T - T _ {\mathrm{ad}}) = \chi \frac {\partial^ {2} T}{\partial x ^ {2}}.
$$

For periodic vibrations of frequency $\omega$ , the differences $\tau_{\mathrm{ad}} = T_{\mathrm{ad}} - T_0$ , $\tau = T - T_0$ from the equilibrium temperature $T_0$ are proportional to $e^{-i\omega t}$ , and we have $\tau'' + i\omega \tau / \chi = i\omega \tau_{\mathrm{ad}} / \chi$ , the prime denoting differentiation with respect to $x$ . Since, by (35.2), $\tau_{\mathrm{ad}}$ is proportional to $u_{ll}$ , and the components $u_{ik}$ are proportional to $x$ (see §17), it follows that $\tau_{\mathrm{ad}} = Ax$ , where $A$ is a constant which need not be calculated, since it does not appear in the final result. The solution of the equation $\tau'' + i\omega \tau / \chi = i\omega Ax / \chi$ , with the boundary condition $\tau' = 0$ for $x = \pm \frac{1}{2} h$ (the surface of the rod being insulated), is

$$
\tau = A \left(x - \frac {\sin k x}{k \cos \frac {1}{2} k h}\right), \quad k = (1 + i) \sqrt {(\omega / 2 \chi)}.
$$

The moment $M_{y}$ of the internal stress forces in a rod bent in the xz-plane is composed of the isothermal part $M_{y,iso}$ (i.e. the value for isothermal bending) and the part due to the non-uniform heating of the rod. If $M_{y,ad}$ is the moment in adiabatic bending, the second part of the moment is reduced from $M_{y,ad}-M_{y,iso}$ in the ratio

$$
1 + f (\omega) = \int_ {- \frac {1}{2} h} ^ {\frac {1}{2} h} z \tau \mathrm{d} z / \int_ {- \frac {1}{2} h} ^ {\frac {1}{2} h} z \tau_ {\mathrm{ad}} \mathrm{d} z.
$$

Defining the YOUNG's modulus $E_{\omega}$ for any frequency $\omega$ as the coefficient of proportionality between $M_y$ and $I_y / R$ (see (17.8)), and noticing that $E_{\mathrm{ad}} - E = E^2 T\alpha^2 / 9C_p$ (see (6.8); $E$ is the isothermal YOUNG's modulus), we can put

$$
E _ {\omega} = E + [ 1 + f (\omega) ] E ^ {2} T \alpha^ {2} / 9 C _ {p}.
$$

A calculation shows that $f(\omega) = (24 / k^3 h^3)(\frac{1}{2} kh - \tan \frac{1}{2} kh)$ . For $\omega \to \infty$ we obtain $f = 1$ , which is correct, since $E_{\infty} = E_{\mathrm{ad}}$ , and for $\omega \to 0$ , $f = 0$ and $E_0 = E$ .

The frequencies of the characteristic vibrations are proportional to the square root of the YOUNG's modulus (see §25, Problems 4–6). Hence

$$
\omega = \omega_ {0} \left[ 1 + f (\omega_ {0}) \frac {E T \alpha^ {2}}{1 8 C _ {p}} \right],
$$

where $\omega_{0}$ are the characteristic frequencies for adiabatic vibrations. This value of $\omega$ is complex. Separating the real and imaginary parts ( $\omega = \omega' + i\beta$ ), we find the characteristic frequencies

$$
\omega^ {\prime} = \omega_ {0} \bigg [ 1 - \frac {E T \alpha^ {2}}{3 C _ {p}} \cdot \frac {1}{\xi^ {3}} \cdot \frac {\sinh \xi - \sin \xi}{\cosh \xi + \cos \xi} \bigg ]
$$

and the damping coefficient

$$
\beta = \frac {2 E T \alpha^ {2} \chi}{3 C _ {p} h ^ {2}} \left[ 1 - \frac {1}{\xi} \cdot \frac {\sinh \xi + \sin \xi}{\cosh \xi + \cos \xi} \right],
$$

where $\xi = h\sqrt{(\omega_{0}/2\chi)}$ .

For large $\xi$ the frequency $\omega$ tends to $\omega_0$ , as it should, and the damping coefficient to $2ET\alpha^2\chi / 3C_p h^2$ , in accordance with the result of Problem 3.

Small values of $\xi$ correspond to almost isothermal conditions; in this case

$$
\omega \cong \omega_ {0} \left(1 - \frac {E T \alpha^ {2}}{1 8 C _ {p}}\right) \approx \omega_ {0} \sqrt {(E / E _ {\mathrm{ad}})},
$$

and the damping coefficient $\beta = ET\alpha^{2}h^{2}\omega_{0}^{2}/180C_{p}\chi$ .

---
