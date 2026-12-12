## 题面

> [中文第 8 卷 · §17 · 第 1 题 · 原书 PDF 第 109 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s17-problems.tex) / [英文第 8 卷 · §17 · 第 1 题 · 原书 PDF 第 84 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s17-problems.tex)

对允许有压电性的非热释电晶类，确定压电张量 $\gamma_{i,kl}$ 中哪些分量可以非零，并给出这些分量之间的对称关系。

## 解答

### 解题思路

把压电耦合写成电场与应力的双线性式。对每个晶类，只需让这个式子在点群的生成变换下保持不变。二次轴和镜面常可直接用变号筛选，三次轴和六次轴则可用复数组合追踪旋转相位。

### 压电耦合与分量读法

在正交直角坐标中，记压电耦合为

$$
G=-\widetilde{\Phi}_{\mathrm{pie}}
=\gamma_{i,kl}E_i\sigma_{kl},
\qquad
\gamma_{i,kl}=\gamma_{i,lk}.
$$

这里 $\mathbf E$ 是电场，$\sigma_{kl}$ 是对称应力张量，重复指标遍历 $x,y,z$。例如，$G$ 中 $E_x\sigma_{yz}$ 的系数是 $2\gamma_{x,yz}$，因为求和中同时有 $yz$ 和 $zy$ 两项。以下只写末两指标的一种顺序，未列出的分量由对称性强制为零。所列分量是**允许**非零的分量，其具体数值仍取决于材料。

同一个因子也出现在热力学微分中。固定温度和电场时，$\mathrm d\widetilde{\Phi}=-u_{ik}\mathrm d\sigma_{ik}$。若把 $\sigma_{yz}=\sigma_{zy}$ 当作一个独立变量直接求导，则 $-\partial\widetilde{\Phi}/\partial\sigma_{yz}=2u_{yz}$。

### $D_2$、$D_{2d}$、$T$、$T_d$ 和 $D_4$

对 $D_2$，取三条互相垂直的二次轴为 $x,y,z$ 轴。设一个分量的三个指标中，$x,y,z$ 分别出现 $n_x,n_y,n_z$ 次。绕 $x$ 轴转半周时，该分量乘以 $(-1)^{n_y+n_z}$。对三条轴分别要求不变，可知 $n_x,n_y,n_z$ 的奇偶性必须相同。三者之和为 $3$，故只能各出现一次。于是

$$
G=2\left(AE_x\sigma_{yz}+BE_y\sigma_{xz}+CE_z\sigma_{xy}\right),
\qquad
(A,B,C)=(\gamma_{x,yz},\gamma_{y,xz},\gamma_{z,xy}).
$$

在这个表达式上施加其余对称操作，就得到下列结果。

| 晶类 | 附加对称操作及其作用 | 允许非零的独立分量及关系 |
|---|---|---|
| $D_2$ | 三条二次轴已给出全部限制 | $A,B,C$ 独立 |
| $D_{2d}$ | 取 $z$ 为主轴。镜面 $x=y$ 交换前两项，保留第三项 | $A=B$，$C$ 独立 |
| $T$ | 绕体对角线转 $120^\circ$，三个坐标轴循环换位，三项也循环置换 | $A=B=C$ |
| $T_d$ | 在 $T$ 的基础上施加镜面 $x=y$ 的反射。三项系数相等时，这个反射保持 $G$ 不变 | $A=B=C$ |
| $D_4$ | 绕 $z$ 轴转 $90^\circ$。在 $x\to y,\ y\to -x$ 下，第一项的单项式变为负的第二项，第二项变为负的第一项，第三项变号 | $A=-B$，$C=0$ |

### $S_4$

取 $z$ 轴为四重旋转反射轴。生成变换可写成 $x\to y,\ y\to -x,\ z\to -z$，它的平方是绕 $z$ 轴转半周。先用这个半周旋转筛选，三个指标中只能有零个或两个面内指标。因此候选项为 $E_z\sigma_{zz}$、$E_z$ 乘面内应力，以及面内电场乘含一个 $z$ 指标的剪应力。

再施加生成变换，$E_z\sigma_{zz}$ 和 $E_z(\sigma_{xx}+\sigma_{yy})$ 都变号。$\sigma_{xx}-\sigma_{yy}$ 和 $\sigma_{xy}$ 也变号，因此它们各自与 $E_z$ 的乘积保持不变。含剪应力的项中，$E_x\sigma_{xz}$ 与 $-E_y\sigma_{yz}$ 互换，$E_x\sigma_{yz}$ 与 $E_y\sigma_{xz}$ 互换。保留下来的四组分量为

$$
\begin{aligned}
\gamma_{z,xx}&=-\gamma_{z,yy},&
\gamma_{z,xy}&\ \text{独立},\\
\gamma_{x,xz}&=-\gamma_{y,yz},&
\gamma_{x,yz}&=\gamma_{y,xz}.
\end{aligned}
$$

