## 题面

> [中文第 8 卷 · §56 · 第 1 题 · 原书 PDF 第 258 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch06-ex-s56-problems.tex) / [英文第 8 卷 · §56 · 第 1 题 · 原书 PDF 第 207 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch06-ex-s56-problems.tex)

求处于居间态的超导椭球在外磁场保持恒定时的热容量。设均匀外场沿椭球的一条主轴，采用高斯单位制。

## 解答

### 解题思路

热容量是固定外场时热力学势对温度的二阶导数乘以 $-T$。先由超导相与正常相共存求平均磁化，再利用磁矩与外场互为热力学共轭量，求出居间态相对于纯超导态的热力学势。

### 居间态的磁化与热力学势

记 $\mathfrak H$ 为外场大小，$H_c(T)=H_{\mathrm{cr}}(T)$ 为热力学临界场，$V$ 为椭球体积，$n$ 为沿外场方向的退磁因子，采用三个主轴的退磁因子之和为 $1$ 的约定。以下取 $0<n<1$，忽略热膨胀、正常相的弱磁响应，以及居间态中相界面的能量。

在居间态，两相共存使宏观内场为 $H_c$。这一条件可从体自由能看出。设正常相所占体积分数为 $f$，则平均磁感应强度为 $\bar B=fH_c$，因为正常区的磁感应强度为 $H_c$，超导区的磁感应强度为零。设 $g_s^0$、$g_n^0$ 是两相同温零场下的物质热力学势密度。在临界场两相的固定场势相等，因此有 $g_n^0-g_s^0=H_c^2/(8\pi)$。以 $\bar B$ 为变量时，生成正常区既损失凝聚能，又增加正常区的磁场能，平均体自由能密度为

$$
g_s^0+f\left(g_n^0-g_s^0+\frac{H_c^2}{8\pi}\right)
=g_s^0+\frac{H_c\bar B}{4\pi}.
$$

它对 $\bar B$ 的导数为 $H_c/(4\pi)$，给出上述共存内场。记沿外场方向的平均磁化为 $M$，则椭球的宏观退磁关系为 $H=\mathfrak H-4\pi nM$。居间态取 $H=H_c$，纯超导态取 $\bar B=H+4\pi M=0$，于是

$$
M_{\mathrm t}=\frac{\mathfrak H-H_c}{4\pi n},
\qquad
M_{\mathrm s}=-\frac{\mathfrak H}{4\pi(1-n)}.
$$

居间态的 $\bar B=H_c+4\pi M_{\mathrm t}$ 从 $0$ 增至 $H_c$，因而其外场范围为 $(1-n)H_c\le\mathfrak H\le H_c$。

设 $\mathcal G(T,\mathfrak H)$ 为固定外场的热力学势，满足 $(\partial\mathcal G/\partial\mathfrak H)_T=-VM$。在入口外场 $\mathfrak H_0=(1-n)H_c$，正常相体积分数为零，两种势相接。以纯超导态的势作为比较基准，在同一温度下对外场积分得

$$
\begin{aligned}
\mathcal G_{\mathrm t}-\mathcal G_{\mathrm s}
&=-V\int_{\mathfrak H_0}^{\mathfrak H}
\left(\frac{h-H_c}{4\pi n}+\frac{h}{4\pi(1-n)}\right)\,\mathrm dh\\
&=-\frac{V}{8\pi n(1-n)}
\bigl[\mathfrak H-(1-n)H_c(T)\bigr]^2.
\end{aligned}
$$

### 热容量及两端的跃变

固定 $\mathfrak H$ 时，熵和热容量分别为 $\mathcal S=-(\partial\mathcal G/\partial T)_{\mathfrak H}$ 和 $\mathcal C=-T(\partial^2\mathcal G/\partial T^2)_{\mathfrak H}$。将 $V$、$n$ 视为常数，撇号表示对 $T$ 求导，得到

$$
\boxed{
\mathcal C_{\mathrm t}-\mathcal C_{\mathrm s}
=\frac{VT}{4\pi n}
\left[(1-n)\bigl((H_c')^2+H_cH_c''\bigr)-\mathfrak H H_c''\right].
}
$$

在求出固定外场的热容量后，可以比较同一温度下不同外场的结果。从低场一侧进入居间态时，代入 $\mathfrak H=(1-n)H_c$，居间态一侧的热容量为

$$
\mathcal C_{\mathrm t}\bigl((1-n)H_c\bigr)
=\mathcal C_{\mathrm s}+\frac{VT(1-n)}{4\pi n}(H_c')^2.
$$

因此相对于纯超导态的跃变量为 $VT(1-n)(H_c')^2/(4\pi n)$。在居间态内部，热容量随外场作线性变化，斜率为 $-VT H_c''/(4\pi n)$。

到达高场边界 $\mathfrak H=H_c$ 时，利用零场凝聚能关系对温度求两次导数，可将纯正常态与纯超导态的热容量差写为

$$
\mathcal C_{\mathrm n}-\mathcal C_{\mathrm s}
=-\frac{VT}{4\pi}\bigl((H_c')^2+H_cH_c''\bigr).
$$

因此高场边界的居间态一侧有

$$
\mathcal C_{\mathrm t}(H_c)
=\mathcal C_{\mathrm n}+\frac{VT}{4\pi n}(H_c')^2.
$$

越过该边界进入纯正常态，热容量下降 $VT(H_c')^2/(4\pi n)$，达到 $\mathcal C_{\mathrm n}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The entropy, and thence the heat capacity, are found by differentiating the thermodynamic potential (56.5) with respect to temperature. Neglecting the terms containing the thermal-expansion coefficient, we obtain

$$
\mathcal {C} _ {t} - \mathcal {C} _ {s} = \frac {V T}{4 \pi n} [ (1 - n) (H _ {\mathrm{cr}} ^ {\prime 2} + H _ {\mathrm{cr}} H _ {\mathrm{cr}} ^ {\prime \prime}) - \mathfrak {H} H _ {\mathrm{cr}} ^ {\prime \prime} ],
$$

the prime denoting differentiation with respect to $T$ : $\mathcal{C}_s$ is the heat capacity of the body in the superconducting state, whose slight dependence on $\mathfrak{H}$ we here neglect. Hence it follows that, as $\mathfrak{H}$ varies (at constant temperature), the heat capacity changes discontinuously at the point $\mathfrak{H} = (1 - n)H_{\mathrm{cr}}$ from $\mathcal{C}_s$ to

$$
\mathcal {C} _ {s} + \frac {V T (1 - n)}{4 \pi n} H _ {\mathrm{cr}} ^ {\prime 2},
$$

and thereafter varies linearly with $\mathfrak{H}$ , reaching the value

$$
\mathcal {C} _ {s} - \frac {V T}{4 \pi} (H _ {\mathrm{cr}} ^ {\prime 2} + H _ {\mathrm{cr}} H _ {\mathrm{cr}} ^ {\prime \prime}) + \frac {V T}{4 \pi n} H _ {\mathrm{cr}} ^ {\prime 2} = \mathcal {C} _ {n} + \frac {V T}{4 \pi n} H _ {\mathrm{cr}} ^ {\prime 2}
$$

for $\mathfrak{H} = H_{\mathrm{cr}}$ , whence it falls discontinuously to $\mathcal{C}_n$ .

---
