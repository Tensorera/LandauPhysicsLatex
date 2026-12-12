## 题面

> [中文第 8 卷 · §43 · 第 4 题 · 原书 PDF 第 211 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s43-problems.tex) / [英文第 8 卷 · §43 · 第 4 题 · 原书 PDF 第 166 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s43-problems.tex)

单轴铁磁晶体的两个磁畴沿易磁化轴反向磁化。若畴壁内的磁化始终沿这条轴，并通过磁化强度的大小减至零再增大而反向，求畴壁的表面张力。在 $H=0$ 时，自由能对磁化强度的依赖采用式（39.3）中适用于居里点附近的展开。

## 解答

### 解题思路

把沿易轴的磁化分量 $M(x)$ 当作有正有负的标量。表面张力是局域自由能相对于均匀磁畴的超额值与梯度能之和。两端的磁化及自由能都已知，可用它们确定欧拉方程第一积分中的常数。

### 自由能与畴壁剖面

取易轴为 $z$ 轴，畴壁法线为 $x$ 轴，写成 $\boldsymbol M=M(x)\hat{\boldsymbol z}$。这一构型中 $\nabla\cdot\boldsymbol M=0$，而且畴壁法向的磁化分量为零。取温度在居里点以下且靠近居里点，局域自由能与最低阶梯度项合为

$$
F=F_0-|A|M^2+BM^4+\frac{\alpha_1}{2}(M')^2,
\qquad B>0,\quad \alpha_1>0,
$$

其中撇号表示对 $x$ 求导。均匀磁畴的平衡磁化为 $\pm M_0$，满足 $M_0^2=|A|/(2B)$。减去均匀磁畴的自由能密度后，局域项成为 $B(M^2-M_0^2)^2$。令 $m=M/M_0$，表面张力泛函为

$$
\gamma[m]=\frac{M_0^2}{2}\int_{-\infty}^{\infty}
\left[|A|(1-m^2)^2+\alpha_1(m')^2\right]\,\mathrm dx,
\qquad m(\pm\infty)=\pm1,\quad m'(\pm\infty)=0.
$$

这里 $m$ 是有符号的无量纲标量。材料中的括注 $m\ne 1$ 若理解为边界限制，就会与 $m(+\infty)=1$ 冲突。下面的解在有限 $x$ 处满足 $|m|<1$，在无穷远取相应的极限值。

欧拉方程为 $\alpha_1m''=2|A|m(m^2-1)$。两边乘以 $m'$ 并积分，利用远处的边界条件，得到

$$
\frac{\alpha_1}{2}(m')^2-\frac{|A|}{2}(1-m^2)^2=0.
$$

连接 $-1$ 与 $+1$ 的剖面取递增支。令 $x_0$ 为 $m=0$ 的壁心，分离变量可得

$$
\operatorname{artanh}m=\frac{x-x_0}{\ell},
\qquad
M(x)=M_0\tanh\frac{x-x_0}{\ell},
\qquad
\ell=\sqrt{\frac{\alpha_1}{|A|}}.
$$

### 表面张力

沿此剖面，局域超额自由能与梯度能逐点相等。两项之和也恰好达到由平方项 $\bigl(\sqrt{\alpha_1}\,m'-\sqrt{|A|}(1-m^2)\bigr)^2\ge 0$ 给出的积分下界，因此该剖面在指定边界条件下使自由能最小。用 $\mathrm dx=\ell\,\mathrm dm/(1-m^2)$ 换元，

$$
\gamma
=M_0^2|A|\ell\int_{-1}^{1}(1-m^2)\,\mathrm dm
=\frac{4}{3}M_0^2\sqrt{\alpha_1|A|}.
$$

若将壁能记为 $M_0^2\Delta$，则 $\Delta=\frac43\sqrt{\alpha_1|A|}$。系数 $\alpha_1$ 的量纲为 $|A|$ 乘长度的平方，因此 $\gamma$ 的量纲为能量除以面积。接近居里点时，若刻画偏离易轴代价的各向异性系数 $\beta$ 满足 $\beta/|A|\to\infty$，改变磁化大小所付出的局域自由能代价相对较小，这种畴壁便可能出现。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Throughout the transition layer, $M_{z}$ is equal to $M$ , and varies in the $x$ -direction, which is perpendicular to the wall plane. The free energy density is, taking into account the non-uniformity energy,

$$
F = F _ {0} - | A | M ^ {2} + B M ^ {4} + \frac {1}{2} \alpha_ {1} M ^ {\prime 2}.\tag{1}
$$

The equilibrium value of the magnetization within the domains is here denoted by $M_0$ : $M_0^2 = |A| / 2B$ ; see (39.5). With $m = M / M_0$ ( $m \neq 1$ ), we can write the free energy of the wall as

$$
\frac {1}{2} | A | M _ {0} ^ {2} \int_ {- \infty} ^ {\infty} [ (1 - m ^ {2}) ^ {2} + (\alpha_ {1} / | A |) m ^ {\prime 2} ] \mathrm{d} x;
$$

the additive constant in $F$ is chosen so that $F$ is zero within the domains. This integral is to be minimized with the boundary conditions $m(+\infty) = 1$ , $m(-\infty) = -1$ , $m'(\pm \infty) = 0$ . The first integral of Euler's equation for this

<!-- Source PDF p. 167 -->

variational problem is $(\alpha_{1} / |A|)m^{\prime 2} = (1 - m^{2})^{2}$ . Hence

$$
m (x) = \tanh \sqrt {(| A | / \alpha_ {1})} x,
$$

and the calculation of the integral gives for the surface tension $M_{0}^{2}\Delta$ the value

$$
\Delta = \frac {4}{3} \sqrt {(\alpha_ {1} | A |)}.\tag{2}
$$

This wall structure can in principle occur sufficiently close to the Curie point (if $\beta/|A|$ tends to infinity as $T \rightarrow T_{c}$ ), where a change in the magnitude of M becomes energetically more favourable than a deviation of M from the direction of easy magnetization.

---
