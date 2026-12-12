## 题面

> [中文第 6 卷 · §137 · 第 1 题 · 原书 PDF 第 592 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch16-ex-s137-problems.tex) / [英文第 6 卷 · §137 · 第 1 题 · 原书 PDF 第 529 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch16-ex-s137-problems.tex)

一根毛细管内充满氦 II，管两端维持很小的温差 $\Delta T$。求沿毛细管的热流。

## 解答

### 解题思路

稳态下超流分量的化学势在一阶近似中处处相同，因此温差会建立压差。用这个压差求正常分量的泊肃叶流量，再乘以单位体积随正常分量输运的热量。

### 压差、流速和热流

设管半径为 $R$，长度为 $l$，$x$ 轴从热端指向冷端，并记 $\Delta T=T_{\mathrm{热}}-T_{\mathrm{冷}}>0$。用 $\rho$ 表示总质量密度，$s$ 表示单位质量的熵，$\eta$ 表示正常分量的剪切黏度。在线性近似下，超流速度的二次项可略，稳态超流方程给出 $\mathrm d\mu=0$。由

$$
\mathrm d\mu=\frac{\mathrm dp}{\rho}-s\,\mathrm dT
$$

可得热端到冷端的压强降 $\Delta p=\rho s\Delta T$，即式 (138.3) 的小温差形式。

正常分量在管壁上满足无滑移条件。对充分发展的轴对称层流，轴向黏性平衡为

$$
\frac{\eta}{r}\frac{\mathrm d}{\mathrm dr}
\left(r\frac{\mathrm dv_{\mathrm n}}{\mathrm dr}\right)
=-\frac{\Delta p}{l}.
$$

中心速度有限且 $v_{\mathrm n}(R)=0$，因此

$$
v_{\mathrm n}(r)=\frac{\Delta p}{4\eta l}(R^2-r^2),\qquad
\overline v_{\mathrm n}=\frac{2}{R^2}\int_0^R v_{\mathrm n}(r)r\,\mathrm dr
=\frac{R^2\Delta p}{8\eta l}.
$$

采用正常分量携带熵的输运近似，熵流密度为 $\rho s v_{\mathrm n}$。用管内的参考温度 $T$ 乘以截面总熵流，即得从热端流向冷端的热流率

$$
\boxed{
\dot Q=T\rho s\,\overline v_{\mathrm n}\pi R^2
=\frac{T\pi R^4\rho^2s^2}{8\eta l}\,\Delta T
}.
$$

在两端没有净质量输运的稳态，若 $\rho_{\mathrm n}$、$\rho_{\mathrm s}$ 分别为正常分量和超流分量的密度，则截面质量流率为零，故 $\overline v_{\mathrm s}=-(\rho_{\mathrm n}/\rho_{\mathrm s})\overline v_{\mathrm n}$。超流分量向热端回流。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to (138.3), the pressure difference between the two ends of the capillary is $\Delta p = \rho s\Delta T$ . This difference produces in the capillary a normal flow whose velocity averaged over the cross-section is $\bar{v}_s = R^2\Delta p / 8nI$ , where $R$ and $l$ are the radius and length of the capillary, $\eta$ the viscosity for normal flow (cf. (17.10)). The total heat flux is $Tps\bar{u}_s\pi R^2 = T\pi R^2\rho^2 s^2\Delta T / 8nI$ . There is a superfluid flow in the opposite direction, whose velocity is determined by the condition that there be no net mass transfer: $v_s = -e_n\rho_n / \rho_s$ .

---
