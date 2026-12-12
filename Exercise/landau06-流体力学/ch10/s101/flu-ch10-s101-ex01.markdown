## 题面

> [中文第 6 卷 · §101 · 第 1 题 · 原书 PDF 第 448 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s101-problems.tex) / [英文第 6 卷 · §101 · 第 1 题 · 原书 PDF 第 394 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s101-problems.tex)

一根半无穷长圆柱形管道的 $x>0$ 一侧充满初始静止的多方气体，活塞初始位于 $x=0$。从 $t=0$ 起，活塞以恒定加速度运动，速度为 $U=\pm at$，其中 $a>0$。分别求活塞向管外和向管内运动时产生的气流。图 81(a)、(b) 分别示意这两种情形。

## 解答

### 解题思路

在简单波中，每条从活塞发出的右行特征线都带着发出时的活塞速度。用发出时刻标记特征线，就能求出速度分布，并判断哪一条特征线对应气体脱离活塞，或哪一组特征线最早发生相交。

### 由活塞发出的特征线

设 $p_0,\rho_0,c_0$ 分别为气体的初始压强、密度和声速，$\gamma>1$ 为多方指数，记 $\beta=(\gamma-1)/2$、$k=(\gamma+1)/2$。向右传入静止气体的等熵简单波满足

$$
c=c_0+\beta v,\qquad v+c=c_0+kv,
\qquad
\frac{\rho}{\rho_0}=\left(\frac{c}{c_0}\right)^{2/(\gamma-1)},
\qquad
\frac{p}{p_0}=\left(\frac{c}{c_0}\right)^{2\gamma/(\gamma-1)}.
$$

在每条右行特征线上，$v$ 恒定，故特征线是直线。用带符号的加速度 $s=\pm a$ 写出活塞位置 $X(t)=st^2/2$。在 $\tau$ 时刻从活塞发出的特征线上，$v=s\tau$，所以

$$
\begin{aligned}
x&=\frac{s\tau^2}{2}+(t-\tau)(c_0+ks\tau)\\
 &=c_0t+(kst-c_0)\tau-\frac{\gamma s}{2}\tau^2.
\end{aligned}
$$

$\tau=0$ 给出波前 $x=c_0t$。在波前以外的 $x>c_0t$ 区域，气体保持静止，直至有激波传播到那里。

### 活塞向外运动

取 $s=-a$，令 $w=-v=a\tau$，则特征方程变为

$$
a(c_0t-x)=(c_0+kat)w-\frac{\gamma}{2}w^2.
$$

在波前，$w=0$，故选择与该值相接的二次方程根。记 $B=c_0+kat$，得到

$$
v=-\frac{B-\sqrt{B^2-2\gamma a(c_0t-x)}}{\gamma}.
$$

从活塞到波前，$w$ 逐渐减小到零，声速、密度和压强逐渐增大到初始值。只要活塞表面声速 $c_0-\beta at$ 为正，该解就适用于整个区间 $X(t)\le x\le c_0t$。声速首次降到零的时刻为

$$
t_{\mathrm v}=\frac{c_0}{\beta a}=\frac{2c_0}{(\gamma-1)a}.
$$

令 $U_{\max}=at_{\mathrm v}=2c_0/(\gamma-1)$。在 $t_{\mathrm v}$ 时刻达到零密度的气体边界随后以速度 $-U_{\max}$ 运动，此时特征速度 $v+c$ 恰等于边界速度 $v$。因此，对 $t>t_{\mathrm v}$，

$$
x_{\mathrm g}(t)=-\frac{a}{2}t_{\mathrm v}^2-U_{\max}(t-t_{\mathrm v}),
\qquad
x_{\mathrm g}(t)-X(t)=\frac{a}{2}(t-t_{\mathrm v})^2.
$$

