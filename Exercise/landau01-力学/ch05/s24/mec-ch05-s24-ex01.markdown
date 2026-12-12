## 题面

> [中文第 1 卷 · §24 · 第 1 题 · 原书 PDF 第 88 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s24-problems.tex) / [英文第 1 卷 · §24 · 第 1 题 · 原书 PDF 第 99 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s24-problems.tex)

求线性对称三原子分子 $ABA$ 的小振动频率（图 28）。假设分子势能只依赖于两条键的长度 $A$–$B$、$B$–$A$ 和键角 $\angle ABA$。

## 解答

### 解题思路

先用质心固定和无整体转动的条件去掉刚体运动。沿分子轴的两种伸缩可按交换两个端原子的对称性分离，每个横向平面内则只剩一个改变键角的弯曲坐标。

### 两种纵向伸缩

从左到右给三个原子编号 $1,2,3$，质量分别为 $m_A,m_B,m_A$，平衡键长均为 $l$。记总质量为 $\mu=2m_A+m_B$，沿分子轴向右的位移为 $x_i$。质心固定给出
$$
m_A(x_1+x_3)+m_Bx_2=0.
$$
两条键的一阶伸长量取为 $e_1=x_2-x_1$ 和 $e_2=x_3-x_2$。交换等价的两个端原子要求两键的自身刚度相同，但允许势能中出现 $e_1e_2$ 项。设伸缩谐势能为
$$
U_{\mathrm{伸}}=\frac{k_1}{2}(e_1^2+e_2^2)+h e_1e_2,
$$
其中 $h$ 是两条键伸长量之间的混合二阶导数。题面所述的内坐标依赖允许 $h\ne0$，所附解答采用了 $h=0$ 的弹性模型。

令 $Q_a=x_1+x_3$、$Q_s=x_1-x_3$，则 $x_2=-m_AQ_a/m_B$，且
$$
e_1+e_2=-Q_s,\qquad e_2-e_1=\frac{\mu}{m_B}Q_a.
$$
代入动能及势能，得到纵向拉格朗日函数
$$
L_{\mathrm{伸}}=
\frac{m_A\mu}{4m_B}\dot Q_a^2+\frac{m_A}{4}\dot Q_s^2
-\frac{(k_1-h)\mu^2}{4m_B^2}Q_a^2
-\frac{k_1+h}{4}Q_s^2.
$$
由各坐标的刚度与有效质量之比，得到
$$
\omega_a^2=\frac{(k_1-h)\mu}{m_A m_B},
\qquad
\omega_{s1}^2=\frac{k_1+h}{m_A}.
$$
反对称伸缩 $Q_a$ 中 $x_1=x_3$，一键伸长，另一键缩短（图 28a）。对称伸缩 $Q_s$ 中 $x_1=-x_3$、$x_2=0$，两键同时伸长或缩短（图 28b）。取 $h=0$，两频率平方分别为 $k_1\mu/(m_A m_B)$ 和 $k_1/m_A$。

### 横向弯曲及其简并

在一个含分子轴的平面内，记横向位移为 $y_i$。固定质心并排除该平面内的整体转动，得到
$$
m_A(y_1+y_3)+m_By_2=0,\qquad m_A l(y_3-y_1)=0.
$$
第二式来自平衡位置的质量加权转动条件。两个端原子有相同的横向位移，对应图 28c。取有符号的小弯曲角 $\delta$，使 $\pi-\angle ABA$ 的一阶大小为 $|\delta|$，则
$$
\delta=\frac{(y_1-y_2)+(y_3-y_2)}{l}.
$$
由这三个关系解得
$$
y_1=y_3=\frac{m_Bl}{2\mu}\delta,\qquad
y_2=-\frac{m_Al}{\mu}\delta.
$$
平衡构型绕分子轴旋转对称，弯曲的二次势能在任一横向方向都可写成 $k_2l^2\delta^2/2$。伸缩量是绕轴旋转下不变的标量，弯曲量则有方向，因此谐势能中没有伸缩与弯曲的交叉项。代入横向动能后得到
$$
L_{\mathrm{弯}}=\frac{m_A m_B l^2}{4\mu}\dot\delta^2
-\frac{k_2l^2}{2}\delta^2,
\qquad
\omega_{s2}^2=\frac{2k_2\mu}{m_A m_B}.
$$
两个互相垂直的横向方向各有一个这样的模，故弯曲频率二重简并。英文材料的横向质心式有错项，质量加权和应包含 $y_1,y_2,y_3$；弯曲势能中的系数为 $k_2l^2/2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The longitudinal displacements $x_{1}, x_{2}, x_{3}$ of the atoms are related, according to (24.1), by $m_{A}(x_{1} + x_{3}) + m_{B}x_{2} = 0$ . Using this, we eliminate $x_{2}$ from the Lagrangian of the longitudinal motion

