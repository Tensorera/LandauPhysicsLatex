## 题面

> [中文第 8 卷 · §2 · 第 3 题 · 原书 PDF 第 26 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s02-problems.tex) / [英文第 8 卷 · §2 · 第 3 题 · 原书 PDF 第 21 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s02-problems.tex)

两个导体各自孤立时的电容分别为 $C_1$ 和 $C_2$。它们相距 $r$，且 $r$ 远大于两个导体的线度。求这两个导体组成的系统的电容系数 $C_{ab}$。采用高斯单位制。

## 解答

### 解题思路

给定电荷时，远处导体产生的电势可以先用点电荷的电势近似。这直接给出逆电容矩阵的非对角元，再反演矩阵就能看出远处导体对 $C_{11}$ 和 $C_{22}$ 的首项修正。

### 远距离下的逆电容矩阵

令 $K_{ab}=(\mathbf C^{-1})_{ab}$，则 $\varphi_a=\sum_b K_{ab}e_b$。先令导体 $1$ 带电 $e_1$、导体 $2$ 的总电荷为零。导体 $1$ 的自身电势在首近似下为 $e_1/C_1$，而它在导体 $2$ 处产生的电势为 $e_1/r$。交换两导体的带电状态，可得到另一列系数。因此单极近似给出

$$
\mathbf K_0=
\begin{pmatrix}
1/C_1&1/r\\
1/r&1/C_2
\end{pmatrix}.
$$

这个近似的两个对角元都足以用来计算 $C_{aa}$ 的 $r^{-2}$ 修正。例如，求 $K_{11}$ 时，导体 $2$ 保持总电荷为零，其感应偶极矩由导体 $1$ 在那里产生的电场激发，量级为 $r^{-2}$。该偶极在导体 $1$ 处产生的电势又有一个 $r^{-2}$ 因子。因此在导体形状和尺寸固定时，$K_{11}$ 与 $1/C_1$ 的差从 $r^{-4}$ 阶起，$K_{22}$ 也有相同的误差阶数。

### 反演矩阵并确定保留的阶数

对 $\mathbf K_0$ 求逆，

$$
\mathbf K_0^{-1}
=
\frac{1}{1-C_1C_2/r^2}
\begin{pmatrix}
C_1&-C_1C_2/r\\
-C_1C_2/r&C_2
\end{pmatrix}.
$$

展开分母，保留所求的各项，得到

$$
\boxed{
\begin{aligned}
C_{11}&=C_1\left(1+\frac{C_1C_2}{r^2}\right)+O(r^{-3}),\\
C_{12}=C_{21}&=-\frac{C_1C_2}{r}+O(r^{-2}),\\
C_{22}&=C_2\left(1+\frac{C_1C_2}{r^2}\right)+O(r^{-3}).
\end{aligned}
}
$$

一般选取的距离参考点会使 $K_{12}$ 中出现 $r^{-2}$ 项。在高斯单位制中，$C_a$ 有长度量纲，所以 $C_1C_2/r^2$ 无量纲。$C_{12}<0$ 也符合感应电荷的符号，例如只升高导体 $2$ 的电势时，保持接地的导体 $1$ 会感生负电荷。

若 $r$ 取为两导体各自孤立带电时的电荷中心之间的距离，误差可再降一阶。具体说，设 $d\mu_i$ 是第 $i$ 个孤立导体的平衡电荷分布归一化到总电荷为一后的分布。由库仑核的对称性，导体 $i$ 的恒定电势等于自身总电荷除以 $C_i$，再加上外来电势对 $d\mu_i$ 的平均值。因此，$K_{12}$ 的直接贡献可由两份孤立分布间的平均库仑核求得。若 $\mathbf r$ 连接两个参考点，$\boldsymbol\xi_i$ 是相对各参考点的位移，则

$$
\frac{1}{|\mathbf r+\boldsymbol\xi_2-\boldsymbol\xi_1|}
=
\frac{1}{r}
-\frac{\hat{\mathbf r}\cdot(\boldsymbol\xi_2-\boldsymbol\xi_1)}{r^2}
+O(r^{-3}).
$$

参考点取在电荷中心时，$\int \boldsymbol\xi_i\,d\mu_i=0$，所以 $r^{-2}$ 项的平均值为零。相互极化也不会产生这一阶的贡献。此时 $K_{12}=1/r+O(r^{-3})$，上述 $C_{12}$ 的余项为 $O(r^{-3})$，两个对角元的余项为 $O(r^{-4})$。对球形导体，这些电荷中心就是几何中心。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If conductor 1 has a charge $e_1$ , and conductor 2 is uncharged, then in the first approximation $\phi_1 = e_1 / C_1$ , $\phi_2 = e_1 / r$ ; here we neglect the variation of the field over conductor 2 and its polarization. Thus $C^{-1}_{11} = 1 / C_1$ , $C^{-1}_{12} = 1 / r$ , and similarly $C^{-1}_{22} = 1 / C_2$ . Hence we find†

$$
C _ {1 1} = C _ {1} \left(1 + \frac {C _ {1} C _ {2}}{r ^ {2}}\right), \quad C _ {1 2} = - \frac {C _ {1} C _ {2}}{r}, \quad C _ {2 2} = C _ {2} \left(1 + \frac {C _ {1} C _ {2}}{r ^ {2}}\right).
$$

<!-- Source footnote, PDF p. 21 -->
† The subsequent terms in the expansion are in general of order (in 1/r) one higher than those given. If, however, r is taken as the distance between the “centres of charge” of the two bodies (for spheres, between the geometrical centres), then the order of the subsequent terms is two higher.

---
