## 题面

> [中文第 6 卷 · §64 · 第 1 题 · 原书 PDF 第 299 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s64-problems.tex) / [英文第 6 卷 · §64 · 第 1 题 · 原书 PDF 第 266 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s64-problems.tex)

一个近似均匀的二相系统由悬浮着小液滴的蒸气（湿蒸气）组成，或者由含有小蒸气泡的液体组成。求其中的声速。设声波的波长远大于系统不均匀性的尺度。

## 解答

### 解题思路

声速取决于混合物在绝热压缩时比体积变化得有多快。两相保持局部平衡时，压强一变，饱和温度和两相的质量分数都会改变，因此可先用压强和质量分数描述混合物，再用比熵不变的条件消去质量分数的变化。

### 二相混合物的绝热声速

设相变能在声振动的时间尺度内维持局部相平衡，两相可用共同的压强和温度描述，并忽略界面对热力学量的贡献。令 $x$ 为第 2 相的质量分数，$V$ 为比体积，$s$ 为比熵。两相共存时，温度由饱和曲线 $T=T(p)$ 决定，各纯相的 $V_i$ 和 $s_i$ 沿该曲线都是 $p$ 的函数。混合物满足

$$
V=(1-x)V_1+xV_2,\qquad s=(1-x)s_1+xs_2.
$$

记 $\Delta V=V_2-V_1$、$\Delta s=s_2-s_1$，用撇号表示沿共存曲线对 $p$ 求导。令 $\mathrm ds=0$，得到

$$
0=\bigl[(1-x)s_1'+xs_2'\bigr]\mathrm dp+\Delta s\,\mathrm dx,
\qquad
\left(\frac{\partial x}{\partial p}\right)_s
=-\frac{(1-x)s_1'+xs_2'}{\Delta s}.
$$

将其代入比体积的微分，可得

$$
\begin{aligned}
\left(\frac{\partial V}{\partial p}\right)_s
&=(1-x)V_1'+xV_2'
+\Delta V\left(\frac{\partial x}{\partial p}\right)_s\\
&=(1-x)\left(V_1'-\frac{\Delta V}{\Delta s}s_1'\right)
+x\left(V_2'-\frac{\Delta V}{\Delta s}s_2'\right).
\end{aligned}
$$

由总质量密度 $\rho=1/V$，声速满足

$$
c^2=\left(\frac{\partial p}{\partial\rho}\right)_s
=-\frac{V^2}{(\partial V/\partial p)_s}.
$$

### 用各相的热力学量表示声速

设 $q=T\Delta s$ 为单位质量物质由相 1 转变到相 2 的潜热。克拉珀龙–克劳修斯方程给出共存曲线的斜率

$$
D\equiv\frac{\mathrm dT}{\mathrm dp}
=\frac{T\Delta V}{q}=\frac{\Delta V}{\Delta s}.
$$

对任一相 $i$，记 $c_{pi}$ 为定压比热。由麦克斯韦关系 $(\partial s_i/\partial p)_T=-(\partial V_i/\partial T)_p$ 和 $(\partial s_i/\partial T)_p=c_{pi}/T$，有

$$
\begin{aligned}
V_i'&=\left(\frac{\partial V_i}{\partial p}\right)_T
+D\left(\frac{\partial V_i}{\partial T}\right)_p,\\
s_i'&=-\left(\frac{\partial V_i}{\partial T}\right)_p
+D\frac{c_{pi}}{T}.
\end{aligned}
$$

定义 $B_i=-(V_i'-Ds_i')$，则

$$
B_i=
-\left(\frac{\partial V_i}{\partial p}\right)_T
-\frac{2T\Delta V}{q}\left(\frac{\partial V_i}{\partial T}\right)_p
+\frac{Tc_{pi}(\Delta V)^2}{q^2},
\qquad i=1,2.
$$

因此，二相平衡声速为

$$
\boxed{c=\frac{(1-x)V_1+xV_2}{\sqrt{(1-x)B_1+xB_2}}.}
$$

令 $b_i=(\partial V_i/\partial T)_p$，还可以把 $B_i$ 写成

$$
B_i=-\left(\frac{\partial V_i}{\partial p}\right)_{s_i}
+\frac{c_{pi}}{T}\left(D-\frac{Tb_i}{c_{pi}}\right)^2.
$$

