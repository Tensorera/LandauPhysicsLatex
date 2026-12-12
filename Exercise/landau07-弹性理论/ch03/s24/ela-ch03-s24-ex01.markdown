## 题面

> [中文第 7 卷 · §24 · 第 1 题 · 原书 PDF 第 126 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s24-problems.tex) / [英文第 7 卷 · §24 · 第 1 题 · 原书 PDF 第 122 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s24-problems.tex)

一厚度为 $h$ 的平面平行弹性层（介质 1）位于弹性半空间（介质 2）上。层内有振动方向平行于层边界的横波沿层传播。确定这种表面导波的频率与波矢之间的关系。

## 解答

### 解题思路

令波沿 $x$ 传播，位移就只沿与传播方向垂直的 $y$ 轴。先用层顶的零剪应力条件和半空间深处的衰减条件选出两侧的位移形式，再在分界面匹配位移与剪应力。

### 波动方程与边界条件

取接合面为 $z=0$，弹性层占 $0\le z\le h$，半空间占 $z<0$。按自由表面、两介质完全接合的边界条件求解。设两介质为均匀各向同性弹性体，剪切模量为 $\mu_j$，质量密度为 $\rho_j$，横波速度为 $c_{tj}=\sqrt{\mu_j/\rho_j}$，其中 $j=1,2$。

设 $u_{yj}=F_j(z)e^{\mathrm i(kx-\omega t)}$，其余位移分量为零，并取 $k>0$、$\omega>0$。这个位移场的散度为零，横波方程给出

$$
F_j''+\left(\frac{\omega^2}{c_{tj}^2}-k^2\right)F_j=0,
\qquad
\sigma_{zy,j}=\mu_j F_j'(z)e^{\mathrm i(kx-\omega t)}.
$$

半空间中的波必须随 $z\to-\infty$ 衰减，故

$$
F_2(z)=A e^{\kappa_2 z},\qquad
\kappa_2=\sqrt{k^2-\frac{\omega^2}{c_{t2}^2}}>0.
$$

由层顶自由与接合面连续，层内振幅满足

$$
F_1'(h)=0,\qquad
F_1(0)=A,\qquad
\mu_1F_1'(0)=\mu_2\kappa_2 F_1(0).
$$

### 色散方程与存在条件

记 $\kappa_1^2=\omega^2/c_{t1}^2-k^2$。若 $\kappa_1^2<0$，令 $\gamma=\sqrt{-\kappa_1^2}$，满足层顶条件的解为 $F_1(z)=B\cosh[\gamma(h-z)]$。对非零解，其界面导数与位移之比为 $-\gamma\tanh(\gamma h)<0$，而接合条件要求该比值为 $\mu_2\kappa_2/\mu_1>0$。若 $\kappa_1^2=0$，层顶条件使 $F_1$ 为常量，比值为零，也无法匹配。因此必须有 $\kappa_1^2>0$。

取 $\kappa_1>0$，满足层顶条件的解为 $F_1(z)=B\cos[\kappa_1(h-z)]$。代入界面条件得到

$$
\mu_1\kappa_1\sin(\kappa_1 h)
=\mu_2\kappa_2\cos(\kappa_1 h).
$$

$\cos(\kappa_1h)=0$ 时上式无法成立，因而导波的色散关系可写成

$$
\boxed{\tan(\kappa_1 h)=\frac{\mu_2\kappa_2}{\mu_1\kappa_1}},
\qquad
\kappa_1=\sqrt{\frac{\omega^2}{c_{t1}^2}-k^2},
\quad
\kappa_2=\sqrt{k^2-\frac{\omega^2}{c_{t2}^2}}.
$$

两根都必须严格为正，所以 $c_{t1}<\omega/k<c_{t2}$，这样的导波要求层内横波速度低于半空间中的横波速度。满足 $c_{t1}<c_{t2}$ 时，对每个 $k>0$ 都有一个基模。具体地，令 $x=\kappa_1 h$，其允许上界为 $x_{\max}=kh\sqrt{c_{t2}^2/c_{t1}^2-1}$。方程右侧随 $x$ 增大而严格递减，左侧则在每个区间 $m\pi<x<m\pi+\pi/2$ 内严格递增。只要 $x_{\max}>m\pi$，两侧就在该区间的允许部分内恰好相交一次，其中 $m=0,1,2,\ldots$。等号处 $\kappa_2=0$，位移已失去深度衰减。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the plane separating the slab from the half-space as the $xy$ -plane, the half-space being in $z < 0$ and the slab in $0 \leqslant z \leqslant h$ . In the slab we have

$$
u _ {x 1} = u _ {z 1} = 0, \quad u _ {y 1} = f (z) e ^ {i (k x - \omega t)},
$$

and in medium 2 a damped wave:

$$
u _ {x 2} = u _ {z 2} = 0, \quad u _ {y 2} = A e ^ {\kappa_ {2} z} e ^ {i (k x - \omega t)}, \quad \kappa_ {2} = \sqrt {(k ^ {2} - \omega^ {2} / c _ {t 2} ^ {2})}.
$$

For the function $f(z)$ we have the equation

$$
f ^ {\prime \prime} + \kappa_ {1} ^ {2} f = 0, \quad \kappa_ {1} = \sqrt {\left(\omega^ {2} / c _ {t 1} ^ {2} - k ^ {2}\right)}
$$

(we shall see below that $\kappa_{1}^{2} > 0$ ), whence $f(z) = B \sin \kappa_{1}z + C \cos \kappa_{1}z$ . At the free surface of the slab ( $z = h$ ) we must have $\sigma_{zy} = 0$ , i.e. $\partial u_{y1} / \partial z = 0$ . At the boundary between the two media ( $z = 0$ ) the conditions are $u_{y1} = u_{y2}$ , $\mu_{1} \partial u_{y1} / \partial z = \mu_{2} \partial u_{y2} / \partial z$ , $\mu_{1}$ and $\mu_{2}$ being the moduli of rigidity for the two media. From these conditions we find three equations for $A, B, C$ , and the compatibility condition is $\tan \kappa_{1}h = \mu_{2} \kappa_{2} / \mu_{1} \kappa_{1}$ . This equation gives $\omega$ as an implicit function of $k$ ; it has solutions only for real $\kappa_{1}$ and $\kappa_{2}$ , and so $c_{t2} > \omega / k > c_{t1}$ . Hence we see that such waves can be propagated only if $c_{t2} > c_{t1}$ .

---
