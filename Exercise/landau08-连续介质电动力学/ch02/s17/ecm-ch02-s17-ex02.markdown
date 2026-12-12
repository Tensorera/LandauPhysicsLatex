## 题面

> [中文第 8 卷 · §17 · 第 2 题 · 原书 PDF 第 112 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s17-problems.tex) / [英文第 8 卷 · §17 · 第 2 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s17-problems.tex)

对允许有热释电性的晶类，确定压电张量 $\gamma_{i,kl}$ 中哪些分量可以非零，并给出它们之间的对称关系。压电张量的末两指标对称，即 $\gamma_{i,kl}=\gamma_{i,lk}$。

## 解答

### 解题思路

先对只有旋转轴的晶类施加旋转约束，再用竖直镜面筛出相应 $C_{nv}$ 晶类的分量。二次旋转只要求面内指标有偶数个，四次和六次旋转则把面内应力与剪应力限制为少数几个旋转不变量。

### 单位群、单镜面和二次轴

记 $G=\gamma_{i,kl}E_i\sigma_{kl}$，其中 $\sigma_{kl}=\sigma_{lk}$。因此在 $G$ 中，$E_i\sigma_{kk}$ 的系数是 $\gamma_{i,kk}$，而 $E_i\sigma_{kl}$ 在 $k\ne l$ 时的系数是 $2\gamma_{i,kl}$。有主旋转轴时取它为 $z$ 轴。对 $C_{nv}$，取 $xz$ 为一个镜面。对 $C_s$，取 $z$ 垂直于唯一镜面。

$C_1$ 只有恒等操作，故全部 $3\times 6=18$ 个分量都允许非零。

$C_s$ 的镜面反射使 $z$ 变号，只有含零个或两个 $z$ 指标的分量可以保留。写成分量清单就是

$$
C_s\qquad
\gamma_{\alpha,xx},\quad \gamma_{\alpha,xy},\quad
\gamma_{\alpha,yy},\quad \gamma_{\alpha,zz},\quad
\gamma_{z,z\alpha},
\qquad \alpha=x,y.
$$

$C_2$ 的半周旋转使 $x,y$ 一起变号，故只保留含零个或两个面内指标的分量。若电场指标为 $z$，应力可取 $\sigma_{zz}$ 或任一面内分量。若电场指标在面内，应力必须是 $\sigma_{xz}$ 或 $\sigma_{yz}$。因此

$$
C_2\qquad
\gamma_{z,zz},\ \gamma_{z,xx},\ \gamma_{z,yy},\ \gamma_{z,xy},\
\gamma_{x,xz},\ \gamma_{x,yz},\ \gamma_{y,xz},\ \gamma_{y,yz}.
$$

$C_{2v}$ 还要求在 $xz$ 镜面下不变。反射使 $y$ 变号，排除上式中含一个 $y$ 指标的三项，得到

$$
C_{2v}\qquad
\gamma_{z,zz},\ \gamma_{z,xx},\ \gamma_{z,yy},\
\gamma_{x,xz},\ \gamma_{y,yz}.
$$

### 四次轴、六次轴和竖直镜面

令 $W=E_x+\mathrm iE_y$、$V=\sigma_{xz}+\mathrm i\sigma_{yz}$、$Q=\sigma_{xx}-\sigma_{yy}+2\mathrm i\sigma_{xy}$。绕 $z$ 轴转角 $\theta$ 时，$W,V$ 各乘 $e^{\mathrm i\theta}$，$Q$ 乘 $e^{2\mathrm i\theta}$。电场与应力的乘积只会产生 $e^{\mathrm i m\theta}$ 且 $|m|\leq 3$ 的相位。因而对四次轴或六次轴，都只能保留 $m=0$ 的组合。将这些组合展开，得到

$$
\begin{aligned}
G_0={}&A E_z\sigma_{zz}+B E_z(\sigma_{xx}+\sigma_{yy})\\
&+2C(E_x\sigma_{xz}+E_y\sigma_{yz})
+2D(E_x\sigma_{yz}-E_y\sigma_{xz}),
\end{aligned}
$$

其中 $A,B,C,D$ 为实系数。最后一项在 $xz$ 镜面反射下变号，因为每个乘积都含一个 $y$ 指标。前三项在反射下保持不变。因此

$$
\begin{aligned}
C_4,\ C_6\qquad&
\gamma_{z,zz},\quad
\gamma_{z,xx}=\gamma_{z,yy},\quad
\gamma_{x,xz}=\gamma_{y,yz},\quad
\gamma_{x,yz}=-\gamma_{y,xz},\\
C_{4v},\ C_{6v}\qquad&
\gamma_{z,zz},\quad
\gamma_{z,xx}=\gamma_{z,yy},\quad
\gamma_{x,xz}=\gamma_{y,yz}.
\end{aligned}
$$

中文材料在 $C_{6v}$ 一行的 $\gamma_{z,xx}=\gamma_{z,yz}$ 应改为 $\gamma_{z,xx}=\gamma_{z,yy}$。$E_z\sigma_{yz}$ 在 $xz$ 镜面下变号，而面内旋转允许 $E_z$ 与面内应力的迹耦合。

### 三次轴和竖直镜面

对三次轴，$m=0$ 的四项仍然允许，$m=\pm 3$ 也满足旋转条件。新增的两个实组合是

