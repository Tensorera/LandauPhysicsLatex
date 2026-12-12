## 题面

> [中文第 1 卷 · §24 · 第 2 题 · 原书 PDF 第 89 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s24-problems.tex) / [英文第 1 卷 · §24 · 第 2 题 · 原书 PDF 第 100 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s24-problems.tex)

求三角形对称三原子分子 $ABA$ 的小振动频率（图 29）。与上一题一样，假设势能只依赖于两条键的长度 $A$–$B$、$B$–$A$ 和键角 $\angle ABA$。两条平衡键长均为 $l$，平衡键角为 $2\alpha$。

![原书图 29](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0089-1292.jpg>)

## 解答

### 解题思路

关于键角平分线的反射把振动分成一个反对称模和两个对称模。先用质心和转动条件留下这三个自由度，再把键长和键角的变化写成位移投影。反对称频率可直接读出，两个对称频率由一个二阶矩阵决定。

### 消去平移与转动

令 $Y$ 轴沿键角平分线，$X$ 轴在分子平面内并与它垂直。以 $A_1,B_2,A_3$ 给原子编号，令从 $B$ 指向两个 $A$ 的平衡单位矢量分别为 $(s,c)$ 和 $(-s,c)$，其中 $s=\sin\alpha$、$c=\cos\alpha$。记
$$
\mu=2m_A+m_B,\qquad \eta=\frac{\mu}{m_B}.
$$
对非共线构型，垂直于分子平面的三个位移分量可由一次整体平移和绕平面内两轴的整体转动表示，所以三个振动自由度均可在分子平面内描述。平面内的质心约束及绕法线的转动约束为
$$
\begin{aligned}
&m_A(x_1+x_3)+m_Bx_2=0,\qquad
m_A(y_1+y_3)+m_By_2=0,\\
&s(y_1-y_3)-c(x_1+x_3)=0.
\end{aligned}
$$
最后一式来自 $\sum_i m_i(X_i y_i-Y_i x_i)=0$，其中 $(X_i,Y_i)$ 是平衡位置。质心约束已使这条转动条件与所选原点无关，因而可用 $B$ 的平衡位置作原点。

令 $Q_a=x_1+x_3$、$q_1=x_1-x_3$、$q_2=y_1+y_3$。上式给出 $y_1-y_3=Q_a\cot\alpha$、$x_2=-m_AQ_a/m_B$ 和 $y_2=-m_Aq_2/m_B$。将端原子位移写成各自位移和与差的一半，代入动能，得到
$$
K=\frac{m_A}{4}
\left[(\eta-1+s^{-2})\dot Q_a^2+\dot q_1^2+\eta\dot q_2^2\right].
$$

### 键长、键角与谐势能

记两条键的一阶伸长量为 $e_1,e_2$，键角的一阶增量为 $\delta$。伸长量是相对位移沿各自键方向的投影，例如 $e_1=s(x_1-x_2)+c(y_1-y_2)$。键角增量由两条键的垂直位移投影给出，
$$
l\delta=c(x_1-x_3)-s(y_1+y_3-2y_2).
$$
因此，引入 $S=e_1+e_2$、$D=e_1-e_2$ 和 $b=l\delta$ 后，有
$$
S=sq_1+\eta c q_2,\qquad
D=\frac{1+(\eta-1)s^2}{s}Q_a,\qquad
b=cq_1-\eta s q_2.
$$
反射使 $D$ 变号，而 $S,b$ 保持不变。题面允许的谐势能因此可写为
$$
U=\frac{k_1-h}{4}D^2+\frac{k_1+h}{4}S^2+jSb+\frac{k_2}{2}b^2,
$$
其中 $k_1$ 为两键相同的自身刚度，$h$ 为两键之间的混合刚度，$j$ 为对称伸缩与键角变化的混合刚度，$k_2$ 为以 $b$ 表示的弯曲刚度。所附解答取 $h=j=0$。在弯曲的平衡构型中，$S$ 和 $b$ 具有相同的反射对称性，故对称性允许 $j$ 项。

### 反对称振动

$Q_a$ 单独出现在 $D$ 中。由 $D$ 的表达式和动能中 $\dot Q_a^2$ 的系数，得到
$$
\omega_a^2
=\frac{k_1-h}{m_A}\,
\frac{\bigl[1+(\eta-1)s^2\bigr]^2}{s^2(\eta-1+s^{-2})}
=\frac{k_1-h}{m_A}\bigl[1+(\eta-1)s^2\bigr].
$$
这个模满足 $x_1=x_3$、$y_1=-y_3$，见图 29a。取 $h=0$ 就得到
$$
\omega_a^2=\frac{k_1}{m_A}
\left(1+\frac{2m_A}{m_B}\sin^2\alpha\right).
$$