区间 $X(t)<x<x_{\mathrm g}(t)$ 是真空。在 $x_{\mathrm g}(t)<x<c_0t$ 内，仍由同一个二次根给出速度，此时有效的发出时刻为 $0\le\tau<t_{\mathrm v}$。速度从气体自由边界处的极限 $-U_{\max}$ 增至波前的零。

### 活塞向内运动

取 $s=a$，直接用 $v=a\tau$ 得

$$
a(c_0t-x)=(c_0-kat)v+\frac{\gamma}{2}v^2.
$$

在仍能与静止波前连续衔接的时间内，压缩波中的速度为

$$
v=\frac{\sqrt{(c_0-kat)^2+2\gamma a(c_0t-x)}-(c_0-kat)}{\gamma},
\qquad
X(t)\le x\le c_0t.
$$

密度和压强由简单波的等熵关系确定。越晚发出的特征线所带的速度越大，因而传播得越快。检查特征位置对发出时刻的导数，

$$
\frac{\partial x}{\partial\tau}=kat-c_0-\gamma a\tau.
$$

它最早在 $\tau=0$ 处变为零，此时连续压缩波的速度梯度在前缘变得无界，开始形成激波。因此激波形成的时刻和位置为

$$
t_{\mathrm s}=\frac{c_0}{ka}=\frac{2c_0}{a(\gamma+1)},
\qquad
x_{\mathrm s}=c_0t_{\mathrm s}.
$$

上面的压缩波公式给出激波形成前的流动。形成以后，特征线相交所产生的多值分支须由激波取代，波后状态须用质量、动量和能量的跃变条件求解。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If the piston moves out of the pipe $(U = -at)$ , the result is a simple rarefaction wave, whose forward front is propagated to the right, through gas at rest, with velocity $c_{0}$ ; in the region $x > c_{0}t$ the gas is at rest. At the surface of the piston, the gas and the piston must have the same velocity, i.e. we must have v = -at for $x = -\frac{1}{2}at^{2}$ (t > 0). This condition gives for the function $f(v)$ in (101.8)

$$
f (- a t) = - c _ {0} t + \frac {1}{2} \gamma a t ^ {2}.
$$

Hence we have

$$
\begin{array}{r l} & {x - \left[ c _ {0} + \frac {1}{2} (\gamma + 1) v \right] t = f (v)} \\ & {\qquad = c _ {0} v / a + \frac {1}{2} \gamma v ^ {2} / a,} \end{array}
$$

whence

$$
- v = [ c _ {0} + \frac {1}{2} (\gamma + 1) a t ] / \gamma - \sqrt {\{[ c _ {0} + \frac {1}{2} (\gamma + 1) a t ] ^ {2} - 2 a \gamma (c _ {0} t - x) \}} / \gamma .\tag{1}
$$

This formula gives the change in velocity over the region between the piston and the forward front $x = c_0 t$ of the wave (Fig. 81a) during the time interval $t = 0$ to $t = 2c_0 / (\gamma - 1)a$ . The gas velocity is everywhere to the left, like that of the piston, and decreases monotonically in magnitude in the positive $x$ -direction; the density and pressure increase monotonically in that direction. For $t > 2c_0 / (\gamma - 1)a$ , the inequality (101.10) does not hold for the piston velocity, and so the gas can no longer follow the piston. A vacuum is then formed in a region adjoining the piston, beyond which the gas velocity decreases from $-2c_0 / (\gamma - 1)$ to zero according to formula (1).

If the piston moves into the pipe $(U = at)$ , a simple compression wave is formed; the corresponding solution is obtained by merely changing the sign of $a$ in (1) (Fig. 81b). It is valid, however, only until a shock wave is formed;

<!-- Source PDF p. 395 -->

<!-- Source figure: PDF p. 395, v06_0321_0480, block 1326, bbox [339, 185, 653, 295] -->
Fig. 81

the time when this happens is determined from formula (101.15), and is

$$
t = 2 c _ {0} / a (\gamma + 1).
$$

---
