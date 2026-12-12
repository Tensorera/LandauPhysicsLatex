## 题面

> [中文第 6 卷 · §51 · 第 1 题 · 原书 PDF 第 237 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s51-problems.tex) / [英文第 6 卷 · §51 · 第 1 题 · 原书 PDF 第 214 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s51-problems.tex)

无穷大介质的比热容和热导率均为温度的幂函数，密度为常量。在某一时刻，由任意热源释放的热量已传播到某一区域的边界，区域外的温度为零。求从受热区内接近边界时，温度趋于零的规律。

## 解答

### 解题思路

先把温度换成单位体积的焓，使热传导方程直接写成能量守恒的形式。再在随边界移动的坐标中积分，用冷区的零热流确定积分常数。

### 将热传导方程写成焓的方程

设单位质量的比热容为 $c_p=c_*T^p$，热导率为 $\varkappa=\varkappa_*T^q$，其中 $c_*,\varkappa_*>0$，密度 $\rho$ 为常量。以 $T=0$ 为零焓基准需要 $p>-1$，此时单位体积的焓为

$$
W=\rho\int_0^T c_p(s)\,\mathrm ds
=C T^{p+1},\qquad C=\frac{\rho c_*}{p+1}.
$$

若 $p\leq-1$，从零温积分得到的焓发散，以下以零温为有限焓基准的模型便不适用。由 $\nabla W=\rho c_p\nabla T$，可将热扩散率写成

$$
\chi=\frac{\varkappa}{\rho c_p}=aW^n,\qquad
n=\frac{q-p}{p+1},\qquad
a=\frac{\varkappa_*}{\rho c_*}C^{-n}.
$$

于是热源以外的能量方程为

$$
\frac{\partial W}{\partial t}
=\nabla\cdot(\varkappa\nabla T)
=a\nabla\cdot(W^n\nabla W).
$$

### 求移动边界附近的温度

取一小块光滑边界，设其以非零的有限速度 $v>0$ 向冷区推进。求距边界很近时的主导项，可在短时间内把这块边界视为以恒速移动的平面。令 $x$ 沿外法线，$z=x-vt$，边界在 $z=0$，受热区在 $z<0$。代入 $W=W(z)$ 并积分一次，得

$$
-vW'=a(W^n W')',\qquad
aW^n W'+vW=\text{常量},
$$

其中撇号表示对 $z$ 求导。边界上 $W\to0$，冷区的热流为零。由于焓在边界连续，移动边界上没有焓跃变可以平衡热流跃变，故热侧的热流也趋于零。积分常量因此为零。

在 $W>0$ 处除以 $W$，得到 $W^{n-1}W'=-v/a$。若 $n>0$，以 $W(0)=0$ 积分，并记 $d=-z$ 为受热区内到边界的距离，则

$$
W^n\simeq \frac{nv}{a}d,\qquad
\boxed{T\simeq C^{-1/(p+1)}
\left(\frac{nv}{a}d\right)^{1/(q-p)}}.
$$

这里 $n>0$ 等价于 $q>p$。相应的热流为 $-aW^nW'=vW$，它在边界趋于零，与冷区相接。

若 $n=0$，积分给出 $\ln W=\text{常量}-vz/a$，有限 $z$ 处达不到 $W=0$。若 $n<0$，同一次积分给出 $W^n=\text{常量}-nvz/a$，而 $W\to0$ 要求左边趋于无穷大，在有限距离处也无法达到。因此 $n>0$ 支持上述有限距离的传播前沿，$n\leq0$ 则没有这种前沿，传播可以在任意远处产生温度尾部。这里求得的幂律对应正在以 $v>0$ 推进的光滑边界。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If $\kappa$ and $c_{p}$ vary as powers of the temperature, the same is true of the thermometric conductivity $\chi$ and of the heat function

$$
w = \int c _ {p} \mathrm{d} T
$$

(we omit a constant in w). Hence we can put $\chi = aW^n$ , denoting by $W = \rho w$ the heat function per unit volume. Then the thermal conduction equation

$$
\rho c _ {p} \partial T / \partial t = \operatorname{div} (\kappa \operatorname{grad} T)
$$

becomes

$$
\partial W / \partial t = a \operatorname{div} (W ^ {n} \operatorname{grad} W).\tag{1}
$$

During a short interval of time, a small portion of the boundary of the region may be regarded as plane, and its rate of displacement in space, v, may be supposed constant. Accordingly, we seek a solution of equation (1) in the form $W = W(x - vt)$ , where x is the coordinate in the direction perpendicular to the boundary. We have

$$
- v \mathrm{d} W / \mathrm{d} x = a \mathrm{d} (W ^ {n} \mathrm{d} W / \mathrm{d} x) / \mathrm{d} x,\tag{2}
$$

whence we find, after two integrations, that $W$ vanishes as

$$
W \propto | x | ^ {1 / n},\tag{3}
$$

where $|x|$ is the distance from the boundary of the heated region. This also confirms our conclusion that, if n > 0, the heated region has a boundary outside which W and T are zero. If $n \leqslant 0$ , then equation (2) has no solution vanishing at a finite distance, i.e. the heat is distributed through all space at every instant.

---
