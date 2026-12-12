## 题面

> [中文第 3 卷 · §90 · 第 2 题 · 原书 PDF 第 337 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s90-problems.tex) / [英文第 3 卷 · §90 · 第 2 题 · 原书 PDF 第 368 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s90-problems.tex)

求第二类碰撞的总截面随两原子相对运动动能 $E$ 的变化。沿用第 1 题的准经典碰撞条件和两条势能曲线相交的模型，但跃迁由分子转动与电子轨道角动量之间的相互作用引起。（朗道，1932）

## 解答

### 解题思路

转动耦合的矩阵元正比于相对轨道角动量 $M$，所以跃迁概率比自旋–轨道耦合的情形多一个与 $\rho^2$ 成正比的因子。保留由径向速度确定的积分上限，将这个因子一并积入截面。

### 转动耦合与截面

设两条势能曲线 $U_1(r)$、$U_2(r)$ 在 $r=r_0$ 处相交，交点势能为 $U$，径向力为 $F_i=-U_i'(r_0)$。设 $\mu$ 为折合质量，$\rho$ 为碰撞参量，$v_\infty$ 为入射相对速度。以入射通道在无穷远处的势能为零，则

$$
E=\frac12\mu v_\infty^2,\qquad
M^2=2\mu E\rho^2,\qquad
v_r=\sqrt{\frac{2}{\mu}
\left(E-U-\frac{E\rho^2}{r_0^2}\right)}.
$$

分子转动的角速度大小为 $M/(\mu r^2)$。将它与电子轨道角动量的相关分量耦合，得到通道间矩阵元 $V(r)=MD(r)/(\mu r^2)$，其中 $D(r)$ 是电子轨道角动量的相应矩阵元。因此在交点处，记 $D_0=D(r_0)$，有

$$
|V(r_0)|^2=\frac{2E\rho^2 |D_0|^2}{\mu r_0^4}.
$$

同样采用式（90.7）的弱耦合、两次通过且相位已平均的概率 $w=4\pi|V(r_0)|^2/(\hbar|F_2-F_1|v_r)$。在入射轨道能到达交点且跃迁通道开放的条件下，令 $A=E-U>0$、$B=E/r_0^2>0$，则

$$
\sigma
=\frac{8\pi^2}{\hbar|F_2-F_1|}
\sqrt{\frac{\mu}{2}}\,
\frac{2E|D_0|^2}{\mu r_0^4}
\int_0^{\sqrt{A/B}}
\frac{\rho^3\,\mathrm d\rho}{\sqrt{A-B\rho^2}}.
$$

令 $y=A-B\rho^2$，径向积分变为

$$
\int_0^{\sqrt{A/B}}\frac{\rho^3\,\mathrm d\rho}{\sqrt{A-B\rho^2}}
=\frac{1}{2B^2}\int_0^A\frac{A-y}{\sqrt y}\,\mathrm dy
=\frac{2A^{3/2}}{3B^2}.
$$

代回后，显式的 $r_0^4$ 抵消，得到

$$
\boxed{
\sigma(E)=
\frac{16\sqrt{2}\,\pi^2|D_0|^2}
{3\hbar\sqrt{\mu}\,|F_2-F_1|}
\frac{(E-U)^{3/2}}{E}
}.
$$

在这套近似中，$E$ 降向 $U$ 时，能到达交点的最大 $\rho$ 随之减小。转动耦合在小 $\rho$ 时也变弱，因此截面的分子比第 1 题多一个 $E-U$ 因子。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The matrix element V is of the form $V(r) = MD_{\mu r^{2}}$ , where $D(r)$ is the matrix element of the electron orbital angular momentum. By the same method as in Problem 1 we obtain

$$
\sigma = \frac {1 6 \sqrt {2 \pi^ {2} D ^ {2}}}{3 \hbar \sqrt {\mu} | F _ {1} - F _ {1} |} \frac {(E - U) ^ {2 / 2}}{E}.
$$

[Source: Quantum Mechanics, §90, Problem 2, English PDF p. 368.]

---
