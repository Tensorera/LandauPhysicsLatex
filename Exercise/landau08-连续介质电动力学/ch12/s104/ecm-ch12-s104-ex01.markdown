## 题面

> [中文第 8 卷 · §104 · 第 1 题 · 原书 PDF 第 469 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch12-ex-s104-problems.tex) / [英文第 8 卷 · §104 · 第 1 题 · 原书 PDF 第 379 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch12-ex-s104-problems.tex)

求晶体的点群对自然旋光张量 $G_{ik}$ 各分量施加的限制。

## 解答

### 解题思路

$G_{ik}$ 是对称的二阶赝张量。先写出它在正交变换下的不变条件，再用各晶类的转轴和镜面逐项筛选分量。

### 旋转与反射的不变条件

一阶空间色散中，与旋光有关的三阶真张量对一对反对称指标作对偶时会引入列维–奇维塔符号，因此 $G$ 带有赝张量的变换因子。对晶体的任意正交对称操作 $R$，有

$$
G=(\det R)\,RGR^{\mathsf T},
\qquad
G_{ik}=G_{ki}.
$$

绕 $z$ 轴转动 $180^\circ$ 时，$x,y$ 同时变号，所以 $G_{xz}=G_{yz}=0$。若转轴的阶数大于二，$xz,yz$ 分量组成的平面矢量仍须为零，而 $xy$ 平面内的对称二阶张量必须各向同性，即 $G_{xx}=G_{yy}$、$G_{xy}=0$。

例如，关于 $yz$ 平面反射时，$R=\operatorname{diag}(-1,1,1)$。计入 $\det R=-1$ 后，$G_{xx},G_{yy},G_{zz},G_{yz}$ 变号，$G_{xy},G_{xz}$ 保持不变。因此在具有该镜面的晶体中，只可能保留后两项。英文材料在这里重复列出了 $G_{xz}$，分量应按上述变换确定。若晶体具有反演对称性，代入 $R=-I$ 得 $G=-G$，故所有分量都为零。

### 各晶类允许的分量

令 $z$ 沿主轴，在 $C_2,C_{2v}$ 中沿唯一的二重轴，在 $C_s$ 中垂直于镜面。对于 $D_2$，以三条相互垂直的二重轴为坐标轴。表中每个非对角分量也代表与它对称的分量，未列出的分量均为零。

| 晶类 | 允许的分量 | 对称性依据 |
|---|---|---|
| $C_1$ | 全部六个独立分量 | 恒等操作以外没有约束。 |
| $C_2$ | $G_{xx},G_{yy},G_{zz},G_{xy}$ | 绕 $z$ 的二重转动消去 $G_{xz},G_{yz}$。在 $xy$ 平面内选主轴可使 $G_{xy}=0$。 |
| $C_s$ | $G_{xz},G_{yz}$ | 关于 $xy$ 平面反射，仅带一个 $z$ 指标的分量保留。绕 $z$ 选轴可使其中一项为零。 |
| $C_{2v}$ | $G_{xy}$ | 同时满足 $xz$、$yz$ 两个镜面的约束。 |
| $D_2$ | $G_{xx},G_{yy},G_{zz}$ | 三条二重轴合起来消去每个非对角分量。 |
| $C_3,C_4,C_6,D_3,D_4,D_6$ | $G_{xx}=G_{yy}$，另有独立的 $G_{zz}$ | 高阶主轴使横截面各向同性，垂直于主轴的二重轴保留这个对角形式。 |
| $S_4$ | $G_{xx}=-G_{yy}$，另有独立的 $G_{xy}$ | $S_4^2$ 是绕 $z$ 的二重转动，消去 $xz,yz$ 分量。$S_4$ 的赝张量负号再迫使 $G_{zz}=0$ 和平面内迹为零。绕 $z$ 选轴可使 $G_{xy}$ 或 $G_{xx}$ 为零。 |
| $D_{2d}$ | $G_{xy}$ | 取 $xz$、$yz$ 为两个竖直镜面。它们从 $S_4$ 允许的分量中消去对角项。 |
| $T,O$ | $G_{xx}=G_{yy}=G_{zz}$ | 取三条相互垂直的二重轴为坐标轴，先得到对角形式。绕体对角线的三重转动循环交换三个坐标轴。 |

其余非中心对称晶类也可逐一排除。$C_{3v},C_{4v},C_{6v}$ 的主轴先将 $G$ 限为 $\operatorname{diag}(a,a,b)$，竖直镜面再使这个形式整体变号。$C_{3h},D_{3h}$ 同样有高阶主轴，水平镜面使该对角形式整体变号。$T_d$ 的正旋转先将 $G$ 限为标量矩阵，任一镜面便使它为零。

