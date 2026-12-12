## 题面

> [中文第 1 卷 · §35 · 第 3 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s35-problems.tex) / [英文第 1 卷 · §35 · 第 3 题 · 原书 PDF 第 140 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s35-problems.tex)

一个对称重陀螺的下端固定，质心位于对称轴上。当陀螺绕自身对称轴的转动动能远大于重力势能的特征量时，求它的运动。这种陀螺称为快陀螺。图 50 示意其运动。

## 解答

### 解题思路

重力通过力矩改变角动量 $\mathbf M$，所以可先暂时固定 $\mathbf M$，求对称轴的快速运动。再把重力矩在一次快速转动中取平均，求 $\mathbf M$ 本身的慢速进动。

### 对称轴的快速运动

设陀螺质量为 $\mu$，固定点到质心的距离为 $l$，$\mathbf n_3$ 是从固定点指向质心的轴向单位矢量。记 $I_1'$ 为绕过固定点且垂直于对称轴的转动惯量，$I_3$ 为绕对称轴的转动惯量。令 $M=|\mathbf M|$，$\alpha$ 为 $\mathbf M$ 与 $\mathbf n_3$ 的夹角。由对称性，

$$
\mathbf M=I_1'\boldsymbol\Omega+(I_3-I_1')\Omega_3\mathbf n_3,
\qquad
M_3=\mathbf M\cdot\mathbf n_3=I_3\Omega_3.
$$

把第一式代入刚体轴的运动方程，得到

$$
\dot{\mathbf n}_3
=\boldsymbol\Omega\times\mathbf n_3
=\frac{\mathbf M}{I_1'}\times\mathbf n_3.
$$

忽略重力矩时，$\mathbf M$ 是固定矢量。上式表明 $\mathbf n_3$ 与 $\mathbf M$ 的夹角 $\alpha$ 保持不变，$\mathbf n_3$ 绕 $\mathbf M$ 描出半顶角为 $\alpha$ 的圆锥。这一快速运动在本题中称为章动，其角速度和周期为

$$
\boldsymbol\Omega_{\mathrm{nut}}=\frac{\mathbf M}{I_1'},
\qquad
T_{\mathrm{nut}}=\frac{2\pi I_1'}{M}.
$$

### 角动量绕竖直方向的慢进动

取 $\mathbf g$ 为竖直向下的重力加速度矢量。关于固定点的角动量满足精确方程

$$
\dot{\mathbf M}=\mu l\,\mathbf n_3\times\mathbf g.
$$

若一个章动周期内 $\mathbf M$ 的相对变化很小，就可在取平均时把 $\mathbf M$ 和 $\alpha$ 当作常量。$\mathbf n_3$ 垂直于 $\mathbf M$ 的分量转一周后平均为零，平行分量为 $\cos\alpha\,\mathbf M/M$。因此

$$
\left\langle\dot{\mathbf M}\right\rangle
=\frac{\mu l\cos\alpha}{M}\,\mathbf M\times\mathbf g
=\overline{\boldsymbol\Omega}_{\mathrm{pr}}\times\mathbf M,
\qquad
\overline{\boldsymbol\Omega}_{\mathrm{pr}}
=-\frac{\mu l\cos\alpha}{M}\mathbf g.
$$

所以 $\mathbf M$ 绕竖直方向慢速进动，同时 $\mathbf n_3$ 绕缓慢移动的 $\mathbf M$ 快速转动。以竖直向上为正轴，慢进动的有号角速度为 $\mu gl\cos\alpha/M$。英文 OCR 中慢进动公式的因子和分式有误。由重力矩除以角动量可得系数 $\mu l/M$，乘上 $g=|\mathbf g|$ 后量纲为时间的倒数。

平均力矩垂直于 $\mathbf M$，所以平均运动中的 $M$ 保持常量。$M_3=M\cos\alpha$ 则是精确的守恒关系，因为对称轴方向的重力矩为零。取质心与固定点同高时的重力势能为零，忽略量级为 $\mu gl$ 的势能项后，守恒能量给出

$$
E\simeq
\frac{M_3^2}{2I_3}+\frac{M^2-M_3^2}{2I_1'}
=\frac{M^2}{2}
\left(\frac{\cos^2\alpha}{I_3}+\frac{\sin^2\alpha}{I_1'}\right).
$$

### 快慢分离的适用条件

重力矩的大小至多为 $\mu gl$，因此一周内角动量的相对变化至多为 $2\pi I_1'\mu gl/M^2$。对给定陀螺取高速自转极限时，这个量趋于零。若比较形状差异很大的陀螺，应直接检查 $I_1'\mu gl/M^2\ll1$。题面的能量比较 $M_3^2/(2I_3)\gg\mu gl$ 在 $I_1'/I_3$ 很大时，单独使用未必足以保证这一条件。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In a first approximation, neglecting gravity, there is a free precession of the axis of the top about the direction of the angular momentum M, corresponding in this case to the nutation of the top; according to (33.5), the angular velocity of this precession is

$$
\Omega_ {\mathrm{nu}} = \mathbf {M} / I _ {1} ^ {\prime}.\tag{1}
$$

In the next approximation, there is a slow precession of the angular momentum M about the vertical (Fig. 50). To determine the rate of this precession, we average the exact equation of motion (34.3) dM/dt = K over the nutation period. The moment of the force of gravity on the top is $K = d\lambda \times g$ , where $n_{3}$ is a unit vector along the axis of the top. It is evident from symmetry that the result of averaging K over the "nutation cone" is to replace $n_{3}$ by its component (M/M) cos $\alpha$ in the direction of M, where $\alpha$ is the angle between M and the axis of the top. Thus we have dM/dt = $(-\mu/M)\mathbf{g} \times \mathbf{M}$ cos $\alpha$ . This shows that the vector M axis of the top.

precesses about the direction of g (i.e. the vertical) with a mean angular velocity

$$
\widetilde {\Omega} _ {\mathrm{pr}} = - (\mu l ^ {\prime} M) \mathbf {g} \cos \alpha\tag{2}
$$

which is small compared with $\Omega_{nu}$ .

Fig. 50 [English PDF p. 141]

In this approximation the quantities M and $\cos\alpha$ in formulae (1) and (2) are constants, although they are not exact integrals of the motion. To the same accuracy they are related to the strictly conserved quantities E and $M_{3}$ by $M_{3}=M\cos\alpha$ ,

$$
E \approx \frac {1}{2} M ^ {2} \left(\frac {\cos^ {2} \alpha}{I _ {3}} + \frac {\sin^ {2} \alpha}{I _ {1} ^ {\prime}}\right).
$$

[Source: Mechanics, §35, Problem 3, English PDF pp. 140–141.]

---
