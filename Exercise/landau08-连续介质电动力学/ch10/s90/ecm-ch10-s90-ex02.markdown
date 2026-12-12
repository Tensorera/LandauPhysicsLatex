## 题面

> [中文第 8 卷 · §90 · 第 2 题 · 原书 PDF 第 404 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s90-problems.tex) / [英文第 8 卷 · §90 · 第 2 题 · 原书 PDF 第 326 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s90-problems.tex)

试确定半径为 $a$ 的理想导体球形空腔共振器中，电偶极型振荡和磁偶极型振荡的本征频率。空腔内为真空。

## 解答

### 解题思路

先用在球心正则的径向函数构造满足麦克斯韦方程的两类偶极场。球壁只要求切向电场为零，因此分别找出控制两类模式切向电场的径向因子，再令它们在 $r=a$ 处为零。

### 构造偶极场

采用高斯单位制并略去时间因子 $e^{-i\omega t}$。令 $k=\omega/c$，取常矢量 $\mathbf b$，定义

$$
f(r)=\frac{\sin kr}{r},\qquad
\mathbf U=\nabla\times(f\mathbf b),\qquad
\mathbf V=\nabla\times\mathbf U.
$$

$f(0)=k$，且 $f$ 满足 $\nabla^2 f+k^2 f=0$。因此 $\nabla\cdot\mathbf U=0$，并有 $\nabla\times\mathbf V=-\nabla^2\mathbf U=k^2\mathbf U$。这就给出两组满足 $\nabla\times\mathbf E=ik\mathbf H$ 和 $\nabla\times\mathbf H=-ik\mathbf E$ 的场

$$
\begin{array}{c|cc}
 & \mathbf E & \mathbf H\\ \hline
\text{电偶极型} & \mathbf V & -ik\mathbf U\\
\text{磁偶极型} & ik\mathbf U & \mathbf V
\end{array}
$$

例如取 $\mathbf b$ 沿极轴，$\mathbf U=f'(r)\hat{\mathbf r}\times\mathbf b$ 沿方位方向，角度因子为 $\sin\theta$，对应偶极角分布。改变 $\mathbf b$ 的方向给出该偶极频率的三个独立取向。中文转录的电偶极型 $\mathbf E$ 少了一次旋度。补上后才满足两条旋度方程，并得到下面的电偶极边界条件。

### 电偶极型频率

令 $\mathbf b_t=\mathbf b-\hat{\mathbf r}(\hat{\mathbf r}\cdot\mathbf b)$。用双旋度恒等式及 $\nabla^2 f=-k^2f$，得到

$$
\mathbf V=\nabla\bigl(f'(r)\hat{\mathbf r}\cdot\mathbf b\bigr)+k^2 f(r)\mathbf b,
\qquad
\mathbf V_t=\left(\frac{f'(r)}{r}+k^2 f(r)\right)\mathbf b_t.
$$

其中梯度的切向部分来自对 $\hat{\mathbf r}\cdot\mathbf b$ 的角向微分。在 $r=a$ 令 $\mathbf V_t=0$，代入 $f'(r)=k\cos(kr)/r-\sin(kr)/r^2$。记 $x=ka$，便得到

$$
x\cos x+(x^2-1)\sin x=0,
\qquad
\cot x=\frac1x-x \quad (x>0).
$$

各正根 $x_{{\rm e},s}$ 给出 $\omega_{{\rm e},s}=cx_{{\rm e},s}/a$，第一根为 $x_{{\rm e},1}\simeq 2.74$。

### 磁偶极型频率与全腔最低频率

磁偶极型的 $\mathbf E=ik f'(r)\hat{\mathbf r}\times\mathbf b$ 全部沿球面切向。令 $f'(a)=0$，得

$$
x\cos x-\sin x=0,
\qquad
\tan x=x \quad (x>0).
$$

各正根 $x_{{\rm m},s}$ 给出 $\omega_{{\rm m},s}=cx_{{\rm m},s}/a$，第一根为 $x_{{\rm m},1}\simeq 4.49$。两类方程都只取正根，$x=0$ 不对应非零振荡场。

要比较整个球腔的最低频率，可把任意角阶 $\ell$ 的正则径向解写成 $u_\ell(r)=rj_\ell(kr)$，其中 $j_\ell$ 是球贝塞尔函数。径向方程为

$$
-u_\ell''+\frac{\ell(\ell+1)}{r^2}u_\ell=k^2u_\ell.
$$

电型的切向电场正比于 $u_\ell'(a)$，磁型的切向电场正比于 $u_\ell(a)$。在同一 $\ell$ 下，磁型要求试探函数在球壁为零，电型的变分空间允许球壁值自由，其自然边界条件为 $u_\ell'(a)=0$，故磁型最低本征值不低于电型。增大 $\ell$ 又会增大径向算符中的正势项。无源电磁振荡从 $\ell=1$ 开始，球对称的径向场若满足无散度条件则正比于 $1/r^2$，球心正则性要求它为零。因此全腔最低角频率为 $\boxed{\omega_{\min}\simeq 2.74c/a}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In a stationary spherical electric dipole wave, the fields E and H are of the form

$$
\mathbf {E} = e ^ {- i \omega t} \operatorname{curl} \operatorname{curl} \left(\frac {\sin k r}{r} \mathbf {b}\right), \quad \mathbf {H} = - i k e ^ {- i \omega t} \operatorname{curl} \left(\frac {\sin k r}{r} \mathbf {b}\right),
$$

where $\mathbf{b}$ is a constant vector and $k = \omega /c$ (see Fields, §72). The boundary condition $\mathbf{n}\times \mathbf{E} = 0$ at $r = a$ gives $\cot ka = (ka)^{-1} - ka$ . The smallest root of this equation is $ka = 2.74$ . The frequency $\omega = 2.74c / a$ is the lowest eigenfrequency of a spherical resonator.

<!-- Source PDF p. 327 -->

In a stationary spherical magnetic dipole wave, we have

$$
\mathbf {E} = i k e ^ {- i \omega t} \operatorname{curl} \left(\frac {\sin k r}{r} \mathbf {b}\right), \quad \mathbf {H} = e ^ {- i \omega t} \operatorname{curl} \operatorname{curl} \left(\frac {\sin k r}{r} \mathbf {b}\right).
$$

The boundary condition on $\mathbb{E}$ gives the equation $\tan ka = ka$ , whose smallest root is $ka = 4.49$ .

---