第一项是稳定纯相的绝热比体积响应的负值，为正。平方项给出允许相变时增加的响应，因此从二相区趋近纯相端点得到的声速一般低于同一状态的纯相声速。两者在平方项恰好为零时相等。

### 少量蒸气泡与少量液滴的极限

令相 1 为液体、相 2 为蒸气。取理想蒸气近似 $V_2=RT/(\mu p)$，其中 $R$ 是气体常量，$\mu$ 是摩尔质量，并在 $\Delta V$ 中取 $V_2-V_1\simeq V_2$。

**液体含少量蒸气泡。** 固定饱和压强，从二相区取 $x\to0^+$，有 $V\to V_1$、$(1-x)B_1+xB_2\to B_1$。由于 $V_2/V_1$ 很大，对有限的 $x$，仅有 $x\ll1$ 还不足以把混合物比体积近似为 $V_1$，还需 $xV_2\ll V_1$。当 $B_1$ 主要由潜热项决定，即液体自身的等温压缩项和热膨胀项相对较小时，

$$
B_1\simeq\frac{Tc_{p1}V_2^2}{q^2},
\qquad
\boxed{c(0^+)\simeq\frac{qV_1}{V_2\sqrt{Tc_{p1}}}
=\frac{q\mu pV_1}{RT\sqrt{Tc_{p1}}}.}
$$

比体积之比 $V_1/V_2$ 很小，因而这个平衡声速通常远低于纯液体声速。这说明了空化形成蒸气泡时声速为何可能急剧降低。

**蒸气含少量液滴。** 从二相区取 $x\to1^-$，有 $1/c^2\to B_2/V_2^2$。代入 $(\partial V_2/\partial p)_T=-V_2/p$、$(\partial V_2/\partial T)_p=V_2/T$，得到

$$
\boxed{\frac{1}{c(1^-)^2}
\simeq \frac{1}{pV_2}-\frac{2}{q}+\frac{Tc_{p2}}{q^2}
=\frac{\mu}{RT}-\frac{2}{q}+\frac{Tc_{p2}}{q^2}.}
$$

写 $R_s=R/\mu$，同温纯理想蒸气的声速为 $c_{\mathrm g}=\sqrt{\gamma R_sT}$，其中 $\gamma=c_{p2}/(c_{p2}-R_s)$。在上述近似下，两者的差可写成

$$
\frac{1}{c(1^-)^2}-\frac{1}{c_{\mathrm g}^2}
=Tc_{p2}\left(\frac{1}{q}-\frac{R_s}{Tc_{p2}}\right)^2\ge0.
$$

湿蒸气的声速因而通常也会降低，降幅一般比液体出现蒸气泡时小。

### 质量分数的影响与线性声学的范围

在同一饱和压强下比较不同的 $x$，令 $B=(1-x)B_1+xB_2$。由通式，

$$
\frac{\mathrm dc}{\mathrm dx}
=\frac{2\Delta V B-V(B_2-B_1)}{2B^{3/2}}.
$$

分子随 $x$ 线性变化，其在 $x=0$ 和 $x=1$ 的值分别为 $(2V_2-V_1)B_1-V_1B_2$ 和 $V_2B_1+(V_2-2V_1)B_2$。在通常的液汽近似下，$V_2\gg V_1$，且 $B_2/B_1$ 小于 $(2V_2-V_1)/V_1$，两端均为正，声速随蒸气质量分数单调增加。一般热力学参数下可用上式直接判定单调性。

在 $x=0$ 或 $x=1$ 附近，哪怕压强振幅很小，只要扰动使局部状态跨过共存区边界，一个周期内就会交替出现单相响应和二相响应。此时用同一个常数声速描述整个周期的线性近似便失效。对固定的 $0<x<1$，只要扰动足够小，使状态始终留在二相区，仍可使用上述平衡声速。

## 原始解答

> 英文版未辨出独立解答标记，保留该题原段。 公式和符号可对照上方原页链接核查。

<!-- Source: Vol 6 - Landau, Lifshitz - Fluid mechanics (2nd ed, 1987).pdf | §64, problem 1 | PDF p. 266 -->