绕 $z$ 转动坐标轴时，$\sigma_{xx}-\sigma_{yy}$ 与 $2\sigma_{xy}$ 按转角的两倍互相混合。因而只要选取合适的面内轴，就能令 $\gamma_{z,xy}=0$。这相当于将 $E_z$ 所乘的面内对称二次型对角化。

### 轴向旋转的筛选规则

为处理其余晶类，定义

$$
W=E_x+\mathrm iE_y,\qquad
V=\sigma_{xz}+\mathrm i\sigma_{yz},\qquad
Q=\sigma_{xx}-\sigma_{yy}+2\mathrm i\sigma_{xy}.
$$

在绕 $z$ 轴转角 $\theta$ 的主动旋转下，$W,V$ 各乘 $e^{\mathrm i\theta}$，$Q$ 乘 $e^{2\mathrm i\theta}$。例如，$Q$ 的变换与 $(x+\mathrm i y)^2$ 相同。$E_z,\sigma_{zz},\sigma_{xx}+\sigma_{yy}$ 都不随这个旋转改变。

若一个乘积变换时乘 $e^{\mathrm i m\theta}$，则它在 $n$ 次轴下保留的条件是 $m$ 为 $n$ 的整数倍。电场与应力的乘积最多有三个面内指标，所以 $|m|\leq 3$。相位恒为 $1$ 的四个实组合是

$$
E_z\sigma_{zz},\qquad
E_z(\sigma_{xx}+\sigma_{yy}),\qquad
P=\operatorname{Re}(\overline W V)
=E_x\sigma_{xz}+E_y\sigma_{yz},\qquad
J=\operatorname{Im}(\overline W V)
=E_x\sigma_{yz}-E_y\sigma_{xz}.
$$

三次轴还允许 $WQ$ 及其共轭。记

$$
\begin{aligned}
R&=\operatorname{Re}(WQ)
=E_x(\sigma_{xx}-\sigma_{yy})-2E_y\sigma_{xy},\\
I&=\operatorname{Im}(WQ)
=E_y(\sigma_{xx}-\sigma_{yy})+2E_x\sigma_{xy}.
\end{aligned}
$$

这些复数组合只用来筛选标量耦合，最后直接从直角坐标中的 $G$ 读取张量分量。

### $D_6$、$D_3$、$D_{3h}$ 和 $C_{3h}$

对 $D_6$，取 $z$ 为六次轴，$x$ 为面内的一条二次轴。六次轴只允许前面四个相位恒为 $1$ 的组合。绕 $x$ 轴转半周时，$E_z$ 变号，$W\to\overline W$，$V\to-\overline V$。因此前两个组合和 $P$ 都变号，只有 $J$ 保留。于是

$$
D_6\qquad \gamma_{x,yz}=-\gamma_{y,xz}.
$$

对 $D_3$，取 $z$ 为三次轴，$x$ 为面内的一条二次轴。三次轴还允许 $R,I$。绕 $x$ 转半周时，$Q\to\overline Q$，所以 $R$ 为偶、$I$ 为奇。故 $G=2aJ+bR$，得到

$$
D_3\qquad
\gamma_{x,yz}=-\gamma_{y,xz}=a,
\qquad
\gamma_{x,xx}=-\gamma_{x,yy}=-\gamma_{y,xy}=b.
$$

这里中文材料的势函数中，乘 $E_x$ 的 $a$ 项应含 $\sigma_{zy}$。$E_x\sigma_{xy}$ 在绕 $x$ 轴转半周时变号，而 $E_x\sigma_{zy}$ 保持不变。正确的势函数中，整组剪应力项是 $2a(E_y\sigma_{zx}-E_x\sigma_{zy})$。

对 $D_{3h}$，在 $D_3$ 上再加关于 $xy$ 平面的反射。$J$ 含一个 $z$ 指标，反射时变号。$R$ 完全由面内分量构成，因此

$$
D_{3h}\qquad
\gamma_{x,xx}=-\gamma_{x,yy}=-\gamma_{y,xy}.
$$

对 $C_{3h}$，三次轴允许上述六个实组合，关于 $xy$ 平面的反射则排除前四个含奇数个 $z$ 指标的组合。于是 $G=aR-bI$，读得

$$
C_{3h}\qquad
\gamma_{x,xx}=-\gamma_{x,yy}=-\gamma_{y,xy}=a,
\qquad
\gamma_{y,xx}=-\gamma_{y,yy}=\gamma_{x,xy}=-b.
$$

