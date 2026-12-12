## 题面

> [中文第 6 卷 · §77 · 第 3 题 · 原书 PDF 第 351 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s77-problems.tex) / [英文第 6 卷 · §77 · 第 3 题 · 原书 PDF 第 308 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s77-problems.tex)

一根长为 $l$、截面积为 $S$ 的柱形管道，一端开口，另一端由薄膜覆盖。薄膜按给定方式振动并激发声波。求管道开口端的声辐射及管道对辐射的放大作用。沿用细管的一维声学近似，$p$ 表示声压扰动。

## 解答

### 解题思路

薄膜给定了管内一端的速度，开口则在长波主阶近似下给定了另一端的声压。先用这两个条件确定开口的速度，再把管口体积流量代入单极辐射公式。

### 管内驻波与开口速度

取薄膜在 $x=0$、管口在 $x=l$，令薄膜的法向速度为 $u_0\mathrm e^{-\mathrm i\omega t}$，实际速度取实部。设管内平衡密度和声速为 $\rho,c$，$k=\omega/c$。将管内压力和速度写成复振幅形式
$$
P(x)=a\mathrm e^{\mathrm i kx}+b\mathrm e^{-\mathrm i kx},
\qquad
V(x)=\frac{a\mathrm e^{\mathrm i kx}-b\mathrm e^{-\mathrm i kx}}{\rho c}.
$$
边界条件为 $V(0)=u_0$ 和 $P(l)\simeq0$，即
$$
a-b=\rho c u_0,\qquad
a\mathrm e^{\mathrm i kl}+b\mathrm e^{-\mathrm i kl}=0.
$$
令 $V_l=V(l)$。由第二个条件与 $V(l)$ 的定义可得 $a\mathrm e^{\mathrm i kl}=\rho cV_l/2$、$b\mathrm e^{-\mathrm i kl}=-\rho cV_l/2$。代回第一式便有
$$
u_0=V_l\cos(kl),\qquad
V_l=\frac{u_0}{\cos(kl)}.
$$

### 辐射功率、放大倍数与共振

管口的体积流量振幅为 $SV_l$。当管口横向尺寸远小于 $k^{-1}$，且管口直接通向开阔流体时，单极辐射的平均功率为
$$
I_{\mathrm{管}}
=\frac{\rho\omega^2 S^2}{8\pi c}|V_l|^2
=\frac{\rho\omega^2 S^2|u_0|^2}{8\pi c\cos^2(kl)}.
$$
比较时，把面积同为 $S$ 的薄膜直接向流体提供体积流量 $Su(t)$，取它的单极辐射功率为基准。单极功率正比于体积流量时间导数的均方值，因此这个基准对应 $S^2\omega^2|u_0|^2$，管道的功率放大系数为
$$
A=\frac{I_{\mathrm{管}}}{I_{\mathrm{基准}}}
=\frac{|V_l|^2}{|u_0|^2}
=\frac{1}{\cos^2(kl)}.
$$
当 $kl=(n+\tfrac12)\pi$，$n=0,1,2,\ldots$ 时，驱动频率等于一端封闭、一端开口的理想管道本征频率。此时对给定的非零薄膜速度，零开口声压的无损模型没有有限的谐波稳态解。在共振附近，开口的辐射负载会改变边界条件，辐射带走的能量和管内耗散共同限制实际的振幅。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the general solution

$$
p = (a e ^ {i k x} + b e ^ {- i k x}) e ^ {- i \omega t}
$$

we determine the constants $a$ and $b$ from the conditions $v = u = u_0 e^{-ikt}$ , the given velocity of the membrane, at the closed end $(x = 0)$ , and $p = 0$ at the open end $(x = l)$ . These give $ae^{ikl} + be^{-ikl} = 0$ , $a - b = c\rho u_0$ . Determining $a$ and $b$ , we find the gas velocity at the open end of the tube to be $v_0 = u / \cos kl$ . If the tube were absent, the intensity of the sound emitted by the oscillating membrane would be given by the mean square $S^2 |u|^2 = S^2 \omega^2 |u|^2$ , according to formula (74.10) with Su in place of $\dot{V}$ ; $S$ is the cross-sectional area of the membrane. The emission from the end of the tube is proportional to $S^2 |u_0|^2 \omega^2$ . The amplification coefficient of the pipe is $A = S^2 |v_0|^2 / S^2 |u|^2 = 1 / \cos^2 kl$ . This becomes infinite for frequencies of oscillation of the membrane equal to the characteristic frequencies of the tube (resonance); in reality, of course, it remains finite because of effects which we have neglected (such as friction due to the emission of sound).

---
