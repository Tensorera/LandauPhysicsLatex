## 题面

> [中文第 3 卷 · §90 · 第 1 题 · 原书 PDF 第 336 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s90-problems.tex) / [英文第 3 卷 · §90 · 第 1 题 · 原书 PDF 第 367 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s90-problems.tex)

求第二类碰撞的总截面，将其表示为两原子相对运动的动能 $E$ 的函数。跃迁由自旋–轨道相互作用引起。（朗道，1932）

## 解答

### 解题思路

给定碰撞参量 $\rho$，先由能量和角动量守恒求出两条势能曲线交点处的径向速度。这个速度决定弱耦合跃迁概率，把概率乘以入射环带面积，再对能到达交点的轨道积分。

### 交点处的径向速度与跃迁概率

设 $U_1(r)$、$U_2(r)$ 为两条未耦合的势能曲线，在 $r=r_0$ 处相交，共同的势能值为 $U$。定义交点处的径向力 $F_i=-U_i'(r_0)$，设 $F_1\ne F_2$，两原子的折合质量为 $\mu$。以入射通道在无穷远处的势能为零，记无穷远处的相对速度为 $v_\infty$。在原子核运动可作准经典处理时，

$$
E=\frac12\mu v_\infty^2,\qquad
M=\mu v_\infty\rho,
$$

其中 $M$ 为相对轨道角动量，$\rho$ 为碰撞参量，即无相互作用时入射直线与力心的垂直距离。将相对运动的动能分成径向部分和角向部分，有

$$
E=U+\frac12\mu v_r^2+\frac{M^2}{2\mu r_0^2},
\qquad
v_r=\sqrt{\frac{2}{\mu}
\left(E-U-\frac{E\rho^2}{r_0^2}\right)}.
$$

这里 $v_r=|\dot r|_{r_0}$。交点附近两通道的能量差随时间变化的速率大小为 $|F_2-F_1|v_r$，共同的离心势在线间能量差中抵消。记交点处的自旋–轨道耦合矩阵元为 $V=V(r_0)$，它与 $M$ 无关。按式（90.7）的弱耦合近似，单次经过交点的概率为 $2\pi |V|^2/(\hbar |F_2-F_1|v_r)$。一次碰撞在入射和返回时经过交点，两次振幅的相对相位经平均后，概率相加，故

$$
w(\rho)=\frac{4\pi |V|^2}{\hbar |F_2-F_1|v_r}.
$$

### 对碰撞参量积分

在题设的交叉模型中，假定入射通道没有在交点外侧挡住轨道的势垒，并且跃迁通道开放。当 $E>U$ 且 $E>0$ 时，由 $v_r^2\geq 0$ 得

$$
0\leq \rho\leq \rho_{\max}
=r_0\sqrt{\frac{E-U}{E}}.
$$

写 $A=E-U$、$B=E/r_0^2$。环带面积为 $2\pi\rho\,\mathrm d\rho$，所以

$$
\sigma(E)
=\frac{8\pi^2|V|^2}{\hbar|F_2-F_1|}
\sqrt{\frac{\mu}{2}}
\int_0^{\sqrt{A/B}}
\frac{\rho\,\mathrm d\rho}{\sqrt{A-B\rho^2}}.
$$

令 $y=A-B\rho^2$，得

$$
\int_0^{\sqrt{A/B}}
\frac{\rho\,\mathrm d\rho}{\sqrt{A-B\rho^2}}
=\frac{1}{2B}\int_0^A\frac{\mathrm dy}{\sqrt y}
=\frac{\sqrt A}{B}.
$$

于是

$$
\boxed{
\sigma(E)=
\frac{4\pi^2\sqrt{2\mu}\,|V|^2r_0^2}
{\hbar|F_2-F_1|}
\frac{\sqrt{E-U}}{E}
}.
$$

积分上限对应交点和径向转向点重合。此处 $1/v_r$ 的奇异性可积，但恒速跃迁公式在该端点附近失效。上式是弱耦合、准经典且相位已平均的结果。若 $E\leq U$，经典上能穿过交点的轨道集合没有非零面积，近阈值的量子跃迁需另行计算。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. On account of the quasi-classical motion of the nuclei, we can introduce the concept of the impact parameter $\rho$ (the distance at which the nuclei would pass if there were no interaction between them) and define the cross-section $d\sigma$ as the product of the "target area" $2\pi\rho d\rho$ and the transition probability $w(\rho)$ per collision (cf. Mechanics, §18). The total cross-section $\sigma$ is obtained by integrating with respect to $\rho$ .

For spin-orbit interaction, the matrix element $V(r)$ is independent of the angular momentum $M$ of the colliding atoms. We write the velocity $v$ at the point $r = r_0$ , where the curves intersect, in the form

$$
\boldsymbol {v} = \sqrt {[ (2 / \mu) (E - U - M ^ {2} / 2 \mu r _ {0} ^ {2}) ]} = \sqrt {[ (2 / \mu) (E - U - \rho^ {2} E / r _ {0} ^ {2}) ]}.
$$

Here $U$ is the common value of $U_{1}$ and $U_{4}$ at the point of intersection, $\mu$ is the reduced mass of the atoms, and the angular momentum $M = \mu v_{\infty 0}$ , where $v_{\infty 0}$ is the relative velocity of the atoms at infinity. The zero of energy is chosen so that the interaction energy of the atoms in the initial state is zero at infinity; then $E = \frac{1}{2} \mu v_{\infty 0}^{3}$ . Substituting this expression in (90.7), we find

$$
\mathrm{d} \sigma = 2 \pi \rho   \mathrm{d} \rho . w = \frac {8 \pi^ {2} V ^ {2}}{\hbar | F _ {2} - F _ {1} |} \frac {\rho \mathrm{d} \rho}{\sqrt {[ 2 (E - U - \rho^ {2} E / r _ {0} ^ {2}) / \mu ]}}.
$$

The integration with respect to $\rho$ must be taken from zero up to the value for which the velocity $v$ vanishes. As a result we have

$$
\sigma = \frac {4 \sqrt {(2 \mu) \pi^ {2} V ^ {2} r _ {0} ^ {2}}}{\hbar | F _ {2} - F _ {1} |} \frac {\sqrt {(E - U)}}{E}
$$

[Source: Quantum Mechanics, §90, Problem 1, English PDF pp. 367–368.]

---
