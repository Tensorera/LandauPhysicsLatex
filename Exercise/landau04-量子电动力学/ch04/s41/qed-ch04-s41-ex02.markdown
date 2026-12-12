## 题面

> [中文第 4 卷 · §41 · 第 2 题 · 原书 PDF 第 174 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s41-problems.tex) / [英文第 4 卷 · §41 · 第 2 题 · 原书 PDF 第 170 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch04-ex-s41-problems.tex)

粒子在均匀磁场中沿平行于磁场的方向运动。求粒子极化方向的变化。

## 解答

### 解题思路

速度沿磁场时，洛伦兹力为零，速度方向固定。自旋进动方程中沿 $\mathbf H$ 的项和沿 $\mathbf v$ 的项此时共线，可以先合并它们的系数。

### 沿磁场方向运动时的进动

取 $\hbar=c=1$。记 $\varepsilon=m/\sqrt{1-v^2}$，$e$ 为带符号的电荷，$\mu'=\mu-e/(2m)$。因为 $\mathbf v(\mathbf v\cdot\mathbf H)=v^2\mathbf H$，纯磁场中的进动方程化为

$$
\frac{\mathrm d\boldsymbol{\zeta}}{\mathrm dt}
=\left(\frac e\varepsilon+2\mu'
-2\mu'\frac{\varepsilon v^2}{\varepsilon+m}\right)
\boldsymbol{\zeta}\times\mathbf H.
$$

用 $\varepsilon^2v^2=\varepsilon^2-m^2$ 化简系数，

$$
\frac e\varepsilon+2\mu'
\left(1-\frac{\varepsilon v^2}{\varepsilon+m}\right)
=\frac{e+2m\mu'}{\varepsilon}
=\frac{2\mu m}{\varepsilon}.
$$

因此极化沿磁场的分量恒定，横向分量绕磁场轴进动。按 $\dot{\boldsymbol{\zeta}}=\boldsymbol{\Omega}_\zeta\times\boldsymbol{\zeta}$ 的约定，角速度为

$$
\boxed{\boldsymbol{\Omega}_\zeta=-\frac{2\mu m}{\varepsilon}\mathbf H.}
$$

速度方向恒定，所以这也是相对于运动方向观察到的进动角速度。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When $\mathbf{v}$ and $\mathbf{H}$ are in the same direction, equation (41.9) reduces to

$$
\frac {d \zeta}{d t} = \frac {2 \mu m}{\varepsilon} \zeta \times \mathbf {H},
$$

so that $\zeta$ precesses about the common direction of v and H with angular velocity $-2\mu mH/\varepsilon$ .

---
