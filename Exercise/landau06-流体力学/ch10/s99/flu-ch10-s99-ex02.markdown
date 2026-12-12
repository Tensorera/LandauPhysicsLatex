## 题面

> [中文第 6 卷 · §99 · 第 2 题 · 原书 PDF 第 436 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex) / [英文第 6 卷 · §99 · 第 2 题 · 原书 PDF 第 382 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex)

初始静止的多方气体充满一根带活塞的半无穷长圆柱形管道。取管轴为 $x$ 轴，活塞初始位于 $x=0$，气体在 $x>0$ 一侧。从 $t=0$ 起，活塞以恒定速率 $U$ 向管外运动。求由此产生的气流。图 76(a)、(b) 分别示意气体与活塞保持接触和两者之间出现真空的情形。

## 解答

### 解题思路

活塞后退会降低邻近气体的压强，并向静止气体发出稀疏波。先用简单波关系求出气体速度 $v$ 与声速 $c$ 的关系，再检查活塞要求的边界速度 $v=-U$ 能否在正密度气体中达到。

### 稀疏波内的速度和压强

记初始压强、密度和声速为 $p_0,\rho_0,c_0$，多方指数为 $\gamma>1$。对于等熵流动，$p/p_0=(\rho/\rho_0)^\gamma$，且 $c^2=\gamma p/\rho$。向右传入静止气体的简单波保有静止气体给出的特征不变量，因此

$$
v-\frac{2c}{\gamma-1}=-\frac{2c_0}{\gamma-1},
\qquad
c=c_0+\frac{\gamma-1}{2}v.
$$

活塞轨迹 $x=-Ut$ 和初始位置都不引入额外的长度尺度，故用 $\xi=x/t$ 描述流动。在状态随 $\xi$ 变化的稀疏扇内，$\xi=v+c$，从而

$$
v=\frac{2}{\gamma+1}(\xi-c_0),
\qquad
\frac{\rho}{\rho_0}=\left(\frac{c}{c_0}\right)^{2/(\gamma-1)},
\qquad
\frac{p}{p_0}=\left(\frac{c}{c_0}\right)^{2\gamma/(\gamma-1)}.
$$

### 气体与活塞保持接触

当 $U<2c_0/(\gamma-1)$ 时，活塞表面可以达到 $v=-U$，且对应的声速 $c_1=c_0-(\gamma-1)U/2$ 为正。活塞与稀疏波之间是均匀的 1 区，其中

$$
v_1=-U,\qquad
p_1=p_0\left(1-\frac{\gamma-1}{2}\frac{U}{c_0}\right)^{2\gamma/(\gamma-1)}.
$$

在稀疏波内分别令 $v=-U$ 和 $v=0$，得到 2 区的两条边界

$$
x_{12}=(c_1-U)t
=\left(c_0-\frac{\gamma+1}{2}U\right)t,
\qquad
x_{23}=c_0t.
$$

稀疏波内，$v$ 从 $-U$ 线性增至零，压强由 $p_1$ 增至 $p_0$。在 $x>c_0t$ 的 3 区，气体保持初始静止状态。两条边界上的状态量连续，空间导数发生跳变，故都是弱间断。外侧边界始终向右传播。内侧边界在 $U=2c_0/(\gamma+1)$ 时停在 $x=0$，在此速率以下向右传播，在此速率以上向左传播。即使内侧边界向左，它与活塞的距离仍以速率 $c_1$ 增加。

### 真空的形成

令 $U_{\max}=2c_0/(\gamma-1)$。沿上述简单波，$v$ 降到 $-U_{\max}$ 时，$c$、$\rho$ 和 $p$ 同时趋于零。因此，当 $U>U_{\max}$ 时，气体的自由边界为

$$
x_{\mathrm g}=-U_{\max}t.
$$

活塞 $x=-Ut$ 与 $x_{\mathrm g}$ 之间是真空，对应图 76(b) 的 1 区。在 $x_{\mathrm g}<x<c_0t$ 的 2 区，仍用稀疏扇公式，气体侧速度从 $-U_{\max}$ 增至零。在 $x>c_0t$ 的 3 区，气体仍然静止。临界情形 $U=U_{\max}$ 时，零密度边界恰与活塞重合，均匀气体区和真空区的宽度都为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The piston adjoins a region of gas (region 1 in Fig. 76a) which moves in the negative $x$ -direction with constant velocity $-U$ , equal to the velocity of the piston. Then follows a rarefaction wave (2), in which the gas moves in the negative $x$ -direction, its velocity varying linearly from $-U$ to zero according to (99.17). The pressure varies according to (99.16) from $p_1 = p_0[1 - \frac{1}{2} (\gamma - 1)U / c_0]^{2(\gamma / \gamma - 1)}$ in gas 1 to $p_0$ in the gas 3, which is at rest. The boundary of regions 1 and 2 is given by the condition $v = -U$ ; according to (99.17), we have $x = [c_0 - 1](\gamma + 1)U]t = (c - U)t$ , where $c$ is the velocity of sound in gas 1. At the boundary of regions 2 and 3, $v = 0$ , whence $x = c_0 t$ . Both boundaries are weak discontinuities; the second is always propagated to the right (i.e. away from the piston), but the first may be propagated either to the right (as shown in Fig. 76a) or to the left (if the piston velocity $U > 2c_0 / (\gamma + 1)$ ).

<!-- Source PDF p. 383 -->

<!-- Source figure: PDF p. 383, v06_0321_0480, block 1120, bbox [375, 157, 596, 255] -->
FIG. 76

The flow pattern just described can occur only if $U < 2c_0 / (\gamma - 1)$ . If $U > 2c_0 / (\gamma - 1)$ , a vacuum is formed in front of the piston (the gas cannot follow the piston), which extends from the piston to the point $x = -2c_0t / (\gamma - 1)$ (region 1 in Fig. 76b). At this point, $v = -2c_0 / (\gamma - 1)$ ; then follow region 2, in which the velocity decreases to zero at the point $x = c_0t$ , and region 3, where the gas is at rest.

---
