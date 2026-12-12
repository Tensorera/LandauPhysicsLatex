## 题面

> [中文第 6 卷 · §101 · 第 2 题 · 原书 PDF 第 449 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s101-problems.tex) / [英文第 6 卷 · §101 · 第 2 题 · 原书 PDF 第 395 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s101-problems.tex)

一根半无穷长圆柱形管道的 $x>0$ 一侧充满初始静止的多方气体。活塞初始位于 $x=0$，从 $t=0$ 起按任意给定的规律运动。求活塞运动产生的简单波。

## 解答

### 解题思路

对任意的活塞轨迹，给定气体速度可能在不同时刻出现在活塞表面。用特征线的发出时刻 $\tau$ 作参数，就能由 $X(\tau)$ 定出其起点，由 $X'(\tau)$ 定出其传播速度和所携带的气体状态。

### 简单波的参数解

记 $X(t)$ 为活塞位置，$X(0)=0$，$U(t)=X'(t)$。气体位于活塞右侧，初始压强、密度和声速分别为 $p_0,\rho_0,c_0$，多方指数为 $\gamma>1$。在由活塞激发、向右传入静止气体的简单波中，

$$
c=c_0+\frac{\gamma-1}{2}v,
\qquad
v+c=c_0+\frac{\gamma+1}{2}v.
$$

气体与活塞接触时，边界条件是 $v(X(\tau),\tau)=X'(\tau)$。沿由这点发出的右行特征线，$v$ 保持不变，因此对 $t\ge\tau$ 有

$$
\begin{aligned}
v(t,x)&=X'(\tau),\\
x&=X(\tau)+(t-\tau)
\left[c_0+\frac{\gamma+1}{2}X'(\tau)\right].
\end{aligned}
$$

给定 $(t,x)$，从第二式确定到达该点的发出时刻 $\tau$，再由第一式求 $v$。令 $c=c_0+(\gamma-1)X'(\tau)/2$，则

$$
\rho=\rho_0\left(\frac{c}{c_0}\right)^{2/(\gamma-1)},
\qquad
p=p_0\left(\frac{c}{c_0}\right)^{2\gamma/(\gamma-1)}.
$$

### 参数解对应的流动区域

若活塞从静止连续启动，$\tau=0$ 的特征线是 $x=c_0t$，它与右侧的静止气体相接。在活塞与波前之间，只要气体保持接触且特征线尚未相交，上述方程就给出单值的流动。对光滑的 $X$，可用下式检查相邻特征线是否汇聚到同一点

$$
\frac{\partial x}{\partial\tau}
=-\left[c_0+\frac{\gamma-1}{2}X'(\tau)\right]
+(t-\tau)\frac{\gamma+1}{2}X''(\tau).
$$

其中方括号是特征线发出时活塞表面的声速。若活塞向外退得过快，接触状态要求该声速降至零，继续退行便可能在活塞与气体之间形成真空。若压缩使特征线相交，则需要引入激波才能继续求流动。

若启动时速度有跳变，还须解原点处的初始波。突然向外运动时，从原点发出的中心稀疏扇连接静止气体与后续的活塞扰动，扇内满足 $x/t=c_0+(\gamma+1)v/2$，最快的外退速度受 $c=0$ 的真空条件限制。突然向内运动时，初始压缩以激波传播。参数式描述的是与活塞相接、由其发出的连续简单波部分。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the piston begin to move at time $t = 0$ according to the law $x = X(t)$ (with $X(0) = 0$ ); its velocity is $U = X'(t)$ . The boundary condition on the piston ( $v = U$ for $x = X$ ) gives $v = X'(t)$ , $f(v) = X(t) - t[c_0 + \frac{1}{2}(\gamma + 1)X'(t)]$ . If we now regard $t$ as a parameter, these two equations determine the function $f(v)$ in parametric form. Denoting the parameter by $\tau$ , we can write the solution as

$$
v = X ^ {\prime} (\tau), \quad x = X (\tau) + (t - \tau) [ c _ {0} + \frac {1}{2} (\gamma + 1) X ^ {\prime} (\tau) ],\tag{2}
$$

which determines, in parametric form, the required function $v(t, x)$ in the simple wave which is caused by the motion of the piston.

---
