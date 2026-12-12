## 题面

> [中文第 4 卷 · §67 · 第 1 题 · 原书 PDF 第 280 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s67-problems.tex) / [英文第 4 卷 · §67 · 第 1 题 · 原书 PDF 第 277 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s67-problems.tex)

求四个外部粒子中有三个质量相等时的各道物理区域。设 $m_1=m$，$m_2=m_3=m_4=\mu$，例如反应 $K+\pi\to\pi+\pi$。物理区域见图 10。

## 解答

### 解题思路

固定一道的总能量平方后，另一个曼德尔斯塔姆变量随质心系散射角的余弦线性变化。用 $|\cos\theta|\le1$ 求出边界，再用各道的能量阈值选出边界曲线的物理分支。

### 两体道的运动学边界

取 $c=1$，将四条外线的四动量 $q_i$ 一律取为流入反应，令

$$
s=(q_1+q_2)^2,\qquad t=(q_1+q_3)^2,\qquad
u=(q_1+q_4)^2,\qquad s+t+u=h=m^2+3\mu^2.
$$

在 $s$ 道，物理过程为 $1+2\to3+4$。定义运动学函数 $\lambda(x,y,z)=(x-y-z)^2-4yz$。质心系中粒子 1 和 3 的能量分别为 $E_1=(s+m^2-\mu^2)/(2\sqrt s)$、$E_3=\sqrt s/2$，动量大小分别为 $\sqrt{\lambda(s,m^2,\mu^2)}/(2\sqrt s)$ 和 $\sqrt{\lambda(s,\mu^2,\mu^2)}/(2\sqrt s)$。于是

$$
t=m^2+\mu^2-2E_1E_3+2|\mathbf p_1||\mathbf p_3|\cos\theta
=\frac{h-s}{2}+D_s\cos\theta,
\qquad
D_s=\frac{\sqrt{\lambda(s,m^2,\mu^2)\lambda(s,\mu^2,\mu^2)}}{2s}.
$$

以 $u=h-s-t$ 消去 $u$，并记 $C=\mu^2(m^2-\mu^2)^2$，有

$$
\lambda(s,m^2,\mu^2)\lambda(s,\mu^2,\mu^2)
=s^2(h-s)^2-4sC,
\qquad
stu-C=s\left[D_s^2-\left(t-\frac{h-s}{2}\right)^2\right].
$$

因此 $s$ 道物理区域是

$$
s\ge\max\bigl((m+\mu)^2,4\mu^2\bigr),
\qquad
\frac{h-s}{2}-D_s\le t\le\frac{h-s}{2}+D_s,
\qquad u=h-s-t.
$$

边界满足 $stu=C$，区域内满足 $stu\ge C$。在 $s$ 道，$t$ 和 $u$ 也可分别写成两个未来指向、质量同为 $\mu$ 的物理四动量之差的平方，因此均不大于零。当 $m\ne\mu$ 时，$C>0$，两者严格为负。交换三个等质量粒子的编号会循环置换 $s,t,u$，所以图 10 中的三个两体道形状相同。若 $m=\mu$，边界退化为 $stu=0$，各道的能量阈值和散射角区间仍然适用。

### 三体衰变道

道 IV 对应 $1\to2+3+4$，要求 $m\ge3\mu$。在此道中，$s$ 是末态粒子 3、4 的不变质量平方，$t,u$ 是另外两对末态粒子的不变质量平方，三者均至少为 $4\mu^2$。

在粒子 3、4 的质心系里，衰变母粒子 1 与旁观粒子 2 的动量相等，粒子 1 的能量仍为 $(s+m^2-\mu^2)/(2\sqrt s)$。因此 $t$ 的上下限仍是 $(h-s)/2\pm D_s$。衰变道的完整范围为

$$
4\mu^2\le s\le(m-\mu)^2,
\qquad
\frac{h-s}{2}-D_s\le t\le\frac{h-s}{2}+D_s,
\qquad u=h-s-t.
$$

当 $m>3\mu$ 时，这给出图 10 中由 $stu=C$ 的闭合分支围成的区域。当 $m=3\mu$ 时，区域缩为 $s=t=u=4\mu^2$ 一点，三体相空间体积为零。对 $m<3\mu$，判断正象限中的代数曲线是否物理，必须检查三体阈值。例如 $s,t,u$ 若都至少为 $4\mu^2$，便要求 $h\ge12\mu^2$，这在 $m<3\mu$ 时无法满足。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Equation (67.10) becomes

$$
s t u = \mu^ {2} (m ^ {2} - \mu^ {2}) ^ {2},\tag{1}
$$

with

$$
s + t + u = 3 \mu^ {2} + m ^ {2}.
$$

Regions I, II and III are bounded by curves of the same shape, with s > 0, t < 0, u < 0 for region I, and so on. If $m > 3\mu$ , equation (1) also has a branch in the form of a closed curve with s > 0, t > 0, u > 0, which bounds the region of channel IV (Fig. 10).

![FIG. 10.](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/images/p0277-2155.jpg)

---
