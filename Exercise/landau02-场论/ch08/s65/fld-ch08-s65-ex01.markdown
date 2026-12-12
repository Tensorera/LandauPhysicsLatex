## 题面

> [中文第 2 卷 · §65 · 第 1 题 · 原书 PDF 第 202 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch08-ex-s65-problems.tex) / [英文第 2 卷 · §65 · 第 1 题 · 原书 PDF 第 180 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch08-ex-s65-problems.tex)

在高斯单位制中，求由相互作用的带电粒子组成的孤立体系的惯性中心，保留相对阶 $1/c^2$ 的修正。粒子的自场能按质量重正化处理。

## 解答

### 解题思路

惯性中心是粒子和场的总能量一阶矩除以总能量。静能已经是 $c^2$ 阶，所以只需算出非相对论动能和静电相互作用能的一阶矩。难点在于把场的一阶矩改写成粒子位置上的求和。

### 确定所需的能量阶次

设粒子 $a$ 的质量、电荷和位置分别为 $m_a$、$e_a$ 和 $\boldsymbol r_a$，其包括静能的机械能为 $\mathcal E_a$。记场能密度为 $W$，则

$$
\boldsymbol R=
\frac{\sum_a\mathcal E_a\boldsymbol r_a+\int\boldsymbol r W\,\mathrm{d}^3r}
{\sum_a\mathcal E_a+\int W\,\mathrm{d}^3r}.
$$

分子、分母同除以 $c^2$ 后，所需的修正来自原式中 $c^0$ 阶的能量。粒子机械能取 $\mathcal E_a=m_ac^2+\boldsymbol p_a^2/(2m_a)$ 即可。这里 $\boldsymbol p_a$ 可取正则动量，因为它与 $m_a\boldsymbol v_a$ 的差为 $1/c^2$ 阶，代入惯性中心只会影响更高阶。场能也只需保留由瞬时库仑势 $\varphi$ 给出的静电项 $W_{\rm es}=|\nabla\varphi|^2/(8\pi)$。

### 把静电场能的一阶矩化为粒子求和

为处理点粒子处的奇性，可先用以各 $\boldsymbol r_a$ 为中心的小球对称电荷分布计算，再去掉各自的自场贡献并取点粒子极限。对直角坐标分量 $r_i$，有恒等式

$$
r_i|\nabla\varphi|^2
=\nabla\cdot(r_i\varphi\nabla\varphi)
-\partial_i\left(\frac{\varphi^2}{2}\right)
-r_i\varphi\nabla^2\varphi.
$$

在全空间积分时，前两项化为无穷远球面上的积分。若总电荷为 $Q$，远处有 $\varphi=Q/r+O(r^{-2})$。两项的球面积分中，可能留下有限量的单极项均正比于球面法向分量 $n_i$，其球面积分为零，其余项随球半径增大而消失。于是利用 $\nabla^2\varphi=-4\pi\rho$，得到

$$
\int \boldsymbol r W_{\rm es}\,\mathrm{d}^3r
=\frac12\int\boldsymbol r\,\rho\varphi\,\mathrm{d}^3r.
$$

每个小球的自场能一阶矩等于其自场能乘以球心位置。把这份自场能吸收到粒子质量中后，取点粒子极限，只留下其他粒子产生的势。设 $R_{ab}=|\boldsymbol r_a-\boldsymbol r_b|$，则保留的场能一阶矩为

$$
\frac12\sum_a\boldsymbol r_a e_a\sum_{b\ne a}\frac{e_b}{R_{ab}}
=\sum_{a<b}\frac{e_ae_b}{R_{ab}}\frac{\boldsymbol r_a+\boldsymbol r_b}{2}.
$$

同样，使用 $|\nabla\varphi|^2=\nabla\cdot(\varphi\nabla\varphi)-\varphi\nabla^2\varphi$ 计算无位置权重的积分，可得保留的场能为 $\sum_{a<b}e_ae_b/R_{ab}$。每对电荷的相互作用能只计一次。

### 惯性中心及其显式修正

把上述结果代入能量加权公式，在所求精度下有

