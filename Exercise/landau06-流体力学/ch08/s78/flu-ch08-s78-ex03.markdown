## 题面

> [中文第 6 卷 · §78 · 第 3 题 · 原书 PDF 第 355 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s78-problems.tex) / [英文第 6 卷 · §78 · 第 3 题 · 原书 PDF 第 311 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s78-problems.tex)

声波被半径为 $R$ 的固体小球散射。设 $R\ll\sqrt{\nu/\omega}$，其中 $\nu$ 为气体的运动黏度，$\omega$ 为声波角频率。小球的比热很大，温度可视为恒定。求散射截面，并说明可忽略球体平动的条件。

## 解答

### 解题思路

球比黏性扩散长度小，气体对球的作用可由斯托克斯阻力求出，球施加给气体的反作用力就是偶极源。恒温球面还吸收或放出热量，引起气体的体积变化。微分截面取决于这两种声压的相对相位。

### 黏性偶极

取时间因子 $e^{-i\omega t}$，以 $v$ 表示球心处入射速度的复振幅，$\boldsymbol e$ 表示入射方向。设气体的平衡密度为 $\rho$，动力黏度为 $\eta=\rho\nu$。先在球近似静止的条件下计算。由于 $R\sqrt{\omega/\nu}\ll1$，球表面附近的流动可用准定常斯托克斯解。气体对球的力沿入射速度方向，球对气体的反作用力复振幅为

$$
\boldsymbol f=-6\pi\eta Rv\boldsymbol e.
$$

在远大于扰动区的声学远场，可把这项作用视为集中力。线性动量方程和连续性方程给出它所产生的声压方程

$$
\left(\nabla^2-\frac{1}{c^2}\partial_t^2\right)p_{\mathrm d}
=\nabla\cdot\bigl[\boldsymbol f(t)\delta(\boldsymbol r)\bigr].
$$

向外传播的解为 $-\nabla\cdot[\boldsymbol f(t-r/c)/r]/(4\pi)$。取其中的 $1/r$ 项，记散射方向为 $\boldsymbol n$，$\cos\theta=\boldsymbol n\cdot\boldsymbol e$，则远场声压复振幅为

$$
P_{\mathrm d}
=\frac{-i\omega\,\boldsymbol n\cdot\boldsymbol f}{4\pi cr}e^{ikr}
=i\frac{\rho\omega R}{cr}\frac32\nu v\cos\theta\,e^{ikr},
\qquad k=\frac{\omega}{c}.
$$

### 热传导单极

设气体平衡温度为 $T$，导热系数为 $\varkappa$，单位质量定压、定容比热为 $c_p,c_v$。记热扩散率为 $\chi=\varkappa/(\rho c_p)$，定压体膨胀系数为 $\beta$，比热比为 $\gamma=c_p/c_v$。设球附近入射声波的温度扰动振幅为 $\Theta_\infty$，实际温度振幅为 $\Theta(r)$。

在声压在热扩散区内近似均匀时，温度差 $\Theta-\Theta_\infty$ 满足球对称热扩散方程

$$
-i\omega(\Theta-\Theta_\infty)=
\frac{\chi}{r^2}\frac{\mathrm d}{\mathrm dr}
\left[r^2\frac{\mathrm d}{\mathrm dr}(\Theta-\Theta_\infty)\right].
$$

由恒温条件 $\Theta(R)=0$ 和远离球面时恢复入射温度扰动的条件，得到

$$
\Theta(r)=\Theta_\infty
\left[1-\frac Rr e^{-s_\chi(r-R)}\right],
\qquad
s_\chi=(1-i)\sqrt{\frac{\omega}{2\chi}}.
$$

以热量流入球体为正，从球面梯度算得热流率的复振幅

$$
q=4\pi R^2\varkappa\Theta'(R)
=4\pi R\varkappa\Theta_\infty(1+s_\chi R).
$$

当 $R\sqrt{\omega/\chi}\ll1$ 时，可取 $q\simeq4\pi R\varkappa\Theta_\infty$。气体失热使其体积收缩，对应的单极体积流率为 $Q=-\beta q/(\rho c_p)$。由绝热关系 $\Theta_\infty=T\beta p_{\mathrm{in}}/(\rho c_p)$、平面波关系 $p_{\mathrm{in}}=\rho c v$，以及热力学恒等式 $T\beta^2c^2/c_p=\gamma-1$，得到

