## 题面

> [中文第 8 卷 · §62 · 第 3 题 · 原书 PDF 第 286 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s62-problems.tex) / [英文第 8 卷 · §62 · 第 3 题 · 原书 PDF 第 230 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s62-problems.tex)

研究图 37 所示的周期电路。电路由无限多个相同网格依次连接而成，每个网格的独有支路总阻抗为 $Z_1$，与左右相邻网格各有一条阻抗为 $Z_2$ 的公共支路。采用高斯单位制和 $e^{-i\omega t}$ 的时间约定，支路阻抗为

$$
Z_1=-i\left(\frac{\omega L_1}{c^2}-\frac{1}{\omega C_1}\right),\qquad
Z_2=-i\left(\frac{\omega L_2}{c^2}-\frac{1}{\omega C_2}\right).
$$

讨论电振荡在此电路中的传播，求能无衰减传播的频率范围。应用准恒定理论的条件是单个网格的线度远小于尺度 $c/\omega$。

![原书图 37](<../../../../ConvertedLatex(CN)/08Electrodynamics of Continuous Media/images/p0287-2175.jpg>)

## 解答

### 解题思路

相邻网格共用的支路中，实际电流是两个同向约定的网格电流之差。写出网格方程后，用相邻网格振幅的比值 $q$ 描述空间变化。无空间衰减的条件是 $|q|=1$，它会把基尔霍夫方程变成频带条件。

### 网格方程与通带

记第 $\alpha$ 个网格的回路电流振幅为 $i_\alpha$，所有回路均取相同的绕行正向。沿第 $\alpha$ 个回路求电压降之和，得

$$
Z_1 i_\alpha+Z_2(i_\alpha-i_{\alpha-1})
+Z_2(i_\alpha-i_{\alpha+1})=0.
$$

代入 $i_\alpha=I q^\alpha$，消去非零公因子。在 $Z_2\ne0$ 时得到

$$
q+q^{-1}=2+\frac{Z_1}{Z_2},\qquad
q^2-\left(2+\frac{Z_1}{Z_2}\right)q+1=0.
$$

对实频率，$Z_1/Z_2$ 是实数。当 $q=e^{ikl}$ 且 $k$ 为实数时，$l$ 为单个网格的长度，$q+q^{-1}=2\cos(kl)$。所以存在无空间衰减的模，当且仅当

$$
-4\le \frac{Z_1}{Z_2}\le 0.
$$

为求频率范围，记 $S=2(1-\cos kl)$。把条件写成 $Z_1+SZ_2=0$，可避免在阻抗为零处作除法。代入支路阻抗得

$$
\omega^2(k)
=c^2\frac{C_1^{-1}+S C_2^{-1}}{L_1+S L_2},
\qquad 0\le S\le4.
$$

对正的电感和电容，右侧对 $S$ 的导数符号由 $L_1/C_2-L_2/C_1$ 决定。当这个量非零时，$\omega^2$ 随 $S$ 严格单调，故正频率通带的两个端点为

$$
\boxed{
\omega_{S=0}=\frac{c}{\sqrt{L_1C_1}},\qquad
\omega_{S=4}=c\sqrt{\frac{C_1^{-1}+4C_2^{-1}}{L_1+4L_2}}
}.
$$

频率范围从两端点中的较小值到较大值。带内的两个根是互为共轭的单位模根，代表相反的相位推进方向。带边是重根 $q=1$ 或 $q=-1$，分别有同相或逐格反相的有界模。

### 群速度、禁带与退化情形

从色散关系和 $dS/dk=2l\sin(kl)$ 得到正频率分支的群速度

$$
u=\frac{d\omega}{dk}
=\frac{c^2 l\sin(kl)}{\omega(k)}
\frac{L_1/C_2-L_2/C_1}{(L_1+SL_2)^2}.
$$

