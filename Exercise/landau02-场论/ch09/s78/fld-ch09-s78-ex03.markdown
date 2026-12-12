## 题面

> [中文第 2 卷 · §78 · 第 3 题 · 原书 PDF 第 257 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex) / [英文第 2 卷 · §78 · 第 3 题 · 原书 PDF 第 230 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex)

一个电偶极子在力学上是转子。求它散射光的总有效截面。设入射波的角频率 $\omega$ 远大于转子的自由转动角频率 $\Omega_0$，初始偶极矩的各个空间取向等概率。采用高斯单位制和弱波的电偶极近似。

## 解答

### 解题思路

入射电场通过力矩改变偶极矩的方向，只有垂直于偶极矩的电场分量能驱动转动。先由转动方程求出偶极矩的二阶导数，再对初始取向平均，就能用电偶极总辐射功率求截面。

### 求入射场驱动的电偶极辐射

记 $\boldsymbol d$ 为偶极矩，$d=|\boldsymbol d|$ 固定，$J$ 为绕垂直于偶极轴的转轴的转动惯量，$\boldsymbol\Omega$ 为角速度。入射电场 $\boldsymbol E$ 产生力矩 $\boldsymbol d\times\boldsymbol E$，所以

$$
J\dot{\boldsymbol\Omega}=\boldsymbol d\times\boldsymbol E,\qquad
\dot{\boldsymbol d}=\boldsymbol\Omega\times\boldsymbol d.
$$

对第二式求导得到 $\dot{\boldsymbol\Omega}\times\boldsymbol d+\boldsymbol\Omega\times(\boldsymbol\Omega\times\boldsymbol d)$。后项是角速度的二次项。由 $\omega\gg\Omega_0$，可在一个光学周期内忽略自由转动对高频响应的影响，并在线性响应中略去受迫角速度的平方。令 $\hat{\boldsymbol d}=\boldsymbol d/d$ 表示该周期内的参考取向，则受迫二阶导数为

$$
\ddot{\boldsymbol d}
\simeq\frac{(\boldsymbol d\times\boldsymbol E)\times\boldsymbol d}{J}
=\frac{d^2}{J}
\bigl[\boldsymbol E-\hat{\boldsymbol d}(\hat{\boldsymbol d}\cdot\boldsymbol E)\bigr].
$$

### 对偶极取向平均

取向均匀给出 $\langle\hat d_i\hat d_j\rangle_{\mathrm{or}}=\delta_{ij}/3$。因此在给定瞬时电场下，

$$
\left\langle|\ddot{\boldsymbol d}|^2\right\rangle_{\mathrm{or}}
=\frac{d^4}{J^2}
\left(|\boldsymbol E|^2-\frac{|\boldsymbol E|^2}{3}\right)
=\frac{2d^4}{3J^2}|\boldsymbol E|^2.
$$

电偶极总辐射功率为 $2|\ddot{\boldsymbol d}|^2/(3c^3)$，入射平面波的能流为 $c|\boldsymbol E|^2/(4\pi)$。对一个光学周期取平均后，两者含有同一个 $\langle|\boldsymbol E|^2\rangle$ 因子，故

$$
\boxed{\sigma=\frac{16\pi d^4}{9c^4J^2}.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Because of the condition $\omega\gg\Omega_{0}$ , we can neglect the free rotation of the rotator, and consider only the forced rotation under the action of the moment of the forces $d\times E$ exerted on it by the scattered wave. The equation for this motion is: $J\dot{\Omega}=d\times E$ , where J is the moment of inertia of the rotator and $\Omega$ is the angular velocity of rotation. The change in the dipole moment vector, as it rotates without changing its absolute value, is given by the formula $d=\Omega\times d$ . From these two equations, we find (omitting the quadratic term in the small quantity $\Omega$ ):

$$
\ddot {\mathbf {d}} = \frac {1}{J} (\mathbf {d} \times \mathbf {E}) \times \mathbf {d} = \frac {1}{J} [ \mathbf {E} d ^ {2} - (\mathbf {E} \cdot \mathbf {d}) \mathbf {d} ].
$$

Assuming that all orientations of the dipole in space are equally probable, and averaging $\mathbf{d}^2$ over them, we find for the total effective cross-section,

$$
\sigma = \frac {1 6 \pi d ^ {4}}{9 c ^ {4} J ^ {2}}.
$$

[Source: The Classical Theory of Fields, §78, Problem 3, English PDF p. 230.]

---
