## 题面

> [中文第 6 卷 · §24 · 第 1 题 · 原书 PDF 第 112 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex) / [英文第 6 卷 · §24 · 第 1 题 · 原书 PDF 第 100 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s24-problems.tex)

两块平行平板之间有一层黏性流体，其中一块平板在自身平面内作简谐振动，另一块固定。求流体作用于每块平板的摩擦力。

本节各题沿用式（24.4）的记号。设流体的密度为 $\rho$，动力黏度为 $\eta$，运动黏度为 $\nu=\eta/\rho$。对角频率 $\omega>0$，采用时间因子 $e^{-i\omega t}$，并定义

$$
\delta=\sqrt{\frac{2\nu}{\omega}},\qquad
k=\frac{1+i}{\delta},\qquad
k^2=\frac{i\omega}{\nu}.
$$

用复数表示简谐量时，实际物理量取其实部。

## 解答

### 解题思路

平板只沿切向运动，因此只需求切向速度随法向距离的变化。先用两壁的无滑移条件确定速度，再从两壁的速度梯度求剪应力，并按各壁所接触的流体一侧确定力的符号。

### 速度分布与两壁受力

令运动壁为 $x=0$，固定壁为 $x=h$，振动沿 $y$ 方向，运动壁速度记为 $u(t)=u_0e^{-i\omega t}$。在无沿板压强梯度、流动沿板均匀的条件下，切向速度 $v(x,t)$ 满足

$$
\frac{\partial v}{\partial t}
=\nu\frac{\partial^2v}{\partial x^2}.
$$

令 $v=V(x)e^{-i\omega t}$，则 $V''+k^2V=0$。无滑移条件给出 $V(0)=u_0$ 和 $V(h)=0$。取在 $x=h$ 自动为零的正弦解，得到

$$
v(x,t)=u(t)\frac{\sin[k(h-x)]}{\sin(kh)},\qquad
\frac{\partial v}{\partial x}
=-ku(t)\frac{\cos[k(h-x)]}{\sin(kh)}.
$$

流体内的剪应力为 $\sigma_{xy}=\eta\,\partial v/\partial x$。从两块平板分别指向流体的法向为 $+\mathbf e_x$ 和 $-\mathbf e_x$，因而流体作用于两板的单位面积切向力分别为

$$
P_{1y}=\left.\eta\frac{\partial v}{\partial x}\right|_{x=0}
=-\eta k u(t)\cot(kh),
$$

$$
P_{2y}=-\left.\eta\frac{\partial v}{\partial x}\right|_{x=h}
=\frac{\eta k u(t)}{\sin(kh)}.
$$

实际摩擦力取上述表达式的实部。若平板受力面积为 $S$，且可忽略边缘效应，则总力为相应的单位面积力乘以 $S$。当 $h/\delta\ll1$ 时，两壁的力分别趋于 $-\eta u/h$ 和 $+\eta u/h$，与线性剪切流的结果一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek a solution of equation (24.3) in the form†

$$
v = (A \sin k x + B \cos k x) e ^ {- i \omega t},
$$

and determine $A$ and $B$ from the conditions $v = u = u_0 e^{-i\omega t}$ for $x = 0$ and $v = 0$ for $x = h$ , where $h$ is the distance between the planes. The result is

$$
v = u \frac {\sin k (h - x)}{\sin k h}.
$$

The frictional force per unit area on the moving plane is

$$
P _ {1 y} = \eta (\partial v / \partial x) _ {x = 0} = - \eta k u \cot k h,
$$

while that on the fixed plane is

$$
P _ {2 y} = - \eta (\partial v / \partial x) _ {x = h} = \eta k u \operatorname{cosec} k h,
$$

the real parts of all quantities being understood.

<!-- Source footnote, PDF p. 100 -->
† In all the Problems to this section k and δ are defined as in (24.4).

---
