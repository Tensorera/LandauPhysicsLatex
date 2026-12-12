## 题面

> [中文第 6 卷 · §105 · 第 1 题 · 原书 PDF 第 469 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s105-problems.tex) / [英文第 6 卷 · §105 · 第 1 题 · 原书 PDF 第 414 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s105-problems.tex)

求中心稀疏波被静止固壁反射时产生的流动。取稀疏波在 $t=0$ 时由 $x=0$ 发出，沿 $x$ 轴正方向传播，固壁位于 $x=l$。波前右侧气体原来静止，声速为 $c_0$；入射波后的均匀气流速度为 $-U$，其中 $U>0$。若稀疏波由活塞开始以恒定速度向外运动产生，则 $U$ 是活塞速率。反射过程的特征线见图 91 和图 92，对称的两列稀疏波相互作用见图 93。

## 解答

### 解题思路

反射从波前到达固壁时开始。固壁给出 $v=0$，从首次接触点发出的左行特征线则给出与入射简单波的匹配条件。用两族黎曼不变量作为自变量，可以在这两条边界之间求出相互作用区，再沿特征线接到外侧的简单波和均匀区。

### 入射波和相互作用区的边界

设气体沿等熵线满足 $p\propto\rho^\gamma$，$\gamma>1$，并记

$$
m=\frac{2}{\gamma-1},\qquad n=\frac{m-1}{2},\qquad
r=c-\frac{v}{m},\qquad s=c+\frac{v}{m}.
$$

这里 $r,s$ 是黎曼变量，$c=(r+s)/2$、$v=m(s-r)/2$。沿 $C_+$ 有 $s$ 不变，沿 $C_-$ 有 $r$ 不变；两族特征线的速度分别为 $v+c$、$v-c$。

图 91 的 1 区是波前右侧的未扰动静止气体，2 区是入射中心简单波，3 区是波后的均匀流。2 区满足

$$
r=c_0,\qquad
\frac{x}{t}=v+c=c_0+\frac{\gamma+1}{2}v.
$$

在 3 区，$v=-U$、$c=c_3=c_0-U/m$，所以 $s=s_3=c_0-2U/m$。以下先取 $0<U<mc_0$，使入射波后的气体声速为正。

波前在 $t_a=l/c_0$ 到达壁面。图中的 $a$ 点是 $(t_a,l)$。从 $a$ 发出的 $C_-$ 特征线 $ac$ 把尚未受反射影响的入射波与 4 区分开，线上仍有 $r=c_0$。壁面 $ab$ 上 $x=l$、$v=0$，即 $r=s$。

### 相互作用区的流动

引入速度势 $\varphi$，以及以速度和声速为自变量的函数 $\chi$。记单位质量焓为 $w$，选取势的时间规范后，有

$$
\mathrm d\varphi=v\,\mathrm dx-\left(w+\frac{v^2}{2}\right)\mathrm dt,\qquad
\chi=\varphi-vx+\left(w+\frac{v^2}{2}\right)t.
$$

沿等熵线 $\mathrm dw=mc\,\mathrm dc$，因此

$$
\mathrm d\chi=(vt-x)\,\mathrm dv+mc\,t\,\mathrm dc,\qquad
t=\frac{\chi_c}{mc},\qquad x=vt-\chi_v.
$$

在 $v,c$ 平面内，沿 $C_+$ 有 $\mathrm dv=-m\,\mathrm dc$。把上式代入这族特征线上的 $\mathrm dx=(v+c)\,\mathrm dt$，得到

$$
\chi_{cc}+\frac{2n}{c}\chi_c-m^2\chi_{vv}=0.
$$

壁面上 $\chi_v=-l$。沿 $ac$ 有 $\mathrm dv=m\,\mathrm dc$，并且入射波满足 $x=(v+c)t$，所以 $\mathrm d\chi=m[(v+c)t-x]\,\mathrm dc=0$。取势的加法常数使 $\chi(a)=0$，条件便是

$$
\chi_v=-l\quad(v=0),\qquad
\chi=0\quad\left(c-\frac{v}{m}=c_0\right).
$$

对教材中用有限次微分表示的情形，$n$ 是正整数。定义 $D=c^{-1}\partial_c$，微分时保持 $v$ 不变。任意形如 $f(c-v/m)/c$ 的函数满足 $n=1$ 的方程，而算符 $D$ 将 $n=j$ 的方程的解变为 $n=j+1$ 的方程的解。这可由微分算符恒等式 $L_{j+1}D=DL_j$ 验证，其中 $L_j=\partial_c^2+(2j/c)\partial_c-m^2\partial_v^2$，恒等式中保持同一个 $m$。于是取

$$
\chi=\frac{lm}{2^n n!}\,
D^{\,n-1}\left\{\frac{1}{c}
\left[\left(c-\frac{v}{m}\right)^2-c_0^2\right]^n\right\}.
$$

