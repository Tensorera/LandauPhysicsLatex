## 题面

> [中文第 7 卷 · §10 · 第 3 题 · 原书 PDF 第 56 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s10-problems.tex) / [英文第 7 卷 · §10 · 第 1 题 · 原书 PDF 第 53 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s10-problems.tex)

试确定立方晶体的拉伸模量，即杨氏模量，随拉伸方向的变化。取坐标轴沿晶体的棱边，记 $\lambda_1=\lambda_{xxxx}$、$\lambda_2=\lambda_{xxyy}$、$\lambda_3=\lambda_{xyxy}$。

## 解答

### 解题思路

沿任意方向拉伸侧面自由的细杆，均匀应力由杆轴方向和端面拉应力唯一确定。先由立方晶体的应力–应变关系求出各应变分量，再把应变投影到杆轴上，就能得到纵向伸长与拉应力之比。

### 由单轴应力求应变

设杆轴的单位矢量为 $\mathbf n=(n_x,n_y,n_z)$，端面的单位面积拉力为 $p$。端面条件为 $\sigma_{ik}n_k=pn_i$，侧面自由意味着对任意垂直于 $\mathbf n$ 的矢量 $\mathbf t$，有 $\sigma_{ik}t_k=0$。因此，杆内均匀应力为

$$
\sigma_{ik}=p n_i n_k.
$$

记 $\Theta=u_{xx}+u_{yy}+u_{zz}$。由立方晶体的弹性能对各应变分量求变分，得到

$$
\sigma_{ii}=(\lambda_1-\lambda_2)u_{ii}+\lambda_2\Theta
\quad\text{（此式对 \(i\) 不求和）},\qquad
\sigma_{ij}=2\lambda_3u_{ij}\quad(i\ne j).
$$

其中剪切能密度对独立变量 $u_{ij}$ 的导数为 $4\lambda_3u_{ij}$。在 $\mathrm dF=\sum_{i,j}\sigma_{ij}\,\mathrm du_{ij}$ 中，同一个剪切变量出现两次，所以剪切应力是该导数的一半。

三个法向应力相加，并用 $\sum_i n_i^2=1$，得到 $(\lambda_1+2\lambda_2)\Theta=p$。代回即可统一写出全部应变分量

$$
u_{ii}=\frac{p}{\lambda_1-\lambda_2}
\left(n_i^2-\frac{\lambda_2}{\lambda_1+2\lambda_2}\right)
\quad\text{（对 \(i\) 不求和）},\qquad
u_{ij}=\frac{p n_i n_j}{2\lambda_3}\quad(i\ne j).
$$

### 求方向公式及极值

小应变下，沿 $\mathbf n$ 的材料线元的相对伸长为 $\varepsilon_\parallel=\sum_{i,j}u_{ij}n_i n_j$。由 $p=E(\mathbf n)\varepsilon_\parallel$，有

$$
\frac{1}{E(\mathbf n)}
=\frac{\displaystyle\sum_i n_i^4-\frac{\lambda_2}{\lambda_1+2\lambda_2}}
{\lambda_1-\lambda_2}
+\frac{1}{\lambda_3}\sum_{i<j}n_i^2n_j^2.
$$

令 $S=n_x^2n_y^2+n_x^2n_z^2+n_y^2n_z^2$。利用 $\sum_i n_i^4=1-2S$，得到

$$
\boxed{
\frac{1}{E(\mathbf n)}
=\frac{\lambda_1+\lambda_2}
{(\lambda_1-\lambda_2)(\lambda_1+2\lambda_2)}
+\left(\frac{1}{\lambda_3}-\frac{2}{\lambda_1-\lambda_2}\right)S.
}
$$

棱边方向仅有一个方向余弦非零，故 $S=0$，是 $S$ 的最小值。由于 $\sum_i n_i^4\ge (\sum_i n_i^2)^2/3=1/3$，有 $S\le 1/3$，等号在 $n_x^2=n_y^2=n_z^2=1/3$ 时取得，对应立方体的空间对角线。对弹性能正定的晶体，$E$ 为正。因此，若 $S$ 的系数为正，棱边方向的 $E$ 最大、空间对角线方向的 $E$ 最小。系数为负时，两者的大小次序交换。系数为零时，$E$ 与方向无关。

