## 题面

> [中文第 2 卷 · §71 · 第 1 题 · 原书 PDF 第 225 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s71-problems.tex) / [英文第 2 卷 · §71 · 第 1 题 · 原书 PDF 第 201 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s71-problems.tex)

一束带电粒子被与它们完全相同的粒子散射。每个粒子的质量为 $m$、电荷量为 $e$。求总有效辐射 $\varkappa$，即对一次碰撞的总辐射能量按入射面积元 $2\pi\rho\,\mathrm d\rho$ 积分，其中 $\rho$ 为碰撞参数。采用高斯单位制，在质心系内按非相对论库仑轨道计算首个非零的辐射贡献。

## 解答

### 解题思路

相同粒子的电偶极矩在质心系中为零，磁偶极矩又与守恒的轨道角动量成正比，故从电四极矩的三阶导数算起。将功率写成半径和速度分量的函数后，先在固定半径下对碰撞参数积分。

### 首个辐射多极矩

设 $\mathbf r$ 为两粒子的相对位置，分量记为 $x_i$，则两粒子在质心系中的位置为 $\pm\mathbf r/2$，所以 $\mathbf d=0$。轨道磁偶极矩为 $\boldsymbol{\mathfrak m}=e\mathbf M/(2mc)$，其中 $\mathbf M$ 是相对运动的角动量。中心力下 $\mathbf M$ 恒定，因而磁偶极辐射也为零。

按 $D_{ij}=\sum_a e_a(3x_{ai}x_{aj}-|\mathbf r_a|^2\delta_{ij})$ 的定义，电四极矩及其总辐射功率为

$$
D_{ij}=\frac e2(3x_ix_j-r^2\delta_{ij}),\qquad
I=\frac{1}{180c^5}\sum_{i,j}(\dddot D_{ij})^2.
$$

功率中用的是四极矩的三阶时间导数。英文材料将这一导数和下文加速度的时间导数都少印了一点。

### 四极矩的三阶导数

记 $\mathbf u=\mathbf r/r$，取轨道平面内垂直于 $\mathbf u$ 的单位矢量 $\mathbf w$，将相对速度写为 $\mathbf v=v_r\mathbf u+v_\varphi\mathbf w$，其中 $v_r=\dot r$。置 $k=2e^2/m$。由于约化质量为 $m/2$，运动方程及其时间导数为

$$
\mathbf a=\frac{k}{r^2}\mathbf u,\qquad
\dot{\mathbf a}=\frac{k}{r^3}(-2v_r\mathbf u+v_\varphi\mathbf w).
$$

对 $x_ix_j$ 求三阶导数，得到

$$
\begin{aligned}
\frac{\mathrm d^3(x_ix_j)}{\mathrm dt^3}
&=x_i\dot a_j+\dot a_ix_j+3(v_i a_j+a_i v_j)\\
&=\frac{k}{r^2}\left[2v_r u_i u_j+
4v_\varphi(u_iw_j+w_i u_j)\right].
\end{aligned}
$$

取迹得到 $\mathrm d^3(r^2)/\mathrm dt^3=2kv_r/r^2$，所以

$$
\dddot D_{ij}
=\frac{ek}{r^2}\left[v_r(3u_i u_j-\delta_{ij})
+6v_\varphi(u_iw_j+w_i u_j)\right].
$$

在以 $\mathbf u,\mathbf w$ 为前两轴的正交基中，第一组张量的对角元为 $2,-1,-1$，平方和为 $6$。第二组张量只有两个等于 $1$ 的非对角元，平方和为 $2$。两组没有交叉贡献，因此

$$
I=\frac{2e^6}{15m^2c^5r^4}(v_r^2+12v_\varphi^2)
=\frac{2e^6}{15m^2c^5r^4}(v^2+11v_\varphi^2).
$$

### 对碰撞参数和半径积分

设 $v_0$ 为无穷远处的相对速率。由能量守恒和角动量守恒，定义

$$
b=\frac{4e^2}{mv_0^2},\qquad
A(r)=v^2=v_0^2\left(1-\frac b r\right),\qquad
v_\varphi=\frac{\rho v_0}{r},\qquad
|v_r|=\sqrt{A(r)-\frac{\rho^2v_0^2}{r^2}}.
$$

根号中的碰撞参数项含 $v_0^2$，它来自 $v_\varphi^2$，与英文材料中的 $v_0^3$ 有别。入、出两段各贡献一次相同的径向积分。固定 $r$ 时，允许的碰撞参数由 $v_r^2\ge0$ 决定，故 $r\ge b$ 且 $0\le\rho\le r\sqrt{A(r)}/v_0$。于是