把面内坐标轴转过 $\theta$，$R,I$ 的系数混合角为 $3\theta$。因此可选取坐标使 $a$ 或 $b$ 为零。在任意选定的面内轴下，仍应保留上面两组分量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The class $D_{2}$ has three mutually perpendicular twofold axes of symmetry, which we take as the axes of $x, y$ and $z$ . Rotations through $180^{\circ}$ about these axes change the sign of two out of the three coordinates.

<!-- Source PDF p. 85 -->

Since the components $\gamma_{i,k}$ are transformed as the products $x_{i}x_{k}x_{i}$ , the only non-zero components are those with three different suffixes: $\gamma_{x,yz}, \gamma_{z,xy}, \gamma_{y,zx}$ . (The other non-zero components are equal to these, since $\gamma_{i,k} = \gamma_{i,lk}$ .) Accordingly, the piezoelectric part of the thermodynamic potential is†

$$
\tilde {\Phi} _ {\mathrm{pie}} = - 2 (\gamma_ {x, y z} E _ {x} \sigma_ {y z} + \gamma_ {y, x z} E _ {y} \sigma_ {x z} + \gamma_ {z, x y} E _ {z} \sigma_ {x y}).\tag{1}
$$

The class $D_{2z}$ is obtained by adding to the axes of class $D_{2}$ two planes of symmetry passing through one axis (the $z$ -axis, say) and bisecting the angles between the other two. Reflection in one of these planes gives the transformation $x \to y$ , $y \to x$ , $z \to z$ . Hence the components $\gamma_{i,k}$ which differ by interchange of $x$ and $y$ must be equal, so that only two out of the three coefficients in (1) are now independent: $\gamma_{x,yx}, \gamma_{x,yz} = \gamma_{y,xz}$ .

The class $T$ is obtained from the class $D_{2}$ by adding four diagonal threefold axes of symmetry, rotations about which effect a cyclic permutation of $x, y, z$ , e.g. $x \to z$ , $y \to x$ , $z \to y$ . Hence all three coefficients in (1) are equal: $\gamma_{x,yz} = \gamma_{y,zx} = \gamma_{z,xy}$ . The same result is obtained for the cubic class $T_{d}$ .

The class $D_{4}$ has one fourfold axis of symmetry (the z-axis, say) and four twofold axes lying in the xy-plane. Here the symmetry elements of the class $D_{2}$ are supplemented by a rotation through 90° about the z-axis, i.e. the transformation $x \to y$ , $y \to -x$ , $z \to z$ . Consequently, one of the coefficients in (1) must be zero ( $\gamma_{x,xy} = -\gamma_{x,yx} = -\gamma_{x,yx} = 0$ ), and the other two are equal, but opposite in sign: $\gamma_{x,yx} = -\gamma_{y,xx}$ . The same result is obtained for the class $D_{k}$ .

The class $S_4$ includes the transformations $x \to y, y \to -x, z \to -z$ and $x \to -x, y \to -y, z \to z$ . The non-zero components are $\gamma_{x,xy}, \gamma_{x,yz} = \gamma_{y,xz}, \gamma_{z,xx} = -\gamma_{z,yy}, \gamma_{x,zx} = -\gamma_{y,xy}$ . One of these can be made to vanish by a suitable choice of the $x$ and $y$ axes.

The class $D_{n}$ has one threefold axis of symmetry (the $z$ -axis, say), and three twofold axes lying in the $x-y$ -plane; let one of these be the $x$ -axis. To find the restrictions imposed by the presence of a threefold axis, we make a formal transformation by introducing the complex $\zeta^{\prime} = x + iy$ , $\eta = x - iy$ , the coordinate $z$ remains unchanged. We must also transform the tensor $\gamma_{k,i}$ to these new coordinates, in which the suffixes take the values $\eta^{\prime}, z^{\prime}$ . In A rotation across 120° about the $z^{\prime}$ -axis, the difference from the transformation $\xi - \xi^{2}e^{2\pi i}$ , $\eta^{\prime} = \eta^{2}e^{2\pi i}$ , $z - z$ to The only components of the tensor $\gamma_{k,i}$ which remain unchanged and so may be different from zero are $\gamma_{k,i}$ ; $\gamma_{k,i}\sim \gamma_{k,m}$ ; $\gamma_{k,m}\sim \gamma_{k,t}$ ; $\gamma_{k,t}\sim \gamma_{m}$ and $\gamma_{k,t+1}$ . A rotation through 180° after the $x$ -axis gives the transformation $x - x,y \to y - y,z$ with $\xi^{\prime}e^{2\pi i}$ , $\xi^{\prime}e^{2\pi i}$ , $\xi^{\prime}e^{2\pi i}$ ; $\xi^{\prime}e^{2\pi i}$ ; $\xi^{\prime}e^{2\pi i}$ ; $\xi^{\prime}e^{2\pi i}$ , change sign and so must be zero, while the corresponding components listed above are mutually transformed in pairs, giving $\gamma_{k,i}\sim \gamma_{k,m}$ ; $\gamma_{k,i}\sim \gamma_{k,t}$ where $\eta^{\prime}, z^{\prime}$ . In order to write an expression of $\tilde{Q}_{p\varepsilon}$ , we must form the sum $-\gamma_{k,i}\mu_{i}e_{i}$ in wing of the suffixes take the value of $\eta^{\prime}, z^{\prime}$ .