沿棱边方向的模量为

$$
E_{\rm 棱边}=\frac{(\lambda_1-\lambda_2)(\lambda_1+2\lambda_2)}
{\lambda_1+\lambda_2}.
$$

例如沿 $z$ 轴拉伸时，$u_{xx}=u_{yy}=-\nu u_{zz}$，其中泊松比

$$
\nu=\frac{\lambda_2}{\lambda_1+\lambda_2}.
$$

由上一题的正定性条件，$\lambda_1+\lambda_2>0$。将 $-\lambda_1/2<\lambda_2<\lambda_1$ 代入这个关于 $\lambda_2$ 单调递增的比值，得到 $-1<\nu<1/2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the axes of co-ordinates along the three axes of the fourth order. Let the axis of a rod cut from the crystal be in the direction of the unit vector $\mathbf{n}$ . The stress tensor $\sigma_{ik}$ in the extended rod must satisfy the following conditions: when $\sigma_{ik}$ is multiplied by $n_i$ , the resulting extension force must be parallel to $\mathbf{n}$ (condition at the ends of the rod); when it is multiplied by a vector perpendicular to $\mathbf{n}$ , the result must be zero (condition on the sides of the rod). Such a tensor must be of the form $\sigma_{ik} = pn_{i}n_{k}$ , where $p$ is the extension force per unit area of the ends of the rod. Calculating the components $\sigma_{ik}$ by means of the expression (10.9) for the free energy† and comparing them with the formulae $\sigma_{ik} = pn_{i}n_{k}$ , we find the components of the strain tensor to be

$$
u _ {x x} = p \frac {(c _ {1} + 2 c _ {2}) n _ {x} ^ {2} - c _ {2}}{(c _ {1} - c _ {2}) (c _ {1} + 2 c _ {2})}, \quad u _ {x y} = p n _ {x} n _ {y} / 2 c _ {3},
$$

and similarly for the remaining components. Here we have put $\lambda_{xxxx} = c_1$ , $\lambda_{xxyy} = c_2$ , $\lambda_{xyxy} = c_3$ .

The relative longitudinal extension of the rod is $u = (\mathrm{d}l' - \mathrm{d}l) / \mathrm{d}l$ , where $\mathrm{d}l'$ is given by formula (1.2) and $\mathrm{d}x_{i} / \mathrm{d}l = n_{i}$ . For small deformations this gives $u = u_{ik}n_{i}n_{k}$ . The YOUNG's modulus is determined by the coefficient of proportionality in $p = Eu$ , and is

$$
E = \left[ \frac {c _ {1} + c _ {2}}{(c _ {1} + 2 c _ {2}) (c _ {1} - c _ {2})} + \left(\frac {1}{c _ {3}} - \frac {2}{c _ {1} - c _ {2}}\right) \left(n _ {x} ^ {2} n _ {y} ^ {2} + n _ {x} ^ {2} n _ {z} ^ {2} + n _ {y} ^ {2} n _ {z} ^ {2}\right) \right] ^ {- 1}.
$$

E has extremum values in the directions of the edges (i.e. of the co-ordinate axes) and of the spatial diagonals of the cube.

† In calculating $\sigma_{ik}$ , the following fact must be borne in mind. If we effect the calculation, not directly from the formulae $\sigma_{ik} = \lambda_{iklm}u_{lm}$ , but by differentiation of the expression for the free energy with respect to the components of the tensor $u_{ik}$ , the derivatives with respect to $u_{ik}$ with $i \neq k$ give twice the values of the corresponding components $\sigma_{ik}$ . This is because the expressions $\sigma_{ik} = \partial F / \partial u_{ik}$ are meaningful only as indicating that $\mathrm{d}F = \sigma_{ik} \, \mathrm{d}u_{ik}$ ; in the sum $\sigma_{ik} \, \mathrm{d}u_{ik}$ , however, the term in the differential $\mathrm{d}u_{ik}$ for each component with $i \neq k$ of the symmetrical tensor $u_{ik}$ appears twice.

---
