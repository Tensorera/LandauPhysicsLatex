## 题面

> [英文第 2 卷 · §100 · 第 5 题 · 原书 PDF 第 315 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s100-problems.tex)

取光速 $c=1$。在上一题的球对称托尔曼解中，适当选择三个径向函数 $F(R)$、$f(R)$ 和 $\tau_0(R)$，为点质量的引力场构造覆盖尽可能完整的参考系。这里 $R$ 是共动径向坐标，$\tau$ 是共动钟的固有时，$r(\tau,R)$ 是面积半径。图 22 用于标示视界、奇点以及共动粒子的运动。

## 解答

### 解题思路

令托尔曼解中的 $F$ 为常数，可使中心以外成为球对称真空。再选取 $f<0$ 的径向测地线，让每条共动轨道既有外行段又有内落段，并用带正负号的 $R$ 标记最大延拓中的两个外部区域。

### 选择托尔曼解的自由函数

用点号表示固定 $R$ 对 $\tau$ 求导，下标 $R$ 表示固定 $\tau$ 对 $R$ 求导。托尔曼度规、径向运动方程和密度方程为

$$
ds^2=d\tau^2-\frac{r_R^2}{1+f(R)}\,dR^2-r^2d\Omega^2,\qquad
\dot r^{\,2}=f(R)+\frac{F(R)}r,\qquad
8\pi G\varepsilon=\frac{F_R}{r^2r_R}.
$$

取 $F(R)=r_g=2GM>0$，其中 $M$ 是质量参数，则 $r>0$ 处为史瓦西真空。选取

$$
q(R)=1+\frac{R^2}{r_g^2},\qquad
f(R)=-\frac1q,\qquad
\tau_0(R)=\frac{\pi r_g}{2}q^{3/2},
\qquad -\infty<R<\infty.
$$

将 $\tau_0$ 理解为内落支到达 $r=0$ 的时刻，并让参数 $\eta$ 随 $\tau$ 增大，有

$$
\frac r{r_g}=\frac q2(1-\cos\eta),\qquad
\frac{\tau}{r_g}=\frac{q^{3/2}}2(\eta-\sin\eta-\pi),
\qquad 0<\eta<2\pi.
$$

固定 $R$ 求导可核对 $\dot r=q^{-1/2}\sin\eta/(1-\cos\eta)$，从而

$$
\dot r^{\,2}=\frac{r_g}{r}-\frac1q.
$$

英文材料参数式中写的是 $\pi-\eta+\sin\eta$，相当于将这里的 $\eta$ 换成 $2\pi-\eta$。若保留那个参数式，$\eta=2\pi$ 属于过去奇点，$\eta=0$ 属于未来奇点。这里采用随固有时递增的参数，使图 22 对两条奇点曲线所标的参数值与粒子的运动次序一致。

### 度规过喉部与视界的正则性

写 $x=\eta-\pi$，则

$$
r=\frac{r_gq}{2}(1+\cos x),\qquad
\tau=\frac{r_gq^{3/2}}2(x+\sin x).
$$

固定 $\tau$ 求导，得到

$$
\left.\frac{\partial r}{\partial q}\right|_\tau
=\frac{r_g}{2}\left(
1+\cos x+\frac32\frac{\sin x\,(x+\sin x)}{1+\cos x}
\right)>0,\qquad -\pi<x<\pi.
$$

不等式成立是因为 $1+\cos x>0$，而 $\sin x$ 和 $x+\sin x$ 同号。记这个偏导为 $r_q$。利用 $1+f=(R/r_g)^2/q$，径向度规系数可写成

$$
\frac{r_R^2}{1+f}=\frac{4q}{r_g^2}r_q^2.
$$

右端在 $R=0$ 有有限的正值，因而消除了原式在那里的 $0/0$。在 $\tau=0$ 截面上，$r=r_gq$ 的最小值位于 $R=0$，这就是连接两个外部区域的喉部。度规系数在 $r=r_g$ 处也正则，因此共动轨道能够穿过视界。

### 图 22 与坐标覆盖范围

图 22 中，$A'C'B'$ 对应过去的 $r=0$ 奇点，$\eta=0$，而 $ACB$ 对应未来的 $r=0$ 奇点，$\eta=2\pi$。$AOA'$ 和 $BOB'$ 是 $r=r_g$ 的视界曲线。在靠近过去奇点的内部区域，未来指向的运动只能使 $r$ 增大。在靠近未来奇点的内部区域，未来指向的运动只能使 $r$ 减小。这是因为在 $r<r_g$ 时，$r$ 的梯度是类时的，一旦选定时间方向，沿未来指向的因果曲线便不能改变 $r$ 的增减方向。

图中的竖线 $R=\text{常数}$ 是共动粒子的世界线。对 $R\ne0$，粒子从过去奇点 $a$ 出发，经 $b$ 穿出过去视界，在 $\tau=0$ 到达最大半径 $r_{\max}=r_gq$，再经 $c$ 穿入未来视界，最后在

$$
\tau=\frac{\pi r_g}{2}q^{3/2}
$$

到达未来奇点 $d$。$R=0$ 的轨道在 $O$ 点达到 $r=r_g$，没有进入外部区域。

还可以用史瓦西坐标检验覆盖的全局范围。令 $t_{\mathrm S}$ 为史瓦西 Killing 坐标，在两个外部区域均以最大伸展截面为 $t_{\mathrm S}=0$。沿共动测地线，带符号的 Killing 能量为