在 $ac$ 上，括号里的零点原有 $n$ 重，微分 $n-1$ 次后仍至少剩一重，所以 $\chi=0$。在壁面上，先对 $v$ 求导再置 $v=0$，大括号中的表达式变为 $-2n(c^2-c_0^2)^{n-1}/m$。用

$$
D^{\,n-1}(c^2-c_0^2)^{n-1}=2^{n-1}(n-1)!
$$

即得 $\chi_v=-l$。由 $\chi$ 求出 $t,x$，再由 $v,c$ 求出

$$
\rho=\rho_0\left(\frac{c}{c_0}\right)^m,\qquad
p=p_0\left(\frac{c}{c_0}\right)^{m+2},
$$

便得到 4 区的参数解。

### 入射波尾线与相互作用的结束条件

沿 $ac$ 特征线，在尚可用入射波表示的边界上，

$$
\frac{\mathrm dx}{\mathrm dt}
=\frac{n}{n+1}\frac{x}{t}-\frac{2m}{m+1}c_0.
$$

用 $x(t_a)=l$ 积分，得到

$$
x_{ac}(t)=-mc_0t+(m+1)l
\left(\frac{t}{t_a}\right)^{n/(n+1)}.
$$

这里的幂指数是 $n/(n+1)$。材料中所列的 $m/(m+1)$ 对应入射波内的质点轨迹。两种曲线都能通过 $a$ 点，但 $C_-$ 在该点的速度必须为 $-c_0$，质点在该点的速度为零。

入射波的尾线 $Oc$ 上 $v=-U$，故 $x/t=c_0-(m+1)U/m$。将它与 $x_{ac}/t$ 相等，得到

$$
\left(\frac{t_c}{t_a}\right)^{-1/(n+1)}
=1-\frac{U}{mc_0},\qquad
t_c=\frac{l}{c_0}
\left(1-\frac{U}{mc_0}\right)^{-(n+1)}.
$$

$t_c$ 是反射影响到达入射波尾的时刻，此后完整的入射简单波 2 区已经消失。即使 $Oc$ 指向负 $x$ 方向，只要 $c_3>0$，这个交点仍在有限时间出现。

相互作用区还可用以下参数方程表示，这也给出 $n$ 取非整数时的解。以 $(r,s)$ 为自变量，在 4 区有

$$
x_r=(v+c)t_r,\qquad x_s=(v-c)t_s,\qquad
t_{rs}=-\frac{n+1}{r+s}(t_r+t_s).
$$

沿 $ac$，由上面的 $x_{ac}/t$ 与入射波内的 $v=m(s-c_0)/2$ 得

$$
t(c_0,s)=t_a\left(\frac{2c_0}{c_0+s}\right)^{n+1}.
$$

壁面上 $x(r,r)=l$，而 $v=0$，故由 $x_r+x_s=0$ 得 $t_r=t_s$。可以把 $t$ 对称延拓为 $t(r,s)=t(s,r)$，于是另一条数据线上的值为 $t(r,c_0)=t(c_0,r)$。具体地，设 $g(z)=t_a[2c_0/(c_0+z)]^{n+1}$，在 $r+s>0$ 的区域可由以下积分方程求解

$$
\begin{aligned}
t_r(r,s)&=g'(r)+\int_s^{c_0}
\frac{n+1}{r+\sigma}\,[t_r(r,\sigma)+t_s(r,\sigma)]\,\mathrm d\sigma,\\
t_s(r,s)&=g'(s)+\int_r^{c_0}
\frac{n+1}{\zeta+s}\,[t_r(\zeta,s)+t_s(\zeta,s)]\,\mathrm d\zeta .
\end{aligned}
$$

两式从 $r=s=c_0$ 朝较小的 $r,s$ 作逐次积分，再用 $t(c_0,c_0)=t_a$、$x(c_0,c_0)=l$ 积分恢复 $t,x$。在与 $r+s=0$ 分离的闭区域内，积分核有界，逐次积分确定唯一解。由于 $g'<0$、积分核为正，$t_r,t_s<0$，参数变换的雅可比在 $c>0$ 的相互作用区内非零。

从 $c$ 点开始，入射波的最后一条 $C_+$ 在 4 区内带着固定值 $s=s_3$ 前进。每条 $C_-$ 穿过这条尾线后，以自身的不变量 $r$ 和共同的 $s_3$ 确定状态，并以恒定速度 $v-c$ 直线传播，构成图 91 的反射简单波 5 区。设该 $C_-$ 与尾线相交于 $(t_e,x_e)$，则它在 5 区的方程为

$$
x=x_e+(v-c)(t-t_e),\qquad
v=\frac m2(s_3-r),\qquad c=\frac{r+s_3}{2}.
$$

最后一条 $C_+$ 要到达壁面，必须在壁面上满足 $r=s=s_3$。

