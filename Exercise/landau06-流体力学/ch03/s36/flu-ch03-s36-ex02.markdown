## 题面

> [中文第 6 卷 · §36 · 第 2 题 · 原书 PDF 第 182 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch03-ex-s36-problems.tex) / [英文第 6 卷 · §36 · 第 2 题 · 原书 PDF 第 164 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch03-ex-s36-problems.tex)

求从无穷长窄缝喷出的浸没湍流射流，其宽度和平均速度随下游距离的变化规律。窄缝沿长度方向均匀，射流喷入同种静止流体。

## 解答

### 解题思路

无穷长窄缝给出平面射流，因而每单位缝长的射流截面尺度是半宽 $Y$。先由自相似扩展确定 $Y$，再用每单位缝长的轴向动量流率确定速度的衰减。

### 射流宽度与平均速度

以 $x$ 为离窄缝的下游距离，$y$ 为横向坐标，$Y(x)$ 为湍流区半宽。在充分发展区，平均速度剖面按 $y/Y$ 自相似，湍流横向输运速度的尺度与射流的特征平均速度 $u(x)$ 成正比。流体向下游走过距离 $x$ 的时间尺度为 $x/u$，故横向扩展的尺度与 $x$ 成正比。以 $\alpha$ 表示半张角，远离出口时有

$$
Y=x\tan\alpha.
$$

湍流区的两侧边界是沿窄缝相交的两个平面。这里忽略有限缝宽对出口附近流动的影响。

设 $\rho$ 为流体密度。在静止环境中，射流卷吸的流体远处没有轴向动量，充分发展的自由射流保持由喷口输入的轴向动量流率。若平均轴向速度写作 $u(x)g(y/Y)$，则每单位缝长的轴向动量流率的量级为

$$
M\sim\rho\int_{-Y}^{Y}u^2g^2(y/Y)\,\mathrm dy
\sim\rho u^2Y.
$$

剖面相似使积分给出的无量纲系数与 $x$ 无关。由 $M$ 恒定以及 $Y\propto x$，得

$$
u\propto x^{-1/2}.
$$

### 质量流率与局部雷诺数

湍流区每单位缝长的质量流率 $Q$ 以及以 $Y$ 为长度尺度的局部雷诺数 $\mathrm{Re}$ 分别满足

$$
Q\sim \rho uY\propto \sqrt{x},
\qquad
\mathrm{Re}=\frac{uY}{\nu}\propto\sqrt{x},
$$

其中 $\nu$ 是运动黏度。平面射流的全张角经验值约为 $2\alpha=25^\circ$，与圆射流的全张角接近。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. By the same reasoning as for the axial jet, we conclude that the turbulent region is bounded by two planes intersecting along the slit, i.e. the half-width of the jet is $Y = x \tan \alpha$ . The momentum flux in the jet (per unit length of the slit) is of the order of $\rho u^2 Y$ . The dependence of the mean velocity $u$ on $x$ is therefore given by $u \sim \text{constant} / \sqrt{x}$ . The discharge through a cross-section of the turbulent region is $Q \sim \rho u Y$ , whence $Q = \text{constant} \times \sqrt{x}$ . The local Reynolds number $R = uY / v$ increases in the same way with $x$ . The experimental data give a value $2\alpha \cong 25^\circ$ for the angle of a plane jet, about the same as for a circular jet.

---
