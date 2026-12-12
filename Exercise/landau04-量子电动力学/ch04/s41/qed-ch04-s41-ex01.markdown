## 题面

> [中文第 4 卷 · §41 · 第 1 题 · 原书 PDF 第 174 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s41-problems.tex) / [英文第 4 卷 · §41 · 第 1 题 · 原书 PDF 第 170 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s41-problems.tex)

粒子在垂直于均匀磁场 $\mathbf H$ 的平面内运动，即 $\mathbf v\perp\mathbf H$。求粒子极化方向的变化。

## 解答

### 解题思路

极化矢量和速度都绕磁场方向转动。分别用自旋进动方程和洛伦兹力方程求出这两个转速，再相减，就能得到极化相对运动方向的转动。

### 极化与速度的进动

取 $\hbar=c=1$。记 $e$ 为带符号的粒子电荷，$m$ 为质量，$\mu$ 为总磁矩系数，$\mu'=\mu-e/(2m)$ 为反常磁矩系数。极化矢量 $\boldsymbol{\zeta}$ 用粒子的瞬时静止系自旋来定义，以实验室时间 $t$ 描述它的演化。记 $\varepsilon=m/\sqrt{1-v^2}$，并规定角速度 $\boldsymbol{\Omega}$ 满足 $\dot{\boldsymbol{\zeta}}=\boldsymbol{\Omega}\times\boldsymbol{\zeta}$。

纯磁场中的自旋进动方程为

$$
\dot{\boldsymbol{\zeta}}=\boldsymbol{\zeta}\times
\left[
\left(\frac e\varepsilon+2\mu'\right)\mathbf H
-2\mu'\frac{\varepsilon}{\varepsilon+m}\,
\mathbf v(\mathbf v\cdot\mathbf H)
\right].
$$

因为 $\mathbf v\cdot\mathbf H=0$，极化矢量绕磁场轴以角速度

$$
\boxed{\boldsymbol{\Omega}_\zeta
=-\left(\frac e\varepsilon+2\mu'\right)\mathbf H}
$$

进动。它沿磁场的分量恒定，垂直于磁场的投影以同一角速度转动。

磁场不做功，故 $\varepsilon$ 恒定。由 $\mathbf p=\varepsilon\mathbf v$ 和洛伦兹力可得

$$
\varepsilon\dot{\mathbf v}
=e\,\mathbf v\times\mathbf H
=\left(-e\mathbf H\right)\times\mathbf v,
\qquad
\boldsymbol{\Omega}_v=-\frac e\varepsilon\mathbf H.
$$

因此，在随速度方向转动的坐标系中，极化在轨道平面内的投影以角速度

$$
\boxed{\boldsymbol{\Omega}_{\mathrm{rel}}=-2\mu'\mathbf H}
$$

转动。若 $\mu'=0$，该投影与速度之间的夹角保持恒定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The right-hand side of equation (41.9) is reduced to its first term, and the vector $\zeta$ therefore precesses about the direction of $\mathbf{H}$ (the $z$ -axis) with angular velocity

$$
- \frac {2 \mu m + 2 \mu^ {\prime} (\varepsilon - m)}{\varepsilon} \mathbf {H} = - \left(\frac {e}{\varepsilon} + 2 \mu^ {\prime}\right) \mathbf {H}.
$$

The projection of $\zeta$ on the xy-plane (denoted by $\zeta_{1}$ ) rotates in that plane with the same angular velocity. The vector $\mathbf{v}$ rotates in that plane with angular velocity $-e\mathbf{H}/\varepsilon$ , as can be seen from the equation of motion $\dot{\mathbf{p}} = \varepsilon\dot{\mathbf{v}} = e\mathbf{v} \times \mathbf{H}$ . Hence $\zeta_{1}$ rotates with angular velocity $-2\mu'\mathbf{H}$ relative to the direction of $\mathbf{v}$ .

---
