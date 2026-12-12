## 题面

> [中文第 2 卷 · §70 · 第 4 题 · 原书 PDF 第 223 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s70-problems.tex) / [英文第 2 卷 · §70 · 第 4 题 · 原书 PDF 第 199 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s70-problems.tex)

一个电荷从另一个电荷旁边经过。设相对速度足够大，使库仑作用引起的轨道偏离很小，同时相对速度仍远小于光速。求整个经过过程中放出的总辐射能量的角分布。沿用质心系、高斯单位制和非相对论电偶极近似。

## 解答

### 解题思路

小偏转条件允许用直线轨道上的位置计算库仑加速度。将加速度的横向投影平方对时间积分，沿入射方向和沿碰撞参数方向的加速度分量会给出不同的角分布权重。

### 直线轨道上的加速度

记 $\mu=m_1m_2/(m_1+m_2)$、$q=e_1/m_1-e_2/m_2$，并用带符号的 $\alpha=e_1e_2$ 写出势能 $U=\alpha/r$。设 $v$ 为入射相对速率，$\rho>0$ 为碰撞参数。小偏转条件为 $\mu v^2\gg|\alpha|/\rho$，且 $v\ll c$。取 $x$ 轴沿入射速度，$y$ 轴沿碰撞参数矢量，取 $t=0$ 为直线近似下最接近的时刻，则

$$
x\simeq vt,\qquad y\simeq \rho,\qquad r\simeq\sqrt{v^2t^2+\rho^2}.
$$

将这些位置代入库仑力，得到所需阶次的加速度

$$
\ddot x\simeq\frac{\alpha vt}{\mu(v^2t^2+\rho^2)^{3/2}},\qquad
\ddot y\simeq\frac{\alpha\rho}{\mu(v^2t^2+\rho^2)^{3/2}}.
$$

### 按观测方向积分辐射功率

设 $\mathbf n$ 为观测方向，$n_x,n_y$ 为其分量，$\mathrm d\Omega$ 为相应的立体角元。用 $\ddot{\mathbf d}=\mu q\ddot{\mathbf r}$ 写出

$$
\mathrm d\mathcal E_{\mathbf n}
=\frac{\mu^2q^2}{4\pi c^3}\,\mathrm d\Omega
\int_{-\infty}^{\infty}
\left[(1-n_x^2)\ddot x^2+(1-n_y^2)\ddot y^2
-2n_xn_y\ddot x\ddot y\right]\mathrm dt.
$$

两个平方项均为加速度的平方。英文材料中的 $\dot y^2$ 少了一点，它的量纲也与其余各项不一致。交叉项 $\ddot x\ddot y$ 对 $t$ 为奇函数，积分为零。令 $u=vt/\rho$，两个平方项的积分分别为

$$
\begin{aligned}
\int_{-\infty}^{\infty}\ddot x^2\,\mathrm dt
&=\frac{\alpha^2}{\mu^2v\rho^3}
\int_{-\infty}^{\infty}\frac{u^2\,\mathrm du}{(1+u^2)^3}
=\frac{\alpha^2}{\mu^2v\rho^3}\frac{\pi}{8},\\
\int_{-\infty}^{\infty}\ddot y^2\,\mathrm dt
&=\frac{\alpha^2}{\mu^2v\rho^3}
\int_{-\infty}^{\infty}\frac{\mathrm du}{(1+u^2)^3}
=\frac{\alpha^2}{\mu^2v\rho^3}\frac{3\pi}{8}.
\end{aligned}
$$

例如取 $u=\tan\eta$，两个无量纲积分的被积函数分别变为 $\sin^2\eta\cos^2\eta$ 和 $\cos^4\eta$，积分限均为 $-\pi/2$ 至 $\pi/2$。代回即得

$$
\boxed{\mathrm d\mathcal E_{\mathbf n}
=\frac{\alpha^2}{32vc^3\rho^3}
\left(\frac{e_1}{m_1}-\frac{e_2}{m_2}\right)^2
(4-n_x^2-3n_y^2)\,\mathrm d\Omega.}
$$

角因子等于 $(1-n_x^2)+3(1-n_y^2)$，在所有方向上均为非负。相吸与相斥只改变这一近似下加速度的整体符号，辐射能量因而相同。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The angle of deflection is small if the kinetic energy $\mu v^{2}/2$ is large compared to the potential energy, which is of order $a/\varrho (\mu v^{2} \gg a/\varrho)$ . We choose the plane of the motion as the x, y plane, with the origin at the center of inertia and the x axis along the direction of the velocity. In first approximation, the trajectory is the straight line x = vt, $y = \varrho$ . In the next approximation, the equations of motion give

$$
\mu \ddot {x} = \frac {\alpha}{r ^ {2}} \frac {x}{r} \cong \frac {\alpha v t}{r ^ {3}}, \quad \mu \ddot {y} = \frac {\alpha}{r ^ {2}} \frac {y}{r} \cong \frac {\alpha \varrho}{r ^ {3}},
$$

with

$$
r = \sqrt {x ^ {2} + y ^ {2}} \cong \sqrt {\varrho^ {2} + v ^ {2} t ^ {2}}.
$$

Using formula (67.7), we have:

$$
d \mathcal {E} \mathbf {n} = d o \frac {\mu^ {2}}{4 \pi c ^ {3}} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2} \int_ {- \infty} ^ {\infty} [ \ddot {x} ^ {2} + \dot {y} ^ {2} - (\ddot {x} n _ {\mathrm{x}} + \ddot {y} n _ {\mathrm{y}}) ^ {2} ] d t,
$$

where n is the unit vector in the direction of do. Expressing the integrand in terms of t and performing the integration, we get:

$$
d \mathcal {E} _ {\mathbf {n}} = \frac {\alpha^ {2}}{3 2 v c ^ {3} \varrho^ {3}} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2} (4 - n _ {x} ^ {2} - 3 n _ {y} ^ {2}) d o.
$$

[Source: The Classical Theory of Fields, §70, Problem 4, English PDF pp. 199–200.]

---
