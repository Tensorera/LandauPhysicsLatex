## 题面

> [中文第 6 卷 · §101 · 第 4 题 · 原书 PDF 第 450 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s101-problems.tex) / [英文第 6 卷 · §101 · 第 4 题 · 原书 PDF 第 396 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s101-problems.tex)

活塞在一维管道中按 $x=X(t)$、$U=X'(t)$ 的规律振动，且 $X(0)=0$、$\overline X=0$、$\overline U=0$。活塞向初始静止的气体辐射小振幅平面声波。求保留到振幅二阶时，气体速度、密度和压强扰动、质量流密度及能流密度在固定位置的时间平均值。

## 解答

### 解题思路

沿右行特征线把固定位置的波形追溯到活塞的发射时刻。活塞在发射时的位置改变了波形的时间参数，给平均速度带来二阶修正。求出这个修正后，用等熵关系展开密度、压强以及相应的通量。

### 固定位置的平均与波形参数的平均

用下标 $0$ 表示未扰动状态，下文在波形光滑、特征线尚未相交的区域内计算。对右行等熵简单波，

$$
\mathrm dv=\frac{c}{\rho}\,\mathrm d\rho,\qquad u=v+c,
$$

其中 $u$ 是右行特征线速度。定义无量纲非线性系数

$$
\alpha_0=1+\frac{\rho_0}{c_0}
\left(\frac{\partial c}{\partial\rho}\right)_{s,0}.
$$

于是 $u=c_0+\alpha_0v+O(v^2)$。对多方气体，$\alpha_0=(\gamma+1)/2$，而且这个线性关系是精确的。

同一条特征线上 $v$ 和 $u$ 均为常量，所以可用 $\xi=t-x/u$ 标记该特征线，并写成 $v=F(\xi)$。这里 $\xi$ 中的第一项是 $t$，从量纲上看，$x/u$ 也是时间。固定 $x$，对 $t=\xi+x/u(F(\xi))$ 微分，得到

$$
\mathrm dt=\mathrm d\xi+x\frac{\mathrm d}{\mathrm d\xi}
\left(\frac1{u(F(\xi))}\right)\mathrm d\xi.
$$

记 $\varepsilon$ 为振幅阶数，即将给定形状和时间尺度的活塞运动整体乘以 $\varepsilon$。上式给出保留到二阶的积分

$$
\int_{t_1}^{t_2}v\,\mathrm dt
=\int_{\xi_1}^{\xi_2}F(\xi)\,\mathrm d\xi
-\frac{x\alpha_0}{2c_0^2}
\left[F(\xi_2)^2-F(\xi_1)^2\right].
$$

端点项中的 $1/2$ 来自 $\int F\,\mathrm dF=F^2/2$。对于周期运动，端点项在整周期上消失。对于有界的非周期运动，只要长期平均存在，端点项和两种积分区间长度之差在除以总时长后也都消失。因此 $\overline v=\overline F$，且这个平均与 $x$ 无关。对于 $v^2$，变量变换的修正从三阶开始，故二阶精度下 $\overline{v^2}=\overline{F^2}$。

### 活塞边界与平均速度

设 $\tau$ 是特征线离开活塞的时刻。把 $t=\tau$、$x=X(\tau)$ 代入 $\xi$ 的定义，并用活塞边界上的速度条件，得到

$$
\tau=\xi+\frac{X(\tau)}{u(U(\tau))},\qquad
F(\xi)=U(\tau).
$$

由于 $X=O(\varepsilon)$、$U=O(\varepsilon)$，求 $F$ 的二阶项时，只需用 $\tau-\xi=X(\xi)/c_0+O(\varepsilon^2)$。于是

$$
F(\xi)=U(\xi)+\frac{X(\xi)}{c_0}\frac{\mathrm dU}{\mathrm d\xi}
+O(\varepsilon^3).
$$

利用 $\overline U=0$、$\mathrm dX/\mathrm d\xi=U$，以及有界量 $XU$ 的全导数平均为零，得

$$
\overline v=-\frac{\overline{U^2}}{c_0},
\qquad
\overline{v^2}=\overline{U^2}
$$

至二阶成立。平均速度为负，方向指向活塞。

### 平均质量流密度与能流密度

