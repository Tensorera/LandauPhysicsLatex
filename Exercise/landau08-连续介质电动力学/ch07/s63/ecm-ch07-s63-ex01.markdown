## 题面

> [中文第 8 卷 · §63 · 第 1 题 · 原书 PDF 第 292 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s63-problems.tex) / [英文第 8 卷 · §63 · 第 1 题 · 原书 PDF 第 235 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s63-problems.tex)

半径为 $a$、电导率为 $\sigma$ 的均匀各向同性导体球，在均匀恒定的外磁场 $\boldsymbol{\mathfrak H}$ 中以恒定角速度 $\boldsymbol{\Omega}$ 转动。球的磁导率为 $\mu=1$。求暂态消失后球的磁矩，以及磁场作用在球上的力矩。

采用高斯单位制和磁准静态近似。可利用 §59 习题 1 的球形导体响应。在随球转动的参考系中，对时间因子为 $e^{-i\omega t}$ 的均匀外磁场，磁矩的复振幅为 $V\alpha(\omega)$ 乘以外场的复振幅，其中 $V=4\pi a^3/3$，$\alpha$ 为单位体积的复磁极化率。

## 解答

### 解题思路

把恒定外场分解为平行和垂直于转轴的两部分。横向分量在随球转动的坐标系中成为频率为 $\Omega$ 的圆极化交变场，可用导电球的复极化率求磁矩。转回静止系后，用磁矩与恒定外场的叉积求力矩。

### 随球转动的外场

在静止系中取 $\hat{\mathbf z}$ 沿 $\boldsymbol{\Omega}$，令 $\Omega=|\boldsymbol{\Omega}|$，并选取 $x$ 轴使外场为 $\boldsymbol{\mathfrak H}=(\mathfrak H_x,0,\mathfrak H_z)$。随球转动的 $\xi,\eta$ 轴在 $t=0$ 与 $x,y$ 轴重合。外场在转动系中的分量是

$$
\mathfrak H_\xi=\mathfrak H_x\cos\Omega t,\qquad
\mathfrak H_\eta=-\mathfrak H_x\sin\Omega t,\qquad
\mathfrak H_z=\text{常量}.
$$

前两项可写成 $\operatorname{Re}\{\mathfrak H_x(1,-i)e^{-i\Omega t}\}$。轴向场在转动系中恒定，暂态涡流消失后，$\mu=1$ 的球没有由该分量产生的磁矩。

这一换系方法可以直接由感应方程验证。球内速度为 $\mathbf v=\boldsymbol{\Omega}\times\mathbf r$，运动导体的欧姆定律为 $\mathbf j=\sigma(\mathbf E+\mathbf v\times\mathbf H/c)$。结合安培定律、法拉第定律和 $\nabla\cdot\mathbf H=0$，得

$$
\frac{\partial\mathbf H}{\partial t}
+(\mathbf v\cdot\nabla)\mathbf H
-\boldsymbol{\Omega}\times\mathbf H
=\frac{c^2}{4\pi\sigma}\nabla^2\mathbf H.
$$

左端正是固定于球的材料点上，磁场在转动基底中的时间导数，以静止系的矢量表示。故在转动系中，球内场满足静止导体的磁扩散方程。球形边界在换系时保持原形，球外磁场在准静态近似下仍按无电流区的磁场方程处理。

### 导电球的磁极化率

先对频率为 $\omega>0$、沿某个固定方向的均匀外场振幅 $H_0$ 求响应。由于球各向同性，结果也适用于圆极化场的每个分量。令

$$
k^2=\frac{4\pi i\sigma\omega}{c^2},\qquad x=ka,\qquad \operatorname{Im}k>0.
$$

以外场方向作极轴，记极角为 $\vartheta$。取磁矢势的唯一非零分量为 $A_\varphi=f(r)\sin\vartheta$，使 $\mathbf H=\nabla\times\mathbf A$。球内矢势满足亥姆霍兹方程，径向方程为 $f''+2f'/r+(k^2-2/r^2)f=0$。在球心正则的解和球外的解分别为

$$
f_{\mathrm{in}}(r)=D j_1(kr),\qquad
f_{\mathrm{out}}(r)=\frac{H_0r}{2}+\frac{m}{r^2}.
$$

这里 $j_1(u)=\sin u/u^2-\cos u/u$，$m$ 是沿外场方向的磁矩振幅。第一项产生均匀外场，第二项产生偶极场。由 $H_r=2f\cos\vartheta/r$ 和 $H_\vartheta=-(rf)'\sin\vartheta/r$，以及 $\mu=1$、有限电导率下无独立表面电流片，知 $f$ 和 $f'$ 在 $r=a$ 连续。将导数匹配式与 $2/a$ 倍的函数匹配式相加，偶极项消去，得到