### 两个对称振动

令 $\boldsymbol z=(q_1,\sqrt{\eta}\,q_2)^{\mathsf T}$，使对称部分的动能为 $m_A|\dot{\boldsymbol z}|^2/4$。再令
$$
\boldsymbol v=(s,\sqrt{\eta}\,c)^{\mathsf T},\qquad
\boldsymbol w=(c,-\sqrt{\eta}\,s)^{\mathsf T},
$$
则 $S=\boldsymbol v^{\mathsf T}\boldsymbol z$、$b=\boldsymbol w^{\mathsf T}\boldsymbol z$。运动方程为 $\ddot{\boldsymbol z}+H\boldsymbol z=0$，其中
$$
H=\frac{1}{m_A}
\left[(k_1+h)\boldsymbol v\boldsymbol v^{\mathsf T}
+2j(\boldsymbol v\boldsymbol w^{\mathsf T}+\boldsymbol w\boldsymbol v^{\mathsf T})
+2k_2\boldsymbol w\boldsymbol w^{\mathsf T}\right].
$$
相应振型是 $H$ 的两个本征矢量，均满足 $x_1=-x_3$、$y_1=y_3$，见图 29b、29c。利用 $\det(\boldsymbol v,\boldsymbol w)=-\sqrt{\eta}$，求得矩阵的迹和行列式
$$
\begin{aligned}
P&=\frac{(k_1+h)(s^2+\eta c^2)+2k_2(c^2+\eta s^2)
+4j(1-\eta)sc}{m_A},\\
R&=\frac{\eta}{m_A^2}\bigl[2k_2(k_1+h)-4j^2\bigr].
\end{aligned}
$$
于是两个对称频率的平方为
$$
\omega_{s1,s2}^2=\frac{P\pm\sqrt{P^2-4R}}{2}.
$$
在 $h=j=0$ 的模型中，这等价于
$$
\omega^4-\omega^2
\left[
\frac{k_1}{m_A}\left(1+\frac{2m_A}{m_B}\cos^2\alpha\right)
+\frac{2k_2}{m_A}\left(1+\frac{2m_A}{m_B}\sin^2\alpha\right)
\right]
+\frac{2\mu k_1k_2}{m_Bm_A^2}=0.
$$
在该模型中令 $2\alpha\to\pi$，$s\to1$、$c\to0$，两个对称坐标解耦，三个频率平方趋于 $k_1\mu/(m_Am_B)$、$k_1/m_A$ 和 $2k_2\mu/(m_Am_B)$，对应上一题的三个频率值。严格共线时，绕分子轴的刚体转动不再产生位移，垂直于原分子平面的方向也可发生弯曲，因此线性分子的弯曲频率具有二重简并。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. By (24.1) and (24.2) the $x$ and $y$ components of the displacements $\mathbf{u}$ of the atoms are related by

$$
\begin{array}{c} {m _ {A} (x _ {1} + x _ {3}) + m _ {B} x _ {2} = 0,} \\ {m _ {A} (y _ {1} + y _ {3}) + m _ {B} y _ {2} = 0,} \\ {(y _ {1} - y _ {3}) \sin \alpha - (x _ {1} + x _ {3}) \cos \alpha = 0.} \end{array}
$$

The changes $\xi_{1}$ and $\delta l_{2}$ in the distances $AB$ and $BA$ are obtained by taking the components along these lines of the vectors $\mathbf{u}_{1}-\mathbf{u}_{2}$ and $\mathbf{u}_{3}-\mathbf{u}_{2}$ :

$$
\begin{array}{l} \delta l _ {1} = (x _ {1} - x _ {2}) \sin \alpha + (y _ {1} - y _ {2}) \cos \alpha , \\ \delta l _ {2} = - (x _ {3} - x _ {2}) \sin \alpha + (y _ {3} - y _ {2}) \cos \alpha . \end{array}
$$

The change in the angle $ABA$ is obtained by taking the components of those vectors perpendicular to $AB$ and $BA$ :

$$
\delta = \frac {1}{l} [ (x _ {1} - x _ {2}) \cos \alpha - (y _ {1} - y _ {2}) \sin \alpha ] + \frac {1}{l} [ - (x _ {3} - x _ {2}) \cos \alpha - (y _ {3} - y _ {2}) \sin \alpha ].
$$

