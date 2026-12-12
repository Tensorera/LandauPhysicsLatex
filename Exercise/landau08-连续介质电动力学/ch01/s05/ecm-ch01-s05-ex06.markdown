## 题面

> [中文第 8 卷 · §5 · 第 6 题 · 原书 PDF 第 61 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex) / [英文第 8 卷 · §5 · 第 6 题 · 原书 PDF 第 47 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex)

求带电球形液滴的稳定性条件（瑞利，1882）。按高斯单位制，取真空中的孤立导电液滴，形变时总电荷和液体体积保持不变。考察小形变的稳定性，并比较液滴分成两个等大、等电荷液滴前后的能量。

## 解答

### 解题思路

在体积和电荷固定时，形变通常会增加表面积，也可能增大电容并降低静电能。把两项能量都展开到形变的二阶，便可找出最先失稳的形变模式。等分成两滴是有限形变，可直接比较两种构型的能量。

### 固定体积时的面积和电容

记原半径为 $R$，总电荷为 $e$，表面张力系数为 $\alpha$。能量为 $U=e^2/(2C)+\alpha S$，其中 $C$ 是电容，$S$ 是表面积。用球谐函数分解线性形变，先考虑任意一个次数为 $\ell$ 的实球谐函数 $Y$。设形变后的表面为

$$
r_s=R(1+sY+s^2G),\qquad |s|\ll1,
$$

其中 $G$ 是为了维持体积而引入的二阶修正，$\langle\cdot\rangle$ 表示球面角平均。对 $\ell\ge 1$ 有 $\langle Y\rangle=0$。将体积积分中的 $r_s^3$ 展开到二阶，得 $\langle G\rangle=-\langle Y^2\rangle$。

记 $\nabla_\Omega$ 为单位球面上的梯度。面积元展开为

$$
dS=R^2\left[1+2sY+s^2\left(2G+Y^2+\frac12|\nabla_\Omega Y|^2\right)\right]d\Omega.
$$

利用球谐函数的关系 $\langle|\nabla_\Omega Y|^2\rangle=\ell(\ell+1)\langle Y^2\rangle$，得到

$$
S-4\pi R^2
=2\pi R^2(\ell-1)(\ell+2)s^2\langle Y^2\rangle+O(s^3).
$$

求电容时，暂将液滴表面电势取为 $1$，无穷远处取为零。这时远处电势中 $1/r$ 项的系数就是电容。满足外部拉普拉斯方程的一阶电势为

$$
\varphi=\frac{R}{r}+s\left(\frac{R}{r}\right)^{\ell+1}Y
+s^2\varphi_2+O(s^3).
$$

在实际表面 $r_s$ 上，前两项之和为 $1-s^2(G+\ell Y^2)+O(s^3)$，所以 $\varphi_2(R)=G+\ell Y^2$。只有这个边界值的球面平均产生 $1/r$ 项。因此

$$
C=R\left[1+(\ell-1)s^2\langle Y^2\rangle\right]+O(s^3).
$$

### 小形变的瑞利阈值

将面积和电容代回固定电荷时的能量，二阶能量变化为

$$
\Delta U^{(2)}
=(\ell-1)s^2\langle Y^2\rangle
\left[2\pi\alpha R^2(\ell+2)-\frac{e^2}{2R}\right].
$$

固定体积排除了独立的 $\ell=0$ 形变，$\ell=1$ 对应整体平移。不同球谐模态在二阶能量中按正交性解耦，因此只需检查各个 $\ell\ge2$。方括号随 $\ell$ 增大，最先失稳的是 $\ell=2$。其中轴对称的 $P_2(\cos\theta)$ 模态就是球向旋转椭球的变形。于是二阶能量对所有小形变都严格为正的条件为

$$
\boxed{e^2<16\pi\alpha R^3}.
$$

等号处二阶形变模态的恢复力消失。超过阈值时，足够小的二阶角向形变就能降低能量。

### 与两个等大液滴的能量比较

两个子滴各带电 $e/2$，体积守恒给出各自半径 $R/2^{1/3}$。当它们相距足够远、相互作用能可忽略时，记 $t=2^{1/3}$，则分裂后的总能量与原能量分别为

$$
U_{\rm two}=\frac{e^2}{2R}\frac{t}{2}+4\pi\alpha R^2t,
\qquad
U_{\rm one}=\frac{e^2}{2R}+4\pi\alpha R^2.
$$

表面积增加，而静电自能减小。要求这两个远离的等大液滴具有更高的总能量，即 $U_{\rm two}>U_{\rm one}$，得到

$$
\boxed{e^2<16\pi\alpha R^3\,\frac{2^{1/3}-1}{2-2^{1/3}}
\simeq 0.351\,\bigl(16\pi\alpha R^3\bigr)}.
$$

这个有限形变的能量比较只涉及指定的等分终态。在两个阈值之间，远离的等分终态能量较低，而球形液滴对无穷小形变仍有恢复力。分裂过程的能垒不能由这两个终态的能量差求出。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The sum of the electrostatic and surface energies of the drop is $\mathcal{U} = e^2 / 2C + aS$ , where $\alpha$ is the surface-tension coefficient of the liquid, C the capacitance of the drop and S its surface area. Instability occurs (with increasing $e$ ) with respect to deformation of the sphere into a spheroid, and does so when $\mathcal{U}$ becomes a decreasing function of the eccentricity (for a given volume). The spherical shape always corresponds to an extremum of $\mathcal{U}$ ; the stability condition is therefore $[c^3\mathcal{U} / c(a - b)^3]_{a = g > 0}$ , where $a$ and $b$ are the semiaxes of the spheroid, and the differentiation is carried out with $ab^2 =$ constant. Using the formula for the surface of a spheroid and (4.18) for its capacitance, we find after a somewhat lengthy calculation $e^3 < 16na^2\alpha$ .

This condition ensures stability of the drop with respect to small deformations. It is found to be weaker than the condition for stability with respect to large deformations that divide the drop into two equal drops with charge $\frac{1}{2}e$ and radius $a/2^{1/3}$ .

$$
e ^ {2} <   1 6 \pi a ^ {3} \alpha (2 ^ {1 / 3} - 1) / (2 - 2 ^ {1, 3}) = 0. 3 5 \times 1 6 \pi a ^ {3} \alpha .
$$

---
