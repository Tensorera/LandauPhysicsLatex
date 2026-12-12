## 题面

> [中文第 10 卷 · §10 · 第 1 题 · 原书 PDF 第 44 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s10-problems.tex) / [英文第 10 卷 · §10 · 第 1 题 · 原书 PDF 第 43 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s10-problems.tex)

求稀薄单原子气体的热导率，在展开式（10.7）中只保留首项。

## 解答

### 解题思路

首项近似把热导率的计算化为一个碰撞积分。用质心速度和相对速度表示碰撞前后的热流基函数，动量守恒与能量守恒会消去其中大部分项。

### 首项投影与热导率

取 $k_{\mathrm B}=1$。设原子质量为 $m$，数密度为 $n$，并记 $\beta=m/(2T)$。在气体的局部静止系中，用速度分布
$$
f_{\mathrm M}(\mathbf v)=n\varphi(\mathbf v),
\qquad
\varphi(\mathbf v)=\left(\frac{\beta}{\pi}\right)^{3/2}e^{-\beta v^2}.
$$
令 $\boldsymbol\psi(\mathbf v)=\mathbf v(\beta v^2-5/2)$。它与首个非平凡的索宁基函数 $\mathbf v S_{3/2}^{1}(\beta v^2)$ 至多相差一个整体符号，这个符号在碰撞积分的平方中消失。热传导的流项为 $f_{\mathrm M}\boldsymbol\psi\cdot\nabla T/T$。其中 $5/2$ 可由局部平衡分布的梯度看出。用 $P=nT$ 改写其空间梯度，
$$
\mathbf v\cdot\nabla f_{\mathrm M}
=f_{\mathrm M}\mathbf v\cdot
\left[\frac{\nabla P}{P}
+\left(\beta v^2-\frac52\right)\frac{\nabla T}{T}\right].
$$
局部流速的欧拉加速度项消去 $\nabla P$ 项。

首项近似取 $\delta f=-C f_{\mathrm M}\boldsymbol\psi\cdot\nabla T$。设 $g=|\mathbf v-\mathbf v_1|$ 为碰撞前的相对速率，$\Delta$ 表示碰撞后一对粒子的量之和减去碰撞前的和。定义
$$
\mathcal I_q=\int
\varphi(\mathbf v)\varphi(\mathbf v_1)\,
g\,|\Delta\boldsymbol\psi|^2\,d^3v\,d^3v_1\,d\sigma,
$$
其中 $d\sigma$ 是弹性散射的微分截面。把线性化碰撞方程投影到 $\boldsymbol\psi$ 上，利用两粒子交换及碰撞前后的对称性，碰撞项化为平方增量并带有因子 $1/4$。再由各向同性对矢量分量取平均，得到
$$
\frac{n}{3T}\langle|\boldsymbol\psi|^2\rangle
=\frac{Cn^2}{12}\mathcal I_q.
$$
这里 $\langle\cdot\rangle$ 表示对 $\varphi$ 的平均。由高斯矩得 $\langle|\boldsymbol\psi|^2\rangle=15/(4\beta)$，因此 $C=15/(n\beta T\mathcal I_q)$。

$\boldsymbol\psi$ 与动量基函数正交，即 $\langle v_i\psi_j\rangle=0$。因此在计算热流 $\mathbf q=\int (mv^2/2)\mathbf v\,\delta f\,d^3v$ 时，可用 $T\boldsymbol\psi$ 替换积分中的 $(mv^2/2)\mathbf v$。由 $\mathbf q=-\kappa\nabla T$ 得
$$
\kappa=\frac{nCT}{3}\langle|\boldsymbol\psi|^2\rangle
=\frac{75}{4\beta^2\mathcal I_q}.
$$
按题中展开式的归一化，$a_{11}=\beta^2\mathcal I_q/4$，故首项系数和热导率为
$$
A_1=\frac{nTC}{\beta}=\frac{15}{4a_{11}},
\qquad
\boxed{\kappa=\frac{75}{16a_{11}}}.
$$

### 碰撞积分的约化

