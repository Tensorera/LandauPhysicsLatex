## 题面

> [中文第 6 卷 · §103 · 第 1 题 · 原书 PDF 第 460 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s103-problems.tex) / [英文第 6 卷 · §103 · 第 1 题 · 原书 PDF 第 405 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s103-problems.tex)

对于多方气体中的中心简单波，求第二族特征线的方程。取波从坐标原点发出、向右方静止气体传播的情形，未扰动气体的声速为 $c_0$，多方指数为 $\gamma>1$。

## 解答

### 解题思路

中心简单波内，第一族特征线是从原点发出的直线，因而 $v+c=x/t$。用这个关系和简单波的等熵关系把第二族的速度 $v-c$ 写成 $x/t$ 的函数，就得到一个可直接积分的线性方程。

### 第二族特征线 $C_-$

在右行简单波内，

$$
c=c_0+\frac{\gamma-1}{2}v,\qquad
\frac{x}{t}=v+c=c_0+\frac{\gamma+1}{2}v.
$$

因此 $v=2(x/t-c_0)/(\gamma+1)$。第二族特征线 $C_-$ 满足

$$
\frac{\mathrm dx}{\mathrm dt}=v-c
=\frac{3-\gamma}{\gamma+1}\frac{x}{t}
-\frac{4c_0}{\gamma+1}.
$$

记 $\beta=(3-\gamma)/(\gamma+1)$。由于 $(1-\beta)2c_0/(\gamma-1)=4c_0/(\gamma+1)$，令 $Y=x+2c_0t/(\gamma-1)$，方程化为 $\mathrm dY/\mathrm dt=\beta Y/t$，故 $Y=Ct^\beta$。

简单波与右侧静止气体的分界线为 $x=c_0t$。用 $t_0$ 标记第二族特征线通过该分界线的时刻，即 $x(t_0)=c_0t_0$，则扇形区内的曲线为

$$
\boxed{
x=-\frac{2c_0}{\gamma-1}t
+\frac{\gamma+1}{\gamma-1}c_0t_0
\left(\frac{t}{t_0}\right)^{(3-\gamma)/(\gamma+1)}.
}
$$

在 $t=t_0$ 代入特征线方程，得 $\mathrm dx/\mathrm dt=-c_0$，与静止气体中左行特征线的斜率一致。

### 气体质点轨迹 $C_0$

质点在 $x$-$t$ 平面中的轨迹满足

$$
\frac{\mathrm dx}{\mathrm dt}=v
=\frac{2}{\gamma+1}\left(\frac{x}{t}-c_0\right).
$$

令 $Y=x+2c_0t/(\gamma-1)$，这次有 $\mathrm dY/\mathrm dt=2Y/[(\gamma+1)t]$。同样用与波前的交点 $(t_0,c_0t_0)$ 标记，则

$$
x=-\frac{2c_0}{\gamma-1}t
+\frac{\gamma+1}{\gamma-1}c_0t_0
\left(\frac{t}{t_0}\right)^{2/(\gamma+1)}.
$$

这条曲线在波前处的速度为零，与当地气体的初始静止状态相接。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In a centred simple wave propagated into gas at rest to the right of it, we have $x / t = v + c = c_0 + \frac{1}{2} (\gamma + 1)v$ . The characteristics $C_+$ form the pencil $x = \text{constant} \times t$ . The characteristics $C_-$ , on the other hand, are determined by the equation

$$
\frac {\mathrm{d} x}{\mathrm{d} t} = v - c = \frac {3 - \gamma}{\gamma + 1} \frac {x}{t} - \frac {4}{\gamma + 1} c _ {0}.
$$

<!-- Source PDF p. 406 -->

integrating, we find

$$
x = - \frac {2}{\gamma - 1} c _ {0} t + \frac {\gamma + 1}{\gamma - 1} c _ {0} t _ {0} \left(\frac {t}{t _ {0}}\right) ^ {(3 - \gamma) / (\gamma + 1)},
$$

where the constant of integration has been chosen so that the characteristic $C_{-}$ passes through the point $x = c_0 t_0, t = t_0$ on the characteristic $C_{+}(x = c_0 t)$ which is the boundary between the simple wave and the region at rest.

The "streamlines" in the xt-plane are given by the equation

$$
\frac {\mathrm{d} x}{\mathrm{d} t} = v = \frac {2}{\gamma + 1} \left(\frac {x}{t} - c _ {0}\right),
$$

whence, for the characteristic $C_{0}$ ,

$$
x = - \frac {2}{\gamma - 1} c _ {0} t + \frac {\gamma + 1}{\gamma - 1} c _ {0} t _ {0} \left(\frac {t}{t _ {0}}\right) ^ {2 / (\gamma + 1)}.
$$

---
