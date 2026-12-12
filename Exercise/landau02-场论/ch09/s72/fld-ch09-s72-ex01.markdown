## 题面

> [中文第 2 卷 · §72 · 第 1 题 · 原书 PDF 第 229 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s72-problems.tex) / [英文第 2 卷 · §72 · 第 1 题 · 原书 PDF 第 204 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s72-problems.tex)

求局域电荷体系在近距离处的电四极辐射和磁偶极辐射的势。采用高斯单位制。设源的尺度为 $a$，观察点在源外，且 $a\ll R_0$、$a\ll\lambda$，其中 $R_0$ 是观察点到源区原点的距离，$\lambda$ 是特征波长。保留这一阶多极场的近区项。英文题面问的是场，下面也给出由两组势求场的公式。

## 解答

### 解题思路

在推迟势中，源点坐标同时影响传播距离和推迟时刻，所以应对整个推迟核作空间展开。矢势的一阶项由电流的一阶矩决定，将它分成对称、反对称和迹三部分，就能识别电四极势与磁偶极势。

### 展开推迟势并分解电流矩

设 $\mathbf X$ 为观察点的位置，$\mathbf x$ 为源点的位置，$R_0=|\mathbf X|$，$R=|\mathbf X-\mathbf x|$，$t'=t-R_0/c$。记 $\partial_\alpha=\partial/\partial X_\alpha$，重复的空间指标求和。矢势的一阶项为

