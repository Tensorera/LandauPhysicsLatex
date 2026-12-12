## 题面

> [中文第 6 卷 · §101 · 第 3 题 · 原书 PDF 第 449 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s101-problems.tex) / [英文第 6 卷 · §101 · 第 3 题 · 原书 PDF 第 395 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s101-problems.tex)

一根半无限长圆柱形管道内充满起初静止的多方气体。取活塞的初始位置为 $x=0$，管道沿 $x$ 轴正方向延伸。气体的初始声速为 $c_0$，多方指数为 $\gamma>1$。活塞从 $t=0$ 开始按速度规律 $U=at^n$ 运动，其中 $n>0$。求激波最初形成的时间和位置。

## 解答

### 解题思路

用发射时刻 $\tau$ 标记从活塞出发的右行特征线。激波最初形成于这些特征线开始会聚成包络的位置，因此先求每条特征线满足 $(\partial x/\partial\tau)_t=0$ 的时刻，再找其中最早的一个。

### 建立特征线方程

在向右传播的简单波中，气体速度 $v$ 与局部声速 $c$ 满足

$$
c=c_0+\frac{\gamma-1}{2}v,
\qquad
v+c=c_0+\frac{\gamma+1}{2}v.
$$

从活塞发出的特征线上，$v$ 保持为发射时刻的活塞速度 $U(\tau)$。活塞位置为 $X(\tau)=a\tau^{n+1}/(n+1)$，故

$$
v=a\tau^n,\qquad
x(t;\tau)=\frac{a\tau^{n+1}}{n+1}
 +(t-\tau)\left(c_0+\frac{\gamma+1}{2}a\tau^n\right),
\qquad 0\leq \tau\leq t.
$$

若 $a=0$，气体保持静止。若 $a<0$，活塞向外退，$U'(\tau)<0$。在气体仍贴住活塞的阶段，

$$
\left(\frac{\partial x}{\partial\tau}\right)_t
=-c(\tau)+(t-\tau)\frac{\gamma+1}{2}U'(\tau)<0.
$$

后发的特征线与先发的特征线分开，形成稀疏波。若活塞继续加速外退，使边界处的声速降到零，此后活塞与气体之间出现真空。这个过程中没有压缩激波形成。

### 求压缩波的最早会聚时刻

设 $a>0$，并记

$$
B=\gamma-1+n(\gamma+1).
$$

对特征线方程在固定 $t$ 下求导，得到

$$
\left(\frac{\partial x}{\partial\tau}\right)_t
=-c_0+\frac{an(\gamma+1)}{2}t\tau^{n-1}
-\frac{aB}{2}\tau^n.
$$

对于 $\tau>0$，令该导数为零，得到会聚时刻

$$
T(\tau)=\frac{2c_0}{an(\gamma+1)}\tau^{1-n}
+\frac{B}{n(\gamma+1)}\tau.
$$

由于 $B>n(\gamma+1)$，有 $T(\tau)>\tau$，这些会聚点都在相应特征线发出之后。波前由 $\tau=0$ 的特征线 $x=c_0t$ 给出。

- **$0<n<1$。** $T(\tau)$ 随 $\tau$ 增大而增大，且 $T(0^+)=0$。任取 $t>0$，$\partial x/\partial\tau$ 在 $\tau\to0^+$ 时为正，在 $\tau=t$ 时为 $-c(t)<0$。因此简单波解在任意短的正时间内已发生折叠。激波在活塞开始运动的极限时刻形成，即 $t_*=0$、$x_*=0$。
- **$n=1$。** $T(\tau)$ 随 $\tau$ 线性增大，最早会聚发生在 $\tau=0$ 的波前上。因此
  $$
  t_*=\frac{2c_0}{a(\gamma+1)},\qquad
  x_*=\frac{2c_0^2}{a(\gamma+1)}.
  $$
- **$n>1$。** $T(\tau)$ 在 $\tau\to0^+$ 和 $\tau\to\infty$ 时均趋于无穷，在波内有唯一的最小值。令 $T'(\tau_*)=0$，得到
  $$
  \tau_*^n=\frac{2c_0(n-1)}{aB},\qquad
  t_*=T(\tau_*)=\frac{B}{(n-1)(\gamma+1)}\tau_*.
  $$
  代回特征线方程，并用 $t_*-\tau_*=2\gamma\tau_*/[(n-1)(\gamma+1)]$，可得
  $$
  \begin{aligned}
  x_*
  &=c_0(t_*-\tau_*)+
  a\tau_*^{n+1}\left(\frac{1}{n+1}+\frac{\gamma}{n-1}\right)\\
  &=2c_0\tau_*\left(\frac{\gamma}{(n-1)(\gamma+1)}
  +\frac{1}{n+1}\right).
  \end{aligned}
  $$
  这两式连同 $\tau_*=[2c_0(n-1)/(aB)]^{1/n}$ 给出了所求时间和位置。$\tau_*$ 具有时间量纲，$c_0\tau_*$ 具有长度量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If a < 0, i.e. the piston moves out of the pipe, a simple rarefaction wave results, in which no shock wave is formed. We therefore assume that a > 0, i.e. the piston moves into the pipe, causing a simple compression wave.

When the function $v(x, t)$ is given by the parametric formulae (2), and $X = a\tau^{n+1} / (n + 1)$ , the time and place of formation of the shock wave are given by the equations

$$
\left. \begin{array}{l} \left(\frac {\partial x}{\partial \tau}\right) _ {t} = - c _ {0} + \frac {1}{2} t \tau^ {n - 1} a n (\gamma + 1) - \frac {1}{2} a \tau^ {n} [ \gamma - 1 + n (\gamma + 1) ] = 0, \\ \left(\frac {\partial^ {2} x}{\partial \tau^ {2}}\right) _ {t} = \frac {1}{2} t \tau^ {n - 2} a n (n - 1) (\gamma + 1) - \frac {1}{2} a n \tau^ {n - 1} [ \gamma - 1 + n (\gamma + 1) ] = 0, \end{array} \right\}\tag{3}
$$

where the second equation must be replaced by $\tau = 0$ if we are concerned with the formation of a shock wave at the forward front of the simple wave.

For n = 1 we find $\tau = 0$ , $t = 2c_{0}/a(\gamma + 1)$ , i.e. the shock wave is formed at the forward front at a finite time after the motion begins, in accordance with the results of Problem 1.

For n < 1, the derivative $\partial x/\partial\tau$ is of variable sign (and therefore the function $v(x)$ for given t is many-valued) for any t > 0. This means that a shock wave is formed at the piston as soon as it begins to move.

For $n > 1$ the shock wave is formed, not at the forward front of the simple wave, but at some intermediate point given by (3). Having determined $\tau$ and $t$ from (3), we can then find the place of formation of the discontinuity from (2). The result is

$$
\begin{array}{c} t = \left(\frac {2 c _ {0}}{a}\right) ^ {1 / n} \frac {1}{\gamma + 1} \left[ \frac {n + 1}{n - 1} \gamma + 1 \right] ^ {(n - 1) / n}, \\ x = 2 c _ {0} \left(\frac {2 c _ {0}}{a}\right) ^ {1 / n} \left[ \frac {\gamma}{\gamma + 1} + \frac {n - 1}{n + 1} \right] \frac {1}{(n - 1) ^ {(n - 1) / n} [ \gamma - 1 + n (\gamma + 1) ] ^ {1 / n}}. \end{array}
$$

---
