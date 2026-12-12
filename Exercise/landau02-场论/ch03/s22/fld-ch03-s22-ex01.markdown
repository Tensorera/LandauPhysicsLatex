## 题面

> [中文第 2 卷 · §22 · 第 1 题 · 原书 PDF 第 78 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s22-problems.tex) / [英文第 2 卷 · §22 · 第 1 题 · 原书 PDF 第 69 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s22-problems.tex)

求质量为 $m$、电荷为 $e$ 的粒子在相互平行、均匀且恒定的电场和磁场中的相对论运动。采用高斯单位制。

## 解答

### 解题思路

沿共同场轴，电场使纵向动量随时间线性变化。横向磁力只转动横向动量，先求出粒子的能量随时间的变化，就能积分得到转角及空间轨道。

### 纵向动量和粒子能量

取共同场轴为 $z$ 轴，写成 $\mathbf E=E\hat{\mathbf z}$、$\mathbf H=H\hat{\mathbf z}$，其中 $E,H$ 是带符号的轴向分量。记 $\mathcal E_{\mathrm{kin}}=\sqrt{m^2c^4+c^2\mathbf p^2}$，它包含静能。洛伦兹力给出
$$
\dot p_z=eE,\qquad
\dot p_x=\frac{eH}{c}v_y,\qquad
\dot p_y=-\frac{eH}{c}v_x,\qquad
\mathbf v=\frac{c^2\mathbf p}{\mathcal E_{\mathrm{kin}}}.
$$
因此 $\mathrm d(p_x^2+p_y^2)/\mathrm dt=0$。令横向动量大小为 $p_t$，并记 $\mathcal E_0=\sqrt{m^2c^4+c^2p_t^2}$。当 $eE\ne0$ 时，可把时刻原点取在 $p_z=0$ 处。若给定时刻 $t_i$ 的纵向动量为 $p_{zi}$，只须取该原点为 $t_i-p_{zi}/(eE)$。以下 $t$ 从此原点计量，于是
$$
p_z=eEt,\qquad
\mathcal E_{\mathrm{kin}}=\sqrt{\mathcal E_0^2+(ceEt)^2}.
$$
电场的功率为 $eEv_z$，所以 $\mathrm d\mathcal E_{\mathrm{kin}}=eE\,\mathrm dz$。选取适当的 $z$ 坐标原点就有 $z=\mathcal E_{\mathrm{kin}}/(eE)$。磁场对纵向动量没有直接作用，但 $v_z=c^2p_z/\mathcal E_{\mathrm{kin}}$ 仍取决于横向动量所贡献的能量。

### 横向旋转和参数轨道

令 $w=p_x+\mathrm i p_y$，则横向方程给出
$$
\dot w=-\mathrm i\frac{eHc}{\mathcal E_{\mathrm{kin}}}w.
$$
选取横向坐标轴使 $w(0)=p_t$，定义相位 $\phi(0)=0$，则
$$
w=p_t e^{-\mathrm i\phi},\qquad
\dot\phi=\frac{eHc}{\mathcal E_{\mathrm{kin}}}.
$$
在 $E,H$ 均非零时，对相位方程积分可得
$$
\phi=\frac{H}{E}\operatorname{arsinh}\!\left(\frac{ceEt}{\mathcal E_0}\right),
\qquad
ct=\frac{\mathcal E_0}{eE}\sinh\!\left(\frac{E}{H}\phi\right).
$$
由 $\dot x+\mathrm i\dot y=c^2 w/\mathcal E_{\mathrm{kin}}$ 再除以 $\dot\phi$，得到
$$
\frac{\mathrm d(x+\mathrm i y)}{\mathrm d\phi}
=\frac{cp_t}{eH}e^{-\mathrm i\phi}.
$$
把横向坐标原点取在圆心，积分后完整的参数解为
$$
\boxed{
\begin{aligned}
ct&=\frac{\mathcal E_0}{eE}\sinh\!\left(\frac{E}{H}\phi\right),\\
x&=\frac{cp_t}{eH}\sin\phi,\qquad
y=\frac{cp_t}{eH}\cos\phi,\\
z&=\frac{\mathcal E_0}{eE}\cosh\!\left(\frac{E}{H}\phi\right).
\end{aligned}}
$$

