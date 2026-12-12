## 题面

> [中文第 6 卷 · §99 · 第 1 题 · 原书 PDF 第 435 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex) / [英文第 6 卷 · §99 · 第 1 题 · 原书 PDF 第 382 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex)

初始静止的多方气体充满一根由活塞封住一端的半无穷长圆柱形管道。从初始时刻起，活塞以恒定速度 $U$ 向管内运动。求由此产生的气流（图 75）。

## 解答

### 解题思路

活塞向管内推进，在前方产生压缩激波。波前气体保持初始状态，波后均匀流的速度由活塞给定；在激波静止系中使用质量、动量和能量守恒，就能求出波速及波后状态。

### 建立活塞与激波之间的流动

以活塞初始位置为 $x=0$，取管内方向为 $x>0$。令激波在管道参考系中的传播速度为 $D$。如图 75 所示，激波前方为 1 区，气体静止，压强为 $p_1$，比体积为 $V_1$，声速为 $c_1=\sqrt{\gamma p_1V_1}$。活塞与激波之间为 2 区，均匀流速由活塞表面不可穿透的条件确定为 $U$。

两侧在激波静止系中都流向活塞一侧，其速率分别为 $D$ 和 $D-U$。记 $j$ 为质量通量密度的大小，质量及动量守恒给出

$$
j=\frac{D}{V_1}=\frac{D-U}{V_2},\qquad
U=j(V_1-V_2),\qquad
p_2-p_1=jU.
$$

因此速度差满足 $U^2=(p_2-p_1)(V_1-V_2)$。再用能量守恒，将冲击前后的比焓差写成 $w_2-w_1=(p_2-p_1)(V_1+V_2)/2$。代入 $w=\gamma pV/(\gamma-1)$ 得

$$
\frac{V_2}{V_1}
=\frac{(\gamma+1)p_1+(\gamma-1)p_2}
{(\gamma-1)p_1+(\gamma+1)p_2}.
$$

### 激波速度和压缩后的状态

由上式求出 $V_1-V_2$，再代入 $j^2=(p_2-p_1)/(V_1-V_2)$，得到

$$
D^2=j^2V_1^2
=\frac{V_1}{2}\bigl[(\gamma-1)p_1+(\gamma+1)p_2\bigr].
$$

另一方面，$p_2-p_1=DU/V_1$。消去 $p_2$ 后，

$$
D^2-\frac{\gamma+1}{2}UD-c_1^2=0.
$$

取向管内传播的正根：

$$
\boxed{
D=\frac{\gamma+1}{4}U+
\sqrt{c_1^2+\frac{(\gamma+1)^2}{16}U^2}
}.
$$

因此波后压强和密度为

$$
\boxed{
\begin{aligned}
\frac{p_2}{p_1}
&=1+\frac{\gamma DU}{c_1^2}\\
&=1+\frac{\gamma(\gamma+1)U^2}{4c_1^2}
+\frac{\gamma U}{c_1}
\sqrt{1+\frac{(\gamma+1)^2U^2}{16c_1^2}},
\\[2pt]
\frac{\rho_2}{\rho_1}&=\frac{D}{D-U},\qquad \rho_1=\frac{1}{V_1}.
\end{aligned}
}
$$

材料中根号下分母的 $1\,6$ 应读为 $16$，它来自二次方程求根时的平方项。由波速方程有 $D-U=c_1^2/D+(\gamma-1)U/2>0$，所以激波始终在活塞前方。对于 $U>0$，有 $D>c_1$，且波后声速 $c_2$ 满足 $c_2^2-(D-U)^2=(D-U)(\gamma+1)U/2>0$，即波前相对激波为超声速，波后相对激波为亚声速，符合压缩激波的条件。

### 自相似流场

活塞和激波从同一点出发，位置分别为 $x_{\mathrm p}=Ut$ 和 $x_{\mathrm s}=Dt$。因此 $t>0$ 时，管内气体的状态是

$$
(v,p,\rho)(x,t)=
\begin{cases}
(U,p_2,\rho_2), & Ut<x<Dt,\\
(0,p_1,\rho_1), & x>Dt.
\end{cases}
$$

两个区域的分界对应固定的 $x/t=D$，活塞对应 $x/t=U$，所以流场是一维自相似流。当 $U\to0^+$ 时，$D\to c_1$ 且 $p_2-p_1\sim \rho_1c_1U$，恢复了小振幅压缩声波的压强与速度关系。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. A shock wave is formed in front of the piston, and moves along the pipe. At the initial instant this shock and the piston are coincident, but at subsequent instants the shock is ahead of the piston, and a region of gas lies between them (region 2). In front of the shock wave (region 1), the gas pressure is equal to its initial value $p_1$ , and its velocity relative to the pipe is zero. In region 2, the gas moves with constant velocity, equal to the velocity $U$ of the piston (Fig. 75). The difference in velocity between regions 1 and 2 is therefore also $U$ , and, by formulae (85.7) and (89.1), we can write

$$
\begin{array}{l} U = \sqrt {\left[ (p _ {2} - p _ {1}) (V _ {1} - V _ {2}) \right]} \\ = (p _ {2} - p _ {1}) \sqrt {\left\{2 V _ {1} / [ (\gamma - 1) p _ {1} + (\gamma + 1) p _ {2} ] \right\}}. \end{array}
$$

Hence we find the gas pressure $p_{2}$ between the piston and the shock wave to be given by

$$
\frac {p _ {2}}{p _ {1}} = 1 + \frac {\gamma (\gamma + 1) U ^ {2}}{4 c _ {1} {} ^ {2}} + \frac {\gamma U}{c _ {1}} \sqrt {\left[ 1 + \frac {(\gamma + 1) ^ {2} U ^ {2}}{1 6 c _ {1} {} ^ {2}} \right]}.
$$

Knowing $p_2$ , we can calculate, from formulae (89.4), the velocity of the shock wave relative to the gas on each side of it. Since gas 1 is at rest, the velocity of the shock relative to it is equal to the rate of propagation of the shock in the pipe. If the $x$ coordinate (along the pipe) is measured from the initial position of the piston (the gas being on the side $x > 0$ ), we find the position of the shock wave at time $t$ to be

$$
x = t \left\{\frac {1}{4} (\gamma + 1) U + \sqrt {\left[ \frac {1}{1 6} (\gamma + 1) ^ {2} U ^ {2} + c _ {1} {} ^ {2} \right]} \right\},
$$

while the position of the piston is x = Ut.

<!-- Source figure: PDF p. 382, v06_0321_0480, block 1112, bbox [387, 664, 644, 802] -->
FIG. 75

---
