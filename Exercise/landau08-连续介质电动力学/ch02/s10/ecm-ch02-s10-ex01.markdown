## 题面

> [中文第 8 卷 · §10 · 第 1 题 · 原书 PDF 第 80 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s10-problems.tex) / [英文第 8 卷 · §10 · 第 1 题 · 原书 PDF 第 62 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s10-problems.tex)

竖直平板电容器的下端浸入介电液体中，两极板的电势保持不变。求极板间液面相对于外部液面的升高量 $h$。

## 解答

### 解题思路

液面升高会让更多高介电常量的液体进入极板间，从而增大电容，同时增加液体的重力势能。极板电压固定时，必须把电源交换的能量计入，再对液面高度求极小值。

### 固定电压下的平衡

取高斯单位制，设液体密度为 $\rho$、介电常量为 $\varepsilon$，重力加速度为 $g$。采用平板近似，忽略边缘场和毛细作用，外部液面取为高度零。设极板间距为 $d$，极板沿水平方向的宽度为 $w$，电压为 $U$。液面升高 $h$ 后，面积为 $wh$ 的极板区域由真空改为液体填充。上下两部分承受同一电压，相当于并联，因此电容增加

$$
\Delta C(h)=\frac{(\varepsilon-1)wh}{4\pi d}.
$$

固定电压时，计入电源的热力学势含有电项 $\tfrac12 CU^2-Uq=-\tfrac12 CU^2$，其中 $q=CU$ 为极板电荷量。升高部分的液体在高度 $z$ 到 $z+dz$ 之间质量为 $\rho wd\,dz$。所以相对于 $h=0$，总势的变化为

$$
\Delta\widetilde F(h)
=\int_0^h\rho gwd\,z\,dz-\frac12U^2\Delta C(h)
=wd\left[\frac{\rho gh^2}{2}
-\frac{\varepsilon-1}{8\pi}E^2h\right],
\qquad E=\frac{U}{d}.
$$

令 $\partial\Delta\widetilde F/\partial h=0$，得到

$$
\boxed{h=\frac{\varepsilon-1}{8\pi\rho g}E^2.}
$$

二阶导数为 $\rho gwd>0$，所以这是稳定平衡。等式也可写成 $\rho gh=(\varepsilon-1)E^2/(8\pi)$，两边均具有压强量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For given potentials on the capacitor plates, $\mathcal{F}$ must be a minimum. $\mathcal{F}$ includes the energy $\frac{1}{2}\rho gh^2$ of the liquid under gravity. From this condition we easily obtain $h = (\varepsilon - 1)E^2 / 8\pi \rho g$ .

---
