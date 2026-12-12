## 题面

> [中文第 6 卷 · §127 · 第 1 题 · 原书 PDF 第 553 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch13-ex-s127-problems.tex) / [英文第 6 卷 · §127 · 第 1 题 · 原书 PDF 第 495 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch13-ex-s127-problems.tex)

一块无穷大翼展的平板翼以小攻角 $\alpha$ 迎向均匀超声速来流，且上游马赫数 $M_1$ 满足 $M_1\alpha\gtrsim 1$。求机翼所受的升力（林内尔，1949）。绕流中的激波和稀疏波见图 130。

## 解答

### 解题思路

平板的两面分别处于压缩和膨胀状态，升力由两面的压强差决定。用高超声速声学比拟，把沿翼弦向下游的发展当作时间演化，两面的压强便分别等于匀速活塞前方和后方的压强。

### 平板两面的活塞模型

设来流速率、密度、压强和声速分别为 $v_1,\rho_1,p_1,c_1$，比热比为 $\gamma$，并记

$$
U=\alpha v_1,\qquad
K=\frac{U}{c_1}=\alpha M_1,\qquad
q_1=\frac12\rho_1v_1^2.
$$

在高超声速、小攻角近似下，轴向位置 $x$ 对应活塞问题的时间 $x/v_1$，平板的横向斜率 $\alpha$ 对应活塞速度 $U$。图 130 的前缘向压缩侧发出激波、向膨胀侧发出稀疏波，尾缘在两侧分别发出相反类型的波，使流向往回偏转同样的角度。翼弦上的压强由前缘产生的两种流动确定，记为 $p_{\rm 压}$ 和 $p_{\rm 膨}$。

### 压缩面的压强

设活塞前方的激波以速率 $D$ 传入静止气体，激波后的气体随活塞以速率 $U$ 运动。激波参考系中的波前、波后法向速率分别为 $D$ 和 $D-U$。质量守恒及密度跃变关系给出

$$
U=D\left(1-\frac{\rho_1}{\rho_2}\right)
=\frac{2}{\gamma+1}\left(D-\frac{c_1^2}{D}\right),
$$

其中 $\rho_2$ 是压缩侧的波后密度。取关于 $D$ 的二次方程的正根，得

$$
\frac{D}{U}=\frac{\gamma+1}{4}+
\sqrt{\frac{1}{K^2}+\left(\frac{\gamma+1}{4}\right)^2}.
$$

由法向动量守恒，$p_{\rm 压}-p_1=\rho_1DU$。再用 $p_1=\rho_1c_1^2/\gamma$，得到

$$
\frac{p_{\rm 压}}{q_1}
=\alpha^2\left(
\frac{2}{\gamma K^2}+\frac{\gamma+1}{2}
+\sqrt{\frac{4}{K^2}+\left(\frac{\gamma+1}{2}\right)^2}
\right).
$$

### 膨胀面的压强

活塞后方形成中心稀疏波。对于这一传播方向，等熵简单波中 $u+2c/(\gamma-1)=2c_1/(\gamma-1)$，其中 $u$ 沿活塞退离气体的方向取正。气体与活塞保持接触时，边界处 $u=U$，故 $c_{\rm 膨}=c_1-(\gamma-1)U/2$。由等熵关系 $p/p_1=(c/c_1)^{2\gamma/(\gamma-1)}$，可得

$$
\frac{p_{\rm 膨}}{p_1}=
\begin{cases}
\displaystyle
\left(1-\frac{\gamma-1}{2}K\right)^{2\gamma/(\gamma-1)},
& K<\dfrac{2}{\gamma-1},\\[6pt]
0,& K\ge\dfrac{2}{\gamma-1}.
\end{cases}
$$

达到临界值时，膨胀侧在平板处达到零声速、零密度的极限。超过这一值，膨胀侧气体与平板之间形成真空。

### 升力与线性极限

设平板弦长为 $l$，$L'$ 为单位翼展所受的升力。压力合力垂直于平板，其垂直于来流的投影带来因子 $\cos\alpha\simeq 1$，所以 $L'\simeq l(p_{\rm 压}-p_{\rm 膨})$。相应的升力系数为

$$
\boxed{
C_y=\frac{L'}{q_1l}
\simeq\alpha^2\left(
\frac{2}{\gamma K^2}+\frac{\gamma+1}{2}
+\sqrt{\frac{4}{K^2}+\left(\frac{\gamma+1}{2}\right)^2}
\right)
-\frac{2\alpha^2}{\gamma K^2}\frac{p_{\rm 膨}}{p_1}
}.
$$

当 $K\ge 2/(\gamma-1)$ 时，最后一项为零。作为极限检验，在 $1\ll M_1\ll1/\alpha$ 的重叠范围内，$K\ll1$，活塞前方的激波速率为 $D=c_1+O(U)$，于是 $p_{\rm 压}-p_1\simeq\rho_1c_1U$。膨胀面的等熵压强式给出 $p_1-p_{\rm 膨}\simeq\gamma p_1K=\rho_1c_1U$。两项相加并除以来流动压，得到线性理论的结果

$$
C_y\simeq \frac{4\alpha}{M_1}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The flow pattern is as shown in Fig. 130: a shock wave and a rarefaction wave leave each of the two edges of the plate, and the stream is turned in them through an angle $\alpha$ in opposite directions.

<!-- Source figure: PDF p. 495, v06_0481_0551, block 285, bbox [342, 511, 637, 692] -->
FIG. 130

According to the sonic analogy, the problem of steady flow past such a plate is equivalent to that of non-steady one-dimensional gas flow on each side of a piston moving with uniform velocity $\alpha v_{1}$ . In front of the piston a shock wave is formed, and behind it a rarefaction wave (see §99, Problems 1 and 2). Using the results there obtained, we find the required lift force as the difference of the pressures on the two sides of the plate. The lift coefficient is

$$
C _ {y} = \alpha^ {2} \left\{\frac {2}{\gamma K ^ {2}} + \frac {\gamma + 1}{2} + \sqrt {\left[ \frac {4}{K ^ {2}} + \left(\frac {\gamma + 1}{2}\right) ^ {2} \right]} \right\} - \frac {2 \alpha^ {2}}{\gamma K ^ {2}} \left[ 1 - \frac {\gamma - 1}{2} K \right] ^ {2 \gamma / (\gamma - 1)},
$$

where $K = \alpha \mathbf{M}_1$ . For $K \geqslant 2 / (\gamma - 1)$ , a vacuum is formed under the plate, and the second term must be omitted. In the range $1 \ll \mathbf{M}_1 \ll 1 / \alpha$ , this formula becomes $C_y = 4\alpha / \mathbf{M}_1$ , as given by the linearized theory, in accordance with the fact that both procedures are applicable in that range.

---
