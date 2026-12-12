## 题面

> [中文第 2 卷 · §13 · 第 1 题 · 原书 PDF 第 57 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s13-problems.tex) / [英文第 2 卷 · §13 · 第 1 题 · 原书 PDF 第 50 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s13-problems.tex)

在实验室系 $L$ 中，质量为 $m_1$ 的粒子以动量 $\mathbf p_1$ 入射，与起初静止、质量为 $m_2$ 的粒子发生弹性碰撞。图 4 中的三角形 $ABC$ 由入射动量 $\mathbf p_1$ 和碰后动量 $\mathbf p'_1,\mathbf p'_2$ 构成。求这两个碰后动量取遍所有可能值时，点 $C$ 的轨迹。图 4(a) 对应 $m_1>m_2$，图 4(b) 对应 $m_1<m_2$。采用 $c=1$ 的单位制。

![原书图 4](<../../../../ConvertedLatex(CN)/02The Classical Theory of Fields/images/p0057-0868.jpg>)

## 解答

### 解题思路

在质心系中，碰后两粒子动量等大反向，且动量大小由弹性条件固定。把粒子 1 的碰后动量变换到实验室系，考察其纵向和横向分量如何随质心系散射角变化。

### 从质心系得到椭圆

取 $A$ 为动量坐标原点，$x$ 轴沿入射方向。由动量守恒，图 4 的构造可写成 $\overrightarrow{AB}=\mathbf p_1$、$\overrightarrow{AC}=\mathbf p'_1$、$\overrightarrow{CB}=\mathbf p'_2$。设 $p_1=|\mathbf p_1|>0$，入射粒子的总能量为 $\mathcal E_1=\sqrt{m_1^2+p_1^2}$。体系总动量与总能量之比给出质心系相对于实验室系的速度
$$
V=\frac{p_1}{\mathcal E_1+m_2},\qquad
\gamma_V=\frac{1}{\sqrt{1-V^2}}.
$$

靶粒子在 $L$ 系中静止，因此它在质心系中以速度 $-V$ 沿 $x$ 轴运动，动量大小为 $m_2\gamma_V V$。英文材料把这里的靶粒子速度归到 $L$ 系，与靶粒子初始静止的条件冲突。速度大小 $V$ 对应质心系中的靶粒子。质心系总动量为零，弹性碰撞前后两粒子的质量和总能量都相同，因此两粒子共有的动量大小在碰撞前后均为
$$
p_0=m_2\gamma_V V.
$$

设粒子 1 在质心系中的能量为 $\mathcal E_{10}=\sqrt{m_1^2+p_0^2}$，碰后动量与入射方向夹角为 $\chi$。固定图 4 所在的散射平面，用有号角遍历该平面内的方向。将动量变换回 $L$ 系，点 $C$ 的坐标为
$$
x=\gamma_V(V\mathcal E_{10}+p_0\cos\chi),\qquad
y=p_0\sin\chi.
$$
消去 $\chi$ 得
$$
\frac{(x-x_c)^2}{a^2}+\frac{y^2}{b^2}=1,\qquad
x_c=\gamma_V V\mathcal E_{10},\quad a=\gamma_V p_0,\quad b=p_0.
$$
所以图 4 中的平面轨迹是椭圆，长轴沿入射方向。若散射平面的方位也任意变化，则三维动量空间中的轨迹是该椭圆绕长轴旋转所得的椭球面。

记 $s=(\mathcal E_1+m_2)^2-p_1^2=m_1^2+m_2^2+2m_2\mathcal E_1$，则 $\gamma_V=(\mathcal E_1+m_2)/\sqrt{s}$，从而
$$
b=\frac{m_2p_1}{\sqrt{m_1^2+m_2^2+2m_2\mathcal E_1}},\qquad
a=\frac{m_2p_1(\mathcal E_1+m_2)}{m_1^2+m_2^2+2m_2\mathcal E_1}.
$$

### 点 $A$ 相对于椭圆的位置

$\chi=0$ 对应粒子 1 的动量保持入射值，所以椭圆的右端点就是 $B$，其横坐标为 $p_1$。左端点的横坐标为
$$
p_1-2a=p_1\frac{m_1^2-m_2^2}{s}.
$$
点 $A$ 的横坐标为零。因此，$m_1>m_2$ 时 $A$ 在椭圆外，如图 4(a)；$m_1<m_2$ 时 $A$ 在椭圆内，如图 4(b)；两质量相等时 $A$ 恰是椭圆的左端点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The required curve is an ellipse whose semiaxes can be found by using the formulas obtained in problem 1 of § 11. In fact, the construction given there determined the locus of the vectors p in the L-system which are obtained from arbitrarily directed vectors $p_{0}$ with given length $p_{0}$ in the C-system.

Fig. 4. [English PDF p. 50]

[Illustration, English PDF p. 50]

Since the absolute values of the momenta of the colliding particles are identical in the $C$ -system, and do not change in the collision, we are dealing with a similar construction for the vector $\mathbf{p}'_1$ , for which

$$
p _ {0} \equiv p _ {1 0} = p _ {2 0} = \frac {m _ {2} V}{\sqrt {1 - V ^ {2}}}
$$

in the C-system where V is the velocity of particle $m_{2}$ in the L-system, coincides in magnitude with the velocity of the center of inertia, and is equal to $V = p_{1}/(\mathcal{E}_{1} + m_{2})$ (see (11.4)). As a result we find that the minor and major semiaxes of the ellipse are

$$
p _ {0} = \frac {m _ {2} p _ {1}}{\sqrt {m _ {1} ^ {2} + m _ {2} ^ {2} + 2 m _ {2} \mathcal {E} _ {1}}}, \quad \frac {p _ {0}}{\sqrt {1 - V ^ {2}}} = \frac {m _ {2} p _ {1} (\mathcal {E} _ {1} + m _ {2})}{m ^ {2} + m _ {2} ^ {2} + 2 m _ {2} \mathcal {E} _ {1}}
$$

(the first of these is, of course, the same as (13.10)).

For $\theta_{1}=0$ , the vector $\mathbf{p}_{1}^{\prime}$ coincides with $\mathbf{p}_{1}$ , so that the distance $AB$ is equal to $p_{1}$ . Comparing $p_{1}$ with the length of the major axis of the ellipse, it is easily shown that the point $A$ lies outside the ellipse if $m_{1}>m_{2}$ (Fig. 4a), and inside it if $m_{1}<m_{2}$ (Fig. 4b).

[Source: The Classical Theory of Fields, §13, Problem 1, English PDF pp. 50–51.]

---
