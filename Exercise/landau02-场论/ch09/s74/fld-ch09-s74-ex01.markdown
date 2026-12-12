## 题面

> [中文第 2 卷 · §74 · 第 1 题 · 原书 PDF 第 241 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s74-problems.tex) / [英文第 2 卷 · §74 · 第 1 题 · 原书 PDF 第 214 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s74-problems.tex)

质量为 $m$、电荷为 $e$ 的粒子在大小为 $H$ 的均匀恒定磁场中作圆周运动，速度垂直于磁场。计入辐射造成的能量损失，求粒子能量随时间的变化规律，以及辐射的能量损失。采用高斯单位制。

## 解答

### 解题思路

磁场在每一时刻只提供垂直于速度的力。用横向加速度的辐射公式把功率写成总能量的函数，随后由能量平衡分离变量。

### 辐射功率与能量方程

在辐射阻尼缓慢改变轨道的近似下，用瞬时圆周运动计算功率。设 $\mathcal E=\gamma mc^2$，则横向加速度为 $w_\perp=|e|vH/(\gamma mc)$。利纳德公式给出

$$
I=\frac{2e^2}{3c^3}\gamma^4w_\perp^2
=\frac{2e^4H^2}{3m^2c^3}(\gamma^2-1)
=\frac{2e^4H^2}{3m^4c^7}
(\mathcal E^2-m^2c^4).
$$

磁场不做功，故 $-\dot{\mathcal E}=I$。令 $\kappa=2e^4H^2/(3m^3c^5)$、$y=\mathcal E/(mc^2)$，则 $\dot y=-\kappa(y^2-1)$。

### 积分并应用初始条件

若 $\mathcal E(0)=\mathcal E_0>mc^2$，记 $y_0=\mathcal E_0/(mc^2)$，分离变量可得

$$
\frac12\ln\frac{y+1}{y-1}
=\kappa t+\frac12\ln\frac{y_0+1}{y_0-1},
\qquad
\boxed{\displaystyle
\mathcal E(t)=mc^2\coth\!\left(\kappa t+\operatorname{arccoth}y_0\right).}
$$

到时刻 $t$ 的累计辐射能量为 $\Delta\mathcal E_{\mathrm{rad}}(t)=\mathcal E_0-\mathcal E(t)$。能量单调降至 $mc^2$，粒子在 $t\to\infty$ 时趋于静止，累计辐射趋于初始动能 $\mathcal E_0-mc^2$。若初始即静止，则 $\mathcal E(t)=mc^2$，全程没有辐射。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: According to (74.2), we have for the energy loss per unit time:

$$
- \frac {d \mathcal {E}}{d t} = \frac {2 e ^ {4} H ^ {2}}{3 m ^ {4} c ^ {7}} (\mathcal {E} ^ {2} - m ^ {2} c ^ {4})
$$

( $\varepsilon$ is the energy of the particle). From this we find:

$$
\frac {\mathcal {E}}{m c ^ {2}} = \coth \left(\frac {2 e ^ {4} H ^ {2}}{3 m ^ {3} c ^ {5}} t + \text { const }\right)
$$

As t increases, the energy decreases monotonically, approaching the value $\mathcal{E}=mc^{2}$ (for complete stopping of the particle) asymptotically as $t\to\infty$ .

[Source: The Classical Theory of Fields, §74, Problem 1, English PDF p. 214.]

---
