## 题面

> [中文第 4 卷 · §67 · 第 2 题 · 原书 PDF 第 280 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s67-problems.tex) / [英文第 4 卷 · §67 · 第 2 题 · 原书 PDF 第 278 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s67-problems.tex)

沿用上一题的曼德尔斯塔姆变量 $s,t,u$，求 $m_1=m$、$m_2=\mu$、$m_3=m_4=0$ 且 $m>\mu$ 时的各道物理区域。例如反应 $\mu+\nu\to e+\nu$，其中忽略中微子质量。物理区域见图 11。

## 解答

### 解题思路

两条无质量外线使散射角边界因式分解为 $s=0$ 和 $tu=m^2\mu^2$。其中 $s$ 可以因交叉换道而变号，所以要在各道分别使用能量阈值来确定不等式的方向和边界的有效部分。

### 边界方程

取 $c=1$，仍用全流入四动量定义 $s=(q_1+q_2)^2$、$t=(q_1+q_3)^2$、$u=(q_1+q_4)^2$。令 $h=m^2+\mu^2$、$C=m^2\mu^2$，则 $s+t+u=h$。在 $s$ 道末态质心系中，两条无质量外线各有能量 $\sqrt s/2$。由两体运动学，

$$
t=\frac{h-s}{2}+\frac{\sqrt{(s-h)^2-4C}}{2}\cos\theta,
\qquad
u=\frac{h-s}{2}-\frac{\sqrt{(s-h)^2-4C}}{2}\cos\theta.
$$

所以 $tu-C=\bigl[(s-h)^2-4C\bigr](1-\cos^2\theta)/4$。边界和各道共同满足的运动学不等式可写成

$$
s(tu-C)=0\quad\text{（边界）},
\qquad
stu\ge Cs\quad\text{（物理区域）}.
$$

在 $s>0$ 的道中，$s$ 是一对粒子的不变质量平方，故可直接用上式得到 $tu\ge C$。交叉到 $s\le0$ 的道时，可以用该道质心系求出不等式的另一侧及相应阈值。

### 三个两体道

在 $s$ 道，入射对的阈值是 $s=(m+\mu)^2$。对任意 $s\ge(m+\mu)^2$，物理范围为

$$
\frac{h-s-\sqrt{(s-h)^2-4C}}{2}
\le t\le
\frac{h-s+\sqrt{(s-h)^2-4C}}{2},
\qquad u=h-s-t.
$$

这里 $t,u<0$，两个端点位于双曲线 $tu=C$ 的负值分支上。

在 $t$ 道，过程为 $1+3\to2+4$，因此 $t\ge m^2$。变量 $s$ 等于两条无质量外线对应的物理四动量之差的平方。在这一道的质心系里，粒子 3、4 的能量分别为 $(t-m^2)/(2\sqrt t)$、$(t-\mu^2)/(2\sqrt t)$。若 $\chi$ 是两者动量的夹角，

$$
s=-\frac{(t-m^2)(t-\mu^2)}{2t}(1-\cos\chi).
$$

因此 $t$ 道和交换两条无质量外线后的 $u$ 道分别为

$$
\begin{aligned}
t&\ge m^2,\qquad h-t\le u\le C/t,\qquad s=h-t-u,\\
u&\ge m^2,\qquad h-u\le t\le C/u,\qquad s=h-u-t.
\end{aligned}
$$

这两个道各有一条边界位于 $s=0$，另一条位于 $tu=C$ 的正值分支上。

### 三体衰变道

粒子 1 可以衰变为质量为 $\mu$ 的粒子 2 和两个无质量粒子。此时 $s$ 是两条无质量外线的不变质量平方，因而 $0\le s\le(m-\mu)^2$。在这两个无质量粒子的质心系里，$t$ 的角度公式与上面得到的相同，故物理范围为

$$
0\le s\le(m-\mu)^2,\qquad
\frac{h-s-\sqrt{(h-s)^2-4C}}{2}
\le t\le
\frac{h-s+\sqrt{(h-s)^2-4C}}{2},
\qquad u=h-s-t.
$$

$s=0$ 处由连续极限得到 $\mu^2\le t\le m^2$，对应两个无质量粒子的动量平行。图 11 中，衰变道由这段直线和双曲线 $tu=C$ 的正值分支围成，直线段两端分别与 $u$ 道和 $t$ 道相接。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The condition (67.5) becomes

$$
s t u \geqslant m ^ {2} \mu^ {2} s,
$$

with $s + t + u = m^2 + \mu^2$ . The physical regions are bounded by the axis $s = 0$ and the two branches of the hyperbola $tu = m^2\mu^2$ (Fig. 11).

![FIG. 11.](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/images/p0278-2174.jpg)

---