The Lagrangian of the molecule is

$$
{\cal L} = \frac {1}{2} m _ {A} (\dot {\bf u} _ {1} ^ {2} + \dot {\bf u} _ {3} ^ {2}) + \frac {1}{2} m _ {B} \dot {\bf u} _ {2} ^ {2} - \frac {1}{2} k _ {1} (\delta l _ {1} ^ {2} + \delta l _ {2} ^ {2}) - \frac {1}{2} k _ {2} l ^ {2} \delta^ {2}.
$$

We use the new co-ordinates $Q_{a} = x_{1} + x_{3}$ , $q_{s1} = x_{1} - x_{3}$ , $q_{s2} = y_{1} + y_{3}$ . The components of the vectors $\mathbf{u}$ are given in terms of these co-ordinates by $x_{1} = \frac{1}{2}(Q_{a} + q_{s1})$ , $x_{3} = \frac{1}{2}(Q_{a} - q_{s1})$ , $x_{2} = -m_{A}Q_{a} / m_{B}$ , $y_{1} = \frac{1}{2}(q_{s2} + Q_{a}\cot \alpha)$ , $y_{3} = \frac{1}{2}(q_{s2} - Q_{a}\cot \alpha)$ , $y_{2} = -m_{A}q_{s2} / m_{B}$ . The Lagrangian becomes

$$
\begin{array}{r l} {L = \frac {1}{4} m _ {A} \Big (\frac {2 m _ {A}}{m _ {B}} + \frac {1}{\sin^ {2} \alpha} \Big) \dot {Q} _ {\alpha} ^ {2} + \frac {1}{4} m _ {A} \dot {q} _ {\alpha 1} ^ {2} + \frac {\mu m _ {A}}{4 q _ {M 1}} \dot {q} _ {\alpha 2} ^ {2} -} & \\ {- \frac {1}{4} k _ {1} Q _ {\alpha} ^ {2} \Big (\frac {2 m _ {A}}{m _ {B}} + \frac {1}{\sin^ {2} \alpha} \Big) \Big (1 + \frac {2 m _ {A}}{m _ {B}} \sin^ {2} \alpha \Big) -} & \\ {- \frac {1}{4} q _ {\alpha 1} z (k _ {1} \sin^ {2} \alpha + 2 k _ {2} \cos^ {2} \alpha) - \frac {1}{4} q _ {\alpha 2} z ^ {\frac {\mu}{2}} \frac {\mu^ {2}}{m _ {B} ^ {2}} (k _ {1} \cos^ {2} \alpha + 2 k _ {2} \sin^ {2} \alpha) +} & \\ {+ q _ {\alpha 3} q _ {\alpha 2} = \frac {\mu}{2 m _ {D}} (2 k _ {2} - k _ {1}) \sin \alpha \cos \alpha .} & \end{array}
$$

Hence we see that the co-ordinate $Q_{a}$ corresponds to a normal vibration antisymmetrical about the $y$ -axis ( $x_{1} = x_{3}, y_{1} = -y_{3}$ ; Fig. 29a) with frequency

$$
\omega_ {a} = \sqrt {\left[ \frac {k _ {1}}{m _ {A}} \left(1 + \frac {2 m _ {A}}{m _ {B}} \sin^ {2} \alpha\right) \right]}.
$$

The co-ordinates $q_{s1}, q_{s2}$ together correspond to two vibrations symmetrical about the y-axis ( $x_1 = -x_3, y_1 = y_3$ ; Fig. 29b, c), whose frequencies $\omega_{s1}, \omega_{s2}$ are given by the roots of the quadratic (in $\omega^2$ ) characteristic equation

$$
\omega^ {4} - \omega^ {2} \left[ \frac {k _ {1}}{m _ {A}} \left(1 + \frac {2 m _ {A}}{m _ {B}} \cos^ {2} \alpha\right) + \frac {2 k _ {2}}{m _ {A}} \left(1 + \frac {2 m _ {A}}{m _ {B}} \sin^ {2} \alpha\right) \right] + \frac {2 \mu k _ {1} k _ {2}}{m _ {A} ^ {2} m _ {B}} = 0.
$$

When $2\alpha = \pi$ , all three frequencies become equal to those derived in Problem 1.

[Source: Mechanics, §24, Problem 2, English PDF pp. 100–101.]

---