$$
\boldsymbol R=
\frac{1}{\mathcal E}\sum_a\boldsymbol r_a
\left(m_ac^2+\frac{\boldsymbol p_a^2}{2m_a}
+\frac{e_a}{2}\sum_{b\ne a}\frac{e_b}{R_{ab}}\right),
$$

其中计算此比值所需的总能量为

$$
\mathcal E=\sum_a m_ac^2+\sum_a\frac{\boldsymbol p_a^2}{2m_a}
+\sum_{a<b}\frac{e_ae_b}{R_{ab}}.
$$

令 $M=\sum_a m_a$，$\boldsymbol R_{\rm m}=\sum_a m_a\boldsymbol r_a/M$。把比值展开到 $1/c^2$ 阶，可直接看出相对于质量中心的位移

$$
\boldsymbol R-\boldsymbol R_{\rm m}
=\frac{1}{Mc^2}
\left[
\sum_a \frac{\boldsymbol p_a^2}{2m_a}(\boldsymbol r_a-\boldsymbol R_{\rm m})
+\sum_{a<b}\frac{e_ae_b}{R_{ab}}
\left(\frac{\boldsymbol r_a+\boldsymbol r_b}{2}-\boldsymbol R_{\rm m}\right)
\right].
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The problem is solved most simply by using the formula

$$
\mathbf {R} = \frac {\sum_ {a} \mathcal {E} _ {a} \mathbf {r} _ {a} + \int W \mathbf {r} d V}{\sum_ {a} \mathcal {E} _ {a} + \int W d V}
$$

[see (14.6)], where $E_{a}$ is the kinetic energy of the particle (including its rest energy), and W is the energy density of the field produced by the particles. Since the $E_{a}$ contain the large quantities $m_{a}c^{2}$ , it is sufficient, in obtaining the next approximation, to consider only those terms in $E_{a}$ and W which do not contain c, i.e. we need consider only the nonrelativistic kinetic energy of the particles and the energy of the electrostatic field. We then have:

$$
\begin{array}{r l} \int W \mathbf {r} d V & = \frac {1}{8 \pi} \int E ^ {2} \mathbf {r} d V \\ & = \frac {1}{8 \pi} \int (\nabla \varphi) ^ {2} \mathbf {r} d V \\ & = \frac {1}{8 \pi} \int \left(d \mathbf {f} \cdot \nabla \frac {\varphi^ {2}}{2}\right) \mathbf {r} - \frac {1}{8 \pi} \int \nabla \frac {\varphi^ {2}}{2} d V - \frac {1}{8 \pi} \int \varphi \Delta \varphi \cdot \mathbf {r} d V; \end{array}
$$

the integral over the infinitely distant surface vanishes; the second integral also is transformed into a surface integral and vanishes, while we substitute $\Delta\varphi = -4\pi\varrho$ in the third integral and obtain:

$$
\int W \mathbf {r} d V = \frac {1}{2} \int \rho \varphi \mathbf {r} d V = \frac {1}{2} \sum_ {a} e _ {a} \varphi_ {a} \mathbf {r} _ {a},
$$

where $\varphi_{a}$ is the potential produced at the point $r_{a}$ by all the charges other than $e_{a}.\dagger$

Finally, we get:

$$
\mathbf {R} = \frac {1}{\mathcal {E}} \sum_ {a} \mathbf {r} _ {a} \left(m _ {a} c ^ {2} + \frac {p _ {a} {} ^ {2}}{2 m _ {a}} + \frac {e _ {a}}{2} \sum_ {b} ^ {\prime} \frac {e _ {b}}{R _ {a b}}\right)
$$

(with a summation over all $b$ except $b = a$ ), where

$$
\mathcal {E} = \sum_ {a} \left(m _ {a} c ^ {2} + \frac {p _ {a} ^ {2}}{2 m _ {a}} + \sum_ {a > b} \frac {e _ {a} e _ {b}}{R _ {a b}}\right)
$$

is the total energy of the system. Thus in this approximation the coordinates of the center of inertia can actually be expressed in terms of quantities referring only to the particles.

Original footnotes

† The elimination of the self-field of the particles corresponds to the mass “renormalization” mentioned in the footnote on p. 90).

[Source: The Classical Theory of Fields, §65, Problem 1, English PDF pp. 180–181.]

---