PROBLEM 1. Determine the velocity of sound in a nearly homogeneous two-phase system consisting of a vapour with small liquid droplets suspended in it (a "wet vapour"), or a liquid with small vapour bubbles in it. The wavelength of the sound is supposed large compared with the size of the inhomogeneities in the system.

SOLUTION In a two-phase system, p and T are not independent variables, but are related by the equation of equilibrium of the phases. A compression or rarefaction of the system is accompanied by a change from one phase to the other. Let x be the fraction (by mass) of phase 2 in the system. We have

$$
\left. \begin{array}{l} s = (1 - x) s _ {1} + x s _ {2}, \\ V = (1 - x) V _ {1} + x V _ {2}, \end{array} \right\}\tag{1}
$$

where the suffixes 1 and 2 distinguish quantities pertaining to the pure phases 1 and 2. To calculate the derivative $(\partial V / \partial p)_s$ , we transform it from the variables $p$ , $s$ to $p$ , $x$ , obtaining $(\partial V / \partial p)_s = (\partial V / \partial p)_x - (\partial V / \partial x)_p(\partial s / \partial p)_x / (\partial s / \partial x)_p$ . The substitution (1) then gives

$$
\left(\frac {\partial V}{\partial p}\right) _ {s} = x \left[ \frac {\mathrm{d} V _ {2}}{\mathrm{d} p} - \frac {V _ {2} - V _ {1}}{s _ {2} - s _ {1}} \frac {\mathrm{d} s _ {2}}{\mathrm{d} p} \right] + (1 - x) \left[ \frac {\mathrm{d} V _ {1}}{\mathrm{d} p} - \frac {V _ {2} - V _ {1}}{s _ {2} - s _ {1}} \frac {\mathrm{d} s _ {1}}{\mathrm{d} p} \right].\tag{2}
$$

The velocity of sound is obtained from (1) and (2), using formula (64.8).

Expanding the total derivatives with respect to the pressure, introducing the latent heat of the transition from phase I to phase 2 ( $q = T(s_2 - s_1)$ ), and using the Clapeyron–Clausius equation for the derivative $dp/dT$ along the curve of equilibrium ( $dp/dT = q/T(V_2 - V_1)$ ; see SP1, §82), we obtain the expression in the first brackets in (2) in the form

$$
\left(\frac {\partial V _ {2}}{\partial p}\right) _ {T} + \frac {2 T}{q} \left(\frac {\partial V _ {2}}{\partial T}\right) _ {p} (V _ {2} - V _ {1}) - \frac {T c _ {p 2}}{q ^ {2}} (V _ {2} - V _ {1}) ^ {2}.
$$

The second bracket is transformed similarly.

Let phase 1 be the liquid and phase 2 the vapour; we suppose the latter to be a perfect gas, and neglect the specific volume $V_{1}$ in comparison with $V_{2}$ . If $x \ll 1$ (a liquid containing some bubbles of vapour), the velocity of sound is found to be

$$
c = q \mu p V _ {1} / R T \sqrt {(c _ {p 1} T)},\tag{3}
$$

where R is the gas constant and $\mu$ the molecular weight. This velocity is in general very small; thus, when vapour bubbles form in a liquid (cavitation), the velocity of sound undergoes a sudden sharp decrease.

If $1 - x \ll 1$ (a vapour containing some droplets of liquid), we obtain

$$
\frac {1}{c ^ {2}} = \frac {\mu}{R T} - \frac {2}{q} + \frac {c _ {p 2} T}{q ^ {2}}.\tag{4}
$$

Comparing this with the velocity of sound in the pure gas (64.15), we find that here also the addition of a second phase reduces the value of $c$ , though by no means so markedly.

As x increases from 0 to 1, the velocity of sound increases monotonically from the value (3) to the value (4). For x = 0 and x = 1 it changes discontinuously as we go from a one-phase system to a two-phase system. This has the result that, for values of x very close to zero or unity, the usual linear theory of sound is no longer applicable, even when the amplitude of the sound wave is small; the compressions and rarefactions produced by the wave are in this case accompanied by a change between a one-phase and a two-phase system, and the essential assumption of a constant velocity of sound no longer holds good.

---
