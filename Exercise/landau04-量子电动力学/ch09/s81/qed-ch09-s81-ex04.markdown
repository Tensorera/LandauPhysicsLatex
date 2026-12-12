## 题面

> [中文第 4 卷 · §81 · 第 4 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex) / [英文第 4 卷 · §81 · 第 4 题 · 原书 PDF 第 341 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex)

在极端相对论极限下，求两个处于确定螺旋性态的电子散射时，入射自旋平行与反平行的微分截面之比。自旋方向在质心系中比较，末态螺旋性求和。

## 解答

### 解题思路

忽略电子质量后，电磁顶点沿每条电子线保持螺旋性。先判断直接图和交换图能否产生同一个末态螺旋性组合，再计算能干涉的振幅之和，并把螺旋性关系换成质心系中的自旋方向关系。

### 固定入射螺旋性的振幅

以 $1,2$ 标记入射电子，$3,4$ 标记出射电子，四动量为 $p_i$。取 $m=0$，定义

$$
s=(p_1+p_2)^2,\qquad
t=(p_1-p_3)^2,\qquad u=(p_1-p_4)^2,\qquad
s+t+u=0.
$$

记 $h_i=2\lambda_i=\pm1$。树级振幅提去共同电荷因子后为

$$
\mathcal M\ \propto\ \frac{J_{31}\cdot J_{42}}{t}
-\frac{J_{41}\cdot J_{32}}{u},
\qquad J_{ij}^{\mu}=\bar u(p_i)\gamma^\mu u(p_j).
$$

用无质量二分量旋量可直接算出电流收缩。记 $\langle ij\rangle$ 和 $[ij]$ 为两类手征旋量的反对称内积，对物理区的实未来向动量，二者的模平方均为 $2p_i\cdot p_j$。若两条线均为左手，二分量矩阵收缩给出

$$
J_{31}\cdot J_{42}=2[34]\langle12\rangle,\qquad
J_{41}\cdot J_{32}=2[43]\langle12\rangle
=-2[34]\langle12\rangle.
$$

两条线均为右手时，交换同样使分子变号。因为 $2p_1\cdot p_2=2p_3\cdot p_4=s$，分子模平方为 $4s^2$。两图产生同一个末态螺旋性组合，电流收缩的交换负号与费米负号相乘，因此提去公共因子 $4$ 后，平方振幅权重为

$$
W_{\rm 同}=s^2\left(\frac1t+\frac1u\right)^2.
$$

若入射螺旋性相反，直接图给出 $(h_3,h_4)=(h_1,h_2)$，交换图给出 $(h_3,h_4)=(h_2,h_1)$。例如，第一条线为左手、第二条线为右手时，直接图的收缩为 $2[32]\langle41\rangle$，模平方为 $4u^2$，因为 $2p_3\cdot p_2=2p_4\cdot p_1=-u$。交换 $3,4$ 后，模平方为 $4t^2$。两个末态正交，所以

$$
W_{\rm 反}=\frac{u^2}{t^2}+\frac{t^2}{u^2}.
$$

若改用四分量迹法，材料中两个 $\gamma^5$ 迹的乘积写成系数 $2$，对应于用 $\operatorname{Tr}/4$ 作归一化迹。用 $\operatorname{Tr}I_4=4$ 的普通迹时，两个迹各多一个因子 $4$，乘积的系数为 $32$。

### 自旋方向与角分布之比

质心系中两入射动量反向，所以相同螺旋性对应自旋反平行，相反螺旋性对应自旋平行。通量、相空间和全同粒子的计数因子在比值中约去。利用 $t+u=-s$，

$$
\frac{\mathrm d\sigma_{\uparrow\uparrow}}
{\mathrm d\sigma_{\uparrow\downarrow}}
=\frac{W_{\rm 反}}{W_{\rm 同}}
=\frac{t^4+u^4}{s^4}.
$$

设 $\theta$ 是 $p_1$ 与 $p_3$ 的三动量夹角，代入 $t=-s(1-\cos\theta)/2$ 和 $u=-s(1+\cos\theta)/2$，得

$$
\boxed{
\frac{\mathrm d\sigma_{\uparrow\uparrow}}
{\mathrm d\sigma_{\uparrow\downarrow}}
=\frac{1+6\cos^2\theta+\cos^4\theta}{8}.
}
$$

比值随 $\cos^2\theta$ 单调增大，在 $\theta=\pi/2$ 时取最小值 $1/8$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In (81.4) we must put, according to (29.22),

$$
\begin{array}{l l} \rho_ {1} = \frac {1}{2} (\gamma p _ {1}) (1 - 2 \lambda_ {1} \gamma^ {5}), & \rho_ {2} = \frac {1}{2} (\gamma p _ {2}) (1 - 2 \lambda_ {2} \gamma^ {5}), \\ \rho_ {1} ^ {\prime} = \frac {1}{2} \gamma p _ {1} ^ {\prime}, & \rho_ {2} ^ {\prime} = \frac {1}{2} \gamma p _ {2} ^ {\prime}, \end{array}
$$

where $\lambda_1, \lambda_2 = \pm \frac{1}{2}$ . The traces are calculated by the formulae given in §22; in particular,

$$
\begin{array}{r l} \operatorname{tr} (\gamma^ {5} (\gamma a) \gamma^ {\mu} (\gamma b) \gamma^ {\nu}) \operatorname{tr} (\gamma^ {5} (\gamma c) \gamma_ {\mu} (\gamma d) \gamma_ {\nu}) & = i ^ {2} (e ^ {\rho \mu \lambda \nu} a _ {\rho} b _ {\lambda}) (e _ {\sigma \mu \tau \nu} c ^ {\sigma} d ^ {\tau}) \\ & = 2 (\delta_ {\sigma} ^ {\rho} \delta_ {\tau} ^ {\lambda} - \delta_ {\tau} ^ {\rho} \delta_ {\sigma} ^ {\lambda}) a _ {\rho} b _ {\lambda} c ^ {\sigma} d ^ {\tau} \\ & = 2 (a c) (b d) - 2 (a d) (b c). \end{array}
$$

The result is

$$
\frac {d \sigma}{d t} \propto \left(\frac {s ^ {2} + u ^ {2}}{t ^ {2}} + \frac {s ^ {2} + t ^ {2}}{u ^ {2}} + \frac {2 s ^ {2}}{t u}\right) + 4 \lambda_ {1} \lambda_ {2} \left(\frac {s ^ {2} - u ^ {2}}{t ^ {2}} + \frac {s ^ {2} - t ^ {2}}{u ^ {2}} + \frac {2 s ^ {2}}{t u}\right).
$$

Since the momenta of the colliding electrons (in the centre-of-mass system) are opposite, antiparallel spins correspond to like helicities $(\lambda_{1}=\lambda_{2})$ , and parallel spins to unlike helicities $(\lambda_{1}=-\lambda_{2})$ . Substituting s, t, u from (81.8) (with $p^{2}\approx\varepsilon^{2}$ ), we find the required ratio:

$$
d \sigma \uparrow \uparrow / d \sigma \uparrow \downarrow = \frac {1}{8} (1 + 6 \cos^ {2} \theta + \cos^ {4} \theta).\tag{1}
$$

This has its least value, $\frac{1}{8}$ , when $\theta = \frac{1}{2}\pi$ .

---
