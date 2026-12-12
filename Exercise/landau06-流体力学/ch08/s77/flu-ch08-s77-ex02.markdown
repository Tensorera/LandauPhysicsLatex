## 题面

> [中文第 6 卷 · §77 · 第 2 题 · 原书 PDF 第 351 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s77-problems.tex) / [英文第 6 卷 · §77 · 第 2 题 · 原书 PDF 第 308 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s77-problems.tex)

求柱形管道开口端向外辐射的平均声能流。设管道横截面积为 $S$，横向尺寸远小于 $c/\omega$，其中 $\omega$ 为声波的角频率，$c$ 为声速。求辐射功率，并给出它与管内入射波功率之比。这里 $p$ 表示声压扰动。

## 解答

### 解题思路

长波下开口处的总声压近似为零，这使入射波和反射波的轴向速度在管口相加。对外部声场，整个小管口可视为体积流量等于 $S$ 乘以管口速度的点源。

### 管口速度与入射功率

设入射波和反射波在管口的声压复振幅分别为 $P_{\mathrm i}$ 和 $P_{\mathrm r}$。以朝管外为速度正向，令 $\rho$ 为流体的平衡密度，则
$$
V_{\mathrm i}=\frac{P_{\mathrm i}}{\rho c},
\qquad
V_{\mathrm r}=-\frac{P_{\mathrm r}}{\rho c}.
$$
在长波主阶近似中，计算管口速度可取 $P_{\mathrm i}+P_{\mathrm r}\simeq0$，所以 $V_{\mathrm r}\simeq V_{\mathrm i}$。管口的总速度复振幅 $V_0\simeq2V_{\mathrm i}$，入射功率为
$$
I_{\mathrm i}=\frac12\rho c S|V_{\mathrm i}|^2
\simeq\frac18\rho c S|V_0|^2.
$$
相应地，若用实际速度的周期平均平方表示，就是 $I_{\mathrm i}\simeq\rho cS\,\overline{v_0^2}/4$。这个 $1/4$ 来自管口速度加倍后取平方。

### 开口辐射的功率

按管口直接通向开阔流体的情形，把体积流量 $Q(t)=Sv_0(t)$ 看成点单极源。其远区速度势和声压为
$$
\varphi(r,t)=-\frac{Q(t-r/c)}{4\pi r},
\qquad
p(r,t)=\frac{\rho\,\dot Q(t-r/c)}{4\pi r}.
$$
速度势的归一化来自源附近球面的净体积流量 $Q$。远区能流密度为 $\overline{p^2}/(\rho c)$，乘以球面积可得
$$
I_{\mathrm{rad}}=\frac{\rho}{4\pi c}\,\overline{\dot Q^{\,2}}
=\frac{\rho\omega^2 S^2}{8\pi c}|V_0|^2.
$$
于是辐射功率分数为
$$
D=\frac{I_{\mathrm{rad}}}{I_{\mathrm i}}
\simeq\frac{S\omega^2}{\pi c^2}.
$$
若管道的截面为半径 $R$ 的圆，则 $D\simeq(\omega R/c)^2\ll1$。这个小量与用近似零声压来求管口速度相容。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the boundary condition p = 0 at the open end of the tube, we can approximately neglect the emitted wave (we shall see that the intensity emitted from the end of the tube is small). Then we have the condition $p_{1} = -p_{1}'$ , where $p_{1}$ and $p_{1}'$ are the pressures in the incident wave and in the wave reflected back into the tube; for the velocities we have correspondingly $v_{1} = v_{1}'$ , so that the total velocity at the end of the tube is $v_{0} = v_{1} + v_{1}' = 2v_{1}$ . The energy flux in the incident wave is $cSpv_{1}^{-2} = \frac{1}{2}cSpv_{0}^{-2}$ . Using (77.5), we obtain for the ratio of the emitted energy to the energy flux in the incident wave $D = S\omega^{2}/\pi c^{2}$ . For a tube with circular cross-section (radius R) we have $D = R^{2}\omega^{2}/c^{2}$ . Since, by hypothesis, $R \ll c/\omega$ , it follows that $D \ll 1$ .

---