$$
Q=-4\pi R\chi\beta\Theta_\infty
=-\frac{4\pi R}{c}\chi(\gamma-1)v.
$$

向外流率为正的声源产生声压 $p_{\mathrm m}=\rho\dot Q(t-r/c)/(4\pi r)$，所以

$$
P_{\mathrm m}
=i\frac{\rho\omega R}{cr}\chi(\gamma-1)v\,e^{ikr}.
$$

### 截面、干涉符号与适用条件

在前向，球对气体的力与热收缩体积流率都和入射速度反相。两者各经一次时间微分转化为远场声压，所得压力同相。因此，令 $\theta$ 为入射传播方向与散射方向的夹角，微分截面为

$$
\boxed{
\mathrm d\sigma
=\frac{\omega^2R^2}{c^4}
\left[\chi(\gamma-1)+\frac32\nu\cos\theta\right]^2
\mathrm d\Omega.
}
$$

所给中英文解答的括号内都写成减号。按其中给出的热体积流率 $Q<0$ 的符号约定，以及球对气体的反作用力方向，向外传播解给出上式的加号。若把角度从入射方向的反向量起，余弦变号，可写成减号。全空间积分中的干涉项为零，两种写法给出同一个总截面

$$
\boxed{
\sigma=\frac{4\pi\omega^2R^2}{c^4}
\left[\chi^2(\gamma-1)^2+\frac34\nu^2\right].
}
$$

设球的质量为 $M=4\pi\rho_0R^3/3$。忽略球的平动要求 $6\pi\eta R\ll M\omega$，按量级即 $\eta R\ll M\omega$。否则，阻力中的速度应取气体相对球的速度，并与球的平动方程联立。上式还用了 $R\sqrt{\omega/\chi}\ll1$ 以及黏性、热扩散区的尺度远小于声波波长的近似。若只放宽热扩散长度与球半径的关系，在热扩散区仍声学紧凑的条件下，单极振幅须保留上面热流率中的复因子 $1+s_\chi R$，再与偶极振幅相加。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case we have to take into account the effect of the gas viscosity on the motion of the sphere, and the vector $\mathbf{A}$ must be modified as shown in §74, Problem 2. For $R\sqrt{(\omega / \nu)} \ll 1$ we have $\mathbf{A} = -3iR\nu \nu / 2\omega$ .

The thermal conductivity of the gas also results in scattering of the same order. Let $T_0' e^{-i\omega t}$ be the temperature variation at a given point in the sound wave. The temperature distribution near a sphere is (see §52, Problem 2)

$$
T ^ {\prime} = T _ {0} ^ {\prime} e ^ {- i \omega t} [ 1 - (R / r) e ^ {- (1 - i) (r - R) \sqrt {(\omega / 2 \chi)}} ]
$$

(for $r = R$ we must have $T' = 0$ ). The amount of heat transferred from the gas to the sphere per unit time is (for $R\sqrt{(\omega / \chi)} \ll 1$ ) $q = 4\pi R^2\kappa [\mathrm{d}T' / \mathrm{d}r]_{r = R} = 4\pi R\kappa T'_0 e^{-i\omega t}$ . This transfer of heat results in a change in the volume of the gas, which can be taken to affect the scattering like a corresponding effective change in the volume of the sphere, $\dot{V} = -4\pi R\chi \beta T'_{0}e^{-i\omega t} = -4\pi R\chi (\gamma -1)v / c,$ where $\beta$ is the coefficient of thermal expansion of the gas and $\gamma = c_p / c_v;$ we have used also formulae (64.13) and (79.2).

<!-- Source PDF p. 312 -->

Taking account of both effects, we obtain the differential scattering cross-section

$$
\mathbf {d} \sigma = (\omega R / c ^ {2}) ^ {2} [ \chi (\gamma - 1) - \frac {3}{2} v \cos \theta ] ^ {2} \mathbf {d} o.
$$

The total cross-section is

$$
\sigma = 4 \pi (\omega R / c ^ {2}) ^ {2} [ \chi^ {2} (\gamma - 1) ^ {2} + \frac {3}{4} \nu^ {2} ].
$$

These formulae are valid only if the Stokes frictional force is small compared with the inertia force, i.e. $\eta R \ll M\omega$ , where $M = 4\pi R^3\rho_0 / 3$ is the mass of the sphere; otherwise, the movement of the sphere by viscous forces becomes important.

---
