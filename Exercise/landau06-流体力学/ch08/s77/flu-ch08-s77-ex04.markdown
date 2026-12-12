## 题面

> [中文第 6 卷 · §77 · 第 4 题 · 原书 PDF 第 351 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s77-problems.tex) / [英文第 6 卷 · §77 · 第 4 题 · 原书 PDF 第 308 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s77-problems.tex)

一根锥形管道的大端开口，小端由薄膜覆盖。薄膜按给定方式振动，求管道开口端的声辐射及声放大系数。沿用柱形管道题的近似，管内声场可作一维处理，开口端的辐射压强可在求管内声场时忽略。以下用 $p$ 表示声压，即压强相对于平衡值的变化。

## 解答

### 解题思路

薄膜给定的是小端的气体速度，而决定开口辐射的是大端的体积流率。先用开口端声压为零选定管内驻波，再由声压梯度求两端的速度之比。

### 管内声压与两端速度

从锥顶沿轴线量取坐标 $x$，则横截面积为 $S(x)=S_0x^2$。小端和大端分别位于 $x_1>0$ 和 $x_2>x_1$，管长为 $l=x_2-x_1$。设 $c$ 和 $\rho$ 分别为气体的声速和平衡密度，$\omega$ 为薄膜振动的角频率，$k=\omega/c$。写 $p(x,t)=\operatorname{Re}\{P(x)e^{-i\omega t}\}$，轴向速度的复振幅记为 $v(x)$。线性动量方程和连续性方程给出

$$
-i\omega\rho v=P',\qquad
-i\omega\frac{P}{c^2}+\frac{\rho}{S}(Sv)'=0.
$$

消去 $v$，并代入锥形管道的截面积，得到

$$
\frac{1}{S}(SP')'+k^2P=0,
\qquad
P''+\frac{2}{x}P'+k^2P=0.
$$

令 $Y=xP$，则 $P''+2P'/x=Y''/x$，所以 $Y''+k^2Y=0$。满足开口条件 $P(x_2)=0$ 的解可以写成

$$
P(x)=B\frac{\sin[k(x_2-x)]}{x}.
$$

设薄膜速度的复振幅为 $u$，则 $v(x_1)=u$。由 $v=P'/(i\omega\rho)$，以及

$$
P'(x_1)=-\frac{B}{x_1^2}\bigl(\sin kl+kx_1\cos kl\bigr),
\qquad
P'(x_2)=-\frac{Bk}{x_2},
$$

可得开口速度 $v_2$ 与薄膜速度之比

$$
\frac{v_2}{u}
=\frac{kx_1^2}{x_2(\sin kl+kx_1\cos kl)}.
$$

### 辐射功率与放大系数

记薄膜和管口的体积流率复振幅分别为 $Q_1=S(x_1)u$ 和 $Q_2=S(x_2)v_2$。在管口尺寸远小于波长的近似下，向无界气体辐射的远场声压振幅为 $\rho\omega|Q_2|/(4\pi r)$，其中 $r$ 是到管口的距离。将平均声强 $|P_{\mathrm{sc}}|^2/(2\rho c)$ 对球面积分，得到平均辐射功率

$$
\overline{\mathcal P}_{\mathrm{rad}}
=\frac{\rho\omega^2}{8\pi c}|Q_2|^2
=\frac{\rho\omega^2|S(x_1)u|^2}{8\pi c}\,A.
$$

以同一薄膜直接向外辐射的功率为基准，声放大系数为

$$
\boxed{
A=\left|\frac{Q_2}{Q_1}\right|^2
=\frac{k^2x_2^2}{(\sin kl+kx_1\cos kl)^2}.
}
$$

当 $kl\to 0$ 时，分母括号内的量趋于 $k(l+x_1)=kx_2$，因而 $A\to 1$，对应两端体积流率相等的低频极限。分母为零给出理想管道的共振条件。共振附近，管口的辐射反作用和管内耗散会限制实际振幅。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The cross-section of the tube is $S = S_0 x^2$ ; let the values of the coordinate $x$ which correspond to the smaller and larger ends be $x_1, x_2$ , so that the length of the tube is $l = x_2 - x_1$ . The general solution of equation (77.4) is $p = (1 / x)(a^{ikx} + b^{-ikx})e^{-i\omega t}$ , a and b are determined from the conditions $v = u$ for $x = x_1$ and $p = 0$ for $x = x_2$ . The amplification coefficient is found to be

$$
A = \frac {S _ {0} ^ {2} x _ {2} ^ {4} | v _ {2} | ^ {2}}{S _ {0} ^ {2} x _ {1} ^ {4} | u | ^ {2}} = \frac {k ^ {2} x _ {2} ^ {2}}{(\sin k l + k x _ {1} \cos k l) ^ {2}}.
$$

---