$$
E=\left(1-\frac{r_g}{r}\right)\dot t_{\mathrm S}
=\frac{R}{r_g\sqrt q}.
$$

对 $r\ne r_g$，结合度规中 $\tau,R$ 两坐标的正交性与径向运动方程，有

$$
\det\frac{\partial(t_{\mathrm S},r)}{\partial(\tau,R)}
=\frac{r_R}{E}=\frac{2\sqrt q}{r_g}r_q,
\qquad
\left.\frac{\partial t_{\mathrm S}}{\partial R}\right|_r
=-\frac{2\sqrt q\,r_q}{r_g\dot r}.
$$

当 $r>r_g$ 固定时，每个外部区域内的内落支和外行支在 $\dot r=0$ 处相接，对应 $t_{\mathrm S}=0$。沿两支增大 $|R|$，$t_{\mathrm S}$ 单调走向相反的两端。当 $0<r<r_g$ 固定时，过去和未来内部各自对应一支，每支上的 $R$ 都可从 $-\infty$ 变到 $+\infty$，而 $t_{\mathrm S}$ 沿该支单调变化。在这些固定 $r$ 的曲线上，$|R|\to\infty$ 时 $1+\cos x=2r/(r_gq)$，于是 $r_q$ 按 $\sqrt q$ 增长，$|\dot r|$ 趋于 $\sqrt{r_g/r}$。上式表明 $t_{\mathrm S}$ 的范围在各区域都延伸到无穷远。

在视界上可用正则的克鲁斯卡尔零坐标代替 $t_{\mathrm S}$。沿一支视界，非零的克鲁斯卡尔坐标的绝对值取对数后，其对 $R$ 的导数的绝对值是上式取 $r\to r_g$ 后再除以 $2r_g$。它沿该支单调变化，从 $R=0$ 的分叉点延伸到 $|R|\to\infty$ 时的无穷远端。由此，所构造的同步参考系覆盖两个外部区域、黑洞和白洞内部及其视界，达到史瓦西时空的最大延拓。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: When $F = \text{const} \neq 0$ , we have from (11), $\varepsilon = 0$ , so that the solution applies to empty space, i.e. it describes the field produced by a point mass (which is located at the center where there is a singularity of the metric). So setting $F = 1, f = 0, \tau_0(R) = R$ , we get the metric (100.3). To achieve our purpose, we must start from a solution that contains both "expanding" and "contracting" space-time regions. These are the Tolman solutions with $f < 0$ ; from (10a) we see that as the parameter $\eta$ changes monotonically (from 0 to $2\pi$ ) for given $R$ , the time $\tau$ changes monotonically, while $r$ goes through a maximum. We set, the time $\tau$ changes monotonically, while $r$ goes through a maximum. We set

$$
f F = r _ {g}, \quad = - \frac {1}{\left(\frac {R}{r _ {g}}\right) ^ {2} + 1}, \quad \tau_ {0} = \frac {\pi}{2} r _ {g} \left(\frac {R ^ {2}}{r _ {g} ^ {2}} + 1\right) ^ {3 / 2}.
$$

The we have:

$$
\frac {r}{r _ {g}} = \frac {1}{2} \left(\frac {R ^ {2}}{r _ {g} ^ {2}} + 1\right) (1 - \cos \eta), \quad \frac {\tau}{r _ {g}} = \frac {1}{2} \left(\frac {R ^ {2}}{r _ {g} ^ {2}} + 1\right) ^ {3 / 2} (\pi - \eta + \sin \eta)
$$

(where the parameter $\eta$ runs through values 0 to $2\pi$ ).

(In Fig. 22, the curves $ACB$ and $A'C'B'$ correspond to $r = 0$ (parameter values $\eta = 2\pi$ and $\eta = 0$ ). The curves $AOA'$ and $BOB'$ correspond to the Schwarzschild sphere $r = r_g$ . Between $A'C'B'$ and $A'OB'$ is a region of space-time in which only motion out from the center is possible, and between $ACB$ and $AOB$ a region in which motion occurs only toward the center.

The world line of a particle that is at rest relative to this reference system is a vertical line $(R = \text{const})$ . It starts from $r = 0$ (point $a$ ), cuts the Schwarzschild sphere at point $b$ , and at time $\tau = 0$ reaches its farthest distance $[r = r_g(R^2 / r_g^2 + 1)]$ , after which the particle again begins to fall in toward the Schwarzschild sphere, passing through it at point $c$ and arriving once more at $r = 0$ (point $d$ ) at the time $\tau = (\pi / 2)((R^2 / r_g^2) + 1)^{3/2}$ .

This reference system is complete: both ends of the world line of any particle moving in the field lie either on the true singularity $r = 0$ or go out to infinity. The metric (100.3) covers only the region

Fig. 22. [English PDF p. 316]

to the right of $AOA'$ (or to the left of $BOB'$ ), and the “expanding” reference system covers the region to the right of $BOB'$ (or to the left of $AOA'$ ). The system with metric (97.14) covers only the region to the right of $BOA'$ (or to the left of $AOB'$ ).

Original footnotes

† Such a system was first found by M. Kruskal, Phys. Rev. 119, 1743 (1960). The form of the solution given here (in which the reference system is synchronous) is due to I. D. Novikov (1963).

The case $F = 0$ corresponds to the absence of a field; by a suitable transformation of the variables, the metric can be brought to galilean form.

[Source: The Classical Theory of Fields, §100, Problem 5, English PDF pp. 315–316.]

---