$$
{\cal L} = \frac {1}{2} m _ {A} (\dot {x} _ {1} ^ {2} + \dot {x} _ {3} ^ {2}) + \frac {1}{2} m _ {B} \dot {x} _ {2} ^ {2} - \frac {1}{2} k _ {1} [ (x _ {1} - x _ {2}) ^ {2} + (x _ {3} - x _ {2}) ^ {2} ],
$$

and use new co-ordinates $Q_{a} = x_{1} + x_{3}, Q_{s} = x_{1} - x_{3}$ . The result is

$$
{\cal L} = \frac {\mu m _ {A}}{4 m _ {B}} \dot {Q} _ {a} ^ {2} + \frac {m _ {A}}{4} \dot {Q} _ {s} ^ {2} - \frac {k _ {1} \mu^ {2}}{4 m _ {B} ^ {2}} Q _ {a} ^ {2} - \frac {k _ {1}}{4} Q _ {s} ^ {2},
$$

where $\mu = 2m_A + m_B$ is the mass of the molecule. Hence we see that $Q_{a}$ and $Q_{s}$ are normal co-ordinates (not yet normalised). The co-ordinate $Q_{a}$ corresponds to a vibration antisymmetrical about the centre of the molecule ( $x_1 = x_3$ ; Fig. 28a), with frequency $\omega_{a} = \sqrt{(k_1\mu / m_A m_B)}$ . The co-ordinate $Q_{s}$ corresponds to a symmetrical vibration ( $x_1 = -x_3$ ; Fig. 28b), with frequency $\omega_{a1} = \sqrt{(k_1/m_A)}$ .

The transverse displacements $y_1, y_2, y_3$ of the atoms are, according to (24.1) and (24.2), related by $m_A(y_1 + y_2) + mgy_2 = 0$ , $y_1 = y_3$ (a symmetrical bending of the molecule; Fig. 28c). The potential energy of this vibration can be written as $\frac{1}{2} k g_{1}^{2}\delta^{2}$ , where $\delta$ is the deviation of the angle $ABA$ from the value $\pi$ , given in terms of the displacements by $\delta = [(y_1 - y_2) + (y_3 - y_2)]/l$ . Expressing $y_1, y_2, y_3$ in terms of $\delta$ , we obtain the Lagrangian of the transverse motion:

$$
\begin{array}{r l} {L} & {= \frac {1}{2} m _ {A} (\dot {y} _ {1} ^ {2} + \dot {y} _ {3} ^ {2}) + \frac {1}{2} m _ {B} \dot {y} _ {2} ^ {2} - \frac {1}{2} k _ {2} l ^ {2} \delta^ {2}} \\ & {= \frac {m _ {A} m _ {B}}{4 \mu} l ^ {2} \dot {\delta} ^ {2} - \frac {1}{2} k _ {2} l ^ {2} \delta^ {2},} \end{array}
$$

whence the frequency is $\omega_{s2}=\sqrt{(2k_{2}\mu/m_{A}m_{B})}$ .

[Source: Mechanics, §24, Problem 1, English PDF p. 99.]

---
