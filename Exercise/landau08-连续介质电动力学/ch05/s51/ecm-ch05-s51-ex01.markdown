## 题面

> [中文第 8 卷 · §51 · 第 1 题 · 原书 PDF 第 238 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s51-problems.tex) / [英文第 8 卷 · §51 · 第 1 题 · 原书 PDF 第 191 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s51-problems.tex)

求反铁磁体碳酸铁 $\mathrm{FeCO_3}$ 的压磁张量中由对称性允许的非零分量。晶体的磁结构见图 29。

![原书图 29](<../../../../ConvertedLatex(CN)/08Electrodynamics of Continuous Media/images/p0234-1268.jpg>)

## 解答

### 解题思路

压磁张量把对称应力张量 $\sigma_{jk}$ 映射为轴矢量磁化 $\boldsymbol M$。先按绕三重轴旋转时的变换规律对应应力与磁化分量，再用水平二重轴确定各耦合项的相对符号。

### 三重轴和二重轴对耦合的限制

取 $z$ 轴沿三重轴，$x$ 轴沿一条水平二重轴。磁晶类为 $D_{3d}=D_3\times C_i$，其对称操作不含时间反演 $R$。空间反演同时保持应力和轴矢量磁化不变，因此考察 $D_3$ 的两个旋转生成元即可。

令 $M_+=M_x+iM_y$，并把应力分量组合为

$$
s=\sigma_{xx}-\sigma_{yy}+2i\sigma_{xy},
\qquad
w=\sigma_{xz}+i\sigma_{yz}.
$$

绕 $z$ 轴主动旋转角度 $\phi$ 时，$M_+$ 与 $w$ 同乘 $e^{i\phi}$，而 $s$ 乘 $e^{2i\phi}$。对三重旋转 $\phi=2\pi/3$，有 $e^{-2i\phi}=e^{i\phi}$，所以 $\bar s$ 与 $w$ 都可线性耦合到 $M_+$。平面内的应力迹 $\sigma_{xx}+\sigma_{yy}$ 与 $\sigma_{zz}$ 在三重旋转下不变，只可能耦合到 $M_z$。

绕 $x$ 轴转 $\pi$ 时，$M_+\mapsto\bar M_+$，$s\mapsto\bar s$，$w\mapsto-\bar w$。若写 $M_+=a\bar s+bw$，这一变换要求 $a=\bar a$ 和 $b=-\bar b$，故可取 $a=\lambda_1$、$b=i\lambda_2$，其中 $\lambda_1,\lambda_2$ 均为实数。上述两个应力标量在这次旋转下保持不变，$M_z$ 则变号，故相应耦合均为零。展开 $M_+$ 得

$$
\begin{aligned}
M_x&=\lambda_1(\sigma_{xx}-\sigma_{yy})-\lambda_2\sigma_{yz},\\
M_y&=-2\lambda_1\sigma_{xy}+\lambda_2\sigma_{xz},\\
M_z&=0.
\end{aligned}
$$

### 压磁张量分量

采用 $M_i=\sum_{j,k}q_{i,jk}\sigma_{jk}$、$q_{i,jk}=q_{i,kj}$ 的约定。求和同时计入 $jk$ 和 $kj$，所以非对角应力前的系数等于相应张量分量的两倍。允许的非零分量为

$$
\begin{aligned}
q_{x,xx}&=\lambda_1,&
q_{x,yy}&=-\lambda_1,&
q_{y,xy}=q_{y,yx}&=-\lambda_1,\\
q_{x,yz}=q_{x,zy}&=-\frac{\lambda_2}{2},&
q_{y,xz}=q_{y,zx}&=\frac{\lambda_2}{2}.
\end{aligned}
$$

其余分量由对称性约束为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As already mentioned in §50, the magnetic class of this structure is the same as the crystal class $D_{34}$ and does not contain the element $R$ at all. The transformations of this class leave invariant the expression

$$
\tilde {\Phi} _ {p m} = - \lambda_ {1} [ (\sigma_ {x x} - \sigma_ {y y}) H _ {x} - 2 \sigma_ {x y} H _ {y} ] - \lambda_ {2} (\sigma_ {x z} H _ {y} - \sigma_ {y z} H _ {x}),
$$

the z-axis being along the threefold symmetry axis, and the x-axis along one of the horizontal twofold axes. (This expression for the class $D_{3}$ in the piezoelectric case has been found in §17, Problem 1; it remains valid in the piezomagnetic case for the class $D_{M} = D_{3} \times C_{1}$ also, since the spatial inversion $I$ leaves unchanged both the tensor $\sigma_{ik}$ of rank two and the axial vector H.) The magnetization is therefore

$$
M _ {x} = \dot {\lambda} _ {1} (\sigma_ {x x} - \sigma_ {y y}) - \lambda_ {2} \sigma_ {y z}, \quad M _ {y} = - 2 \dot {\lambda} _ {1} \sigma_ {x y} + \lambda_ {2} \sigma_ {x z}.
$$

---
