## 题面

> [中文第 6 卷 · §100 · 第 1 题 · 原书 PDF 第 443 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s100-problems.tex) / [英文第 6 卷 · §100 · 第 1 题 · 原书 PDF 第 389 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s100-problems.tex)

一个平面激波正入射到静止的平面固壁上并发生反射。入射波前的气体原来静止。设气体为多方气体，求反射波后方的气体压强（H. 于戈尼奥，1885）。图 79 示意入射、反射时激波与气体的运动方向。

## 解答

### 解题思路

入射激波使气体获得朝向固壁的速度，反射激波则把这股气流减速到零。两道激波造成的气体速度变化大小相等，可用质量和动量守恒把这个条件转化为压强与比体积的关系。

### 消去两道激波的比体积

用下标 1、2、3 分别表示入射波前未受扰动的气体、入射波后的气体、反射波后的气体。记 $V_i=1/\rho_i$ 为比体积，$\gamma>1$ 为多方指数。实验室系中 $v_1=0$，由于固壁不可穿透，$v_3=0$，因此两道激波的速度跃变大小均为 $|v_2|$。

对任意一道激波，以 $\mathrm u,\mathrm d$ 分别标记上游和下游。设 $j$ 为激波坐标系中的质量通量，则动量守恒给出 $p_{\mathrm d}-p_{\mathrm u}=j^2(V_{\mathrm u}-V_{\mathrm d})$，速度跃变的大小为 $|j|(V_{\mathrm u}-V_{\mathrm d})$。由此得到

$$
(p_2-p_1)(V_1-V_2)=(p_3-p_2)(V_2-V_3).
$$

用单位质量内能 $e=pV/(\gamma-1)$ 代入激波能量关系 $e_{\mathrm d}-e_{\mathrm u}=(p_{\mathrm d}+p_{\mathrm u})(V_{\mathrm u}-V_{\mathrm d})/2$，整理得激波绝热线

$$
\frac{V_{\mathrm d}}{V_{\mathrm u}}
=\frac{(\gamma+1)p_{\mathrm u}+(\gamma-1)p_{\mathrm d}}
{(\gamma-1)p_{\mathrm u}+(\gamma+1)p_{\mathrm d}}.
$$

令 $A=(\gamma+1)p_1+(\gamma-1)p_2$、$D=(\gamma-1)p_1+(\gamma+1)p_2$。对入射波应用上式，得 $V_2=V_1 A/D$、$V_1-V_2=2V_1(p_2-p_1)/D$。对反射波应用上式，得

$$
V_2-V_3=\frac{2V_2(p_3-p_2)}{(\gamma-1)p_2+(\gamma+1)p_3}.
$$

代回速度跃变关系，消去 $V_1,V_2$ 后得到

$$
A(p_3-p_2)^2
=(p_2-p_1)^2\big[(\gamma-1)p_2+(\gamma+1)p_3\big].
$$

### 选根并检验极限

设 $d=p_2-p_1>0$、$q=p_3-p_1$。因为右侧方括号等于 $A+(\gamma+1)q$，方程可分解为

$$
q\big[A(q-2d)-(\gamma+1)d^2\big]=0.
$$

根 $q=0$ 对应 $p_3=p_1<p_2$，无法作为压缩激波的下游状态。物理解为

$$
p_3-p_2=d+\frac{(\gamma+1)d^2}{A},
\qquad
\frac{p_3}{p_2}
=\frac{(3\gamma-1)p_2-(\gamma-1)p_1}
{(\gamma+1)p_1+(\gamma-1)p_2}.
$$

所给中英公式的分母中，$p_1$ 项写成了负号。消元方程中的 $A$ 确定该项为正号，且只有这样才能在 $d\to0$ 时得到 $p_3/p_2\to1$。弱激波极限下，反射产生的压强增量在一阶近似中为 $p_3-p_2\simeq p_2-p_1$，符合声波在刚壁处的反射结果。

在 $p_2/p_1\to\infty$ 的强激波极限下，把所得压强比代入两道激波的绝热线，得到

$$
\frac{p_3}{p_2}\longrightarrow\frac{3\gamma-1}{\gamma-1},
\qquad
\frac{V_2}{V_1}\longrightarrow\frac{\gamma-1}{\gamma+1},
\qquad
\frac{V_3}{V_2}\longrightarrow\frac{\gamma-1}{\gamma}.
$$

因此，所给材料中的 $(\gamma-1)/\gamma$ 是反射波两侧的比体积比 $V_3/V_2$。总压缩对应的比值为 $V_3/V_1\to(\gamma-1)^2/[\gamma(\gamma+1)]$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When a shock wave is incident on a rigid wall, a reflected shock wave is propagated away from the wall. We denote by the suffixes 1, 2 and 3 respectively quantities pertaining to the undisturbed gas in front of the incident shock, the gas behind this shock (which is also the gas in front of the reflected shock) and the gas behind the reflected shock; see Fig. 79, where the arrows indicate the direction of motion of the shock waves and of the

$$
\xrightarrow {2} \left| \begin{array}{c c} & 1 \\ \hline \end{array} \right|
$$

$$
\overrightarrow {2} \leftarrow 3
$$

FIG. 79

<!-- Source PDF p. 390 -->

gas itself. The gas in regions 1 and 3, which adjoin the wall, is at rest relative to the wall. The relative velocity of the gases on the two sides of the discontinuity is the same in both the incident and the reflected shock wave, and equal to the velocity of gas 2. Using formula (85.7) for the relative velocity, we therefore have $(p_{2} - p_{1})(V_{1} - V_{2}) = (p_{3} - p_{2})(V_{2} - V_{3})$ . The equation of the shock adiabatic (89.1) for each shock gives

$$
\frac {V _ {2}}{V _ {1}} = \frac {(\gamma + 1) p _ {1} + (\gamma - 1) p _ {2}}{(\gamma - 1) p _ {1} + (\gamma + 1) p _ {2}}, \quad \frac {V _ {3}}{V _ {2}} = \frac {(\gamma + 1) p _ {2} + (\gamma - 1) p _ {3}}{(\gamma - 1) p _ {2} + (\gamma + 1) p _ {3}}.
$$

We can eliminate the specific volumes from these three equations, and the result is

$$
(p _ {3} - p _ {2}) ^ {2} [ (\gamma + 1) p _ {1} + (\gamma - 1) p _ {2} ] = (p _ {2} - p _ {1}) ^ {2} [ (\gamma + 1) p _ {3} + (\gamma - 1) p _ {2} ].
$$

This is a quadratic equation for $p_3$ , which has the trivial root $p_3 = p_1$ ; cancelling $p_3 - p_1$ , we obtain

$$
\frac {p _ {3}}{p _ {2}} = \frac {(3 \gamma - 1) p _ {2} - (\gamma - 1) p _ {1}}{(\gamma - 1) p _ {2} - (\gamma + 1) p _ {1}},
$$

which determines $p_{3}$ from $p_{1}$ and $p_{2}$ . In the limiting case of a very strong incident shock, the further compression of the gas in the reflected shock is given by $p_{3} = (3\gamma - 1)p_{2}/(\gamma - 1)$ , $V_{3}/V_{1} = (\gamma - 1)/\gamma$ , while for a weak shock $p_{3} - p_{2} = p_{2} - p_{1}$ , corresponding to the sound-wave approximation.

---