### 沿光轴的旋光

式 (104.15) 中决定沿单位方向 $\mathbf n$ 的旋光分裂的量是 $G_{ik}n_i n_k$。在单轴的 $S_4,D_{2d}$ 晶体中，光轴沿 $z$，所以该量等于 $G_{zz}=0$。在双轴的 $C_{2v}$ 晶体中，零阶介电张量的主轴是 $x,y,z$，两条光轴同处于折射率椭球的最大、最小主轴所张成的平面内。这个平面可能是 $xz$、$yz$ 或 $xy$。对于前两种情形，

$$
G_{ik}n_i n_k=2G_{xy}n_xn_y=0.
$$

仅凭 $C_{2v}$ 对称性无法排除光轴落在 $xy$ 平面的情形，因为对称性没有固定三个主介电值的大小顺序。若 $z$ 是中间主值对应的方向，光轴就在 $xy$ 平面内，且 $2G_{xy}n_xn_y$ 一般可非零。因此，材料中关于 $C_{2v}$ 沿光轴无旋光的结论，需要光轴位于某个竖直镜面的附加条件。

对于 $C_s$，相应的标量为 $2n_z(G_{xz}n_x+G_{yz}n_y)$。当光轴位于镜面内时它为零，光轴斜出镜面时则可非零。因此，$C_s$ 允许晶体具有镜面对称性，同时沿光轴出现自然旋光。若未给定 $C_{2v}$ 的主值顺序，材料中称 $C_s$ 为唯一此类晶类的说法也需要上述限定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Under any rotation, the pseudotensor $G_{ik}$ behaves as a true tensor; in particular, the presence of an $n$ -fold axis of symmetry with $n > 2$ results, as for a true symmetrical tensor of rank two, in complete isotropy and a plane perpendicular to the axis. The behaviour of the pseudotensor $G_{ik}$ under reflection is determined by the fact that it is dual to a true tensor of rank three: under any reflection which changes the sign of a given component of a true tensor of rank two, the corresponding component of $G_{ik}$ remains unchanged, and vice versa. For example, on reflection in the $yz$ -plane the components $G_{xx}, G_{yy}, G_{xz}, G_{yz}$ change sign. but $G_{xz}, G_{xz}$ do not.

We give below the non-vanishing components of the tensor $G_{ik}$ for all crystal classes which allow natural activity. The $z$ -axis is taken along the threefold, fourfold, or sixfold axis of symmetry or (in the classes $C_2, C_{2v}$ ) along the only twofold axis of symmetry or (in the class $C_s$ ) perpendicular to the plane of symmetry. When three mutually perpendicular axes of symmetry are present, they are the coordinate axes.

Class $C_1$ : all.

Class $C_2$ : $G_{xx}$ , $G_{yy}$ , $G_{zz}$ , $G_{xy}$ , the last of which may be made to vanish by a suitable choice of the x and y axes.  
Class $C_x$ : $G_{xz}$ , $G_{yy}$ , one of which may be made to vanish by a suitable choice of the x and y axes.

Class $C_{2s}: G_{xy}$ (the $xz$ and $yz$ planes being planes of symmetry).

$$
D _ {y}: G _ {x x}, G _ {y y}, G _ {z z}.
$$

Classes $C_3, C_4, C_6, D_3, D_4, D_6: G_{xx} = G_{yy}, G_{zz}$ .

Class $S_{4}: G_{xx} = -G_{yy}, G_{xy}$ , one of which may be made to vanish by a suitable choice of the x and y axes. Class $D_{2d}: G_{xy}$ (the x and y axes being in vertical planes of symmetry).

$$
T, O: G _ {x x} = G _ {y y} = G _ {z z}.
$$

<!-- Source PDF p. 380 -->

It may be noted that, in uniaxial crystals of the classes $S_4$ and $D_{2d}$ , the scalar (104.15) is zero if the vector $n$ is in the $z$ -direction, since $G_{zz} = 0$ . This means that in these crystals there is no natural-activity effect in the direction of the optical axis.

In a biaxial crystal of the class $C_{2}$ , the optical axes are in one of the planes of symmetry. For vectors n lying in the xz or yz plane the scalar (104.15) is again identically zero, so that here also there is no effect in the direction of the optical axes. The only crystal class which allows rotation of the plane of polarization along the optical axis but not enantiomorphism is the monoclinic class $C_{s}$ .

---