$$
\tilde {\Phi} _ {p i e} = - 2 \gamma_ {\eta , z \xi} (E _ {\eta} \sigma_ {z \xi} - E _ {\xi} \sigma_ {z \eta}) - \gamma_ {\xi , \xi \xi} (E _ {\xi} \sigma_ {\xi \xi} + E _ {\eta} \sigma_ {\eta \eta}).
$$

Here the components $E_{i}$ and $\sigma_{ik}$ in the coordinates $\xi, \eta, z$ must also be expressed in terms of those in the original coordinates $x, y, z$ . This is easily done by using the fact that the components of a tensor are transformed as the products of the corresponding coordinates. Hence, for example, from $\xi\xi = xx - yy + 2ixy$ , we have $\sigma_{\xi\xi} = \sigma_{xx} - \sigma_{yy} + 2i\sigma_{xy}$ . The result is

$$
\tilde {\Phi} _ {p i e} = 2 a (E _ {y} \sigma_ {z x} - E _ {x} \sigma_ {z y}) + b [ 2 E _ {y} \sigma_ {x y} - E _ {x} (\sigma_ {x x} - \sigma_ {y y}) ],\tag{2}
$$

where $a = 2i\gamma_{n,x}$ and $b = 2\gamma_{\xi ,\xi \xi}$ are real constants. The relations between the components $\gamma_{i,k}$ in the coordinates $x,y,z$ are, as we see from (2),

$$
\gamma_ {y, x x} = - \gamma_ {x, x y} \equiv - a, \quad \gamma_ {y, x y} = - \gamma_ {x, x x} = \gamma_ {x, y y} \equiv - b.
$$

The class $D_{3h}$ is obtained from the class $D_3$ by adding a plane of symmetry (the xy-plane) perpendicular to the threefold axis. Reflection in this plane changes the sign of $z$ , and so $\gamma_{n,zt} = 0$ , so that only the term with the coefficient $b$ remains in (2).

The class $C_{2b}$ has a threefold axis and a plane of symmetry perpendicular to it. Reflection in this plane changes the sign of $z$ , and so all components $\gamma_{1,k}$ whose suffixes contain $z$ an odd number of times must be zero. Taking into account also the restrictions derived above which are imposed by the threefold axis of symmetry, we find that only the two components $\gamma_{n,m}$ and $\gamma_{c,c'}$ are not zero. These quantities must be complex conjugates in order that $\Phi$ should be real. Putting $2\gamma_{n,\pi n} = a - ib$ , $2\gamma_{\xi ,\xi \xi} = a + ib$ , we find

<!-- Source PDF p. 86 -->

$$
\tilde {\Phi} _ {\mathrm{pie}} = a [ 2 E _ {y} \sigma_ {x y} - E _ {x} (\sigma_ {x x} - \sigma_ {y y}) ] + b [ 2 E _ {x} \sigma_ {x y} + E _ {y} (\sigma_ {x x} - \sigma_ {y y}) ].\tag{3}
$$

Either a or b can be made to vanish by a suitable choice of the x and y axes.

<!-- Source footnote, PDF p. 85 -->
To avoid misunderstanding it should be recalled that, if we calculate the components of the strain tensor $u_{ik}$ by direct differentiation of the actual expression for $\tilde{\Phi}$ with respect to $g_{ik}$ , the derivatives with respect to components $\sigma_{ik}$ with $i \neq k$ give twice the corresponding components $u_{ik}$ , because the expressions $u_{ik} = -\tilde{c}\tilde{\Phi};\partial g_{ik}$ are essentially meaningful only as representing the fact that $d\tilde{\Phi} = -u_{ik}d\sigma_{ik}$ , and the terms containing the differentials of non-diagonal components of the symmetrical tensor $g_{ik}$ appear twice in the sum $u_{ik}d\sigma_{ik}$ .

<!-- Source footnote, PDF p. 85 -->
$^{1}$ In non-orthogonal coordinates such as $\zeta$ , $n_{i}$ , z the covariant and contravariant components of tensors must be distinguished. This should have done in returning to the original coordinates x, y, z: if the components $E_{i}$ and $\sigma_{u}$ transform contravariantly, then those of the tensor $\gamma_{i,ki}$ transform covariantly. We avoid this necessity, however, by obtaining the required relations between the components $\gamma_{\cdot,ki}$ in the coordinates x, y, z directly from the form of the scalar combination (2).

---
