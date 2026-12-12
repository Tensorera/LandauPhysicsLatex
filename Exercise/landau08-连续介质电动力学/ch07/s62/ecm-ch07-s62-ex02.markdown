## 题面

> [中文第 8 卷 · §62 · 第 2 题 · 原书 PDF 第 286 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s62-problems.tex) / [英文第 8 卷 · §62 · 第 2 题 · 原书 PDF 第 230 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s62-problems.tex)

求由电阻 $R$、电容 $C$ 和自感 $L$ 三条并联支路组成的无源准恒定电路的本征频率。采用高斯单位制，理想电感支路的电压为 $(L/c^2)\,dI_L/dt$。

## 解答

### 解题思路

三条支路的端电压相同，且无外部电流注入。对自由振荡，三条支路的电流必须自行抵消，因此可用总导纳为零确定允许的复频率。

### 本征频率和自由响应

设公共端电压为 $Ue^{-i\omega t}$，各支路的电流正向均取为从同一节点流向另一节点。电阻、电容和电感支路的电流振幅分别为

$$
I_R=\frac{U}{R},\qquad I_C=-i\omega C U,\qquad
I_L=\frac{ic^2}{\omega L}U.
$$

由 $I_R+I_C+I_L=0$，非零端电压要求

$$
\frac{1}{R}-i\omega C+\frac{ic^2}{\omega L}=0.
$$

乘以 $i\omega/C$ 后得到

$$
\omega^2+\frac{i}{RC}\omega-\frac{c^2}{LC}=0,
$$

故

$$
\boxed{\omega_\pm=-\frac{i}{2RC}\pm
\sqrt{\frac{c^2}{LC}-\frac{1}{4R^2C^2}}}.
$$

令 $\omega_0=c/\sqrt{LC}$、$\gamma=1/(2RC)$。当 $\gamma<\omega_0$ 时，振荡角频率为 $\sqrt{\omega_0^2-\gamma^2}$，振幅按 $e^{-\gamma t}$ 衰减。当 $\gamma>\omega_0$ 时，两个 $\omega$ 都在虚轴下半部，对应两个纯衰减过程。临界情形 $\gamma=\omega_0$ 有重根，电压的通解为 $(A+Bt)e^{-\gamma t}$。在 $R\to\infty$ 的极限，电阻支路开路，两根回到 $\pm\omega_0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The impedances of the three branches are $Z_{1} = R, Z_{2} = i / \omega C, Z_{3} = -i\omega L / c^{2}$ , and the currents in them are such that $J_{1} + J_{2} + J_{3} = 0, Z_{1}J_{1} = Z_{2}J_{2} = Z_{3}J_{3}$ . Hence we have $1 / Z_{1} + 1 / Z_{2} + 1 / Z_{3} = 0$ , whence

$$
\omega = - \frac {i}{2 R C} \pm \sqrt {\left[ \frac {c ^ {2}}{L C} - \frac {1}{4 R ^ {2} C ^ {2}} \right]}.
$$

---