$$
\begin{aligned}
R=\operatorname{Re}(WQ)&=E_x(\sigma_{xx}-\sigma_{yy})-2E_y\sigma_{xy},\\
I=\operatorname{Im}(WQ)&=E_y(\sigma_{xx}-\sigma_{yy})+2E_x\sigma_{xy}.
\end{aligned}
$$

于是 $C_3$ 的耦合可写为 $G=G_0+FR+HI$，其中 $F,H$ 为实系数。$xz$ 镜面反射将 $W,Q$ 变为各自的复共轭，故 $R$ 为偶、$I$ 为奇。$C_{3v}$ 排除 $HI$ 和 $G_0$ 中的 $D$ 项。完整清单为

$$
\begin{aligned}
C_{3v}\qquad&
\gamma_{z,zz},\quad \gamma_{z,xx}=\gamma_{z,yy},\quad
\gamma_{x,xz}=\gamma_{y,yz},\quad
\gamma_{x,xx}=-\gamma_{x,yy}=-\gamma_{y,xy},\\[2pt]
C_3\qquad&
\gamma_{z,zz},\quad \gamma_{z,xx}=\gamma_{z,yy},\quad
\gamma_{x,xz}=\gamma_{y,yz},\quad
\gamma_{x,xx}=-\gamma_{x,yy}=-\gamma_{y,xy},\\
&\gamma_{x,yz}=-\gamma_{y,xz},\quad
\gamma_{y,xx}=-\gamma_{y,yy}=\gamma_{x,xy}.
\end{aligned}
$$

### 选轴可额外消去的分量

- 对 $C_s$，可沿面内向量 $(\gamma_{x,zz},\gamma_{y,zz})$ 选取 $x$ 轴，使 $\gamma_{y,zz}=0$。若该向量为零，这两个分量已经消失。
- 对 $C_2$，可绕 $z$ 轴转动坐标，使面内对称矩阵 $(\gamma_{z,\alpha\beta})_{\alpha,\beta=x,y}$ 对角化，从而使 $\gamma_{z,xy}=0$。
- 对 $C_3$，面内坐标转角 $\theta$ 使 $R,I$ 的系数按 $3\theta$ 混合，所以可令 $F,H$ 之一为零。$C_4$ 和 $C_6$ 的 $G_0$ 在绕 $z$ 轴任意转角下都保持原式，因而这类选轴无法额外消去分量。
- 对 $C_1$，三个坐标轴都可自由选择。对每个单位向量 $\mathbf n$ 定义对称矩阵 $M_{kl}(\mathbf n)=n_i\gamma_{i,kl}$。把 $M(\mathbf n)\mathbf n$ 投影到垂直于 $\mathbf n$ 的平面，得到单位球面上连续的切向量场。球面上的连续切向量场至少有一个零点。取该零点方向为 $z$ 轴，就有 $\gamma_{z,xz}=\gamma_{z,yz}=0$。再转动面内坐标轴，将 $M(\mathbf n)$ 的面内子矩阵对角化，即可同时令 $\gamma_{z,xy}=0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the $z$ -axis be the twofold, threefold, fourfold or sixfold axis of symmetry, or in the class $C_s$ be perpendicular to the plane of symmetry. In the classes $C_{ss}$ , the $xz$ -plane is a plane of symmetry.

We give below for each class all the components $\gamma_{i,kl}$ which are not zero.

Class $C_1$ : all $\gamma_{i,kl}$ .

C: all those in which the suffix z appears twice or not at all.

$$
\tilde {C} _ {2 v}: \gamma_ {z, x x}, \gamma_ {z, y y}, \gamma_ {z, z z}, \gamma_ {x, x z}, \gamma_ {y, y z}.
$$

$C_{2}$ : the same, together with $\gamma_{x,yz},\gamma_{y,xz},\gamma_{z,xy}$ .

$$
C _ {4 v} ^ {-}: \gamma_ {z, x x} = \gamma_ {z, y y}, \gamma_ {z, z z}, \gamma_ {x, x z} = \gamma_ {y, y z}.
$$

$C_{4}$ : the same, together with $\gamma_{x,yz} = -\gamma_{y,xz}$ .

$$
C _ {3 t}: \gamma_ {z, z z}, \gamma_ {x, x x} = \gamma_ {y, y z}, \gamma_ {x, x x} = - \gamma_ {x, y y} = - \gamma_ {y, x y}, \gamma_ {z, x x} = \gamma_ {z, y y}
$$

$C_{3}$ : the same, together with $\gamma_{x,yz} = -\gamma_{y,xz}, \gamma_{y,xx} = -\gamma_{y,yy} = \gamma_{x,xy}$ .

$$
C _ {6 v}: \gamma_ {z, z z}, \gamma_ {x, x z} = \gamma_ {y, y z}, \gamma_ {z, x x} = \gamma_ {z, y y}.
$$

$C_{6}$ : the same, together with $\gamma_{x,yz} = -\gamma_{y,xz}$ .

By a suitable choice of directions of the x, y, z axes three more components can be made zero in the class $C_{1}$ , and by a choice of the x and y axes one more component can be made zero in the classes $C_{x}, C_{2}, C_{3}$ ; in $C_{4}$ and $C_{6}$ , the expression $\gamma_{i,kj}E_{i}\sigma_{kl}$ is invariant under rotation through any angle about the z axis, and therefore no further reduction in the number of non-zero components $\gamma_{i,kj}$ is possible.

---
