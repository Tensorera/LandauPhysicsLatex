## 题面

> [中文第 10 卷 · §15 · 第 7 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex) / [英文第 10 卷 · §15 · 第 7 题 · 原书 PDF 第 73 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex)

一块平板在高度稀薄气体中以速率 $V$ 沿自身平面运动。设气体温度为 $T_2$，分子与平板碰撞时完全适应。求平板没有其他热交换时达到的稳态温度 $T_1$。取 $k_{\mathrm B}=1$。

## 解答

### 解题思路

在平板参考系中，气体的相对速度平行于板面，所以分子撞板的通量保持原值，而每个入射分子平均多带来 $mV^2/2$ 的能量。用平板的稳态能量平衡求温度。

### 平衡入射与逸出能流

设分子质量为 $m$，单面的粒子通量为 $\nu$。入射分子在运动方向上的速度可写成热运动速度与切向漂移速度之和。计算平均动能时，热速度的切向平均值为零，故交叉项为零，过面分子的平均能量增加 $mV^2/2$。根据题 4，静止平衡气体的过面分子平均携带 $\bar\varepsilon(T)+T/2$，其中 $\bar\varepsilon(T)$ 是气体中每个分子的平均能量。

完全适应的逸出分子在板系中以 $T_1$ 出射，通量仍为 $\nu$。令入射能流等于逸出能流，约去 $\nu$，得到

$$
\bar\varepsilon(T_1)+\frac{T_1}{2}
=\bar\varepsilon(T_2)+\frac{T_2}{2}+\frac{mV^2}{2}.
$$

若每个分子的定容热容 $c_v$ 在这个温区可视为常数，则

$$
\boxed{T_1-T_2=\frac{mV^2}{2c_v+1}.}
$$

若 $c_v$ 随温度变化，温度由 $\int_{T_2}^{T_1}[c_v(T)+1/2]\,\mathrm dT=mV^2/2$ 确定。平板在 $V=0$ 时与气体同温，滑动时升温，且温升与运动方向无关。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Proceeding as in Problem 4, we have for the energy contributed $\nu(c_{1}T_{2} + \frac{1}{2} T_{2} + \frac{1}{2} mV^{2})$ , and for that carried away $\nu T_{1}(c_{1} + \frac{1}{2})$ . Equating these gives

$$
T _ {1} - T _ {2} = m V ^ {2} / (2 c _ {\mathrm{r}} + 1).
$$

---
