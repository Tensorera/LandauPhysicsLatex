## 题面

> [中文第 1 卷 · §18 · 第 1 题 · 原书 PDF 第 64 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex) / [英文第 1 卷 · §18 · 第 1 题 · 原书 PDF 第 77 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex)

求质点在半径为 $a$ 的刚性球上散射的有效截面。设 $r$ 为质点到球心的距离，相互作用势能在 $r<a$ 时为 $U=\infty$，在 $r>a$ 时为 $U=0$。碰撞几何见图 19。

## 解答

### 解题思路

先用碰撞点的球面法线把瞄准距离 $\rho$ 与质心系散射角 $\chi$ 联系起来，再把入射圆环的面积换算为单位立体角的截面。若球在实验室系中初始静止，还需做角度变换，并检查同一个实验室散射角是否对应两条质心系出射方向。

### 质心系中的微分截面和总截面

在相对运动中，质点在球外沿直线运动。碰撞时，速度的切向分量保持不变，法向分量反向。设 $\varphi_0$ 为从碰撞点指向来处的入射线与外法线之间的夹角。由图 19 的直角三角形和镜面反射几何，

$$
\rho=a\sin\varphi_0,\qquad
\chi=\pi-2\varphi_0,\qquad
\rho=a\cos\frac{\chi}{2}.
$$

因此，正碰 $\rho=0$ 对应反向散射 $\chi=\pi$，擦边极限 $\rho\to a$ 对应 $\chi\to0$。瞄准平面上半径从 $\rho$ 到 $\rho+\mathrm d\rho$ 的圆环面积给出相应的截面。记绕入射轴积分后的立体角元为 $\mathrm d\Omega=2\pi\sin\chi\,\mathrm d\chi$，则

$$
\mathrm d\sigma
=2\pi\rho\left|\frac{\mathrm d\rho}{\mathrm d\chi}\right|\mathrm d\chi
=\frac{\pi a^2}{2}\sin\chi\,\mathrm d\chi
=\frac{a^2}{4}\,\mathrm d\Omega.
$$

散射在质心系中各向同性。积分遍及整个球面，得总截面

$$
\sigma=4\pi\frac{a^2}{4}=\pi a^2.
$$

这也等于瞄准平面上所有会与球相撞的入射轨道所占的圆盘面积。

### 实验室系中入射质点的散射截面

设入射质点和球的质量分别为 $m_1$、$m_2$，球初始静止，入射速度为 $v_\infty\hat{\mathbf z}$。记碰撞后相对速度的单位方向为 $\hat{\mathbf n}$，其与 $\hat{\mathbf z}$ 的夹角为 $\chi$。令 $k=m_1/m_2$，则质点在实验室系中的末速度为

$$
\mathbf v_1'=\frac{m_2v_\infty}{m_1+m_2}
\bigl(\hat{\mathbf n}+k\hat{\mathbf z}\bigr).
$$

令 $\theta_1$ 为 $\mathbf v_1'$ 与入射轴的夹角，$\hat{\mathbf e}_1$ 为其单位方向，并写成 $\hat{\mathbf n}+k\hat{\mathbf z}=\lambda\hat{\mathbf e}_1$，其中 $\lambda>0$。设 $t=\cos\theta_1$。由 $|\lambda\hat{\mathbf e}_1-k\hat{\mathbf z}|=1$ 得

$$
D=\sqrt{1-k^2\sin^2\theta_1},\qquad
\lambda_\pm=kt\pm D,\qquad
\cos\chi=\lambda_\pm t-k.
$$

方位角在这一步变换中保持不变。对每个满足 $\lambda_\pm>0$ 的分支，单位立体角的截面要乘上雅可比

$$
\left|\frac{\mathrm d\cos\chi}{\mathrm dt}\right|
=\left|2kt\pm\frac{D^2+k^2t^2}{D}\right|
=\frac{\lambda_\pm^2}{D},
\qquad
D^2+k^2t^2=1+k^2\cos 2\theta_1.
$$

当 $m_1<m_2$ 时，只有正号分支适用，$\theta_1$ 可遍及 $0\leq\theta_1\leq\pi$。于是

$$
\frac{\mathrm d\sigma_1}{\mathrm d\Omega_1}
=\frac{a^2}{4}
\left(
2k\cos\theta_1+
\frac{1+k^2\cos 2\theta_1}{\sqrt{1-k^2\sin^2\theta_1}}
\right).
$$

当 $m_1>m_2$ 时，出射方向限于前向锥 $0\leq\theta_1\leq\arcsin(1/k)$。锥内两个分支均适用，须将它们的截面相加，得

$$
\frac{\mathrm d\sigma_1}{\mathrm d\Omega_1}
=\frac{a^2}{2}
\frac{1+k^2\cos 2\theta_1}{\sqrt{1-k^2\sin^2\theta_1}}.
$$

