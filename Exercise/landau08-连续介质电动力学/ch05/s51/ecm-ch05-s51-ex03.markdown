## 题面

> [中文第 8 卷 · §51 · 第 3 题 · 原书 PDF 第 239 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s51-problems.tex) / [英文第 8 卷 · §51 · 第 3 题 · 原书 PDF 第 191 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s51-problems.tex)

求反铁磁体氧化铬 $\mathrm{Cr_2O_3}$ 的磁电张量中由对称性允许的非零分量。晶体属于空间群 $D_{3d}^{6}$（见 §50）。每个单胞有四个铬原子，分别位于三重轴上坐标为 $u$、$\frac12-u$、$\frac12+u$、$1-u$ 的等价位置，其中 $u<\frac14$。磁矩沿该轴排列，具体取向见图 32。

![原书图 32](<../../../../ConvertedLatex(CN)/08Electrodynamics of Continuous Media/images/p0240-1365.jpg>)

## 解答

### 解题思路

把线性磁电响应写成自由能中对电场 $\boldsymbol E$ 和磁场 $\boldsymbol H$ 各一次的项。绕三重轴旋转先限制轴向和平面内的耦合，水平二重旋转再检验平面内的反对称项，最后用组合反演 $IR$ 检查这些项能否存在。

### 三重旋转与水平二重旋转

取 $z$ 轴沿三重轴，$x$ 轴沿一条水平二重轴。图 32 所对应的磁晶类为 $D_{3d}(D_3)$。其中 $2C_3$ 和 $3U_2$ 是纯旋转，另外还有 $IR$、$2S_6R$ 和 $3\sigma_dR$。定义磁电张量 $\alpha_{ij}$ 使双线性自由能密度为

$$
\widetilde\Phi_{\mathrm{m-e}}
=-\sum_{i,j}\alpha_{ij}E_iH_j.
$$

在纯旋转下，极矢量 $\boldsymbol E$ 与轴矢量 $\boldsymbol H$ 按同一个旋转矩阵变换。绕 $z$ 轴转 $2\pi/3$ 时，$E_z$ 和 $H_z$ 各自不变，而平面内没有方向在此次旋转下保持不变。因此轴向分量与平面分量之间的交叉耦合均为零。平面内的 $2\times2$ 耦合矩阵必须与这次旋转对易，故只能由单位矩阵和二维反对称矩阵线性组合而成。对应的自由能项是

$$
\widetilde\Phi_{\mathrm{m-e}}
=-\alpha_\parallel E_zH_z
-\alpha_\perp(E_xH_x+E_yH_y)
-\eta(E_xH_y-E_yH_x).
$$

绕 $x$ 轴转 $\pi$ 时，$y$、$z$ 分量变号。前两项保持不变，最后一项变号，所以 $\eta=0$。

### 组合反演与非零分量

空间反演 $I$ 使极矢量 $\boldsymbol E$ 变号，保持轴矢量 $\boldsymbol H$ 不变。时间反演 $R$ 保持 $\boldsymbol E$ 不变，使 $\boldsymbol H$ 变号。因此在群中实际出现的 $IR$ 下，$\boldsymbol E$ 和 $\boldsymbol H$ 同时变号，保留下来的双线性项均为偶。$S_6R$ 和 $\sigma_dR$ 可由 $IR$ 与相应的纯旋转生成，故也保持这些项不变。

磁电张量的允许非零分量为

$$
\boxed{\alpha_{xx}=\alpha_{yy}=\alpha_\perp,\qquad
\alpha_{zz}=\alpha_\parallel.}
$$

全部非对角分量为零。$\alpha_\perp$ 与 $\alpha_\parallel$ 是两个独立系数。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The antiferromagnet in question belongs to the magnetic class $D_{3d}(D_3)$ , which contains the elements $2C_3$ , $3U_2$ , $IR$ , $2S_6R$ , $3\sigma_dR$ . These transformations leave invariant the expression

$$
\tilde {\Phi} _ {m - e} = - \alpha_ {\parallel} E _ {z} H _ {z} - \alpha_ {\perp} (E _ {x} H _ {x} + E _ {y} H _ {y}),
$$

the z-axis being along the trigonal axis; the non-zero components are therefore $\alpha_{xx} = \alpha_{yy} = \alpha_{\perp}, \alpha_{zz} = \alpha_{\parallel}$ .

---