$$
Dk\left[j_1'(x)+\frac{2}{x}j_1(x)\right]=\frac{3H_0}{2}.
$$

用 $j_1'(x)+2j_1(x)/x=j_0(x)=\sin x/x$ 求出 $D$，再由 $m=a^2[D j_1(x)-H_0a/2]$ 得

$$
\boxed{
\alpha(\omega)=\frac{m}{VH_0}
=-\frac{3}{8\pi}\left(1-\frac{3}{x^2}+\frac{3\cot x}{x}\right)
}.
$$

### 静止系中的磁矩

令 $\alpha(\Omega)=\alpha'+i\alpha''$。在转动系中，将外场的复振幅乘以 $V\alpha(\Omega)$ 后取实部，得

$$
\begin{aligned}
\mathcal M_\xi&=V\mathfrak H_x
(\alpha'\cos\Omega t+\alpha''\sin\Omega t),\\
\mathcal M_\eta&=V\mathfrak H_x
(-\alpha'\sin\Omega t+\alpha''\cos\Omega t),\\
\mathcal M_z&=0.
\end{aligned}
$$

将分量绕 $z$ 轴转回静止系，得到恒定的磁矩

$$
\boxed{
\mathcal M_x=V\alpha'\mathfrak H_x,\qquad
\mathcal M_y=V\alpha''\mathfrak H_x,\qquad
\mathcal M_z=0
}.
$$

等价地，若 $\boldsymbol{\mathfrak H}_\perp=\boldsymbol{\mathfrak H}-(\boldsymbol{\mathfrak H}\cdot\hat{\mathbf z})\hat{\mathbf z}$，则 $\boldsymbol{\mathcal M}=V(\alpha'\boldsymbol{\mathfrak H}_\perp+\alpha''\hat{\mathbf z}\times\boldsymbol{\mathfrak H}_\perp)$。英文材料开头把角速度方向写成了 $x$ 轴，又把横向场振幅写成了 $\mathfrak H_z$。绕 $z$ 轴的坐标变换和后续力矩式都要求转轴为 $z$，振荡振幅为 $\mathfrak H_x$。

### 力矩与极限检验

均匀外场对局域电流分布的磁力矩为 $\mathbf K=\boldsymbol{\mathcal M}\times\boldsymbol{\mathfrak H}$，故

$$
\boxed{
\begin{aligned}
K_x&=V\alpha''\mathfrak H_x\mathfrak H_z,\\
K_y&=-V\alpha'\mathfrak H_x\mathfrak H_z,\\
K_z&=-V\alpha''\mathfrak H_x^2.
\end{aligned}
}
$$

在 $e^{-i\omega t}$ 约定下，焦耳耗散对应 $\alpha''\ge0$。因此 $K_z$ 为制动力矩，维持匀速转动所需的轴向机械功率为 $-\Omega K_z=V\Omega\alpha''\mathfrak H_x^2$。若外场平行于转轴，磁矩和力矩均为零。

慢转时，展开 $\cot x$ 得 $\alpha(\Omega)=x^2/(40\pi)+O(x^4)$，故 $\alpha''\simeq \sigma\Omega a^2/(10c^2)$，轴向制动力矩随 $\Omega$ 线性趋于零。若在准静态模型的适用范围内，趋肤深度 $\delta=c/\sqrt{2\pi\sigma\Omega}\ll a$，则 $V\alpha'\to-a^3/2$，而 $\alpha''\to0$。此时横向磁场主要局限在球的表层，轴向静场仍可穿入球内。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the external field have components $\mathfrak{H}_{x}, 0, \mathfrak{H}_{z}$ in a fixed system of coordinates with the $x$ -axis in the direction of the angular velocity vector $\Omega$ . In a coordinate system $\xi, \eta, z$ which rotates with the sphere. The field components are $\mathfrak{H}_{\xi} = \mathfrak{H}_{z} \cos \Omega$ , $\mathfrak{H}_{\eta} = -\mathfrak{H}_{z} \sin \Omega$ , $\mathfrak{H}_{z}$ , or, in complex form, $\mathfrak{H}_{\xi} = \mathfrak{H}_{z} e^{-i\alpha t}$ , $\mathfrak{H}_{z} = -i\mathfrak{H}_{z} e^{-i\alpha t}$ , $\mathfrak{H}_{z}$ .

Thus variable fields with frequency $\Omega$ act along the $\xi$ and $\eta$ axes, and the magnetic moment which they induce is

$$
\begin{array}{r l} & {\mathcal {M} _ {\xi} = V \mathrm{re} (\alpha \mathfrak {H} _ {\xi}) = V \mathfrak {H} _ {x} (\alpha^ {\prime} \cos \Omega t + \alpha^ {\prime \prime} \sin \Omega t),} \\ & {\mathcal {M} _ {\eta} = V \mathrm{re} (\alpha \mathfrak {H} _ {\eta}) = V \mathfrak {H} _ {x} (- \alpha^ {\prime} \sin \Omega t + \alpha^ {\prime \prime} \cos \Omega t),} \end{array}
$$

where $V\alpha$ is the complex magnetic polarizability of the sphere, which has been determined in §59, Problem 1. Along the z-axis, on the other hand, the magnetic field is constant, and therefore causes no magnetic moment $\mu = 1$ . The components of the magnetic moment in the fixed system of coordinates are $\mathcal{M}_x = V^\alpha \mathfrak{S}_x$ , $\mathcal{M}_y = V^{\alpha'} \mathfrak{S}_x, \mathcal{M}_z = 0$ . Thus in this problem $\alpha'$ and $\alpha''$ give the components of the magnetic moment of the sphere respectively parallel and perpendicular to the plane of the vectors $\Omega$ and $\tilde{\Omega}$ .

The torque on the sphere is $K = M \times H$ . Its components relative to the fixed axes are

$$
K _ {x} = V \alpha^ {\prime \prime} \mathfrak {H} _ {x} \mathfrak {H} _ {z}, \qquad K _ {y} = - V \alpha^ {\prime} \mathfrak {H} _ {x} \mathfrak {H} _ {z}, \qquad K _ {z} = - V \alpha^ {\prime \prime} \mathfrak {H} _ {x} ^ {2}.
$$

The above reduction of the problem of a sphere rotating in a field to that of a sphere at rest in a variable field is perfectly natural, in view of the comment at the end of the solution in §9, Problem 1. An interesting feature of the analogy is that, as the frequency $\omega$ of the variable magnetic field increases, the field is squeezed out of the sphere: in the limit $\omega \to \infty$ , all the lines of force pass round the sphere, not through it. In a similar way, a magnetic field perpendicular to the axis of rotation is squeezed out of a rapidly rotating sphere.

---