一般情形下带边的群速度为零，因此闭区间的端点表示有界的无衰减模，具有非零群速度的传播发生在通带内部。

在通带外且 $Z_2\ne0$ 时，两个 $q$ 是相异的实根，乘积为 $1$。对从一端驱动并向 $\alpha$ 增大方向延伸的半无限电路，有界性选出 $|q|<1$ 的根。距驱动端 $x=\alpha l$ 处的振幅因而按 $e^{-\eta x}$ 减小，其中 $\eta=-\ln|q|/l>0$。各支路的阻抗均为纯虚数，周期平均耗散功率为零。这种衰减来自周期结构只允许倏逝模存在。

如果 $Z_2=0$ 而 $Z_1\ne0$，网格方程直接要求所有 $i_\alpha=0$。如果 $L_1C_1=L_2C_2$，两个端点重合，且在共同谐振频率处 $Z_1=Z_2=0$。此时网格方程不再约束相邻振幅，色散关系是平的，群速度为零，因而没有有限宽度的传播通带。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The current in mesh $\alpha$ is denoted by $i_{\alpha}$ , as shown in Fig. 37. Kirchhoff's second law gives for this mesh $Z_{1}i_{\alpha} + Z_{2}(2i_{\alpha} - i_{\alpha -1} - i_{\alpha +1}) = 0$ . This is a linear difference equation in the integral variable $\alpha$ , with constant coefficients. We seek the solution in the form $i_{\alpha} = \text{constant} \times q^{n}$ , obtaining for the parameter $q$ the equation

$$
q ^ {2} - \left(2 + \frac {Z _ {1}}{Z _ {2}}\right) q + 1 = 0.\tag{1}
$$

Let $-4 \leqslant Z_{1}/Z_{2} \leqslant 0$ , corresponding to values of $\omega^{2}$ lying between $c^{2}/L_{1}C_{1}$ and $c^{2}(4/C_{2}+1/C_{1})/(4L_{2}+L_{1})$ . Then equation (1) has two complex conjugate roots with moduli $|q| = 1$ . This means that the current does not decrease from one mesh to the next, i.e. the electric oscillations are propagated in the circuit without damping. Putting $q = e^{Rt}$ , where $l$ is the length of one mesh and $k$ is the “wave number” of the oscillations propagated in the circuit, we can calculate the velocity of propagation $u$ from the general result $u = d\omega/dk$ .

If, however, $\omega$ is outside the range mentioned, equation (1) has two real roots $q_{1}$ and $q_{2}$ , say; since $q_{1} = 1$ , one root ( $q_{1}$ , say) is less than 1 in absolute magnitude, while $q_{2}$ is greater. It is easy to see that the propagation of undamped oscillations in the circuit is then impossible. To elucidate the reason for this, let us consider a circuit of which is not possible to be found in the circuit. The current is given by the same time and time of some manner. This closure corresponds mathematically to a certain boundary condition, by means of which we can determine the ratio of the coefficients $c_{1}$ and $c_{2}$ in the general solution $i_{k} = c_{1}, q_{1} + c_{2}, q_{2} - (A - w)$ , where $A$ is in the "coordinate" of the end of the circuit. This ratio is of the order of unity. As $A$ is an increase, the second term on the solution rapidly becomes very small compared with the first term, because $|q_{1}| > 1$ . Thus the solution is $i_{k} = c_{1}, q_{1} + c_{2}$ , but $|q_{2}| < 1$ everywhere except for a small part near the end of the circuit, and $|q_{3}| <$ decreases towards the end of the circuit.

It should be emphasized that this damping does not involve dissipative absorption, because there is no resistance in the circuit; it can be imagined as being the result of reflection of the oscillatory impulse from each successive mesh of the circuit.

<!-- Source footnote, PDF p. 230 -->
† The condition for the quasi-steady theory to be applicable to such a periodic circuit is that the dimension of one mesh should be small compared with the “wavelength” c/ω.

---
