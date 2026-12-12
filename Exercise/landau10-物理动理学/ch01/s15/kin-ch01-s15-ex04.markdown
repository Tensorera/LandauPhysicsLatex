## 题面

> [中文第 10 卷 · §15 · 第 4 题 · 原书 PDF 第 70 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex) / [英文第 10 卷 · §15 · 第 4 题 · 原书 PDF 第 72 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex)

物体表面温度为 $T_1$，入射稀薄气体的温度为 $T_2$，两者的温差很小，气体相对表面无宏观流速。设单位面积上从气体传给物体的热流为 $q=\alpha(T_2-T_1)$，求分子与表面发生完全适应时的系数 $\alpha_0$。温度以能量为单位，取 $k_{\mathrm B}=1$。

## 解答

### 解题思路

热流等于分子到达与离开表面时携带的能流之差。穿过表面的分子按法向速率加权，所以应先求每个过面分子平均携带的能量，再乘以入射与逸出共有的粒子通量。

### 求单位面积上的分子通量

设气体的数密度为 $n$，分子质量为 $m$，$u>0$ 为过面速度的法向大小。对温度为 $T$ 的麦克斯韦分布，法向速度的边缘分布为

$$
g_T(u)=\sqrt{\frac{m}{2\pi T}}\exp\!\left(-\frac{mu^2}{2T}\right).
$$

单位面积、单位时间内的入射分子数为

$$
\nu=n\int_0^\infty u\,g_T(u)\,\mathrm du
=n\sqrt{\frac{T}{2\pi m}}
=\frac{P}{\sqrt{2\pi mT}},
\qquad P=nT.
$$

完全适应时，逸出分子在表面参考系中按壁温 $T_1$ 的半空间平衡分布出射。表面无净粒子交换，故逸出分布的归一化由入射通量决定。实际入射通量由气体温度 $T_2$ 决定，线性化时可在共同参考温度 $T\simeq T_1\simeq T_2$ 处取值。

### 求过面分子的平均能量

设温度为 $T$ 时每个分子的平均内部能量为 $\bar\varepsilon_{\rm int}(T)$，内部运动与平动在平衡分布中独立。两个切向平动自由度合计贡献 $T$。法向平动能须按通量平均，结果为

$$
\frac{m}{2}
\frac{\int_0^\infty u^3e^{-mu^2/(2T)}\,\mathrm du}
     {\int_0^\infty u e^{-mu^2/(2T)}\,\mathrm du}
=T.
$$

因此每个过面分子的平均能量为

$$
E_{\rm flux}(T)=\bar\varepsilon_{\rm int}(T)+2T
=\bar\varepsilon(T)+\frac{T}{2},
\qquad
\bar\varepsilon(T)=\bar\varepsilon_{\rm int}(T)+\frac{3T}{2}.
$$

记 $c_v=\mathrm d\bar\varepsilon/\mathrm dT$ 为每个分子的定容热容。入射与逸出能流之差为

$$
q=\nu\left[E_{\rm flux}(T_2)-E_{\rm flux}(T_1)\right]
\simeq \nu\left(c_v+\frac12\right)(T_2-T_1).
$$

所以

$$
\boxed{\alpha_0=\frac{P}{\sqrt{2\pi mT}}\left(c_v+\frac12\right).}
$$

这里使用的是 $\bar\varepsilon$ 对温度的导数。若 $c_v$ 在所考虑的温区为常数，并选取相应的能量零点，才可一并写成 $\bar\varepsilon=c_vT$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The amount of energy contributed per unit time by molecules colliding with unit area of the surface of a body is $f f_{2}v_{2}e d_{1}$ , where $f_{2}$ is the Boltzmann distribution function with the temperature $T_{2}$ of the gas, $\epsilon$ is the energy of a molecule and the $x$ -axis is perpendicular to the surface. The amount of energy carried away by the same molecules is found (in the case of complete accommodation) simply by replacing $T_{3}$ by the temperature $T_{1}$ of the body. The heat flux is

$$
q = \int (f _ {2} - f _ {1}) \epsilon v _ {s} d \Gamma ,
$$

the integration over $v_{s}$ being from 0 to $\infty$ . The energy of the molecule is written as $\epsilon = \epsilon_{m} + \frac{1}{2}mv^{2}$ , where $\epsilon_{m}$ is the internal energy. The value given by calculation for each integral is

$$
\int f \epsilon v _ {x} d \Gamma = \nu (\bar {\epsilon} _ {\mathrm{eff}} + 2 T) = \nu (\bar {\epsilon} + \frac {1}{2} T) = \nu T (c _ {v} + \frac {1}{2}),
$$

where $\bar{\varepsilon} = c,T$ is the mean energy of a molecule and $\nu = P / \sqrt{(2\pi mT)}$ the number of molecules striking unit area of the surface per unit time. The heat $q$ is equal to the difference between the energies of the molecules arriving and leaving in equal numbers, i.e. for the same $\nu$ . The value obtained for the coefficient in $q = \alpha (T_2 - T_1)$ is

$$
\alpha_ {0} = \frac {P}{\sqrt {(2 \pi m T)}} (c _ {4} + \frac {1}{2});
$$

the difference $T_{2}-T_{1}$ is assumed small, and so we put $T_{1}\approx T_{2}=T$ .

---
