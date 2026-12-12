## 题面

> [中文第 8 卷 · §105 · 第 1 题 · 原书 PDF 第 471 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch12-ex-s105-problems.tex) / [英文第 8 卷 · §105 · 第 1 题 · 原书 PDF 第 381 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch12-ex-s105-problems.tex)

求立方晶系非旋光晶体中，描述二阶空间色散的张量 $\beta_{iklm}$ 各分量之间的关系。

## 解答

### 解题思路

先用沿坐标轴的二重转动筛掉不可能存在的指标组合，再用体对角线方向的三重转动把剩余分量分组。最后检查各点群中是否还有交换两个坐标轴的操作。

### 二重轴与三重轴给出的关系

在 §105 的非旋光情形下，$\beta_{iklm}$ 是介电张量中二次项 $\beta_{iklm}k_lk_m$ 的系数。对称的介电响应和 $k_lk_m$ 的对称性分别给出

$$
\beta_{iklm}=\beta_{kilm}=\beta_{ikml}.
$$

两个指标对的角色不同。第一对标记介电张量分量，第二对与波矢分量缩并，因此这里没有预先要求 $\beta_{iklm}=\beta_{lmik}$。

在 $T_d,T_h,O_h$ 中，沿立方坐标轴 $x,y,z$ 都有二重转动。设一个分量的四个指标中，$x,y,z$ 分别出现 $N_x,N_y,N_z$ 次。绕 $x$ 轴转动 $180^\circ$ 会乘上 $(-1)^{N_y+N_z}$，绕另外两轴也有相应条件。要使分量非零，三个出现次数的奇偶性必须相同。由于 $N_x+N_y+N_z=4$，三个数都必须是偶数。于是只剩两类组合，即四个指标全同，或两个不同指标各出现两次。

沿体对角线的三重转动循环交换 $x,y,z$。把这种循环对称性与指标对内的交换对称性合用，得到四组候选分量

$$
\begin{aligned}
\beta_1&=\beta_{xxxx}=\beta_{yyyy}=\beta_{zzzz},\\
\beta_2&=\beta_{xxzz}=\beta_{yyxx}=\beta_{zzyy},\\
\beta_3&=\beta_{xyxy}=\beta_{yzyz}=\beta_{zxzx},\\
\beta_4&=\beta_{zzxx}=\beta_{xxyy}=\beta_{yyzz}.
\end{aligned}
$$

例如，$\beta_{xyyx}=\beta_{xyxy}$ 由交换最后两个指标直接得到。未列出且不能由上述对称性得到的分量均为零。

### 区分三个非旋光立方晶类

在 $T_h$ 中，除上述正旋转外，可由反演生成其余操作。反演给四阶真张量乘上 $(-1)^4=1$，所以四组分量彼此独立。

在 $O_h$ 中，绕 $z$ 轴的四重转动把 $\beta_{xxzz}$ 变为 $\beta_{yyzz}$，故

$$
\beta_2=\beta_4.
$$

在 $T_d$ 中，关于 $x=y$ 平面的镜面反射也把 $\beta_{xxzz}$ 变为 $\beta_{yyzz}$。由于 $\beta$ 是真张量，反射时没有额外的行列式因子，因而同样有 $\beta_2=\beta_4$。其余组之间没有进一步关系，因为这些点群的操作在立方坐标下只作坐标的带符号置换，保留了四指标全同、同一对内指标相同、同一对内指标不同这三种形式。

所以 $T_h$ 有四个独立分量，$T_d$ 和 $O_h$ 各有三个。给定材料只对 $O_h$ 加上了 $\beta_2=\beta_4$，其中遗漏了 $T_d$ 的镜面对称约束。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Natural gyrotropy does not occur in the crystal classes $T_{d}$ , $T_{h}$ , $O_{h}$ .

In the classes $T_{d}$ and $T_{b}$ , we take the $x, y$ and $z$ axes along the three twofold axes of symmetry. The non-zero components of the tensor are

$$
\beta_ {1} \equiv \beta_ {x x x x} = \beta_ {y y y}, = \beta_ {z z z z}, \quad \beta_ {2} \equiv \beta_ {x x z z} = \beta_ {y y x x} = \beta_ {z z y},
$$

$$
\beta_ {3} = \beta_ {x y x y} = \beta_ {y z y z} = \beta_ {z x z x}, \quad \beta_ {4} \equiv \beta_ {z z x x} = \beta_ {x x y y} = \beta_ {y y z z}.
$$

In the class $O_{h}$ , the three $C_{2}$ axes become $C_{4}$ axes, and so we also have $\beta_{2} = \beta_{4}$ .

---
