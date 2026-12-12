## 题面

> [中文第 6 卷 · §128 · 第 2 题 · 原书 PDF 第 560 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch14-ex-s128-problems.tex) / [英文第 6 卷 · §128 · 第 2 题 · 原书 PDF 第 501 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch14-ex-s128-problems.tex)

设燃烧发生在液体表面，反应在从液面蒸发出来的蒸气中进行。考虑重力和毛细作用，求这种燃烧方式的稳定性条件（Л. Д. 朗道，1944）。

反应只涉及蒸气物质本身，没有空气中的氧气等其他组分参与，即所讨论的是自发分解反应。

## 解答

### 解题思路

把液面及其附近的薄反应区合并成一个带表面张力的间断面。求出阵面起伏引起的静水压和毛细压强差，再把它代入速度匹配所给出的色散关系，判断哪个波数最容易失稳。

### 重力和表面张力如何改变阵面条件

取 $x$ 轴竖直向上，未扰动液面在 $x=0$。下方液体为介质 1，上方已燃气体为介质 2，$\rho_1>\rho_2$。两侧未扰动速度 $v_1,v_2$ 均指向上方，质量通量 $j=\rho_1v_1=\rho_2v_2>0$。沿用薄阵面模型，两侧分别作不可压缩处理，局部质量通量保持恒定，切向速度连续。

令 $g$ 为重力加速度大小，$\alpha$ 为表面张力系数，$\zeta(y,t)$ 为液面的向上位移。基态压强梯度为 $\partial_x p_i^{(0)}=-\rho_i g$，故在抬升后的界面处，两侧基态压强差改变了 $-(\rho_1-\rho_2)g\zeta$。同时，取由液体指向气体的法向，线性曲率为 $-\partial_y^2\zeta$。将实际界面上的压强差与毛细压强相配，得到

$$
p_1'-p_2'=-\alpha\partial_y^2\zeta+(\rho_1-\rho_2)g\zeta.
$$

对 $\zeta=D e^{iky+\Omega t}$，记 $\Delta\rho=\rho_1-\rho_2$，则压强振幅满足 $P_1-P_2=(\alpha k^2+g\Delta\rho)D$。

### 色散关系和临界质量通量

两侧均匀流体中的扰动方程与第 1 题相同，因而阵面处的速度振幅满足

$$
u_1=u_2=\Omega D,\qquad
w_1=i u_1,\qquad
w_2=-\frac{i\Omega}{kv_2}u_2+\frac{iP_2}{j}.
$$

再用 $w_1+ikv_1D=w_2+ikv_2D$ 和上游动量方程 $P_1=-\rho_1(v_1+\Omega/k)u_1$，得到

$$
\frac{P_1-P_2}{jD}
=-2\Omega-\frac{\Omega^2}{k}
\left(\frac{1}{v_1}+\frac{1}{v_2}\right)-k(v_1-v_2).
$$

代入重力和毛细作用给出的压强差，整理为

$$
(v_1+v_2)\Omega^2+2kv_1v_2\Omega
+v_1v_2\left[k^2(v_1-v_2)
+\frac{gk\Delta\rho+\alpha k^3}{j}\right]=0.
$$

对每个 $k>0$，二次项和一次项的系数均为正。常数项为负时有一个正实根，常数项为零时有一个零根。因此，严格稳定要求常数项对所有 $k>0$ 都为正。用 $v_2-v_1=j\Delta\rho/(\rho_1\rho_2)$，并从常数项除去正因子 $kv_1v_2/j$，得到条件

$$
f(k)=\alpha k^2-\frac{j^2\Delta\rho}{\rho_1\rho_2}k+g\Delta\rho>0.
$$

重力稳定长波，表面张力稳定短波。对 $\alpha>0$，$f(k)$ 的最小值出现在

$$
k_*=\frac{j^2\Delta\rho}{2\alpha\rho_1\rho_2},\qquad
f(k_*)=g\Delta\rho-
\frac{j^4(\Delta\rho)^2}{4\alpha\rho_1^2\rho_2^2}.
$$

因此严格稳定的条件为

$$
\boxed{j^4<\frac{4\alpha g\rho_1^2\rho_2^2}{\rho_1-\rho_2}}.
$$

等号对应波数 $k_*$ 的中性模态，超过临界值时，$f(k)<0$ 的波数区间内有增长模态。液体的密度通常远大于已燃气体的密度，此时可取 $\rho_1-\rho_2\simeq\rho_1$，稳定条件近似为

$$
\boxed{j^4<4\alpha g\rho_1\rho_2^2}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let us consider the combustion zone in vapour near the liquid surface as a surface of discontinuity, but now let this surface have a surface tension $\alpha$ . The calculations are entirely similar to those of Problem 1, the only difference being that, instead of the boundary condition (3), we now have $p_{1}^{\prime}-p_{2}^{\prime}=-\alpha\partial^{2}\zeta/\partial y^{2}+(\rho_{1}-\rho_{2})g\zeta$ ; medium 1 is the liquid and medium 2 the burnt gas. The conditions (4) and (5) are unchanged. In place of equation (9) we obtain

$$
\Omega^ {2} (v _ {1} + v _ {2}) + 2 \Omega k v _ {1} v _ {2} + \left[ k ^ {2} (v _ {1} - v _ {2}) + \frac {g k (\rho_ {1} - \rho_ {2}) + \alpha k ^ {3}}{j} \right] v _ {1} v _ {2} = 0.
$$

The stability condition in this case is that the roots of this equation should have negative real parts, i.e. the free term must be positive for all k. This requirement gives the stability condition $j^{4} < 4ag\rho_{1}^{2}\rho_{2}^{2}/(\rho_{1}-\rho_{2})$ . Since the density of the gaseous combustion products is small compared with that of the liquid ( $\rho_{1} \gg \rho_{2}$ ), the condition becomes in practice

$$
j ^ {4} <   4 \alpha g \rho_ {1} \rho_ {2} ^ {2}.
$$

<!-- Source footnote, PDF p. 501 -->
† The reaction takes place in the vapour without involving any extraneous substances (such as atmospheric oxygen), i.e. it is a spontaneous decomposition reaction.

---
