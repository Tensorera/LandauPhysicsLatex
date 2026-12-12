## 题面

> [中文第 2 卷 · §11 · 第 1 题 · 原书 PDF 第 48 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex) / [英文第 2 卷 · §11 · 第 1 题 · 原书 PDF 第 43 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex)

一个以速度 $V$ 运动的母粒子在飞行中衰变为两个粒子。求每个衰变粒子在实验室系（$L$ 系）中的出射角与能量的关系。出射角从母粒子的运动方向量起，母粒子的静止系记为 $C$ 系。本题取 $c=1$。

## 解答

### 解题思路

子粒子在 $C$ 系中的能量由两体运动学固定。把这个能量写成 $L$ 系中的能量和纵向动量，再用能量与动量的关系消去动量大小。反求能量时，可以用动量椭圆与出射射线的交点判断有几个物理解。

### 出射角和能量的关系

设母粒子质量为 $M$，所考察的子粒子质量为 $m$，另一子粒子质量为 $m_{\mathrm b}$。在 $C$ 系中，由母粒子四动量减去该子粒子的四动量并取平方，得到 $m_{\mathrm b}^2=M^2+m^2-2M\mathcal E_0$。因此该子粒子在 $C$ 系中的能量、动量大小和速率为

$$
\mathcal E_0=\frac{M^2+m^2-m_{\mathrm b}^2}{2M},
\qquad
p_0=\sqrt{\mathcal E_0^2-m^2},
\qquad
v_0=\frac{p_0}{\mathcal E_0}.
$$

取 $x$ 轴沿母粒子的运动方向，记 $\gamma=(1-V^2)^{-1/2}$。在 $L$ 系中，子粒子能量为 $\mathcal E$，动量大小为 $p=\sqrt{\mathcal E^2-m^2}$，出射角为 $\theta$。逆洛伦兹变换给出 $\mathcal E_0=\gamma(\mathcal E-Vp\cos\theta)$，于是对 $V>0$ 且 $p>0$，

$$
\boxed{\cos\theta=
\frac{\mathcal E-\mathcal E_0\sqrt{1-V^2}}
{V\sqrt{\mathcal E^2-m^2}}.}
$$

分别把两个子粒子的质量及其 $\mathcal E_0$ 代入，即得各自的关系。若 $V=0$，则 $\mathcal E=\mathcal E_0$，能量与出射方向无关。

### 给定出射角时的能量分支

令 $K=\mathcal E_0\sqrt{1-V^2}$、$b=V\cos\theta$。原方程是 $\mathcal E-K=b\sqrt{\mathcal E^2-m^2}$，平方后得到

$$
(1-b^2)\mathcal E^2-2K\mathcal E+K^2+b^2m^2=0.
$$

解这个二次方程后，必须将根代回平方前的等式，并要求 $p>0$。例如，$\theta=\pi/2$ 时直接有 $\mathcal E=K$。原解中关于正根个数的说法应理解为符合这些限制的能量分支。仅凭根为正，无法判断它是否对应给定出射方向。

为了判定分支数，设 $\theta_0$ 是 $C$ 系中的出射角，在包含出射方向的纵向平面取横坐标 $y$。由

$$
p_x=\gamma(p_0\cos\theta_0+V\mathcal E_0),
\qquad
p_y=p_0\sin\theta_0
$$

消去 $\theta_0$，得到动量端点的轨迹

$$
p_y^2+\left(\frac{p_x}{\gamma}-V\mathcal E_0\right)^2=p_0^2.
$$

当 $p_0>0$ 时，这是半轴为 $\gamma p_0$ 和 $p_0$ 的椭圆。图 3 中，$A$ 是动量原点，$O$ 是椭圆中心，中心沿 $+x$ 方向距原点 $\gamma V\mathcal E_0$。由 $A$ 沿给定 $\theta$ 作射线，每个非零交点给出一个 $p$，从而给出一个 $\mathcal E$。在经典低速极限下，$\gamma\simeq1$，该椭圆趋于圆。

