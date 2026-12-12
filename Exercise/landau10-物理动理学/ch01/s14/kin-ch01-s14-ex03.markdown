## 题面

> [中文第 10 卷 · §14 · 第 3 题 · 原书 PDF 第 63 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s14-problems.tex) / [英文第 10 卷 · §14 · 第 3 题 · 原书 PDF 第 64 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s14-problems.tex)

半径为 $R$ 的球体浸没在气体中，远离球体处维持恒定温度梯度 $\nabla T=\mathbf A$。求热滑移引起的气体作用在球体上的力 $\mathbf F$。

## 解答

### 解题思路

球体和气体的热导率共同决定球面上的切向温度梯度。先用稳态导热边界条件求这个梯度，再将它换算为滑移速度，用球外的斯托克斯流求合力。

### 球面温度梯度

设球体和气体的热导率分别为 $\kappa_1$ 和 $\kappa_2$，气体的剪切黏度为 $\eta$，热滑移系数为 $\mu$。取球心为原点、$\mathbf A$ 为极轴，令 $A=|\mathbf A|$，极角为 $\theta$。采用轻度稀薄气体的小梯度近似，在球体固定、远处气体静止的条件下工作。流速是一阶小量，因此温度扰动的对流在所求阶次可忽略。球内外的温度均满足拉普拉斯方程。满足球心有限和远场条件的轴对称解为
$$
T_{\rm in}=T_0+C r\cos\theta,
\qquad
T_{\rm out}=T_0+\left(Ar+\frac{B}{r^2}\right)\cos\theta.
$$
在主阶导热近似中，球面温度连续，法向热流连续。因此
$$
C=A+\frac{B}{R^3},
\qquad
\kappa_1 C=\kappa_2\left(A-\frac{2B}{R^3}\right).
$$
消去 $B$ 后得
$$
C=\frac{3\kappa_2}{\kappa_1+2\kappa_2}A,
\qquad
\frac1R\frac{\partial T(R,\theta)}{\partial\theta}
=-\frac{3\kappa_2}{\kappa_1+2\kappa_2}A\sin\theta.
$$

### 热滑移驱动的球外流动

在线性阶，球外速度 $\mathbf v$ 和压强扰动 $p$ 满足 $\eta\nabla^2\mathbf v=\nabla p$、$\nabla\cdot\mathbf v=0$。记 $\mathbf n=\mathbf r/r$。与球面滑移具有相同角分布、且在无穷远衰减的两个解可以组合成
$$
\mathbf v=
-\frac{a}{r}\big[\mathbf A+\mathbf n(\mathbf A\cdot\mathbf n)\big]
+\frac{b}{r^3}\big[3\mathbf n(\mathbf A\cdot\mathbf n)-\mathbf A\big],
\qquad
p=-\frac{2\eta a}{r^2}(\mathbf A\cdot\mathbf n).
$$
第二个速度项正比于调和函数 $(\mathbf A\cdot\mathbf r)/r^3$ 的梯度，无需压强项即可满足斯托克斯方程。第一个速度项的拉普拉斯算符给出上式所列压强的梯度除以 $\eta$。这也确定了两个项不同的径向幂次。

速度的径向和极角分量为
$$
v_r=2A\cos\theta\left(-\frac a r+\frac b{r^3}\right),
\qquad
v_\theta=A\sin\theta\left(\frac a r+\frac b{r^3}\right).
$$
球面不可穿透，故 $v_r(R)=0$，给出 $b=aR^2$。球面切向气体速度等于热滑移速度，故
$$
v_\theta(R)=\frac{\mu}{R}\frac{\partial T}{\partial\theta}
\quad\Longrightarrow\quad
a=\frac b{R^2}=-\frac{3\kappa_2 R\mu}{2(\kappa_1+2\kappa_2)}.
$$

### 应力积分与受力方向

流体应力为 $\boldsymbol\sigma=-p\mathbf I+\eta[\nabla\mathbf v+(\nabla\mathbf v)^{\mathsf T}]$。由于球外 $\nabla\cdot\boldsymbol\sigma=0$，在任意同心球面上积分 $\boldsymbol\sigma\cdot\mathbf n$ 都给出同一个结果，等于气体作用在固体球面上的力。取积分球面趋于无穷远，$r^{-3}$ 速度项产生的应力衰减为 $r^{-4}$，积分后趋于零。由 $r^{-1}$ 速度项和相应压强得到
$$
\sigma_{rr}=-p+2\eta\,\partial_r v_r
=\frac{6\eta a}{r^2}(\mathbf A\cdot\mathbf n),
\qquad
\sigma_{r\theta}=0
$$
到远场应力的主阶。因此，利用 $\int n_i n_j\,d\Omega=(4\pi/3)\delta_{ij}$，
$$
\boxed{
\mathbf F
=8\pi\eta a\,\mathbf A
=-\frac{12\pi\eta\mu R\kappa_2}{\kappa_1+2\kappa_2}\,\mathbf A
}.
$$
当 $\mu>0$ 时，球体受力指向冷端。在 $\kappa_1/\kappa_2\to\infty$ 的极限，球面趋于等温，滑移和受力均趋于零。这里沿用本节的小梯度条件，球半径上的温度变化须远小于绝对温度，且平均自由程须远小于 $R$。前两题的圆管也要求半径尺度上的温度变化很小。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The temperature distribution within the sphere is given by

$$
T = \frac {3 \kappa_ {2}}{\kappa_ {1} + 2 \kappa_ {2}} A r \cos \theta ,
$$

where $\kappa_{1}$ and $\kappa_{2}$ are the thermal conductivities of the sphere and the gas; r and $\theta$ are spherical polar coordinates with the origin at the centre of the sphere and the polar axis along A (see FM, §50, Problem 2). Hence we find for the temperature gradient along the surface of the sphere

$$
\frac {1}{R} \frac {\partial T}{\partial \theta} = - \frac {3 \kappa_ {2}}{\kappa_ {1} + 2 \kappa_ {2}} A \sin \theta .
$$

The laminar flow of the gas resulting from the thermal slip is determined only by the one vector A. The corresponding solution of the Navier-Stokes equation may therefore be sought in the same form as in the problem of liquid flow past a sphere moving in it (see FM, §20):

$$
\mathbf {v} = - a \frac {\Lambda + n (\Lambda , n)}{r} + b \frac {3 n (\Lambda , n) - \Lambda}{r},
$$

where $n = r / r$ ; the additive constant in $v$ is omitted, since we must have $v = 0$ as $r \to x$ . The constants $a$ and $b$ are found from the conditions

$$
\tau_ {r} = 0, \quad v _ {\theta} = (\mu / R) \partial T / \partial \theta \quad \text { at } \quad r = R;
$$

<!-- Source PDF p. 65 -->

their values are

$$
a = b / R ^ {2} = - 3 \kappa_ {2} R \mu / 2 (\kappa_ {1} + 2 \kappa_ {2}).
$$

The force on the sphere is

$$
\mathbf {F} = 8 \pi a \eta \mathrm{A}: - 1 2 \pi \eta \mu R \kappa_ {2} \nabla T / (\kappa_ {1} + 2 \kappa_ {2}).
$$

For the surface effects considered in these Problems to be in fact small compared with the volume effects, the temperature must vary only slightly over the radius of the tube in Problems 1 and 2, and over the radius of the sphere in Problem 3.

---