锥外截面为零。锥缘两分支合并，单位立体角的截面出现可积发散。

当 $m_1=m_2$ 时，$\hat{\mathbf n}+\hat{\mathbf z}$ 平分这两个单位矢量的夹角，故 $\chi=2\theta_1$。直接变换立体角即得

$$
\frac{\mathrm d\sigma_1}{\mathrm d\Omega_1}
=a^2\cos\theta_1,\qquad 0\leq\theta_1<\frac{\pi}{2}.
$$

后半球截面为零。$\chi=\pi$ 时质点在实验室系中停下，出射方向取极限理解。带绝对值的写法也须限于运动学允许的角域。英文对照的几条实验室系公式末尾误写了 $\mathrm d\sigma_1$，这里对应的微元是 $\mathrm d\Omega_1=2\pi\sin\theta_1\,\mathrm d\theta_1$。

### 实验室系中球的反冲截面

球的末速度为

$$
\mathbf v_2'=\frac{m_1v_\infty}{m_1+m_2}
\bigl(\hat{\mathbf z}-\hat{\mathbf n}\bigr).
$$

因此其反冲角 $\theta_2$ 满足 $\tan\theta_2=\sin\chi/(1-\cos\chi)=\cot(\chi/2)$，即 $\chi=\pi-2\theta_2$。用这一关系变换质心系截面，得

$$
\frac{\mathrm d\sigma_2}{\mathrm d\Omega_2}
=\frac{a^2}{4}\,
\frac{\sin\chi}{\sin\theta_2}
\left|\frac{\mathrm d\chi}{\mathrm d\theta_2}\right|
=a^2\cos\theta_2,\qquad 0\leq\theta_2<\frac{\pi}{2}.
$$

后半球截面为零。$\chi=0$ 时球没有反冲，$\theta_2=\pi/2$ 是角度的极限值。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since a particle moves freely outside the sphere and cannot penetrate into it, the path consists of two straight lines symmetrical about the radius to the point where the particle strikes the sphere (Fig. 19). It is evident from Fig. 19 that

$$
\rho = a \sin \phi_ {0} = a \sin \frac {1}{2} (\pi - \chi) = a \cos \frac {1}{2} \chi .
$$

Fig. 19 [English PDF p. 77]

Substituting in (18.7) or (18.8), we have

$$
\mathrm{d} \sigma = \frac {1}{2} \pi a ^ {2} \sin \chi \mathrm{d} \chi = \frac {1}{4} a ^ {2} \mathrm{d} o,\tag{i}
$$

i.e. the scattering is isotropic in the C system. On integrating $d\sigma$ over all angles, we find that the total cross-section $\sigma = \pi a^{2}$ , in accordance with the fact that the “impact area” which the particle must strike in order to be scattered is simply the cross-sectional area of the sphere.

In order to change to the $L$ system, $\chi$ must be expressed in terms of $\theta_{1}$ by (17.4). The calculations are entirely similar to those of §16, Problem 2, on account of the formal resemblance between formulae (17.4) and (16.5). For $m_{1} < m_{2}$ (where $m_{1}$ is the mass of the particle and $m_{2}$ that of the sphere) we have

$$
\mathrm{d} \sigma_ {1} = \frac {1}{4} a ^ {2} \bigg [ 2 (m _ {1} / m _ {2}) \cos \theta_ {1} + \frac {1 + (m _ {1} / m _ {2}) ^ {2} \cos 2 \theta_ {1}}{\sqrt {[ 1 - (m _ {1} / m _ {2}) ^ {2} \sin^ {2} \theta_ {1} ]}} \bigg ] \mathrm{d} \sigma_ {1},
$$

where $\mathrm{do}_1 = 2\pi \sin \theta_1\mathrm{d}\theta_1$ . If, on the other hand, $m_2 <   m_1$ , then

$$
\mathrm{d} \sigma_ {1} = \frac {1}{2} a ^ {2} \frac {1 + (m _ {1} / m _ {2}) ^ {2} \cos 2 \theta_ {1}}{\sqrt {[ 1 - (m _ {1} / m _ {2}) ^ {2} \sin^ {2} \theta ]}} \mathrm{d} \sigma_ {1}.
$$

For $m_1 = m_2$ , we have $\mathrm{d}\sigma_1 = a^2 |\cos \theta_1| \mathrm{d}\sigma_1$ , which can also be obtained directly by substituting $\chi = 2\theta_1$ from (17.9) in (1).

For a sphere originally at rest, $\chi = \pi - 2\theta_{2}$ in all cases, and substitution in (1) gives

$$
\mathrm{d} \sigma_ {2} = a ^ {2} | \cos \theta_ {2} | \mathrm{d} o _ {2}.
$$

[Source: Mechanics, §18, Problem 1, English PDF pp. 77–78.]

---