- **$V<v_0$，图 3(a)。** $A$ 在椭圆内。每个出射方向都恰有一个物理解。
- **$V>v_0$，图 3(b)。** 椭圆完全在 $p_x>0$ 一侧。$0\le\theta<\theta_{\max}$ 时射线与椭圆有两个交点，$\theta=\theta_{\max}$ 时相切，角度再大则没有交点。
- **$V=v_0>0$。** 椭圆经过 $A$，对应有一个发射构型使该子粒子在 $L$ 系中静止。对非零动量，只有 $0\le\theta<\pi/2$，每个这样的方向恰有一个物理解。

当 $V>v_0$ 时必有 $m>0$。在前向的切线方向，令二次方程的判别式为零。由 $\Delta/4=b^2[K^2-(1-b^2)m^2]$ 得

$$
m^2V^2\sin^2\theta_{\max}=p_0^2(1-V^2),
\qquad
\boxed{\sin\theta_{\max}=\frac{p_0\sqrt{1-V^2}}{mV}.}
$$

若恰在阈值且 $p_0=0$，椭圆缩为一点。此时有质量的子粒子随母粒子一起运动，$V>0$ 时只沿正前方出射。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Let $E_{0}$ be the energy of one of the decay particles in the C-system [i.e. $E_{10}$ or $E_{20}$ in (11.3)], E the energy of this same particle in the L-system, and $\theta$ its angle of emergence in the L-system (with respect to the direction of V). By using the transformation formulas we find:

$$
\mathcal {E} _ {0} = \frac {\mathcal {E} - V p \cos \theta}{\sqrt {1 - V ^ {2}}},
$$

so that

$$
\cos \theta = \frac {\mathcal {E} - \mathcal {E} _ {0} \sqrt {1 - V ^ {2}}}{V \sqrt {\mathcal {E} ^ {2} - m ^ {2}}}.\tag{1}
$$

For the determination of $\mathcal{E}$ from $\cos \theta$ we then get the quadratic equation

$$
\mathcal {E} ^ {2} (1 - V ^ {2} \cos^ {2} \theta) - 2 \mathcal {E} \mathcal {E} _ {0} \sqrt {1 - V ^ {2}} + \mathcal {E} _ {0} ^ {2} (1 - V ^ {2}) + V ^ {2} m ^ {2} \cos^ {2} \theta = 0,\tag{2}
$$

which has one positive root (if the velocity $v_{0}$ of the decay particle in the C-system satisfies $v_{0} > V$ ) or two positive roots (if $v_{0} < V$ ).

The source of this ambiguity is clear from the following graphical construction. According to (9.15), the momentum components in the L-system are expressed in terms of quantities referring to

the $C$ -system by the formulas

$$
p _ {x} = \frac {p _ {0} \cos \theta_ {0} + \mathcal {E} _ {0} V}{\sqrt {1 - V ^ {2}}}, \quad p _ {y} = p _ {0} \sin \theta_ {0}.
$$

Eliminating $\theta_0$ , we get

$$
p _ {y} ^ {2} + (p _ {x} \sqrt {1 - V ^ {2}} - \mathcal {E} _ {0} V) ^ {2} = p _ {0} ^ {2}.
$$

Fig. 3. [English PDF p. 44]

With respect to the variables $p_x, p_y$ , this is the equation of an ellipse with semiaxes $p_0 / \sqrt{1 - V^2}$ , $p_0$ , whose center (the point $O$ in Fig. 3) has been shifted a distance $\mathcal{E}_0 V / \sqrt{1 - V^2}$ from the point $\mathbf{p} = 0$ (point $A$ in Fig. 3).†

If $V > p_{0}/E_{0} = v_{0}$ , the point A lies outside the ellipse (Fig. 3b), so that for a fixed angle $\theta$ the vector p (and consequently the energy E) can have two different values. It is also clear from the construction that in this case the angle $\theta$ cannot exceed a definite value $\theta_{max}$ (corresponding to the position of the vector p in which it is tangent to the ellipse). The value of $\theta_{max}$ is most easily determined analytically from the condition that the discriminant of the quadratic equation (2) go to zero:

$$
\sin \theta_ {\mathrm{max}} = \frac {p _ {0} \sqrt {1 - V ^ {2}}}{m V}.
$$

[Source: The Classical Theory of Fields, §11, Problem 1, English PDF pp. 43–44.]

---
