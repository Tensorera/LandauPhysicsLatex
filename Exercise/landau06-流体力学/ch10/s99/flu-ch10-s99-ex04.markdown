## 题面

> [中文第 6 卷 · §99 · 第 4 题 · 原书 PDF 第 437 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex) / [英文第 6 卷 · §99 · 第 4 题 · 原书 PDF 第 384 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex)

一根无穷长管道由活塞隔开。初始时活塞静止于 $x=0$，左侧 $x<0$ 充满压强为 $p_0$ 的静止多方气体，右侧 $x>0$ 为真空。求活塞在气体膨胀作用下的运动。

## 解答

### 解题思路

要求活塞的加速度，需要先把活塞表面的压强写成活塞速度 $U$ 的函数。气体向右膨胀，稀疏波向左传入静止气体，因此应使用与这支波对应的特征不变量，再积分活塞的受力方程。

### 活塞表面的气体压强

记初始声速为 $c_0$，多方指数为 $\gamma>1$，活塞的位置为 $X(t)$。左行简单波满足

$$
v+\frac{2c}{\gamma-1}=\frac{2c_0}{\gamma-1}.
$$

稀疏波的前缘 $x=-c_0t$ 向左传入静止气体，波区的另一边界是活塞 $x=X(t)$。在活塞表面，气体速度等于 $U=\dot X$，因而该处的声速和压强为

$$
c_{\mathrm p}=c_0-\frac{\gamma-1}{2}U,
\qquad
p_{\mathrm p}=p_0\left(\frac{c_{\mathrm p}}{c_0}\right)^{2\gamma/(\gamma-1)}.
$$

### 速度和位置

设 $m$ 是活塞单位面积的质量。右侧真空的压强为零，故单位面积的净推力为 $p_{\mathrm p}$，有

$$
m\frac{\mathrm dU}{\mathrm dt}
=p_0\left(1-\frac{\gamma-1}{2c_0}U\right)^{2\gamma/(\gamma-1)},
\qquad U(0)=0.
$$

令 $U_{\max}=2c_0/(\gamma-1)$、$y=1-U/U_{\max}$、$n=2\gamma/(\gamma-1)$，则

$$
\frac{\mathrm dy}{\mathrm dt}=-\frac{p_0}{mU_{\max}}y^n,
\qquad
y^{1-n}=1+(n-1)\frac{p_0}{mU_{\max}}t.
$$

设 $b=(\gamma+1)p_0/(2mc_0)$、$k=(\gamma-1)/(\gamma+1)$，得到

$$
U(t)=U_{\max}\left[1-(1+bt)^{-k}\right].
$$

再用 $X(0)=0$ 积分一次，得到

$$
X(t)=U_{\max}\left[t-\frac{(1+bt)^{1-k}-1}{b(1-k)}\right].
$$

初始加速度为 $p_0/m$。任意有限时刻都有 $U<U_{\max}$、$c_{\mathrm p}>0$，因此气体仍与活塞接触。随着 $t\to\infty$，活塞速度趋于 $U_{\max}$，表面压强和加速度均趋于零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. A rarefaction wave is formed in the gas; one of its boundaries moves to the right with the piston, and the other moves to the left. The equation of motion of the piston is

$$
m \mathrm{d} U / \mathrm{d} t = p _ {0} [ 1 - \frac {1}{2} (\gamma - 1) U / c _ {0} ] ^ {2 \gamma / (\gamma - 1)},
$$

where $U$ is the velocity of the piston and $m$ its mass per unit area. Integrating, we obtain

$$
U (t) = \frac {2 c _ {0}}{\gamma - 1} \left\{1 - \left[ 1 + \frac {(\gamma + 1) p _ {0} t}{2 m c _ {0}} \right] ^ {- (\gamma - 1) / (\gamma + 1)} \right\}.
$$

---
