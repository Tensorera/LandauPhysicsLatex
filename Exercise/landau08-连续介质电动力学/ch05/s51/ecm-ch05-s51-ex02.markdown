## 题面

> [中文第 8 卷 · §51 · 第 2 题 · 原书 PDF 第 239 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s51-problems.tex) / [英文第 8 卷 · §51 · 第 2 题 · 原书 PDF 第 191 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s51-problems.tex)

求磁晶类 $D_{4h}(D_{2h})$ 的晶体中，压磁张量由对称性允许的非零分量。反铁磁体二氟化锰 $\mathrm{MnF_2}$ 和二氟化钴 $\mathrm{CoF_2}$ 属于这一类型。

## 解答

### 解题思路

先用两个水平二重旋转筛掉磁化与应力分量中变号规律不同的组合，再用四重旋转与时间反演的组合 $C_4R$ 确定剩余耦合之间的关系。时间反演使磁化变号，同时保持应力不变。

### 磁对称操作对线性响应的限制

取 $z$ 轴沿四重轴，$x$、$y$ 轴沿两条水平二重轴。绕 $x$ 轴转 $\pi$ 时，$(M_x,M_y,M_z)$ 的符号依次为 $(+,-,-)$。绕 $y$ 轴转 $\pi$ 时，符号依次为 $(-,+,-)$。对角应力在这两个旋转下均为偶，三个剪应力的符号则为

| 应力分量 | 绕 $x$ 轴转 $\pi$ | 绕 $y$ 轴转 $\pi$ |
|---|---|---|
| $\sigma_{yz}$ | $+$ | $-$ |
| $\sigma_{xz}$ | $-$ | $+$ |
| $\sigma_{xy}$ | $-$ | $-$ |

由于线性响应式的两边必须按相同的规律变换，候选项只有

$$
M_x=a\,\sigma_{yz},\qquad M_y=b\,\sigma_{xz},\qquad M_z=c\,\sigma_{xy}.
$$

取 $C_4$ 为绕 $z$ 轴主动旋转 $\pi/2$。再施以时间反演 $R$，各分量变换为

$$
\begin{aligned}
(M_x,M_y,M_z)&\mapsto(M_y,-M_x,-M_z),\\
(\sigma_{yz},\sigma_{xz},\sigma_{xy})
&\mapsto(\sigma_{xz},-\sigma_{yz},-\sigma_{xy}).
\end{aligned}
$$

变换后的第一条响应式要求 $M_y=a\sigma_{xz}$，与原来的第二条比较得 $a=b$。第三条等式的两边同号翻转，故 $c$ 仍独立。空间反演保持应力和轴矢量磁化不变，其余群操作可由这些旋转、组合操作及反演生成。于是可写成

$$
M_x=\lambda_1\sigma_{yz},\qquad
M_y=\lambda_1\sigma_{xz},\qquad
M_z=\lambda_2\sigma_{xy}.
$$

英文转录末式的 $M_y=\lambda_1\sigma_{xx}$ 中，下标 $xx$ 应为 $xz$。绕 $x$ 轴转 $\pi$ 时 $M_y$ 变号，$\sigma_{xx}$ 保持不变，而 $\sigma_{xz}$ 正好变号。

### 压磁张量分量

按 $M_i=\sum_{j,k}q_{i,jk}\sigma_{jk}$、$q_{i,jk}=q_{i,kj}$ 的约定，非对角应力在双重求和中各出现两次，故允许的非零分量为

$$
\begin{aligned}
q_{x,yz}=q_{x,zy}=q_{y,xz}=q_{y,zx}&=\frac{\lambda_1}{2},\\
q_{z,xy}=q_{z,yx}&=\frac{\lambda_2}{2}.
\end{aligned}
$$

其余分量均为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. This class has the elements (besides the unit element) $C_2, 2C_4R, 2U_2, 2U'_2R, I, \sigma_h, 2\sigma_v, 2\sigma'_vR$ ; the notation is everywhere as in QM, §95. These transformations leave invariant the expression

$$
\tilde {\Phi} _ {p m} = - \lambda_ {1} (\sigma_ {x z} H _ {y} + \sigma_ {y z} H _ {x}) - \lambda_ {2} \sigma_ {x y} H _ {z},
$$

the $z$ -axis being along the fourfold symmetry axis, the $x$ and $y$ axes along two horizontal twofold axes. The magnetization is therefore

$$
M _ {x} = \lambda_ {1} \sigma_ {y z}, M _ {y} = \lambda_ {1} \sigma_ {x x}, M _ {z} = \lambda_ {2} \sigma_ {x y}.
$$

<!-- Source footnote, PDF p. 191 -->
‡ The antiferromagnets manganese difluoride (MnF₂) and cobalt difluoride (CoF₂) are of this type

---