- 若 $s_3>0$，交点在正声速区域内，因此在有限时刻 $t_b=t(s_3,s_3)$ 到达壁面。在 $b$ 点之后，反射波后方的 $1'$ 区为静止气体，声速为 $s_3$。
- 若 $s_3\leq0$，壁面没有声速为正的这一终态。壁面声速趋于零所需的时间无穷大。可用时间方程的正核验证这一点。函数 $K(r+s)^{-m}$ 也满足时间方程，取足够小的 $K>0$，可使它的负偏导在正方形 $0<r,s\leq c_0$ 的两条数据线上均小于 $-g'$。积分方程的正核把这个大小关系传入内部，沿对角线积分即得 $t(r,r)$ 随 $r\to0^+$ 发散。因而相互作用区在壁面处持续到任意长的时间。

图 91 和图 92 所用的 $U=2c_0/(\gamma+1)$ 区分的是入射尾线 $Oc$ 的传播方向。按上述壁面和等熵气体条件，决定壁面处相互作用能否在有限时间结束的是 $s_3>0$，即 $U<c_0/(\gamma-1)$。这两个阈值一般不同。入射波后达到真空极限 $U=mc_0$ 时，连 $ac$ 与入射尾线相遇的时间 $t_c$ 也趋于无穷大。

### 两列相同稀疏波的相互作用

若两列波同时从 $x=0$ 和 $x=2l$ 出发并相向传播，关于中面 $x=l$ 的对称性要求速度反号、声速和压强相同。因此中面上始终有 $v=0$，与固壁问题的速度条件相同。图 93 中左半区的解就是上述反射解，右半区取 $v(x,t)=-v(2l-x,t)$、$c(x,t)=c(2l-x,t)$，密度和压强也关于中面对称。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the rarefaction wave be formed at the point $x = 0$ at time $t = 0$ , and propagated in the positive $x$ -direction; it reaches the wall after a time $t = l / c_0$ , where $l$ is the distance to the wall. Figure 91 shows the characteristics for the reflection of the wave. In regions 1 and 1' the gas is at rest; in region 3 it moves with a constant velocity $v = -U$ .† Region 2 is the incident rarefaction wave (with rectilinear characteristics $C_{+}$ ), and region 5 is the reflected wave (with rectilinear characteristics $C_{-}$ ). Region 4 is the "region of interaction", in which the solution is required; the linear characteristics become curved on entering this region. The solution is entirely determined by the boundary conditions on the segments ab and ac. On ab (i.e. on the wall) we must have $v = 0$ for $x = l$ ; by (105.1), we hence obtain the condition $\partial \chi / \partial v = -l$ for $v = 0$ . The boundary ac with the rarefaction wave is part of a characteristic $C_{-}$ , and we therefore have $c - \frac{1}{2} (\gamma - 1)v = c - v / (2n + 1) = \text{constant}$ ; since, at the point $a, v = 0$ and $c = c_0$ , the constant is $c_0$ . On this boundary $\chi$ must be zero, so that we have the condition $\chi = 0$ for $c - v / (2n + 1) = c_0$ . It is easily seen that a function of the form (105.9) which satisfies these conditions is

$$
\chi = \frac {l (2 n + 1)}{2 ^ {n} n !} \left(\frac {\partial}{c \partial c}\right) ^ {n - 1} \left\{\frac {1}{c} \left[ \left(c - \frac {v}{2 n + 1}\right) ^ {2} - c _ {0} ^ {2} \right] ^ {n} \right\},\tag{1}
$$

and this gives the required solution.

<!-- Source figure: PDF p. 414, v06_0321_0480, block 1702, bbox [365, 361, 676, 622] -->
FIG. 91

The equation of the characteristic ac is (see §103, Problem)

$$
x = - (2 n + 1) c _ {0} t + 2 (n + 1) l \left(t c _ {0} / l\right) ^ {(2 n + 1) / 2 (n + 1)}.
$$

Its intersection with the characteristic Oc

$$
x / t = c _ {0} - \frac {1}{2} (\gamma + 1) U = c _ {0} - 2 (n + 1) U / (2 n + 1)
$$

determines the time at which the incident wave disappears:

$$
t _ {c} = \frac {l (2 n + 1) ^ {n + 1} c _ {0} {} ^ {n}}{\left[ (2 n + 1) c _ {0} - U \right] ^ {n + 1}}.
$$

In Fig. 91 it is assumed that $U < 2c_0 / (\gamma + 1)$ ; in the opposite case, the characteristic $Oc$ is in the negative x-direction (Fig. 92). The interaction of the incident and reflected waves then lasts for an infinite time (not, as in Fig. 91, for a finite time).

The function (1) also describes the interaction between two equal centred rarefaction waves which leave the points x = 0 and x = 2l at time t = 0 and are propagated towards each other; this is evident from symmetry (Fig. 93).

<!-- Source PDF p. 415 -->

<!-- Source figure: PDF p. 415, v06_0321_0480, block 1715, bbox [314, 58, 647, 288] -->
FIG. 92

<!-- Source figure: PDF p. 415, v06_0321_0480, block 1716, bbox [314, 342, 660, 544] -->
FIG. 93

<!-- Source footnote, PDF p. 414 -->
† If the rarefaction wave is due to a piston which begins to move out of a pipe at a constant velocity, then U is the velocity of the piston.

---
