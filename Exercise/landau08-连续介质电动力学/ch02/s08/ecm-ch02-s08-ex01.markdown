## 题面

> [中文第 8 卷 · §8 · 第 1 题 · 原书 PDF 第 73 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s08-problems.tex) / [英文第 8 卷 · §8 · 第 1 题 · 原书 PDF 第 56 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s08-problems.tex)

一个介电常量为 $\varepsilon$ 的旋转椭球置于真空中的均匀电场内。求外电场对椭球施加的力矩。

## 解答

### 解题思路

把外电场分解为沿对称轴和垂直于对称轴的分量。两个方向的退极化系数不同，感应偶极矩的两个分量因此有不同的比例系数，再用偶极矩与外场的叉积求力矩。

### 感应偶极矩与力矩

取高斯单位制，记均匀外场为 $\mathbf E_0$，椭球体积为 $V$，对称轴方向的单位矢量为 $\mathbf u$。对称轴没有指定正向，可以选取 $0\leq\alpha\leq\pi/2$，其中 $\alpha$ 是 $\mathbf u$ 与 $\mathbf E_0$ 的夹角。取 $\mathbf v$ 为外场在垂直于对称轴的平面内的投影方向，则

$$
\mathbf E_0=E_0(\cos\alpha\,\mathbf u+\sin\alpha\,\mathbf v).
$$

设对称轴方向的退极化系数为 $n$，两个横向系数相等。由三个主轴方向的系数之和为 $1$，每个横向系数为 $n_\perp=(1-n)/2$。沿任一主轴 $i$，内部均匀电场满足 $E_i=E_{0i}-4\pi n_i P_i$，其中 $P_i=(\varepsilon-1)E_i/(4\pi)$ 是极化强度分量。于是偶极矩分量为

$$
p_i=VP_i=\beta_i E_{0i},\qquad
\beta_i=\frac{V}{4\pi}\frac{\varepsilon-1}{1+n_i(\varepsilon-1)}.
$$

代入 $\mathbf K=\mathbf p\times\mathbf E_0$，得到

$$
\mathbf K=(\beta_\parallel-\beta_\perp)E_0^2
\cos\alpha\sin\alpha\,(\mathbf u\times\mathbf v).
$$

两个系数的差为

$$
\begin{aligned}
\beta_\parallel-\beta_\perp
&=\frac{V(\varepsilon-1)^2}{4\pi}
\frac{n_\perp-n}
{[1+n(\varepsilon-1)][1+n_\perp(\varepsilon-1)]}\\
&=\frac{V(\varepsilon-1)^2(1-3n)}
{4\pi(n\varepsilon+1-n)[(1-n)\varepsilon+1+n]}.
\end{aligned}
$$

因此力矩大小为

$$
\boxed{
K=\frac{V E_0^2(\varepsilon-1)^2|1-3n|\sin 2\alpha}
{8\pi(n\varepsilon+1-n)[(1-n)\varepsilon+1+n]}.
}
$$

当 $0<\alpha<\pi/2$ 时，绕 $\mathbf u\times\mathbf v$ 的正向转动会使 $\mathbf u$ 转向外场。长旋转椭球有 $n<1/3$，力矩使 $\alpha$ 减小，对称轴趋于平行外场。扁旋转椭球有 $n>1/3$，力矩使 $\alpha$ 增大，对称轴趋于垂直外场。球的三个退极化系数相等，力矩为零。

### 导电椭球的极限

对于固定形状且 $0<n<1$ 的椭球，令 $\varepsilon\to\infty$，分母中两个含 $\varepsilon$ 的因子的乘积趋近于 $n(1-n)\varepsilon^2$，所以

$$
\boxed{
K_{\mathrm{导体}}=\frac{|1-3n|}{8\pi n(1-n)}\,VE_0^2\sin 2\alpha.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to the general formula (16.13), the torque on an ellipsoid is $\mathbf{K} = \mathcal{P}\times \mathcal{E}$ , where $\mathcal{P}$ is the dipole moment of the ellipsoid. In a spheroid, the vector $\mathcal{P}$ is in a plane passing through the axis of symmetry and the direction of $\mathcal{E}$ . The torque is perpendicular to this plane, and a calculation of its magnitude from formulae (8.10) gives

$$
K = \frac {(\varepsilon - 1) ^ {2} | 1 - 3 n | \mathfrak {E} ^ {2} V \sin 2 \alpha}{8 \pi [ n \varepsilon + 1 - n ] [ (1 - n) \varepsilon + 1 + n ]},
$$

where $\alpha$ is the angle between the direction of $\mathfrak{G}$ and the axis of symmetry of the spheroid, and $n$ is the depolarizing factor along the axis (so that the depolarizing factors in the directions perpendicular to the axis are $\frac{1}{2} (1 - n)$ ). The torque is directed so that it tends to turn the axis of symmetry of a prolate ( $n < \frac{1}{3}$ ) or oblate ( $n > \frac{1}{3}$ ) ellipsoid parallel or perpendicular to the field respectively.

For a conducting ellipsoid ( $\varepsilon \rightarrow \infty$ ) we have

$$
K = \frac {| 1 - 3 n |}{8 \pi n (1 - n)} V \mathfrak {E} ^ {2} \sin 2 \alpha .
$$

---