### 轨道的半径、螺距和速度

当 $p_t>0$ 时，横向投影为半径 $cp_t/|eH|$ 的圆。随粒子从 $p_z=0$ 向未来运动，轴向速度的大小上升，转动角速度的大小 $|\dot\phi|=|eH|c/\mathcal E_{\mathrm{kin}}$ 下降，故每转一周的轴向位移大小逐圈增大。中英材料末尾的角速度式均漏了时间导数，右端对应 $\dot\phi$。纵向速度满足
$$
v_z=\frac{c^2eEt}{\sqrt{\mathcal E_0^2+(ceEt)^2}}
\ \longrightarrow\ c\,\operatorname{sgn}(eE)\qquad (t\to+\infty).
$$
若 $p_t=0$，轨道退化为沿场轴的直线。若去掉磁场，横向动量恒定；若去掉电场，纵向动量和粒子能量恒定，横向以恒定角速度旋转，有纵向速度时形成等螺距螺旋。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The magnetic field has no influence on the motion along the common direction of E and H (the z axis), which therefore occurs under the influence of the electric field alone; therefore according to § 20 we find:

$$
z = \frac {\mathcal {E} _ {\mathrm{kin}}}{e E}, \quad \mathcal {E} _ {\mathrm{kin}} = \sqrt {\overline {{\mathcal {E} _ {0} ^ {2}}} + (\overline {{c e E t}}) ^ {2}}.
$$

For the motion in the $xy$ plane we have the equation

$$
\dot {p} _ {x} = \frac {e}{c} H v _ {y}, \quad \dot {p} _ {y} = - \frac {e}{c} H v _ {x},
$$

or

$$
\frac {d}{d t} (p _ {x} + i p _ {y}) = - i \frac {e H}{c} (v _ {x} + i v _ {y}) = - \frac {i e H c}{\mathcal {E} _ {\mathrm{kin}}} (p _ {x} + i p _ {y}).
$$

Consequently

$$
p _ {x} + i p _ {y} = p _ {t} e ^ {- i \phi},
$$

where $p_t$ is the constant value of the projection of the momentum on the $xy$ plane, and the auxiliary quantity $\phi$ is defined by the relation

$$
d \phi = e H c \frac {d t}{\mathcal {E} _ {\mathrm{kin}}},
$$

from which

$$
c t = \frac {\mathcal {E} _ {0}}{e E} \sinh \frac {E}{H} \phi .\tag{1}
$$

Furthermore we have:

$$
p _ {x} + i p _ {y} = p _ {t} e ^ {- i \phi} = \frac {\mathcal {E} _ {\mathrm{kin}}}{c ^ {2}} (\dot {x} + i \dot {y}) = \frac {e H}{c} \frac {d (x + i y)}{d \phi},
$$

so that

$$
x = \frac {c p _ {t}}{e H} \sin \phi , \quad y = \frac {c p _ {t}}{e H} \cos \phi .\tag{2}
$$

Formulas (1), (2) together with the formula

$$
z = \frac {\mathcal {E} _ {0}}{e E} \cosh \frac {E}{H} \phi ,\tag{3}
$$

determine the motion of the particle in parametric form. The trajectory is a helix with radius $cp_{t}/eH$ and monotonically increasing step, along which the particle moves with decreasing angular velocity $\phi = eHc/\mathscr{E}_{kin}$ and with a velocity along the z axis which tends toward the value c.

[Source: The Classical Theory of Fields, §22, Problem 1, English PDF pp. 69–70.]

---
