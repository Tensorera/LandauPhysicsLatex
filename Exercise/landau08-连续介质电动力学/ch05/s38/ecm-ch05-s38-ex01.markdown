## 题面

> [中文第 8 卷 · §38 · 第 1 题 · 原书 PDF 第 190 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s38-problems.tex) / [英文第 8 卷 · §38 · 第 1 题 · 原书 PDF 第 149 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s38-problems.tex)

列出允许铁磁性存在的所有磁晶类，并指出各类允许的自发磁化方向。

## 解答

### 解题思路

均匀自发磁化 $\boldsymbol M$ 是在时间反演下变号的轴矢量。先把每个空间操作换成它对轴矢量的作用，再找能使同一条磁化轴保持不变的操作，以及哪些操作必须结合时间反演才能保持 $\boldsymbol M$ 本身不变。

### 判据与分类方法

记时间反演为 $R$，空间反演为 $I$。对正交空间操作 $Q$，轴矢量的变换矩阵为 $\det(Q)Q$。磁晶类中的操作若写成 $QR^s$，其中 $s=0$ 或 $1$，允许的均匀磁化须满足

$$
(-1)^s\det(Q)Q\,\boldsymbol M=\boldsymbol M.
$$

因此，普通镜面反射对轴矢量的作用相当于绕镜面法线转 $180^\circ$。普通镜面保留法向磁化，结合 $R$ 的镜面保留面内磁化。空间反演 $I$ 保持轴矢量，$IR$ 则使任意方向的 $\boldsymbol M$ 变号。Ⅱ型包含单独的 $R$，故没有允许铁磁性的Ⅱ型磁晶类。对于磁空间群，平移对均匀磁化没有影响，因此含有平移与 $R$ 的乘积也会排除铁磁性。按题中采用的分类，允许铁磁性要求磁性原胞与晶体原胞重合，这里的晶格指形成磁结构后可能已畸变的晶格。

为核对枚举的完备性，把普通点群 $G$ 的每个操作 $Q$ 映成正规转动 $\det(Q)Q$。允许磁化的方向须张成一条在这些正规转动下保持的直线。沿该直线保持磁化方向的操作组成子群 $H$，反转磁化方向的操作必须与 $R$ 相乘。若所有操作都保持方向，得到Ⅰ型。若两种操作都有，$H$ 是 $G$ 的指数二子群，磁晶类按 $G(H)$ 记为 $H\cup(G\setminus H)R$。

晶体正规转动群为平凡群、循环群、二面体群或立方转动群。平凡群允许任意直线。循环群保留主轴，二阶循环群还保留垂直于主轴的每条直线。二阶二面体群保留三条二重轴所在的直线，选取其中一条，对于相应点群的分类只需列一个代表。更高阶二面体群只保留主轴，绕横向二重轴的转动使主轴上的磁化反向。立方转动群含有不同方向的三重轴，无法保持同一条直线。把这些方向判据用于各普通晶类，得到以下列表。

### Ⅰ型磁晶类

| 磁晶类 | 允许的磁化方向 |
|:--|:--|
| $C_1,\ C_i$ | 任意方向 |
| $C_s$ | 垂直于镜面 |
| $C_2,\ C_{2h},\ C_4,\ S_4,\ C_{4h},\ C_3,\ C_6,\ S_6,\ C_{3h},\ C_{6h}$ | 沿主轴 |

例如，$C_{3h}$ 的三重转动已把磁化限制在主轴上，水平镜面对轴矢量又恰好保留这一方向。中英文材料均把Ⅰ型 $C_s$ 的磁化写成在镜面内。按轴矢量的镜面变换，面内分量会反号，应取垂直于镜面的方向。

### Ⅲ型磁晶类

| 磁晶类 | 允许的磁化方向 |
|:--|:--|
| $C_2(C_1),\ C_{2h}(C_i)$ | 垂直于 $C_2R$ 轴 |
| $C_s(C_1)$ | 在 $\sigma R$ 镜面内 |
| $C_{2v}(C_s)$ | 在 $\sigma_v R$ 镜面内，且垂直于 $C_2R$ 轴 |
| $D_2(C_2),\ C_{2v}(C_2),\ D_{2h}(C_{2h})$ | 沿未结合 $R$ 的 $C_2$ 轴 |
| $D_4(C_4),\ C_{4v}(C_4),\ D_{2d}(S_4),\ D_{4h}(C_{4h})$ | 沿四重主轴 |
| $D_3(C_3),\ C_{3v}(C_3),\ D_{3d}(S_6),\ D_{3h}(C_{3h})$ | 沿三重主轴 |
| $D_6(C_6),\ C_{6v}(C_6),\ D_{6h}(C_{6h})$ | 沿六重主轴 |

在 $C_{2v}(C_s)$ 中，未结合 $R$ 的镜面要求磁化沿其法线。这条法线也位于另一个结合 $R$ 的竖直镜面内，并垂直于二重轴。这里垂直于二重轴的是磁化方向，竖直镜面本身包含二重轴。$C_{2h}$ 含有空间反演，所以允许磁化的 $C_{2h}(C_i)$ 必须把 $I$ 放在未结合 $R$ 的子群中。类似地，$C_{4v}$ 中的保向子群由四重转动生成，为 $C_4$。这些子群关系也可用来辨认英文材料中错乱的群标记。

Ⅰ型有 $13$ 类，Ⅲ型有 $18$ 类，共有 $31$ 个磁晶类允许铁磁性。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The classes of type II do not allow ferromagnetism. It must be emphasized that the same is therefore true of every space group of type II or IIIb that contains translations multiplied by R; these transformations certainly change the sign of M. In other words, for ferromagnetism to occur, it is always necessary that the magnetic unit cell should coincide with the crystallographic one.‡

Of the classes of type I (which are the same as the ordinary crystal classes), the following allow the existence of an axial vector M: $C_1$ and $C_i$ with M in any direction; $C_s$ with M in the plane of symmetry; $C_2, C_{2h}, C_4, S_4, C_{4h}, C_3, C_6, S_6, C_{3h}, C_{6h}$ with M parallel to the axis of symmetry.

For ferromagnetism to exist in classes of type III, they must never contain the element IR, which changes the sign of the vector M whatever the direction of the latter. Of such classes, the following allow ferromagnetism: $C_{2}(C_{1})$ , $C_{2b}(C_{1})$ with M perpendicular to the $C_{2}R$ axis; $C_{4}(C_{1})$ with M in the $\sigma R$ plane; $C_{2a}(C_{2})$ with M in the $\sigma_{a}R$ plane and perpendicular to the $C_{2}R$ axis; $D_{2}(C_{2})$ , $C_{2v}(C_{2})$ , $D_{2h}(C_{2h})$ with M parallel to the $C_{2}$ axis; $D_{4}(C_{4})$ , $C_{6a}(C_{4h})$ , $D_{2a}(S_{4})$ , $D_{4b}(C_{4h})$ , $D_{3}(C_{3})$ , $C_{3v}(C_{3})$ , $D_{3d}(S_{6})$ , $D_{3h}(C_{3h})$ , $D_{6}(C_{6})$ , $C_{6v}(C_{6})$ , $D_{6h}(C_{6h})$ with M parallel to the $C_{4}$ , $C_{3}$ or $C_{6}$ axis.

---