设 $\mathbf V=(\mathbf v+\mathbf v_1)/2$ 为两原子的质心速度，$\mathbf g=\mathbf v-\mathbf v_1$ 为相对速度，撇号表示碰撞后。碰撞中 $\mathbf V'=\mathbf V$，$|\mathbf g'|=g$，且
$$
\mathbf v=\mathbf V+\frac{\mathbf g}{2},
\qquad
\mathbf v_1=\mathbf V-\frac{\mathbf g}{2},
\qquad
v^2+v_1^2=2V^2+\frac{g^2}{2},
\qquad
d^3v\,d^3v_1=d^3V\,d^3g.
$$
将速度代入基函数中唯一对碰撞增量有贡献的三次项，
$$
v^2\mathbf v+v_1^2\mathbf v_1
=2\left(V^2+\frac{g^2}{4}\right)\mathbf V
+(\mathbf V\cdot\mathbf g)\mathbf g.
$$
因此
$$
\Delta\boldsymbol\psi
=\beta\big[(\mathbf V\cdot\mathbf g')\mathbf g'
-(\mathbf V\cdot\mathbf g)\mathbf g\big].
$$
设 $\theta$ 是 $\mathbf g$ 与 $\mathbf g'$ 之间的散射角。由 $\langle V_iV_j\rangle_{\text{方向}}=V^2\delta_{ij}/3$，
$$
\left\langle|\Delta\boldsymbol\psi|^2\right\rangle_{\text{方向}}
=\frac{2\beta^2V^2}{3}
\left[g^4-(\mathbf g\cdot\mathbf g')^2\right]
=\frac{2\beta^2}{3}V^2g^4\sin^2\theta.
$$

两原子的麦克斯韦权重在 $\mathbf V$、$\mathbf g$ 下分解为两个归一化的高斯权重，质心速度部分有 $\langle V^2\rangle=3/(4\beta)$。相对速率的概率元为 $4\pi(\beta/2\pi)^{3/2}e^{-\beta g^2/2}g^2\,dg$。于是
$$
\boxed{
a_{11}=\frac{\beta^4}{4}\left(\frac{\beta}{2\pi}\right)^{1/2}
\int_0^\infty dg\,e^{-\beta g^2/2}g^7
\int_0^\pi d\theta\,\sin^2\theta\,
\frac{d\sigma(g,\theta)}{d\theta}
}.
$$
这里 $d\sigma/d\theta$ 已对散射方位角积分。径向幂次 $g^7$ 来自相对速度体积元的 $g^2$、碰撞率的 $g$ 和基函数平方增量的 $g^4$。$a_{11}$ 的量纲为面积除以速度，故 $\kappa$ 在 $k_{\mathrm B}=1$ 的单位制中具有速度除以面积的量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. With one term of the expansion, equations (10.9) reduce to $A_{1} = 15 / 4a_{11}$ . To calculate the integral (10.10) with $l = s = 1$ , we express $v, v_{1}, v', v_{i}$ in terms of the velocity of the centre of mass and the relative velocities of the two atoms:

$$
\begin{array}{c} \mathbf {V} = \frac {1}{2} (\mathbf {v} + \mathbf {v} _ {1}) = \frac {1}{2} (\mathbf {v} ^ {\prime} + \mathbf {v} _ {1} ^ {\prime}), \\ \mathbf {v} _ {\text {rel}} = \mathbf {v} - \mathbf {v} _ {1}, \quad \mathbf {v} _ {\text {rel}} ^ {\prime} = \mathbf {v} ^ {\prime} - \mathbf {v} _ {1} ^ {\prime}, \\ v ^ {2} + v _ {1} ^ {2} = 2 V ^ {2} + \frac {1}{2} v _ {\text {rel}} ^ {2}, \\ d ^ {3} p d ^ {3} p _ {1} = m ^ {6} d ^ {3} V d ^ {3} v _ {\text {rel}}. \end{array}
$$

<!-- Source PDF p. 44 -->

A simple calculation gives

$$
\Delta (\mathbf {v} S _ {2} ^ {1}) = \Delta (\beta v ^ {2} \mathbf {v}) = \beta [ (\mathbf {V}, \mathbf {v} _ {\mathrm{rel}} ^ {\prime}) \mathbf {v} _ {\mathrm{rel}} ^ {\prime} - (\mathbf {V}, \mathbf {v} _ {\mathrm{rel}}) \mathbf {v} _ {\mathrm{rel}} ],
$$

Squaring and averaging over the directions of V, we obtain

$$
\beta^ {2} [ v _ {\text {rel}} ^ {4} - (\mathbf {v} _ {\text {rel}}, \mathbf {v} _ {\text {rel}} ^ {\prime}) ^ {2} ] V ^ {2} = \{\beta^ {2} v _ {\text {rel}} ^ {4} V ^ {2} \sin^ {2} \theta .
$$

Integration over $4\pi V^{2}$ dV and over the directions of $v_{rd}$ (the latter reducing to a multiplication by $4\pi$ ) gives finally

$$
a _ {1 1} = \frac {1}{4} \beta^ {*} (\beta / 2 \pi) ^ {1 / 2} \int_ {0} ^ {\pi} \int_ {0} ^ {\pi} \exp (- \frac {1}{2} \beta v _ {r e l} ^ {2}) v _ {r e l} ^ {2} \sin^ {2} \theta \frac {d \sigma}{d \theta} d \tau_ {r e l} d \theta ;\tag{1}
$$

the thermal conductivity is

$$
\kappa = 7 5 / 1 6 a _ {1 1}.\tag{2}
$$

---