记 $\rho'=\rho-\rho_0$、$p'=p-p_0$。一阶等熵关系给出 $\rho'=\rho_0v/c_0$、$p'=\rho_0c_0v$。因此二阶平均质量流密度为

$$
\overline{\rho v}
=\rho_0\overline v+\frac{\rho_0}{c_0}\overline{v^2}=0.
$$

气体向外运动时密度较大，速度与密度的正相关恰好抵消负的平均速度所产生的质量流。这符合一维管道中的质量守恒。对活塞和任一固定截面之间的气体，活塞处无质量穿过，截面的净流出量等于这段气体质量的减少量。

设 $w$ 为单位质量的焓。能流密度为 $q=\rho v(w+v^2/2)$，动能项在三阶才出现。用等熵关系 $\mathrm dw=\mathrm dp/\rho$，并消去 $w_0\overline{\rho v}$，得到

$$
\overline q
=\rho_0\overline{(w-w_0)v}
=\overline{p'v}
=\rho_0c_0\overline{U^2}.
$$

### 平均密度与平均压强

令 $\eta=\rho'/\rho_0$。声速的等熵展开为 $c=c_0[1+(\alpha_0-1)\eta+O(\eta^2)]$。代入 $\mathrm dv=c\,\mathrm d\rho/\rho$ 并积分，

$$
\frac{v}{c_0}=\eta+\frac{\alpha_0-2}{2}\eta^2+O(\eta^3).
$$

将此式反解，再从 $\mathrm dp=c^2\,\mathrm d\rho$ 积分，分别得到

$$
\begin{aligned}
\frac{\rho'}{\rho_0}
&=\frac{v}{c_0}+\frac{2-\alpha_0}{2c_0^2}v^2+O(\varepsilon^3),\\
p'&=c_0^2\rho'+(\alpha_0-1)\rho_0v^2+O(\varepsilon^3).
\end{aligned}
$$

压强展开中乘在 $\rho'$ 前的是未扰动声速的平方 $c_0^2$。若把它读作局部的 $c^2$，会改变二阶系数。取平均后，保留到二阶有

$$
\boxed{
\overline{\rho'}=-\frac{\alpha_0\rho_0}{2c_0^2}\overline{U^2},
\qquad
\overline{p'}=-\frac{2-\alpha_0}{2}\rho_0\overline{U^2}.
}
$$

例如对 $\gamma=5/3$ 的气体，$\alpha_0=4/3$，平均压强比未扰动值低 $\rho_0\overline{U^2}/3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We start from the exact solution (101.9), which we write in an equivalent form with a different choice of argument:

$$
v = F (t - x / u), \quad u = c _ {0} + \alpha_ {0} v,\tag{4}
$$

where $\alpha_0 = \frac{1}{2} (\gamma + 1)$ , or $v = F(\xi)$ , where $\xi$ is determined implicitly by the equation

$$
\xi = t - x / u (\xi).\tag{5}
$$

We shall show that, in a calculation as far as second-order quantities, averaging over $t$ is equivalent to averaging over $\xi$ . For a given $x$ ,

$$
\mathrm{d} t = \mathrm{d} \xi \left(1 - \frac {x}{u ^ {2}} \frac {\mathrm{d} u}{\mathrm{d} \xi}\right) \cong \mathrm{d} \xi \left(1 - \frac {x \alpha_ {0}}{c _ {0} {} ^ {2}} \frac {\mathrm{d} v}{\mathrm{d} \xi}\right);
$$

in the denominator $u^2$ , the small quantity $v \ll c_0$ can be neglected. The effect sought is due to cumulative nonlinear distortions of the profile, and is found by solving (4) for $v$ . Hence

$$
\begin{array}{r l} \int_ {t _ {1}} ^ {t _ {2}} v \mathrm{d} t & = \int_ {\xi_ {1}} ^ {\xi_ {2}} \left\{F - \frac {x \alpha_ {0}}{c _ {0} ^ {2}} F \frac {\mathrm{d} F}{\mathrm{d} \xi} \right\} \mathrm{d} \xi \\ & = \int_ {\xi_ {1}} ^ {\xi_ {2}} F \mathrm{d} \xi - \frac {x \alpha_ {0}}{c _ {0} ^ {2}} \left[ F ^ {2} (\xi_ {2}) - F ^ {2} (\xi_ {1}) \right], \end{array}
$$

The second term is always finite and makes no contribution when averaged over a long interval of time. Since also

$$
\begin{array}{r l} \xi_ {2} - \xi_ {1} & \cong t _ {2} - t _ {1} + (\alpha_ {0} x / c _ {0} ^ {2}) (v _ {2} - v _ {1}) \\ & \cong t _ {2} - t _ {1}, \end{array}
$$

we reach the result that $\vec{v}^{\prime} = \vec{v}^{\prime\prime}$ , where the index beside the bar shows the variable over which the averaging is done (and will be omitted henceforward); the average over t is therefore independent of x.

For the problem with an oscillating piston, $F(\xi)$ is determined by equation (2), which may be written as

$$
v (\tau) = X ^ {\prime} (\tau), \quad \tau = \xi + X (\tau) / u (\tau)
$$

or, since the oscillation amplitude is small,

$$
\tau \cong \xi + (1 / c _ {0}) X (\xi), v (\tau) \cong U (\xi) + (1 / c _ {0}) X (\xi) d U (\xi) / d \xi .
$$

Averaging the last expression gives

$$
\bar {v} = (1 / c _ {0}) \overline {{X}} \mathrm{d} U / d \xi = (1 / c _ {0}) \overline {{\mathrm{d} (X U) / \mathrm{d} \xi}} - (1 / c _ {0}) \overline {{U ^ {2}}}
$$

and, since the mean value of a total derivative is zero,

$$
\bar {v} = - \overline {{{U ^ {2}}}} / c _ {0}.\tag{6}
$$

To the same accuracy, the time-averaged mass flux density is

$$
\overline {{{{\rho v}}}} = \rho_ {0} \bar {v} + \overline {{{{\rho^ {\prime} v}}}} = \rho_ {0} \bar {v} + \rho_ {0} \overline {{{{v ^ {2}}}}} / c _ {0}.
$$

Using (6) and the relation (in the same approximation) $v^{2} = U^{2}$ , we find that pv = 0, as it should be, according to the conservation of mass, in the purely one-dimensional case, where no mass is transferred “sideways”. The mean energy flux density is

$$
\bar {q} = \overline {{\rho w v}} = w _ {0} \overline {{\rho v}} + \rho_ {0} \overline {{w ^ {\prime} v}} = \overline {{p ^ {\prime} v}} = \rho_ {0} c _ {0} \overline {{v ^ {2}}}
$$

(cf. §65); thus $\bar{q} = \rho_0 c_0 \overline{U^2}$ .

To calculate $p'$ and $\rho'$ , we have to express $p'$ and $\rho'$ in terms of $v$ as far as $v^2$ terms. From (101.7), or from (101.4)

<!-- Source PDF p. 397 -->

and (101.6) for a non-polytropic gas, we have

$$
\rho^ {\prime} / \rho_ {0} = v / c _ {0} + (2 - \alpha) v ^ {2} / 2 c _ {0} ^ {2}, \quad p ^ {\prime} = c ^ {2} \rho^ {\prime} + (\alpha - 1) \rho_ {0} v ^ {2},
$$

and on averaging†

$$
\overline {{{{\rho^ {\prime}}}}} = - \frac {1}{2} \alpha \rho_ {0} \overline {{{{U ^ {2}}}}} / c _ {0} ^ {2}, \quad \overline {{{{p ^ {\prime}}}}} = - \frac {1}{2} (2 - \alpha) \rho_ {0} \overline {{{{U ^ {2}}}}}.\tag{7}
$$

Note that $\overline{p'}$ here is not zero even in the quadratic approximation; cf. the end of §65.

<!-- Source footnote, PDF p. 396 -->
† The solution follows that by L. A. Ostrovskii (1968).

<!-- Source footnote, PDF p. 396 -->
‡ For waves with small amplitude, (4) is valid for any (not necessarily polytropic) gas if $\alpha_{0}$ is defined by (102.2).

<!-- Source footnote, PDF p. 397 -->
† These formulae were derived, with more restrictive assumptions, by A. Eichenwald (1932).

---