$$
A^{(1)}_\alpha
=-\frac{1}{c}\partial_\beta
\left(\frac{S_{\alpha\beta}(t')}{R_0}\right),
\qquad
S_{\alpha\beta}(t)=\int x_\beta j_\alpha(\mathbf x,t)\,\mathrm d^3x.
$$

这是将推迟核视为 $\mathbf X-\mathbf x$ 的函数所得到的泰勒项。空间导数同时作用于 $1/R_0$ 和 $t'$。矢势的零阶项是 $\dot{\mathbf d}(t')/(cR_0)$，其中 $\mathbf d$ 是电偶极矩。现在只提取电四极和磁偶极部分。

设 $\rho_{\mathrm e}$ 为电荷密度，并定义

$$
Q_{\alpha\beta}=\int \rho_{\mathrm e}x_\alpha x_\beta\,\mathrm d^3x,\qquad
Q=Q_{\alpha\alpha},\qquad
D_{\alpha\beta}=3Q_{\alpha\beta}-\delta_{\alpha\beta}Q,
\qquad
\mathbf m=\frac{1}{2c}\int\mathbf x\times\mathbf j\,\mathrm d^3x.
$$

由连续性方程积分分部，得到 $\dot Q_{\alpha\beta}=S_{\alpha\beta}+S_{\beta\alpha}$。用 Levi-Civita 符号 $\epsilon_{\alpha\beta\gamma}$ 写出反对称部分，便有

$$
S_{\alpha\beta}
=\frac16\dot D_{\alpha\beta}
 +\frac16\delta_{\alpha\beta}\dot Q
 -c\epsilon_{\alpha\beta\gamma}m_\gamma.
$$

标势的电荷二阶矩项来自推迟核的二阶展开，等于 $\frac12\partial_\alpha\partial_\beta[Q_{\alpha\beta}(t')/R_0]$。它的迹项为 $\frac16\nabla^2[Q(t')/R_0]$。在源外，$\nabla^2[Q(t')/R_0]=\ddot Q(t')/(c^2R_0)$，所以标势和矢势的两个迹项合在一起是纯规范项，对电磁场的贡献为零。

### 电四极势、磁偶极势及其场

去掉迹项后，电四极势为

$$
A^{(Q)}_\alpha=-\frac{1}{6c}\partial_\beta
 \left(\frac{\dot D_{\alpha\beta}(t')}{R_0}\right),
\qquad
\varphi^{(Q)}=\frac16\partial_\alpha\partial_\beta
 \left(\frac{D_{\alpha\beta}(t')}{R_0}\right).
$$

磁偶极部分来自 $S_{\alpha\beta}$ 的反对称项，故

$$
\mathbf A^{(m)}=\nabla\times\frac{\mathbf m(t')}{R_0},
\qquad
\varphi^{(m)}=0.
$$

为写出电四极场，令 $F_\alpha=\partial_\beta[D_{\alpha\beta}(t')/R_0]$。由 $\mathbf E=-\nabla\varphi-c^{-1}\partial_t\mathbf A$、$\mathbf H=\nabla\times\mathbf A$ 得

$$
\mathbf E^{(Q)}
=\frac16\left(\frac{1}{c^2}\partial_t^2\mathbf F
-\nabla(\nabla\cdot\mathbf F)\right),
\qquad
\mathbf H^{(Q)}=-\frac{1}{6c}\nabla\times\partial_t\mathbf F.
$$

同样代入磁偶极势，得到

$$
\mathbf E^{(m)}=-\frac1c\nabla\times\frac{\dot{\mathbf m}(t')}{R_0},
\qquad
\mathbf H^{(m)}=\nabla\times\nabla\times\frac{\mathbf m(t')}{R_0}.
$$

这些导数式保留了近区项。例如，对任一分量 $f(t')$，沿径向微分给出 $-\dot f(t')/(cR_0)-f(t')/R_0^2$。英文转录在 $\mathbf H^{(m)}$ 中多了一个时间导数，在 $A^{(Q)}_\alpha$ 的系数中多了一个 $c$。前者由对 $\mathbf A^{(m)}$ 取旋度直接确定，后者由推迟矢势的 $1/c$ 前因子确定。

### 电四极势的频率分量

取时间约定 $e^{-i\omega t}$，令 $k=\omega/c$。推迟产生因子 $e^{ikR_0}$，时间微分产生因子 $-i\omega$，于是

$$
A_\alpha^{(Q,\omega)}
=\frac{ik}{6}D_{\alpha\beta}^{(\omega)}
 \partial_\beta\frac{e^{ikR_0}}{R_0},
\qquad
\varphi^{(Q,\omega)}
=\frac16D_{\alpha\beta}^{(\omega)}
 \partial_\alpha\partial_\beta\frac{e^{ikR_0}}{R_0}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Assuming, for brevity, that dipole radiation is not present, we have (see the calculation carried out in § 71)

$$
\mathbf {A} = \frac {1}{c} \int \mathbf {j} _ {t - \frac {R}{c}} \frac {d V}{R} \cong - \frac {1}{c} \int (\mathbf {r} \cdot \nabla) \frac {\mathbf {j} _ {t - \frac {R _ {0}}{c}}}{R _ {0}} d V
$$

where we have expanded in powers of $r = R_{0} - R$ . In contrast to what was done in § 71, the factor $1/R_{0}$ cannot here be taken out from under the differentiation sign. We take the differential operator out of the integral and rewrite the integral in tensor notation:

$$
A _ {\alpha} = - \frac {1}{c} \frac {\partial}{\partial X _ {\beta}} \int \frac {x _ {\beta} j _ {\alpha}}{R _ {0}} d V
$$

$(X_{\beta}$ are the components of the radius vector $\mathbf{R}_0$ ). Transforming from the integral to a sum over the charges, we find

$$
A _ {\alpha} = - \frac {1}{c} \frac {\partial}{\partial X _ {\beta}} \frac {\left(\sum e v _ {\alpha} x _ {\beta}\right) _ {t ^ {\prime}}}{R _ {0}}.
$$

In the same way as in § 71, this expression breaks up into a quadrupole part and a magnetic dipole part. The corresponding scalar potentials are calculated from the vector potentials in the same way as in the text. As a result, we obtain for the quadrupole radiation:

$$
A _ {\alpha} = - \frac {c}{6 c} \frac {\partial}{\partial X _ {\beta}} \frac {\dot {D} \alpha \beta}{R _ {0}}, \quad \phi = \frac {1}{6} \frac {\partial^ {2}}{\partial X _ {\alpha} \partial X _ {\beta}} \frac {D _ {\alpha \beta}}{R _ {0}},
$$

and for the magnetic dipole radiation:

$$
\mathbf {A} = \operatorname{curl} \frac {\mathfrak {m}}{R _ {0}}, \quad \phi = 0
$$

[all quantities on the right sides of the equations refer as usual to the time $t' = t - (R_{0}/c)$ ]. The field intensities for magnetic dipole radiation are:

$$
\mathbf {E} = - \frac {1}{c} \operatorname{curl} \frac {\dot {\mathfrak {m}}}{R _ {0}}, \quad \mathbf {H} = \operatorname{curl} \operatorname{curl} \frac {\dot {\mathfrak {m}}}{R _ {0}}.
$$

Comparing with (72.3), (72.4), we see that in the magnetic dipole case, E and H are expressed in terms of m in the same way as—H and E are expressed in terms of d for the electric dipole case.

The spectral components of the potentials of the quadrupole radiation are:

$$
A _ {\alpha} ^ {(\omega)} = \frac {i k}{6} D _ {\alpha \beta} ^ {(\omega)} \frac {\partial}{\partial X _ {\beta}} \frac {e ^ {i k R _ {0}}}{R _ {0}}, \quad \phi^ {(\omega)} = \frac {1}{6} D _ {\alpha \beta} ^ {(\omega)} \frac {\partial^ {2}}{\partial X _ {\alpha} \partial X _ {\beta}} \frac {e ^ {i k R _ {0}}}{R _ {0}}.
$$

Because of their complexity, we shall not give the expressions for the field.

[Source: The Classical Theory of Fields, §72, Problem 1, English PDF pp. 204–205.]

---