$$
\varkappa=\frac{8\pi e^6}{15m^2c^5}
\int_b^\infty\frac{\mathrm dr}{r^4}
\int_0^{r\sqrt A/v_0}
\frac{\rho\,\mathrm d\rho\,(A+11\rho^2v_0^2/r^2)}
{\sqrt{A-\rho^2v_0^2/r^2}}.
$$

令 $u=\rho v_0/r$，内层积分变为

$$
\frac{r^2}{v_0^2}\int_0^{\sqrt A}
\frac{u(A+11u^2)}{\sqrt{A-u^2}}\,\mathrm du
=\frac{r^2}{v_0^2}A^{3/2}\left(1+\frac{22}{3}\right).
$$

这里两项分别用到 $\int_0^{\sqrt A}u\,\mathrm du/\sqrt{A-u^2}=\sqrt A$ 和 $\int_0^{\sqrt A}u^3\,\mathrm du/\sqrt{A-u^2}=2A^{3/2}/3$。剩下的积分为

$$
\int_b^\infty\frac{A(r)^{3/2}}{r^2}\,\mathrm dr
=\frac{v_0^3}{b}\int_0^1 z^{3/2}\,\mathrm dz
=\frac{2v_0^3}{5b},\qquad z=1-\frac b r.
$$

代入 $b=4e^2/(mv_0^2)$，最终得到

$$
\boxed{\varkappa=\frac{4\pi}{9}\frac{e^4v_0^3}{mc^5}.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: In the collision of identical particles, dipole radiation (and also magnetic dipole radiation) does not occur, so that we must calculate the quadrupole radiation. The quadrupole moment tensor of a system of two identical particles (relative to their center of mass) is

$$
D _ {\alpha \beta} = \frac {e}{2} (3 x _ {\alpha} x _ {\beta} - r ^ {2} \delta_ {\alpha \beta}),
$$

where $x_{a}$ are the components of the radius vector r between the particles. After threefold

differentiation of $D_{\alpha\beta}$ , we express the first, second, and third derivatives with respect to time of $x_{\alpha}$ in terms of the relative velocity of the particles $v_{\alpha}$ as:

$$
\dot {x} _ {\alpha} = v _ {\alpha}, \quad \mu \ddot {x} _ {\alpha} = \frac {m}{2} \ddot {x} _ {\alpha} = \frac {e ^ {2} x _ {\alpha}}{r ^ {3}}, \quad \frac {m}{2} \ddot {x} _ {\alpha} = e ^ {2} \frac {v _ {\alpha} r - 3 x _ {\alpha} v _ {r}}{r ^ {4}},
$$

where $v_{r}=v\cdot r/r$ is the radial component of the velocity (the second equality is the equation of motion of the charge, and the third is obtained by differentiating the second). The calculation leads to the following expression for the intensity:

$$
I = \frac {\ddot {D} _ {\alpha \beta} ^ {2}}{1 8 0 c ^ {5}} = \frac {2 e ^ {6}}{1 5 m ^ {2} c ^ {5}} \frac {1}{r ^ {4}} (v ^ {2} + 1 1 v _ {\phi} ^ {2})
$$

$(v^{2} = v_{r}^{2} + v_{\phi}^{2})$ ; $v$ and $v_{\phi}$ are expressible in terms of $r$ by using the equalities

$$
v ^ {2} = v _ {0} ^ {2} - \frac {4 e ^ {2}}{m r}, \qquad v _ {\phi} = \frac {\varrho v _ {0}}{r}.
$$

We replace the time integration by an integration over $r$ in the same way as was done in Problem 3 of § 70, namely, we write

$$
d t = \frac {d r}{v _ {r}} = \frac {d r}{\sqrt {v _ {0} ^ {2} - \frac {\varrho^ {2} v _ {0} ^ {3}}{r ^ {2}} - \frac {4 e ^ {2}}{m r}}}.
$$

In the double integral (over $\varrho$ and $r$ ), we first carry out the integration over $\varrho$ and then over $r$ . The result of the calculation is:

$$
\varkappa = \frac {4 \pi}{9} \frac {e ^ {4} v _ {0} ^ {3}}{m c ^ {5}}.
$$

[Source: The Classical Theory of Fields, §71, Problem 1, English PDF pp. 201–202.]

---
