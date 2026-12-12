## 题面

> [中文第 7 卷 · §47 · 第 1 题 · 原书 PDF 第 222 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s47-problems.tex)

在层状相液晶的三个弹性模量 $A$、$B$、$C$ 的比例任意时，求声波的相速度。

## 解答

### 解题思路

斜向传播时，密度变化和层间距变化都能提供回复力，并通过模量 $C$ 耦合。把速度分解为波矢与层法线所在平面内的两个分量，求对应的两个 $c^2$ 本征值。

### 建立无耗散声波方程

取层法线 $\boldsymbol n=\hat{\boldsymbol z}$，令 $\rho$ 为平衡质量密度，$r=\rho'/\rho$ 为相对密度扰动，$u$ 为层沿 $z$ 方向的位移。在线性声波近似下，层间应变为 $e=\partial_z u$。按题中的模量约定，声学弹性能密度为

$$
F=\frac{\rho}{2}\bigl(Ar^2+2Cre+Be^2\bigr).
$$

质量守恒和无逾渗时层随流体运动的条件分别给出

$$
\partial_t r=-\nabla\cdot\boldsymbol v,
\qquad
\partial_t u=v_z.
$$

相应的线性动量方程为

$$
\partial_t\boldsymbol v
=-\nabla(Ar+Ce)+\boldsymbol n\,\partial_z(Cr+Be).
$$

两个力项的符号可由弹性能的变化率核对。将 $\partial_t r=-\nabla\cdot\boldsymbol v$ 和 $\partial_t e=\partial_zv_z$ 代入 $\partial_t F$ 并分部积分，弹性能变化率与这两个力所做的功正好相反。再将动量方程对时间求导，消去 $r$ 和 $u$，得到

$$
\partial_t^2\boldsymbol v
=A\nabla(\nabla\cdot\boldsymbol v)-C\nabla\partial_zv_z
+\boldsymbol n\left[-C\partial_z(\nabla\cdot\boldsymbol v)
+B\partial_z^2v_z\right].
$$

这里求的是长波声速，层的弯曲回复力在位移方程中从四阶空间导数开始，对有限的长波声速没有贡献。

### 求两支声波的相速度

取平面波 $\exp(\mathrm i\boldsymbol k\cdot\boldsymbol r-\mathrm i\omega t)$，将 $\boldsymbol k$ 选在 $xz$ 平面。设 $\theta$ 为 $\boldsymbol k$ 与 $z$ 轴的夹角，则 $k_x=k\sin\theta$、$k_z=k\cos\theta$。对于 $\omega\ne0$ 的声波，$y$ 分量方程给出 $v_y=0$。令 $c=\omega/k$，其余两个分量满足

$$
c^2
\begin{pmatrix}v_x\\v_z\end{pmatrix}
=
\begin{pmatrix}
A\sin^2\theta & (A-C)\sin\theta\cos\theta\\
(A-C)\sin\theta\cos\theta & (A+B-2C)\cos^2\theta
\end{pmatrix}
\begin{pmatrix}v_x\\v_z\end{pmatrix}.
$$

矩阵的迹为 $S=A+(B-2C)\cos^2\theta$，行列式为

$$
P
=\bigl[A(A+B-2C)-(A-C)^2\bigr]\sin^2\theta\cos^2\theta
=(AB-C^2)\sin^2\theta\cos^2\theta.
$$

所以声速满足 $c^4-Sc^2+P=0$。取相速度的正值，较快和较慢的两支分别为

$$
\boxed{
c_1=\sqrt{\frac{S+\sqrt{S^2-4P}}{2}},
\qquad
c_2=\sqrt{\frac{S-\sqrt{S^2-4P}}{2}}.
}
$$

对于弹性稳定的液晶，$A>0$、$B>0$ 且 $AB>C^2$，两支在斜向传播时都有正的 $c^2$。当波矢在层面内时，$\theta=\pi/2$，得到 $c_1=\sqrt A$、$c_2=0$。当波矢垂直层面时，$\theta=0$，得到 $c_1=\sqrt{A+B-2C}$、$c_2=0$。这两个特殊方向上的 $c_2=0$ 表示慢支没有与 $k$ 成正比的传播频率，须保留耗散或更高阶的弹性项来确定它的运动。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解: 将方程(47.3)对 t 求导并借助式(47.1), (47.2)消去 $\partial\rho^{\prime}/\partial t$ 与 $\partial u/\partial t$ ，我们得到方程

$$
\frac {\partial^ {2} \boldsymbol {v}}{\partial t ^ {2}} = A \nabla (\nabla \cdot \boldsymbol {v}) - C \nabla \frac {\partial v _ {z}}{\partial z} + \boldsymbol {n} \left[ - C \frac {\partial}{\partial z} (\nabla \cdot \boldsymbol {v}) + B \frac {\partial^ {2} v _ {z}}{\partial z ^ {2}} \right].
$$

对于 $v \propto \exp(i\boldsymbol{k} \cdot \boldsymbol{r} - i\omega t)$ 的平面波, 上面的方程化为

$$
- \omega^ {2} \boldsymbol {v} = - A \boldsymbol {k} (\boldsymbol {k} \cdot \boldsymbol {v}) + C \boldsymbol {k} k _ {z} v _ {z} + \boldsymbol {n} \left[ C k _ {z} (\boldsymbol {k} \cdot \boldsymbol {v}) - B k _ {z} ^ {2} \boldsymbol {v} _ {z} \right].\tag{1}
$$

令波矢 $k$ 位于 $xz$ 平面. 这时由(1)得出, 速度 $\pmb{v}$ 也位于同一平面, 而方程的 $x$ 分量和 $z$ 分量给出由以下两个方程构成的方程组:

$$
v _ {z} \left[ c ^ {2} - (A + B - 2 C) \cos^ {2} \theta \right] + v _ {x} (C - A) \sin \theta \cos \theta = 0,
$$

$$
v _ {z} (C - A) \sin \theta \cos \theta + v _ {x} [ c ^ {2} - A \sin^ {2} \theta ] = 0,
$$

其中 $c = \omega / k$ 为波速, $\theta$ 为 $k$ 与 $z$ 轴间的夹角. 令这个方程组的行列式为零, 我们得到色散方程

$$
c ^ {4} - c ^ {2} \left[ A + (B - 2 C) \cos^ {2} \theta \right] + (A B - C ^ {2}) \sin^ {2} \theta \cos^ {2} \theta = 0.
$$

这个 $c^2$ 的二次方程的较大根和较小根分别确定波速 $c_1$ 和 $c_2$ . 特别是

$$
c _ {1} = \left\{ \begin{array}{l l} A ^ {1 / 2} & (\theta = \pi / 2), \\ (A + B - 2 C) ^ {1 / 2} & (\theta = 0). \end{array} \right.
$$

而在这些方向上 $c_{2}$ 趋于零.

---
