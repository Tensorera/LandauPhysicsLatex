## 题面

> [中文第 6 卷 · §69 · 第 2 题 · 原书 PDF 第 318 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s69-problems.tex) / [英文第 6 卷 · §69 · 第 2 题 · 原书 PDF 第 280 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s69-problems.tex)

共振器的小孔接有一根细管，管的横截面积为 $S$，长度为 $l$。求共振器的本征振动频率。

## 解答

### 解题思路

细管内往复运动的气体提供惯性，腔内气体被压缩或膨胀时提供回复力。统一规定细管中速度的正方向，再将管内气柱的运动方程与腔内的质量守恒联立。

### 气柱运动与腔内压强

设共振器容积为 $V$，外界压强为常量 $p_0$，腔内近似均匀的压强为 $p(t)$，平衡气体密度为 $\rho_0$，绝热声速为 $c$。在细管内速度近似均匀、腔内气体的惯性可忽略的近似下，取细管中的速度 $v$ 向腔外为正。管内气柱的质量为 $\rho_0Sl$，腔内超压给出同向的力 $S(p-p_0)$，所以

$$
\rho_0Sl\,\dot v=S(p-p_0).
$$

中文材料中写作 $S(p_0-p)$ 的力对应向腔内为正的坐标。采用这里的正方向时，$v>0$ 表示腔内失去质量。令 $\rho'(t)$ 为腔内气体的密度扰动，线性质量守恒和绝热压强关系给出

$$
V\dot\rho'=-\rho_0Sv,\qquad
\dot p=c^2\dot\rho'=-\frac{c^2\rho_0S}{V}v.
$$

这里速度的一阶时间导数是加速度，腔压的一阶时间导数与密度的一阶时间导数成正比。英文材料中的多处双点和将 $\rho$ 识别为 $p$ 的写法，与这些方程的量纲不符。

### 本征频率与近似条件

将压强方程再对时间求导，用气柱的运动方程消去 $\dot v$。对压强扰动 $p'=p-p_0$ 得

$$
\ddot p'=-\frac{c^2\rho_0S}{V}\dot v
=-\frac{c^2S}{lV}p'.
$$

负号表示气柱向外加速时，腔压会因气体流出而降低。这个简谐振子的本征角频率和普通频率分别为

$$
\boxed{\omega_0=c\sqrt{\frac{S}{lV}},\qquad
f_0=\frac{c}{2\pi}\sqrt{\frac{S}{lV}}.}
$$

若腔体的典型尺寸为 $L$，腔内压强近似均匀要求 $\omega_0 L/c=L\sqrt{S/(lV)}\ll1$。把细管内气体作为整段气柱处理，也要求 $\omega_0 l/c=\sqrt{Sl/V}\ll1$。上式以几何管长 $l$ 计算气柱惯性，忽略了管口附近随气柱一起运动的气体。在线性振动中，气柱的位移振幅还须远小于 $l$；位移达到与 $l$ 可比的尺度时，每半周期进出管口的气体质量便会与管内气柱的质量可比，上述线性运动方程随之失效。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since the tube is narrow, in considering oscillations accompanied by the movement of gas into and out of the resonator we can suppose that only the gas in the tube has an appreciable velocity, while the gas in the vessel is almost at rest. The mass of gas in the tube is $Spl$ , and the force on it is $S(p_0 - p)$ , where $p$ and $p_0$ are the gas pressures inside and outside the resonator respectively. Hence we must have $Spl\ddot{v} = S(p - p_0)$ , where $v$ is the gas velocity in the tube. The time derivative of the pressure is given by $\ddot{p} = c^2\ddot{p}$ , and the decrease per unit time in the gas density in the resonator (- $\dot{p}$ ) can be supposed equal to the mass of gas leaving the resonator per unit time ( $Spv$ ) divided by the volume $V$ of the resonator. Thus we have $\ddot{p} = -c^2 Spv/V$ , whence

$$
\ddot {p} = - c ^ {2} S \rho \dot {v} / V = - c ^ {2} S (p - p _ {0}) / l V.
$$

This equation gives $p - p_{0} = \text{constant} \times \cos \omega_{0} t$ , where the characteristic frequency $\omega_{0} = c \sqrt{(S/lV)}$ . This is small compared with c/L (where L is the linear dimension of the vessel), and the wavelength is therefore large compared with L.

In solving this problem we have supposed that the linear amplitude of the oscillations of gas in the tube is small compared with its length l. If this were not so, the oscillations would be accompanied by the outflow of a considerable fraction of the gas in the tube, and the linear equation of motion used above would be inapplicable.

---
