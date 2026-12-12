## 题面

> [中文第 6 卷 · §130 · 第 3 题 · 原书 PDF 第 572 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch14-ex-s130-problems.tex) / [英文第 6 卷 · §130 · 第 3 题 · 原书 PDF 第 512 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch14-ex-s130-problems.tex)

爆轰波从装有活塞的管道一端出发，向初始静止的未燃气体传播。活塞从初始时刻起以恒定速度 $U$ 沿爆轰波传播方向运动。求管内气体的运动。

## 解答

### 解题思路

活塞要求与它接触的气体以速度 $U$ 运动。先判断查普曼–儒盖波后的稀疏波能否达到这个速度。若活塞要求更高的产物流速，就需用过压爆轰的跃变条件确定新的波速。

### 查普曼–儒盖波与活塞之间有稀疏波

取活塞的初始位置为 $x=0$，它在时刻 $t$ 位于 $x=Ut$。记查普曼–儒盖波速为 $D_{\rm CJ}$，紧邻波后的声速为 $c_{\rm CJ}$，产物在管道参考系中的速度为 $u_{\rm CJ}=D_{\rm CJ}-c_{\rm CJ}$。产物比热比为 $\gamma_2$。该波所接的右行稀疏波满足

$$
c=c_0+\frac{\gamma_2-1}{2}u,\qquad
\frac{x}{t}=u+c,\qquad
c_0=c_{\rm CJ}-\frac{\gamma_2-1}{2}u_{\rm CJ}.
$$

扇形区的前缘在 $x/t=D_{\rm CJ}$，那里 $u=u_{\rm CJ}$。沿扇形区往后，$x/t$ 和 $u$ 一起减小，因此只有 $U<u_{\rm CJ}$ 时，才有一段非零宽度的稀疏波可以接到活塞所需的速度。令扇形区后缘处 $u=U$，得到

$$
\xi_b=c_0+\frac{\gamma_2+1}{2}U.
$$

于是波后速度分布为

$$
u(x,t)=
\begin{cases}
U,& U\le x/t\le\xi_b,\\[2pt]
\dfrac{2}{\gamma_2+1}\left(\dfrac{x}{t}-c_0\right),
 & \xi_b<x/t<D_{\rm CJ}.
\end{cases}
$$

这就是图 135(a) 的流型。活塞与稀疏波之间是均匀流，其声速为 $c_b=c_0+(\gamma_2-1)U/2$，且 $\xi_b-U=c_b>0$。若 $U=u_{\rm CJ}$，则 $\xi_b=D_{\rm CJ}$，稀疏波区缩为零，活塞与查普曼–儒盖波之间充满以 $U$ 运动的均匀产物。

### 活塞驱动的过压爆轰

给定中英解答用 $U<D_{\rm CJ}$ 划定稀疏波流型，但它给出的扇形区公式要求 $U<u_{\rm CJ}$。在 $u_{\rm CJ}<U<D_{\rm CJ}$ 时，活塞虽然追不上查普曼–儒盖波，所要求的产物流速却已高于稀疏波的最大流速，此时就需要过压爆轰。$U\ge D_{\rm CJ}$ 也属于过压爆轰情形。

设过压波的速度为 $D$，产物状态记为 $b$。波和活塞之间的产物以恒速 $U$ 运动，如图 135(b)。因此波前、波后的相对流速分别为 $D$ 和 $D-U$，速度跃变恰为 $U$。以 $p_1,V_1$ 表示波前压强和比体积，质量、动量守恒给出

$$
j=\frac{D}{V_1},\qquad
V_b=V_1\left(1-\frac{U}{D}\right),\qquad
p_b=p_1+\frac{DU}{V_1}.
$$

记 $a=p_1V_1$，$H=h_1+q$，其中 $h_1$ 是波前显热焓，$q$ 是单位质量的反应放热。将上式代入能量方程

$$
\frac{\gamma_2}{\gamma_2-1}p_b V_b+\frac{(D-U)^2}{2}
=H+\frac{D^2}{2},
$$

整理可得

$$
DU-\frac{\gamma_2 aU}{D}
=(\gamma_2-1)H-\gamma_2 a+\frac{\gamma_2+1}{2}U^2.
$$

在查普曼–儒盖点，波后相对流速等于当地声速，即 $(D_{\rm CJ}-u_{\rm CJ})^2=\gamma_2 p_bV_b$。代入质量和动量关系，得到 $D_{\rm CJ}-\gamma_2a/D_{\rm CJ}=(\gamma_2+1)u_{\rm CJ}$。再把这一关系代回能量方程，可将过压波的方程写成

$$
D-\frac{\gamma_2a}{D}=L,\qquad
L=\frac{\gamma_2+1}{2}\left(U+\frac{u_{\rm CJ}^2}{U}\right).
$$

取正波速，得 $D=(L+\sqrt{L^2+4\gamma_2a})/2$。当 $U>u_{\rm CJ}$ 时，$L<(\gamma_2+1)U$，代入波后声速公式可知 $D-U<c_b$，对应爆轰绝热线上查普曼–儒盖点上方的过压分支。此时 $Ut<x<Dt$ 内产物的速度均为 $U$，$x>Dt$ 处的未燃气体仍静止。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If $U < v_{1}$ , the velocity distribution in the gas has the form shown in Fig. 135a. The gas velocity decreases from $v_{1} - v_{2}$ at x/t = $v_{1}$ to U at x/t = $c_{0} + \frac{1}{2}(y + 1)U$ , with the same value of $c_{0}$ as before. Then follows a region in which the gas moves with constant velocity U.

If $U > v_{1}$ , however, the detonation wave cannot correspond to the Chapman–Jouguet point (since the piston would overtake it). In this case we have an over-compressed detonation wave, corresponding to a point on the adiabatic above the Chapman–Jouguet point. It is determined by the fact that the discontinuity of velocity in the detonation wave must equal the velocity of the piston: $v_{1} - v_{2} = U$ . Throughout the region between the detonation wave and the piston, the gas moves with constant velocity U (Fig. 135b).

<!-- Source figure: PDF p. 512, v06_0481_0551, block 564, bbox [407, 333, 637, 408] -->
(a)

<!-- Source figure: PDF p. 512, v06_0481_0551, block 565, bbox [378, 410, 637, 492] -->
Fig. 135

---
